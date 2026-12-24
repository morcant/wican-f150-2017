# Ford F-150 2017 · WiCAN PRO

Installed 2026-12-24 on firmware `6.0.0-beta.19`. Verified stationary at idle, not calibrated under load. All 27 Ford-specific parameters refreshed on the adapter and reported numeric values in Home Assistant. The original 38 standard requests remain intact.

- [Vehicle profile](Ford-F150-2017-live.json) — the current single catalog entry. Not a full device restore file.
- [AutoPID tables](live-autopid.json) — the installed standard and vehicle-specific rows with polling periods. Replacing a table overwrites its existing rows. Export your own configuration first.
- [Installation and rollback notes](LIVE-NOTES.txt) — the three `before-*.json` files cover only the pre-install AutoPID tables, settings and vehicle association, not a full backup.

Vehicle: `Ford: F150 2017`. Specific polling enabled, init `ATTP6;ATCAF1;`. Transmission requests use `7E1` rather than the Transit profile’s `7E0`. `SHIFT_RAW` is a selector code, not actual gear. Tire pressure uses a divisor of 20. Confirm wheel positions against the cluster. Battery temperature and actual gear were excluded due to questionable readings.

## Installed Ford reads

| Parameter | Request → reply | PID | Unit | Interval (s) |
|---|---|---|---|---:|
| `TYRE_P_FL` | 726 → 72E | `222813` | psi | 30 |
| `TYRE_P_FR` | 726 → 72E | `222814` | psi | 30 |
| `TYRE_P_RR` | 726 → 72E | `222815` | psi | 30 |
| `TYRE_P_RL` | 726 → 72E | `222816` | psi | 30 |
| `BATT_SOC` | 726 → 72E | `224028` | % | 30 |
| `BATT_CURRENT` | 726 → 72E | `224209` | A | 15 |
| `OIL_LIFE` | 7E0 → 7E8 | `22054B` | % | 30 |
| `TRAN_F_TEMP` | 7E1 → 7E9 | `221E1C` | °C | 5 |
| `TC_SLIP` | 7E1 → 7E9 | `221E14` | rpm | 5 |
| `CMD_LINE_PRESS` | 7E1 → 7E9 | `221E1A` | kPa | 15 |
| `CYL_HEAD_CORR` | 7E0 → 7E8 | `220334` | °C | 15 |
| `MISFIRE_CYCLE` | 7E0 → 7E8 | `220345` | none | 15 |
| `GEN_TARGET_V` | 7E0 → 7E8 | `220304` | V | 15 |
| `GEN_CURRENT` | 7E0 → 7E8 | `2204F7` | A | 15 |
| `FAN_REQUEST` | 7E0 → 7E8 | `2203B9` | % | 15 |
| `FUEL_PUMP_DUTY` | 7E0 → 7E8 | `220307` | % | 15 |
| `LOW_FUEL_PRESS` | 7E0 → 7E8 | `220548` | psi | 15 |
| `HPFP_TARGET` | 7E0 → 7E8 | `2203DC` | psi | 15 |
| `AC_PRESSURE` | 7E0 → 7E8 | `220393` | psi | 15 |
| `OCTANE_ADJ` | 7E0 → 7E8 | `2203E8` | none | 15 |
| `WASTEGATE` | 7E0 → 7E8 | `220462` | % | 15 |
| `TIP_ABS` | 7E0 → 7E8 | `22033E` | psi | 15 |
| `TIP_TARGET` | 7E0 → 7E8 | `220466` | psi | 15 |
| `FUEL_TEMP` | 7E0 → 7E8 | `220429` | °C | 15 |
| `INT_CAM_DUTY` | 7E0 → 7E8 | `220316` | % | 15 |
| `EXH_CAM_DUTY` | 7E0 → 7E8 | `220317` | % | 15 |
| `SHIFT_RAW` | 7E1 → 7E9 | `221E23` | none | 5 |

## Sources

Based on [MeatPi’s North American Transit profile](https://github.com/meatpiHQ/wican-fw/blob/main/vehicle_profiles/ford/transit.json) and [OBDb Ford F-150](https://github.com/OBDb/Ford-F-150). Adapted signal data is shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Changes include ECU routing, signal selection, scaling, naming, bounds and polling intervals.
