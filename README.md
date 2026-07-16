# Home Assistant Smart Meter + Electricity Cost Dashboard

Track your electricity meter in real time and estimate your bill *before it
arrives*, inside Home Assistant. Built and tested against a **Landis+Gyr
E450** meter read via **ESPHome**, with cost math modelled on a flat
domestic tariff with net metering (Cyprus/EAC billing structure), but the
cost-tracking package is generic enough to adapt to most flat-rate
electricity tariffs.

This repo has two independent pieces — use one or both:

| Folder | What it is | Requires |
|---|---|---|
| `packages/` | An HA **package** (helpers + automation + template sensors) that turns a handful of numbers from your bill into a live running cost estimate for the current billing period | Core Home Assistant only, no custom cards |
| `dashboard/` | A Lovelace **view** (live power flow, meter detail tiles, and a "Cost This Period" tile) | [HACS](https://hacs.xyz/) + `power-flow-card-plus`, `mushroom`, `card-mod` |

## Prerequisites

- Home Assistant with a smart-meter integration exposing cumulative
  import/export energy sensors (kWh) and, ideally, instantaneous power,
  voltage, current, frequency, and power factor. This was built against a
  Landis+Gyr E450 read via ESPHome over an M-Bus/DLMS interface (a common
  pattern for European DLMS/COSEM smart meters). If you're reading a
  different meter or through a different integration, just make sure it
  exposes at least cumulative import/export energy — that's the only hard
  requirement — and adapt the entity IDs accordingly.
- A flat-rate (non-time-of-use) electricity tariff with a fixed or roughly
  fixed billing cycle length.
- (Optional, for the dashboard) [HACS](https://hacs.xyz/) installed, with
  these frontend cards added:
  - `power-flow-card-plus`
  - `mushroom`
  - `card-mod`

## Install: cost tracker package

1. Copy `packages/eac_cost_tracker.yaml` to `config/packages/` in your HA
   config.
2. If you don't already have packages enabled, add to `configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
   Restart Home Assistant (only needed once, or when adding a brand-new
   package file).
3. Open the package file and replace every occurrence of
   `landis_test_node` with your own meter device's entity prefix (find it
   under **Settings → Devices & Services → Entities**), or repoint the two
   `grid_energy_import_total` / `grid_energy_export_total` sensors at
   whatever cumulative energy entities you already have.
4. From a dashboard card or **Developer Tools → States**, fill in the
   helpers using your latest bill — see
   [`docs/RATES_EXAMPLE.md`](docs/RATES_EXAMPLE.md) for a worked example of
   where each number comes from on a typical bill.
5. Each time a new bill arrives, update the same helpers with the new
   period's numbers. That's the entire ongoing maintenance.

This gives you four new sensors: `EAC Period Net kWh`, `EAC Period Cost
Estimate`, `EAC Period Days Remaining`, and `EAC Period Projected Cost` (a
straight-line projection to the end of the period based on your usage so
far).

## Install: dashboard view

1. Install the three required cards via **HACS → Frontend** if you haven't
   already, then reload/clear your browser cache.
2. In your dashboard, add a new view and paste in the contents of
   `dashboard/eac_dashboard_view.yaml` via the **Raw configuration editor**.
3. Replace every entity ID in the file with your own — the header comment
   at the top of that file lists exactly which entities to swap and why.
4. The last card in the view (`Cost This Period`) depends on the package
   above being installed first.

## Customizing

- **Different billing cycle length?** Change `timedelta(days=63)` in the
  package's automation to match your provider.
- **Time-of-use tariff instead of flat rate?** You'll need to extend the
  `EAC Period Cost Estimate` template sensor to weight kWh by rate band
  instead of a single blended rate — the current math assumes one rate
  applies to the whole period.
- **No solar / no net metering?** Leave the export helpers at `0`; the cost
  math still works, it just always treats "net kWh" as equal to gross
  import.
- **Different meter / integration entirely?** Only the two energy sensors
  referenced in the package's template sensors need to exist — everything
  else in the dashboard view is optional detail tiles you can delete if
  your integration doesn't expose those data points.

## What's *not* included

This repo does not include the ESPHome firmware/YAML for reading the meter
itself — only the Home Assistant-side cost tracking and dashboard, which
work with whatever smart-meter integration is already feeding entities into
your HA instance.
## Changelog

### 2026-07-16
- Fixed a race condition in `EAC Period Cost Estimate`: it previously read
  its net/gross kWh from two intermediate template sensors, which could
  transiently update out of sync and produce a nonsense spike (seen: a
  jump to several hundred euros for under a second). It now computes
  net/gross kWh directly from the raw meter sensors inline, removing the
  extra hop.

### 2026-07-05
- Fixed `EAC Period Days Elapsed` reporting `unknown` due to subtracting
  a timezone-naive date from Home Assistant's timezone-aware `now()`.
  Now compares `.date()` on both sides.
- Fixed the derived period start date being off by one day — the meter
  reading that ends one billing period is the same reading that starts
  the next, so no `+1 day` offset is needed.
- Corrected the assumed billing cycle length from ~61 days to a fixed
  63 days (9 weeks), based on confirming the reading route always lands
  on the same weekday.

### 2026-07-04
- Initial release: cost tracker package and dashboard view.


## License

MIT — see [LICENSE](LICENSE). Use, modify, and share freely; no warranty.
Electricity billing rules vary by country and provider — verify the cost
math matches your own tariff structure before relying on it financially.
