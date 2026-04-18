# Bosch Integration — Complete Reference

A consolidated record of every problem investigated, reasoning applied, change made, and decision taken across all Claude sessions concerning the Bosch TC100 integration in Home Assistant. This document is intended both as a human-readable reference and as context you can pass to Claude Code for continuing work.

---

## 1. Environment & context

- **Home Assistant instance**: "Namai" at `ha.pauliusgulbinas.lt` (Europe/Vilnius), VM in Proxmox on LAN
- **HA version at last check**: 2026.3.4
- **Boiler**: Bosch TC100 (Nefit / EASYCONTROL) — firmware/device identifier `022200`
- **Protocol**: XMPP via Bosch cloud relay (not direct LAN XMPP)
- **HA integration**: `home-assistant-bosch-custom-component` (HACS) wrapping the `bosch-thermostat-client-python` library, which is bundled inside the HA Docker container rather than installed via pip
- **Device JSON file**: `bosch_thermostat_client/db/nefit/022200.json` — originally contributed via Paulius's earlier PR
- **Key storage paths**:
  - Custom component: `/config/custom_components/bosch/` (a.k.a. `/homeassistant/custom_components/bosch/` depending on shell)
  - Sensor subpackage: `/config/custom_components/bosch/sensor/`
  - `__pycache__` directories at both levels — must be cleared as a matter of reflex before any reload/restart meant to pick up an edit (see §6)
- **Supporting tools**: HA MCP (ha-mcp v7.1.0), Terminal add-on, File Editor add-on, SQLite Web add-on, HACS. `python3` CLI is *not* available on HAOS; use the HA container's embedded Python indirectly.

---

## 2. Timeline of sessions

| Session (chat title) | Date | Primary focus |
|---|---|---|
| Home Assistant visibility check | 2026-03-22 | Initial diagnosis; `base.py` `AttributeError` fix; URI casing PR submitted |
| System logs issue identification | 2026-03-24 / 25 | Gateway stuck after HA update; `energy.py` fixes; `recording.py` and `statistic_helper.py` patches drafted; `__init__.py` executor wrapper proposed |
| Bosch integration duplicate notifications | 2026-03-24 | Tuning of `automation.bosch_integration_failed_notification`; failure-mode pattern analysis |
| XMPP connection and password errors after recent changes | 2026-03-25 | Executor wrapper in `__init__.py` broke XMPP → reverted; root cause traced to UPnP `force_poll`; `statistic_helper.py` `mean_type` saga |
| Gas price calculation issue | 2026-04-16 / 17 | `sensor.gas_price` rebuild; Energy dashboard re-linking to Bosch external statistics |
| Bosch integration SSL blocking issue | 2026-04-18 | Confirmation that integration is healthy, blocking SSL is the last remaining open item |
| Bosch integration file modifications | 2026-04-18 | Consolidation: list of files touched and their status |

---

## 3. Architecture notes (useful before reading the fix log)

- The HA component is a **thin wrapper** around `bosch_thermostat_client`. Almost all the URI/endpoint knowledge lives in the library, not in `custom_components/bosch/`.
- The library uses a **JSON database** under `bosch_thermostat_client/db/<vendor>/<model>.json`. Your device matches `db/nefit/022200.json`. URI strings like `/dhwCircuits/dhwA/thermaldesinfect/lastResult` are defined there — **not** hardcoded in Python.
- `BoschGateway.__init__` for XMPP instantiates an `aioxmpp`/`slixmpp` client. This is **event-loop-sensitive** — constructing it off the main event-loop thread breaks the connection (see §4.1).
- External statistics are written by `custom_components/bosch/sensor/statistic_helper.py` via `async_add_external_statistics`. They show up under statistic IDs like `energy:chcentral_heatingexternal` and `energy:hwhot_waterexternal`.
- When Python source changes appear to have no effect after an integration reload, **suspect cached state** — both `__pycache__` on disk and `sys.modules` in memory. See §6 for the full mechanism and recovery recipes.

---

## 4. Issues, reasoning, and outcomes

