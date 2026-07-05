# Finding your rates on an EAC bill (worked example)

This package needs 8 numeric rates/fees plus your last bill's meter
readings, entered once per billing cycle into the `input_number` /
`input_datetime` helpers created by `packages/eac_cost_tracker.yaml`.

The example numbers below are **illustrative only** — they do not belong to
anyone's real account. Replace every value with what's printed on *your own*
current bill.

| Helper | What to look for on your bill | Example value |
|---|---|---|
| `EAC Last Bill End Date` | The billing period end date | `2026-03-14` |
| `EAC Period Start Import kWh` | "Τελευταία" / latest cumulative **import** meter reading | `9820.5` |
| `EAC Period Start Export kWh` | "Τελευταία" / latest cumulative **export** meter reading (only if you have solar/net-metering) | `3110.2` |
| `EAC Generation Rate` | Generation charge, €/kWh | `0.165` |
| `EAC Network Rate` | Network/distribution charge, €/kWh | `0.041` |
| `EAC Fuel Adjustment Rate` | Fuel cost adjustment, €/kWh | `0.019` |
| `EAC PSO Rate` | Public Service Obligation charge, €/kWh | `0.0006` |
| `EAC RES Fund Rate` | Renewable Energy Sources fund charge, €/kWh | `0.004` |
| `EAC Meter Mgmt Fee` | Flat meter management/rental fee, € | `0.90` |
| `EAC Supply Fee` | Flat standing/supply charge, € | `7.50` |
| `EAC VAT Rate` | VAT percentage applied to the above | `5` |

## Notes

- This package assumes a single, blended domestic flat-rate tariff (no
  day/night split). If your tariff has time-of-use rates, you'll need to
  extend the template sensor math in the package to weight kWh by rate
  band.
- "Net kWh" in the package is `(import − import_start) − (export − export_start)`
  — i.e. it accounts for solar export offsetting import under net metering.
  If you don't have solar/net metering, just leave the export helpers at 0
  and they'll have no effect.
- The billing cycle length defaults to 63 days in the package's automation
  (`timedelta(days=63)`). Check your own last two bills' start/end dates and
  adjust that number if your provider's cycle is different (e.g. exactly 60
  or 61 days, or a calendar-month cycle).
- Rates change periodically (e.g. fuel adjustment is often revised monthly
  or bimonthly by the utility) — that's exactly why these live as editable
  helpers rather than hardcoded numbers: update them each time a new bill
  arrives.
