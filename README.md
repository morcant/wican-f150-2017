# Ford F-150 2017 · WiCAN PRO

Tested on firmware `6.0.0-beta.19`. The AutoPID table contains **114 requests** (38 standard and 76 Ford-specific) producing **118 diagnostic parameters**, plus **4 passive CAN filters** for **122 parameters** total. Road tests covered selected signals, including the provisional battery counters. Their units and circuit assignments remain unverified.

See [diagnostic exclusions](UNSUPPORTED.md) for rejected requests, missing replies and uncertain decodes.

- [Vehicle profile](Ford-F150-2017-live.json) — the current single catalog entry. Not a full device restore file.
- [AutoPID tables](live-autopid.json) — the installed standard and vehicle-specific rows with polling periods. Replacing a table overwrites its existing rows. Export your own configuration first.
- [Installation and rollback notes](LIVE-NOTES.txt) — the three `before-*.json` files cover only the pre-install AutoPID tables, settings and vehicle association, not a full backup.

Vehicle: `Ford: F150 2017`. Specific polling enabled, init `ATTP6;ATCAF1;`. Transmission requests use `7E1` rather than the Transit profile’s `7E0`. `SHIFT_RAW` is a selector code, not actual gear. Tire pressure uses a divisor of 20. Confirm wheel positions against the cluster. Battery temperature and actual gear were excluded due to questionable readings.

## Stage 1 passive CAN filters

**Parked test only.** All four signals reached Home Assistant alongside diagnostic polling. The native CAN subscriber dropped frames and reported form errors, even though the SD parameter logger reported no drops. Do not rely on every transition being captured. Road behavior, sleep and wake recovery remain unverified. Wheel speeds are not included.

| Signal | Frame | Interpretation and limits |
|---|---|---|
| `ODO_CAN` | `0x430` | Whole kilometers. Matched the cluster at one stop; verify increments. |
| `FUEL_DISPLAY_CAN` | `0x434` | Percent. Consistent with the gauge at rest; filtering in motion is unconfirmed. |
| `RANGE_CAN_RAW` | `0x263` | Raw code 6 agreed with 2H. Other positions and physical engagement are not verified. |
| `OIL_TEMP_CAN` | `0x156` | Degrees Celsius. Changed during idle; no independent temperature reference. |

Back up your current tables and settings first. The JSON files do not configure the CAN interface. On the tested truck, keep AutoPID enabled, set the native CAN interface to **listen-only at 500 kbit/s**, enable **Read main-bus filters with the CAN interface** (`filters_via_can`) and restart the adapter while parked. Leave raw CAN logging off. Verify your vehicle's bus rate before use. Use the vehicle entry or the complete table, not both.

Check `stats.filters_via_can.active`, `published` and `drops_11` in `/api/autopid`, plus polling freshness and SD errors. If the native interface is unavailable, filters can use OBD monitor windows instead. A payload change can trigger processing before the five-second period expires. To revert, restore your own saved table and settings, restart and verify polling.