### 4.1 `__init__.py` — SSL blocking in `BoschGateway()` construction

**Problem observed**
- `homeassistant.util.loop` warnings on every startup: `load_default_certs` and `set_default_verify_paths` blocking the event loop, originating at `custom_components/bosch/__init__.py` line 239 (inside `BoschGateway(...)`).
- After HA updates or internet blips, the gateway sometimes enters a half-initialised state that only a manual reload (or full restart) clears — so the blocking calls are also correlated with fragile startup behaviour.

**Experiment performed (2026-03-24)**
- Hypothesis: moving `BoschGateway(...)` into `hass.async_add_executor_job(_create_gateway)` would push the blocking SSL setup to a worker thread and make startup cleaner.
- Patch drafted: wrapped the `BoschGateway(...)` construction in an inner `_create_gateway()` function and awaited it via `async_add_executor_job`.

**Negative result (2026-03-25)**
- XMPP authentication started failing with misleading "check your password" errors from the very first boot — integration stuck in `setup_retry`.
- Root cause: `BoschGateway.__init__` for XMPP constructs the `aioxmpp` client, which internally calls `asyncio.get_event_loop()`. When executed inside a thread-pool worker, no running event loop exists in that thread, so the XMPP client is bound to the wrong loop and `gateway.check_connection()` fails immediately.
- Decision: **revert**. The executor wrapper is incompatible with XMPP regardless of whether it would work for the HTTP protocol.

**Net state of the file on disk**
- `__init__.py` is **unchanged from the upstream HACS release**. The upstream code already used a direct `BoschGateway(...)` call on the event loop thread — the executor-wrapper experiment was performed against a working copy and the change was never left in place on the live system.
- The two SSL blocking warnings are accepted as a known cosmetic cost of keeping XMPP functional (HA 2026.3 still tolerates them as warnings, not errors).
- The correct long-term fix would be to patch `slixmpp`/`aioxmpp` itself to defer SSL context creation — out of scope and not currently planned.

**Status**: 🧠 No code change on disk. The important outcome of this investigation is the lesson: **never wrap `BoschGateway(...)` construction in `async_add_executor_job`** — XMPP breaks every time, regardless of retry logic, because `aioxmpp` binds to the wrong event loop.

---

### 4.2 `sensor/base.py` — `AttributeError` flood on every poll

**Problem observed**
- Log flooded (22,000+ lines) with `AttributeError` around every 30-second poll cycle.
- Tracebacks pointed at `base.py` line ~118 referencing `self._attr_state_class`.

**Reasoning**
- In `BoschBaseSensor.__init__`, `_attr_state_class` was set **conditionally**: `if self._bosch_object.state_class:`. For sensors where the underlying Bosch object returned no `state_class`, the attribute was never set at all — and later code referenced `self._attr_state_class` directly, raising `AttributeError`.
- Initial attempts using `getattr(self, "_attr_state_class", None)` partially helped but didn't cover every reference path; on Python 3.14 the property getter on the parent HA class can still raise if backing attribute is missing.
- Clean solution: **always set the attribute**, falling back to `None`.

**Fix applied**
```python
# In __init__ of the sensor base class:
self._attr_state_class = self._bosch_object.state_class or None
```
And revert any adjacent `try/except AttributeError` scaffolding to the simple comparison:
```python
self._state = (
    None
    if self._attr_state_class == "measurement"
    else self._bosch_object.state
)
```

**Status**: ✅ Applied. Error flood confirmed gone in post-fix log.

---

### 4.3 `sensor/energy.py` — multiple teardown-race and null-guard bugs

**Problem observed**
- `AttributeError: 'NoneType' object has no attribute 'get'` and `KeyError: None` in `async_update`, `append_statistics`, and `_insert_statistics`, especially around integration reload/teardown and when the XMPP gateway dropped mid-session.
- Gas statistics (`energy:chcentral_heatingexternal`, `energy:hwhot_waterexternal`) would get "stuck" after crashes, requiring a manual `DELETE FROM statistics WHERE metadata_id IN (3, 4)` to recover.

