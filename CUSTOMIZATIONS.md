# Personal Bosch Integration Customizations

## What was changed

Three files in `custom_components/bosch/sensor/` were modified from the upstream v0.28.2 release:

### `sensor/energy.py`
Gas usage is converted from kWh to m³ by dividing by 11.5 in `append_statistics`:
```python
_value = round(round(stat[self._attr_read_key] / 24, 2) / 11.5, 2)
```

The divisor 11.5 was validated against actual gas meter readings:

| Period | HA gas dashboard | Actual meter | Difference |
|--------|-----------------|--------------|------------|
| 2025-01-27 → 2025-12-27 | 1010.4 m³ | 1005 m³ | +0.54% |

Note: the Bosch app displays kWh/m³ figures that differ significantly from what the API provides to HA — do not use the Bosch app's own totals to derive this factor. Use actual gas meter readings compared against the HA gas dashboard instead. To re-validate or adjust the factor in the future:

> ideal divisor = 11.5 × (HA m³ for period) / (actual meter m³ for same period)

### `sensor/statistic_helper.py`
Two fixes for HA 2026+ compatibility:
- `StatisticMeanType` support — newer HA versions replaced `has_mean=False` with `mean_type=StatisticMeanType.NONE`. The HA version handles both with a try/except import and builds `StatisticMetaData` kwargs dynamically.
- `unit_class` field — detected via annotation inspection and passed as `None` if present.
- Null-safety in `get_last_stats_before_date` — returns `{}` early if `statistic_id` is not in `last_stats`, preventing a `KeyError` crash.

### `sensor/base.py`
Minor simplification of `state_class` assignment:
```python
self._attr_state_class = self._bosch_object.state_class or None
```

---

## Repository setup

The local repo is a fork of the original:

| Remote | URL |
|--------|-----|
| `origin` | `https://github.com/biciukas/home-assistant-bosch-custom-component` (your fork) |
| `upstream` | `https://github.com/bosch-thermostat/home-assistant-bosch-custom-component` (original) |

Customizations live on the `my-customizations` branch. `master` tracks upstream and is never directly modified.

---

## When a new upstream version is released

```bash
# 1. Pull the new upstream changes into local master
git checkout master
git fetch upstream
git merge upstream/master

# 2. Rebase your customizations on top
git checkout my-customizations
git rebase master

# 3. Resolve any conflicts, then push
git push origin my-customizations --force-with-lease
```

After pushing, HA will pick up the update on the next HACS refresh (or trigger it manually in HACS).

---

## HACS setup

To have HACS install from your fork's `my-customizations` branch instead of the original repo:

### One-time setup
1. In HA, go to **HACS → Integrations**
2. Find the Bosch integration and **remove** it
3. Go to **HACS → ⋮ (top right) → Custom repositories**
4. Add `biciukas/home-assistant-bosch-custom-component` with category **Integration**
5. Back in **HACS → Integrations**, find your fork and install it
6. During install (or via the repository options), select branch **`my-customizations`**

After this, HACS installs and updates from your fork's branch rather than the upstream release.

### Automating the rebase with GitHub Actions

Add this file to your fork at `.github/workflows/sync-upstream.yml` to automatically rebase `my-customizations` whenever upstream pushes to `master`:

```yaml
name: Sync with upstream

on:
  schedule:
    - cron: '0 6 * * *'  # daily at 06:00 UTC
  workflow_dispatch:

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: my-customizations
          fetch-depth: 0
          token: ${{ secrets.GITHUB_TOKEN }}

      - name: Configure git
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"

      - name: Fetch upstream
        run: git fetch https://github.com/bosch-thermostat/home-assistant-bosch-custom-component.git master:upstream-master

      - name: Rebase onto upstream master
        run: git rebase upstream-master

      - name: Push
        run: git push origin my-customizations --force-with-lease
```

> **Note:** If the rebase hits a conflict (e.g. upstream changed one of your 3 files), the action will fail and you will need to resolve it manually using the steps in the section above.