Signal reference: [Ford/Lincoln powertrain DBC](https://github.com/commaai/opendbc/blob/a6512a3fce110752565773b503c3d80a814389e7/opendbc/dbc/ford_lincoln_base_pt.dbc). See the [beta.19 implementation](https://github.com/meatpiHQ/meatpi-components/blob/v6.0.0p-beta.19/components/autopid/autopid_hs.h) for native filter behavior.

## Road-test findings

**Verified** means checked against an independent reference. **Road-tested** means the signal responded plausibly while driving. A road-tested formula can still be **provisional** until its units and interpretation are confirmed. **Unreliable** signals should not drive alerts or calculations. **Excluded** signals are absent from this profile.

| Signal | Evidence and remaining checks |
|---|---|
| `SHIFT_RAW` | Road-tested selector, not the gear in use. Repeated shifts support 100 = Park, 101 = Reverse and 103 = Drive. Confirm 102 with a sustained Neutral selection before using that mapping. |
| `TRAN_F_TEMP` | Road-tested through warm-up. Compare with an independent transmission temperature reading before setting alerts. |
| `TC_SLIP`, `CMD_LINE_PRESS`, `OIL_PRESS_EST`, `TIP_ABS` | Road-tested, scaling provisional. Values varied under load. Check against a reference scan tool; commanded pressure is not measured pressure. |
| `MISFIRE_CYCLE` | Provisional. Changes near engine starts do not establish a misfire. Check the counter definition and reset behavior. |
| `FuelTankLevel` | Unreliable for consumption estimates: transient zeros appeared between nonzero samples. Compare with the cluster and investigate a filtered signal. |
| `DistanceSinceCodeClear` | Not an odometer. The standard counter can saturate at 65,535 km. Do not use it to detect trips. |
| Actual gear and battery temperature | Excluded. Transfer-case mode and differential-lock status also need dedicated, independently tested signals. |

### Interpreting road-test data

- A brief `SHIFT_RAW` value of 102 between Drive and Park does not establish that the driver selected Neutral. Polling can miss intermediate positions. Validate the mapping with a sustained selection while stationary.
- `TC_SLIP` approached zero during warm highway cruising, consistent with converter lockup. A median over changed states does not measure time spent locked.
- `FAN_REQUEST` decreased as `ECT_FINE` fell after a temperature peak. This is commanded duty, not measured fan speed.
- `MISFIRE_CYCLE` increased during stationary cold warm-up but not during subsequent driving. It read zero on a warm restart. The counter alone cannot diagnose a misfire.
- `FuelTankLevel` sometimes returned zero for a single polling interval while moving. Preserve raw readings and require a sustained low level before alerting.
- The ignition-off discharge counter advanced by the first observation after a stop. The charge counter advanced later in a different run. A polling timestamp does not establish when a counter changed or whether it measures amp-hours.
- A persistent difference between tire channels warrants a cold gauge check. Confirm wheel assignments before inferring a leak.

For Home Assistant backfill, verify timestamped states as well as the import result. A later restart recovered driving history after an earlier connection failed. Check deferred rows, rejects and logger storage errors separately; zero reported drops alone cannot prove complete coverage.

## Polling changes

The following intervals apply to `live-autopid.json`, not the catalog entry. These are requested intervals; sampling can take longer when multiple requests share the bus. Other intervals are unchanged.

| Interval | Requests |
|---|---|
| 1 s | `CalcEngineLoad`, `IntakeManiAbsPress`, `EngineRPM`, `VehicleSpeed`, `TC_SLIP`, `SHIFT_RAW`, `PEDAL_POS` |
| 2 s | `CMD_LINE_PRESS`, `WASTEGATE`, `TIP_ABS`, `TIP_TARGET`, `OIL_PRESS_EST`, `TQ_REQ` |
| 10 s | `EngineCoolantTemp`, `IntakeAirTemperature`, `CatTempBank1Sens1`, `CatTempBank2Sens1`, `AmbientAirTemp`, `TRAN_F_TEMP`, `CYL_HEAD_CORR`, `FUEL_TEMP`, `ECT_FINE`, `AMBIENT_ALT` |
| 60 s | `TYRE_P_FL`, `TYRE_P_FR`, `TYRE_P_RR`, `TYRE_P_RL` |

## Installed Ford reads

| Parameter | Request → reply | PID | Unit | Interval (s) |
|---|---|---|---|---:|
| `TYRE_P_FL` | 726 → 72E | `222813` | psi | 60 |
| `TYRE_P_FR` | 726 → 72E | `222814` | psi | 60 |
| `TYRE_P_RR` | 726 → 72E | `222815` | psi | 60 |
| `TYRE_P_RL` | 726 → 72E | `222816` | psi | 60 |
| `BATT_SOC` | 726 → 72E | `224028` | % | 30 |
| `BATT_CURRENT` | 726 → 72E | `224209` | A | 15 |
| `OIL_LIFE` | 7E0 → 7E8 | `22054B` | % | 30 |
| `TRAN_F_TEMP` | 7E1 → 7E9 | `221E1C` | °C | 10 |
| `TC_SLIP` | 7E1 → 7E9 | `221E14` | rpm | 1 |
| `CMD_LINE_PRESS` | 7E1 → 7E9 | `221E1A` | kPa | 2 |
| `CYL_HEAD_CORR` | 7E0 → 7E8 | `220334` | °C | 10 |
| `MISFIRE_CYCLE` | 7E0 → 7E8 | `220345` | none | 15 |
| `GEN_TARGET_V` | 7E0 → 7E8 | `220304` | V | 15 |
| `GEN_CURRENT` | 7E0 → 7E8 | `2204F7` | A | 15 |
| `FAN_REQUEST` | 7E0 → 7E8 | `2203B9` | % | 15 |
| `FUEL_PUMP_DUTY` | 7E0 → 7E8 | `220307` | % | 15 |
| `LOW_FUEL_PRESS` | 7E0 → 7E8 | `220548` | psi | 15 |
| `HPFP_TARGET` | 7E0 → 7E8 | `2203DC` | psi | 15 |
| `AC_PRESSURE` | 7E0 → 7E8 | `220393` | psi | 15 |
| `OCTANE_ADJ` | 7E0 → 7E8 | `2203E8` | none | 15 |
| `WASTEGATE` | 7E0 → 7E8 | `220462` | % | 2 |
| `TIP_ABS` | 7E0 → 7E8 | `22033E` | psi | 2 |
| `TIP_TARGET` | 7E0 → 7E8 | `220466` | psi | 2 |
| `FUEL_TEMP` | 7E0 → 7E8 | `220429` | °C | 10 |
| `INT_CAM_DUTY` | 7E0 → 7E8 | `220316` | % | 15 |
| `EXH_CAM_DUTY` | 7E0 → 7E8 | `220317` | % | 15 |
| `SHIFT_RAW` | 7E1 → 7E9 | `221E23` | none | 1 |

## Added Ford reads — provisional

All rows in this section returned data at idle. The formulas, units and meanings are **unconfirmed**. Do not use for alerts. The following checks are required before removing the provisional flags:

- [ ] Compare oil pressure to a trusted independent measurement at cold start and warm idle. Do not treat the raw switch byte as a warning bit.
- [ ] Compare target and measured pressures and angles, pedal, torque demand, bypass and grille duty against a trusted scan tool across operating conditions.
- [ ] Establish the six knock counters’ reset rules, and compare signed misfire acceleration to the Ford monitor. Neither represents a verified fault count.
- [ ] Confirm signed cam angles, ignition corrections, sentinel values and error scaling. Verify raw A/C, injection, oil switch and monitor bitfields and manifold/charge temperature offsets.
- [ ] Cross-check voltage, pressure, temperature and sensor scaling. Do not interpret the quiescent estimate with the engine running as parasitic draw.

| Parameter | Request → reply | PID | Unit | Interval (s) |
|---|---|---|---|---:|
| `OIL_PRESS_EST` | 7E0 → 7E8 | `220415` | kPa | 2 |
| `GRILLE_DUTY` | 7E0 → 7E8 | `220707` | % | 30 |
| `CHARGE_TEMP_RAW` | 7E0 → 7E8 | `220461` | none | 30 |
| `LPFP_DES` | 7E0 → 7E8 | `22041F` | psi | 10 |
| `PEDAL_POS` | 7E0 → 7E8 | `22032B` | % | 1 |
| `TQ_REQ` | 7E0 → 7E8 | `2203AF` | % | 2 |
| `THROTTLE_ACT` | 7E0 → 7E8 | `22093C` | ° | 10 |
| `THROTTLE_DES` | 7E0 → 7E8 | `22091A` | ° | 10 |
| `ECT_FINE` | 7E0 → 7E8 | `22038F` | °C | 10 |
| `IGN_CORR_1` | 7E0 → 7E8 | `2203EC` | ° | 15 |
| `IGN_TIME_1` | 7E0 → 7E8 | `22116B` | ° | 15 |
| `AC_STATE_RAW` | 7E0 → 7E8 | `22099B` | none | 30 |
| `MAN_TEMP_RAW` | 7E0 → 7E8 | `2203CA` | none | 30 |
| `INJ_MODE_RAW` | 7E0 → 7E8 | `22046F` | none | 30 |
| `BYPASS_CMD` | 7E0 → 7E8 | `220427` | none | 15 |
| `CAM_INT_ACT` | 7E0 → 7E8 | `220318` | ° | 15 |
| `CAM_EXH_ACT` | 7E0 → 7E8 | `220319` | ° | 15 |
| `OIL_SW_RAW` | 7E0 → 7E8 | `220416` | none | 30 |
| `MIS_MON_RAW` | 7E0 → 7E8 | `2203C0` | none | 30 |
| `QUIESCENT_EST` | 726 → 72E | `224025` | mA | 60 |
| `BCM_VOLT` | 726 → 72E | `2241E8` | V | 30 |
| `BARO_FINE` | 7E0 → 7E8 | `220353` | psi | 30 |
| `AMBIENT_ALT` | 7E0 → 7E8 | `22057D` | °C | 10 |
| `MAP_SENS_V` | 7E0 → 7E8 | `220301` | V | 30 |
| `HPFP_SENS_V` | 7E0 → 7E8 | `220324` | V | 30 |
| `LPFP_SENS_V` | 7E0 → 7E8 | `22054D` | V | 30 |
| `CAM_EXH_DES` | 7E0 → 7E8 | `2203BB` | ° | 15 |
| `CAM_INT_DES` | 7E0 → 7E8 | `2203BC` | ° | 15 |
| `CAM_INT_ERR` | 7E0 → 7E8 | `22031A` | ° | 15 |
| `CAM_EXH_ERR` | 7E0 → 7E8 | `22031B` | ° | 15 |
| `KNOCK_1` | 7E0 → 7E8 | `2205AC` | none | 15 |
| `KNOCK_2` | 7E0 → 7E8 | `2205AD` | none | 15 |
| `KNOCK_3` | 7E0 → 7E8 | `2205AE` | none | 15 |
| `KNOCK_4` | 7E0 → 7E8 | `2205AF` | none | 15 |
| `KNOCK_5` | 7E0 → 7E8 | `2205B0` | none | 15 |
| `KNOCK_6` | 7E0 → 7E8 | `2205B1` | none | 15 |
| `MIS_ACCEL_1` | 7E0 → 7E8 | `220382` | none | 15 |
| `MIS_ACCEL_2` | 7E0 → 7E8 | `220388` | none | 15 |
| `MIS_ACCEL_3` | 7E0 → 7E8 | `22038A` | none | 15 |
| `MIS_ACCEL_4` | 7E0 → 7E8 | `22038B` | none | 15 |
| `MIS_ACCEL_5` | 7E0 → 7E8 | `22038C` | none | 15 |
| `MIS_ACCEL_6` | 7E0 → 7E8 | `220398` | none | 15 |

## Battery management — seven provisional reads

Each request returned a matching positive response more than once in Park. All seven updated on the adapter and reached Home Assistant. This checks communication, not calibration. Do not use these values for alerts or battery-life estimates yet.

| Parameter | Request → reply | PID | Unit | Interval (s) |
|---|---|---|---|---:|
| `BATT_CHG_IGN_NORM` | 726 → 72E | `22401E` | normalized | 60 |
| `BATT_DIS_ON_NORM` | 726 → 72E | `224021` | normalized | 60 |
| `BATT_DIS_OFF_NORM` | 726 → 72E | `224026` | normalized | 60 |
| `BATT_STATE_RAW` | 726 → 72E | `22420A` | raw | 30 |
| `BATT_FLAGS_RAW` | 726 → 72E | `2241A9` | raw | 30 |
| `AUX_CTRL_RAW` | 726 → 72E | `2240D1` | raw | 60 |
| `BATT_B_EST` | 726 → 72E | `22423C` | A (candidate) | 30 |

- `BATT_CHG_IGN_NORM`, `BATT_DIS_ON_NORM`, `BATT_DIS_OFF_NORM`: normalized cumulative charge with ignition on and discharge with engine on/off. Divide the unsigned word by ten. These are **not established amp-hours**. Compare before shutdown and after the next start.
- `BATT_STATE_RAW`, `BATT_FLAGS_RAW`, `AUX_CTRL_RAW`: state detection, management flags and auxiliary control mode. Keep the flags as a 32-bit field until individual bits are verified.
- `BATT_B_EST`: signed word divided by 32. Confirm circuit and direction independently. Do not equate this with the existing predicted `BATT_CURRENT` or assume a second battery is installed.

## Sources

Based on [MeatPi’s North American Transit profile](https://github.com/meatpiHQ/wican-fw/blob/main/vehicle_profiles/ford/transit.json) and [OBDb Ford F-150](https://github.com/OBDb/Ford-F-150). Adapted signal data is shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Changes include ECU routing, signal selection, scaling, naming, bounds and polling intervals.