**Reasoning**
- During teardown, scheduled `async_update` callbacks could fire after `_bosch_object` data was cleared but before the coroutine was cancelled.
- `_insert_statistics` writes statistics in a loop; a crash mid-run could leave a partial/inconsistent row, and the next clean run would then blindly continue from that bad offset.
- Some methods had classic boolean-logic bugs: `not data and not data.get(VALUE)` short-circuits the wrong way when `data is None`, raising `AttributeError` on `.get()`.
- `last_entry.values()` dropped the date-key; `append_statistics` expected each entry to carry `"d"` (date).

**Fixes applied**
1. `async_update`: guard `if self._bosch_object is None: return` at the very top.
2. `async_update`: guard `if data is None: …` with a proper `return` before any `.get()`.
3. `async_update`: added missing `return` after setting `STATE_UNAVAILABLE` (code was falling through to `value.get()` against `None`).
4. `append_statistics`: guard `if self._attr_read_key is None: return`.
5. `append_statistics`: guard for malformed entries where `stat["d"]` could be `None`; `isinstance(stat, dict)` defensive check.
6. `_insert_statistics`: `if self._bosch_object is None: return` at the top.
7. `_insert_statistics`: split into an outer wrapper + inner `_insert_statistics_inner` with `try/except` — any crash now logs a warning and defers to the next cycle rather than corrupting statistics.
8. `last_entry.values()` → `[{**v, "d": k} for k, v in last_entry.items()]` so date keys survive.

**Status**: ✅ All applied. These fixes also eliminate the need for the manual `DELETE FROM statistics WHERE metadata_id IN (3, 4)` workaround going forward.

---

### 4.4 `sensor/recording.py` — `and` vs `or` null guard (bug identified, fix not applied)

**Problem observed**
- `AttributeError: 'NoneType' object has no attribute 'get'` inside `async_old_gather_update` when `data` was `None`.

**Reasoning**
- The guard was `if not data and not data.get(VALUE):`. When `data is None`, `not data` is `True` and Python evaluates `not data.get(VALUE)` — which crashes.
- Logically, the intent is **either** empty `data` **or** missing `VALUE` → should be `or`.

**Proposed fix (never saved to live system)**
```python
if not data or not data.get(VALUE):
```

**Status**: ⏳ **Not applied on disk.** The bug was identified and the one-character patch drafted during the 2026-03-24 session, but the change was never actually saved to the live `/config/custom_components/bosch/sensor/recording.py`. The bug remains latent — when `data` is `None` during a teardown race or gateway hiccup, `async_old_gather_update` will still crash. Low priority because it only fires under rare conditions, but should be applied the next time `recording.py` is touched.

---

### 4.5 `sensor/statistic_helper.py` — `mean_type` / `StatisticMetaData` saga (⏳ still pending)

**Problem observed**
- HA warning: *"Detected that custom integration 'bosch' doesn't specify `mean_type` when calling `async_import_statistics` at `custom_components/bosch/sensor/statistic_helper.py`, line 113 … This will stop working in Home Assistant 2026.11"*.
- After attempted fixes, HA's recorder started raising SQLite `NOT NULL` constraint errors when trying to UPDATE `statistics_meta.mean_type`.

**Reasoning and iteration history**
1. First attempt: add `mean_type=None` to `StatisticMetaData(...)`. HA still complained — the default `None` is exactly what the warning is about.
2. Second attempt: add `mean_type=StatisticMeanType.NONE` (enum value `0`). The enum wasn't imported; once imported it still behaved the same because…
3. **Root cause identified**: In HA 2026.3, `StatisticMetaData` is a plain `TypedDict`, but the recorder internally derives `mean_type` from `has_mean`. If `has_mean=False` is passed alongside, `mean_type` gets coerced back to `None`, which then fails the DB `NOT NULL` constraint.
4. Third attempt: remove `has_mean` entirely and pass only `mean_type=0`. Also tried manually setting `meta["mean_type"] = 0` after construction to bypass any TypedDict coercion.
5. None of the attempts appeared to take effect — **both Python caches were serving stale state** (see §6 for the full mechanism). At least some of the "no-op" behaviour was genuinely stale bytecode and sticky `sys.modules`, not broken fixes.
6. During these attempts the DB ended up with rows HA couldn't UPDATE, so the gas statistics got into a bad state. The workaround (`DELETE FROM statistics WHERE metadata_id IN (3, 4)`) was applied manually; IDs 3 and 4 correspond to `energy:chcentral_heatingexternal` and `energy:hwhot_waterexternal`.
7. **All the `statistic_helper.py` changes were ultimately reverted** to restore a clean baseline.

**Current state**
- File on disk is back to the upstream baseline.
- `mean_type` warning is still printed. Not fatal in 2026.3, but **must be fixed before HA 2026.11** when `mean_type` becomes mandatory.
- Next attempt must begin with the §6.5 recovery recipes — clear both `__pycache__` dirs, full HA restart, verify bytecode matches source — *before* drawing any conclusion from recorder behaviour. Half the "this fix doesn't work" conclusions in the previous session were caching artefacts.
- Suggested next investigation path: read `/usr/src/homeassistant/homeassistant/components/recorder/models/statistics.py` inside the HA Docker container to see exactly what `StatisticMetaData` accepts and how `mean_type` is derived in 2026.3 / 2026.11.

**Also pending in this file** (spotted during audit, never applied): a `get_last_stats_before_date` unguarded dict access — if `self.statistic_id` is not present in the `last_stats` dict (first run, empty DB, after reload), it raises `KeyError`. The fix is a simple `if self.statistic_id not in last_stats: …` guard.

**Status**: ⏳ Pending. Mandatory before HA 2026.11.

---

### 4.6 `bosch-thermostat-client-python` — URI casing in `db/nefit/022200.json`

**Problem observed**
- Recurring log warnings every ~60s:
  - `Can't update data for thermaldesinfect lastResult. Trying uri: /dhwCircuits/dhwA/thermaldesinfect/lastResult`
  - `Can't update data for thermaldesinfect weekDay. Trying uri: /dhwCircuits/dhwA/thermaldesinfect/weekDay`

**Reasoning**
- Initially assumed the boiler didn't support the endpoints at all.
- The `bosch_scan.json` Paulius shared proved otherwise — the boiler exposes `…/thermaldesinfect/lastresult` and `…/thermaldesinfect/weekday` (all lowercase). Thermal disinfection had run, so real values exist.
- The library's device JSON (`db/nefit/022200.json`) had the camelCase spellings `lastResult` and `weekDay` — a simple case-sensitivity mismatch with the boiler firmware.

**Fix submitted**
- PR against `bosch-thermostat-client-python`: change `lastResult` → `lastresult` and `weekDay` → `weekday` in `db/nefit/022200.json`.
- Awaiting merge and subsequent PyPI release; HACS will pick it up on next integration update.

**Status**: ✅ PR submitted, ⏳ awaiting merge + PyPI release. Until then, the two warnings will continue to appear every minute (cosmetic).

---

## 5. Related infrastructure issues that affected Bosch (but aren't Bosch bugs)

Several outages blamed on the Bosch integration turned out to be upstream infrastructure problems. Recording them here so they aren't re-diagnosed as Bosch bugs in future sessions.

### 5.1 UPnP `force_poll` on ASUS RT-AX86U causing IP instability

- Symptom: XMPP and Forecast.Solar both failing; HA's `system_health` showed host connectivity OK but cloud DNS resolution `pending`.
- Observed the router's reported external IP flipping between the real WAN IP (`78.56.33.140`) and a bogus `40.0.5.0`.
- Root cause: the ASUS router's UPnP daemon returned inconsistent responses to rapid `GetExternalIPAddress` polls triggered by HA's UPnP integration with `force_poll` enabled. The flapping destabilised DNS and broke every cloud-dependent integration — not just Bosch.
- Fix: **disable `force_poll`** in the UPnP integration (Settings → Devices & Services → RT-AX86U-45D0 (UPnP) → Configure → uncheck "Force poll"). Keep it off.
- Lesson: when Bosch XMPP breaks and *another* cloud integration also breaks simultaneously, suspect HA-level networking before touching Bosch code.

### 5.2 Boiler IP-change drops (`unavailable` for 10–99 s)

- History analysis revealed two distinct failure modes:
  - `unknown` — ~3 s blips on HA restart; harmless, ignored by the notification automation.
  - `unavailable` — 10–99 s genuine drops; often correlated with router events, DHCP lease renewals, or the TC100's onboard WiFi reconnecting.
- Mitigation recommended: **static DHCP reservation** for the boiler in the ASUS router, based on its MAC. Not yet applied.
- Diagnostic tip: when the Bosch app on phone works but HA doesn't, the boiler and Bosch cloud are healthy — the issue is between HA and the XMPP relay (network or code).

### 5.3 Stale Bosch config entry IDs

- When the integration was deleted and re-added, HA generated a fresh config entry with no stored credentials, and XMPP started failing with misleading "check your password" errors.
- Recovery: go through **Settings → Devices & Services → Add Integration → Bosch** and re-enter the access key and access token from the boiler label.
- Current entry ID (as of last observed): `01KMKBXJV7VAEBVPF7HJ50JNGP`. IDs change on delete/recreate — always re-query after reconfiguration.

---

## 6. The `__pycache__` pitfall — how Python's caches lie to you

Python source changes under `/config/custom_components/bosch/**/*.py` may appear to have **no effect** after an integration reload, or even after a full HA restart, because of two overlapping caches that Python maintains. During the `mean_type` session of 2026-03-25 we repeatedly modified `statistic_helper.py` and repeatedly saw HA's recorder behaving as if the file still contained the old code. Hours of debugging came down to these caches. This section documents the mechanics so future sessions don't repeat the confusion.

### 6.1 The two caches that compound

1. **On-disk bytecode cache** (`__pycache__/*.pyc`) — compiled bytecode stored next to the source. Defined by PEP 3147 (directory layout) and PEP 552 (validation).
2. **In-memory module cache** (`sys.modules`) — every imported module is kept alive in the running HA process and reused on subsequent `import` statements.

Neither cache is cleared automatically. Neither is cleared by HA's "Reload integration" button. Both have to go before Python will see a new version of your `.py` file.

### 6.2 How Python decides whether to reuse a `.pyc`

Per PEP 552, the default behaviour is **timestamp-based invalidation**: Python stores the source file's mtime and size in the `.pyc` header and, on import, compares them against the source on disk. If they match, the `.pyc` is trusted and the source is never re-parsed.

**This check runs at whole-second mtime resolution.** CPython issue [31772](https://bugs.python.org/issue31772) (still open as of 2026) describes the failure mode: *"SourceLoader uses stale bytecode in case of equal mtime seconds."* If the `.pyc` was written in the same second that the source file is later overwritten, Python concludes the `.pyc` is still valid and **keeps running the old bytecode**. This is exactly the pattern hit when a file is saved via the File Editor add-on and HA is asked to reload a fraction of a second later — or when a paste-and-save via `str_replace` lands inside the same wall-clock second as the previous compilation.

Hash-based invalidation (the `check_source` flag in the `.pyc` header) is immune to this bug but is **not the default** — you'd have to have compiled with `compileall --invalidation-mode=checked-hash`, which nobody does in practice.

### 6.3 How `sys.modules` keeps the old code alive

Even if the `.pyc` on disk *is* regenerated, `sys.modules` still holds the module object imported at HA startup. Subsequent `import custom_components.bosch.sensor.statistic_helper` statements return that cached object without re-reading the file.

`importlib.reload()` only partially fixes this: it re-executes the module body against the same module object, but it does **not** remove old attributes. If you delete a function from the source and call `importlib.reload`, the deleted function is still callable via the module object because reload doesn't touch keys that no longer exist in the new source.

HA's "Reload integration" button is a config-entry-level operation: it calls `async_unload_entry` and then `async_setup_entry`. It does not call `importlib.reload`, does not evict anything from `sys.modules`, and does not re-read the `.py` file from disk. It only re-runs setup logic against the already-loaded module. This is the direct answer to the 2019 HA feature request *"Reload custom component without restart"* that is still open as of 2026: HA's reload genuinely cannot pick up source changes.

### 6.4 How both caches conspired against us during the `mean_type` session

The debugging pattern was:
1. Edit `statistic_helper.py` via File Editor.
2. Trigger integration reload.
3. Look at the recorder error → still says `mean_type=None`.
4. Edit again, reload, repeat.

What was actually happening:
- Step 1 writes new source to disk, but the mtime can land in the same second as the previous `.pyc`. Python's SourceLoader says "cached bytecode is valid, no need to recompile."
- Step 2 does not re-import the module at all — HA's reload skips that step. Even if the `.pyc` *had* been regenerated, `sys.modules` would still hold the old module object from startup.
- Step 3 runs the **original** `statistic_metadata` function loaded at boot, which produces `mean_type=None`.

Neither cache ever broke the loop on its own. Both had to be cleared, and the integration had to be fully re-imported via a full HA restart.

### 6.5 Reliable recovery recipes

**Always clear both cache directories before a restart that's meant to pick up a `.py` edit:**
```bash
rm -rf /config/custom_components/bosch/__pycache__
rm -rf /config/custom_components/bosch/sensor/__pycache__
```

**Always follow up with a full HA restart, not an integration reload.** Reload does not flush `sys.modules`; restart does.

**Verify what's actually on disk before blaming the cache.** Windows line endings (`\r\n`) repeatedly confused `str_replace` during these sessions — the tool may report success while the file is actually unchanged, or changed in subtle ways that don't match what you expect. Use `sha256sum` or `wc -c` on the file before and after the edit to confirm bytes actually changed. For files with `\r\n` line endings, inline `python3 -c "content = open(...).read(); ... open(..., 'w').write(content)"` replacement is more reliable than `str_replace`.

**If you suspect the same-second mtime bug specifically:** `touch <file.py>` to bump mtime forward by at least a second before deleting `__pycache__`. This guarantees the new `.pyc` will have a distinctly different timestamp header.

**Nuclear option — disable bytecode writing entirely for a debugging session.** Setting `PYTHONDONTWRITEBYTECODE=1` in the HA container environment prevents `.pyc` generation entirely (at the cost of slightly slower startup). Not recommended as a permanent setting, but useful to rule out the bytecode cache as a variable while debugging. Note that existing `.pyc` files in `__pycache__` are still *used* even with this set — it only stops new ones being *written* — so you'd still need to clear the folder first.

### 6.6 Troubleshooting flowchart

| Symptom | Likely cause | What to clear / do |
|---|---|---|
| Edited file, reloaded integration, no behaviour change | `sys.modules` still holds old module; `.pyc` possibly stale too | Clear both `__pycache__` dirs → **full HA restart** (not reload) |
| Edited, deleted `__pycache__`, full restart, still no change | File wasn't actually saved as expected, or wrong file edited | `sha256sum` the source on disk and compare to intended content; confirm you're editing `/config/custom_components/bosch/...` and not an `/mnt/user-data/outputs/` staging copy |
| Changes take effect occasionally but not always | Same-second mtime bug (CPython issue 31772) | `touch <file.py>` to bump mtime, `rm -rf __pycache__`, restart |
| Error traceback points at a line number that doesn't match current source | Runtime executing stale bytecode; line numbers correspond to old `.pyc` | Clear both `__pycache__` dirs, restart |
| Removed a function/attribute, but it's still being called | `importlib.reload` partial-reload trap — reload doesn't delete keys | Full HA restart — reload alone cannot remove attributes from a module object |
| Log still references old content of a fixed line (e.g. *"doesn't specify `mean_type`"* after adding it) | Classic combo: `.pyc` stale + `sys.modules` cached | Both caches cleared, full restart, then verify by reading the exact line: `sed -n '113p' statistic_helper.py` |
| `str_replace` reported success but file behaves unchanged | Windows `\r\n` line endings in pasted file, or the `old_str` didn't match exactly | Re-read file with `view`, compare to what you intended to write, prefer inline `python3 -c` replacement for `\r\n` files |

### 6.7 Other reliability notes learned the hard way

- **Full HA restart is more reliable than integration reload even when bytecode isn't the issue** — reload may timeout during unload because the XMPP connector blocks trying to close a dead connection.
- **Clearing logs in the HA UI does not clear the underlying log file on disk** — when isolating post-reload behaviour, find the last `Unloading Bosch` line number and `awk "NR>$LAST"` onwards.
- **GitHub raw/blob URLs are consistently blocked** by the `web_fetch` tool — upload files directly or paste contents into chat.
- **HA developers themselves routinely delete `__pycache__`** when testing custom component edits. From HA core issue 150545: *"I follow the usual process of copying to custom_components, adding a version to the manifest, ensured I have a translation and I also deleted pycache."* This is expected workflow, not a workaround.

---

## 7. Automation: `automation.bosch_integration_failed_notification`

**Automation ID**: `1758222297298`

**Evolution across sessions**
1. Fired twice on every outage because the trigger watched `sensor.central_heating` *and* `sensor.hot_water` — both went `unavailable` almost simultaneously → two independent trigger fires.
2. Added `for: 5s` so both sensors had time to settle before firing. Then kept `mode: single`.
3. Observed that brief 3-second `unknown` blips on HA restart were still spamming; switched the trigger to only `to: unavailable` and raised the stability window to `for: 30s`.
4. When the integration went genuinely down for hours, the notification re-fired repeatedly in a loop; added a 30-minute delay action after the notification, so `mode: single` blocks any re-trigger for that cooldown window.
5. Added `max_exceeded: silent` to suppress the "Already running" log warning when both sensors drop simultaneously.

**Final configuration (currently in place)**
- Triggers: `sensor.central_heating` or `sensor.hot_water` → `unavailable` or `unknown`, `for: 30s`
- Mode: `single`, `max_exceeded: silent`
- Actions: `notify.mobile_app_paulius_pixel_6` with title "Bosch integration", then a 30-minute delay to enforce cooldown.

---

## 8. Gas price / Energy dashboard wiring (related fallout)

Arose out of the Bosch statistics being wiped after crashes (`metadata_id` 3 and 4 deletions). Not Bosch code but Bosch-adjacent and worth keeping together.

- `sensor.gas_price` was rebuilt multiple times as a template helper. The final working config uses:
  - Template: `{% set prices = {2024: 0.59, 2025: 0.69, 2026: 0.65} %}\n{{ prices.get(now().year, 0.65) }}`
  - `state_class: measurement`, `unit_of_measurement: EUR/m³`, no `device_class` (HA rejects `monetary` here)
- The Energy dashboard must be re-linked to the Bosch **external statistics** (`energy:chcentral_heatingexternal`, `energy:hwhot_waterexternal`), not to the live entity `sensor.central_heating` which has shown persistent bad values (`-17` for ~30 days). The external stats are healthy (sum ~7,416 m³ at last check).
- Re-linking path: **Settings → Energy → Gas → pencil → clear selection → search `chcentral`** / `hwhot_water` and pick the `Stats …` option (which corresponds to the external stat).
- If either external stat disappears from the Energy dropdown, the cause is almost always that `metadata_id` rows 3 or 4 were deleted and haven't been repopulated yet by the Bosch integration's next statistics cycle — wait an hour for the next push, then it reappears.

---

## 9. Summary: what's done vs what's pending

### ✅ Applied and confirmed working

| Area | Change | File / location |
|---|---|---|
| `AttributeError` flood | `self._attr_state_class = self._bosch_object.state_class or None` | `custom_components/bosch/sensor/base.py` |
| Teardown-race guards | `_bosch_object`, `data`, `_attr_read_key` None guards; missing `return`; `isinstance`/`d` guards; `_insert_statistics` try/except wrapper; `last_entry` date-key fix | `custom_components/bosch/sensor/energy.py` |
| Notification tuning | `for: 30s`, `mode: single`, `max_exceeded: silent`, 30-min cooldown delay | `automation.bosch_integration_failed_notification` |
| URI casing PR | `lastResult`/`weekDay` → `lastresult`/`weekday` | `bosch-thermostat-client-python` `db/nefit/022200.json` (submitted) |
| UPnP workaround | `force_poll` disabled on ASUS router UPnP integration | HA UPnP integration settings |

### 🧠 Lessons learned / confirmed negative results (no file change on disk)

| Area | Lesson | File |
|---|---|---|
| Event-loop safety | **Do not** wrap `BoschGateway(...)` in `async_add_executor_job` — `aioxmpp` binds to the wrong loop and XMPP breaks every time. Upstream direct call is correct; the file is unchanged from the HACS release. | `custom_components/bosch/__init__.py` |

### ⏳ Pending / open items

| Item | Urgency | Next step |
|---|---|---|
| `recording.py` `and → or` null guard fix | Low (only fires on teardown race with `data=None`) | Apply `if not data or not data.get(VALUE):` in `async_old_gather_update`. Patch was drafted in the 2026-03-24 session but never reached the live system. |
| `mean_type` missing in `async_import_statistics` | **Mandatory before HA 2026.11** | Clear both `__pycache__` dirs (§6.5), then patch `statistic_helper.py` to match what HA 2026.3 / 2026.11 `StatisticMetaData` actually accepts — verify by reading `/usr/src/homeassistant/homeassistant/components/recorder/models/statistics.py` inside the HA container before editing. **Do not conclude "fix doesn't work" without confirming cache state first** — half the "it's not working" signals last session were caching artefacts. |
| `get_last_stats_before_date` unguarded dict access | Low (edge case) | Add `if self.statistic_id not in last_stats: …` guard in `statistic_helper.py` |
| Blocking SSL calls in `__init__.py` | Low (warnings only, tolerated by HA 2026.3) | Real fix lives in `slixmpp`/`aioxmpp` — defer SSL context creation off the init path. Out of scope unless HA escalates from warning to error. |
| URI-casing PR merge + PyPI release | Blocked on upstream maintainer | Monitor `bosch-thermostat-client-python` releases; bump the HACS-installed version when available |
| Static DHCP reservation for TC100 boiler | Low | Set a MAC-based reservation in ASUS router admin to eliminate the most common `unavailable` cause |
| Recorder DB bloat from `sensor.inverter_current_electricity_generation_statistics_time` | Separate issue, tracked here because it pollutes logs when diagnosing Bosch | Add `recorder.exclude.entities` entry in `configuration.yaml` and run a `recorder.purge` with `keep_days: 10, repack: true` via Developer Tools → Actions |

### Notes for whoever picks this up next (human or Claude Code)

- Before concluding that any edit "didn't work", run the §6.6 troubleshooting flowchart. The `mean_type` session wasted hours on this — don't repeat it.
- Always clear `__pycache__` when editing `custom_components/bosch/**/*.py` and verify the running bytecode matches the on-disk source before drawing conclusions from runtime behaviour.
- Never wrap `BoschGateway(...)` construction in an executor — XMPP breaks. This is confirmed, not a theory.
- Bosch config entry IDs change when the integration is deleted/recreated — re-query before passing them to tool calls.
- When Bosch is the obvious suspect but *another* cloud integration is also failing, check HA networking (UPnP, DNS) before touching Bosch code.
- For statistics corruption: `DELETE FROM statistics WHERE metadata_id IN (3, 4)` remains the manual recovery path. After the `energy.py` guards, it should be rarely needed.
- `recording.py` and `__init__.py` on disk are currently **identical to the upstream HACS release**. The only on-disk modifications are in `sensor/base.py` and `sensor/energy.py`.
