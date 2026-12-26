# Diagnostic requests not added to the polling schedule

These observations apply to one 2017 F-150, not every powertrain or model year. Requests and ECU addresses are hexadecimal. Match **both** the transmit address and the command. A negative response is not a measurement, and silence does not prove that a feature is absent.

## Explicitly rejected

The module replied `7F 22 31` (request out of range) under the tested conditions.

| TX → RX | Request | Interpretation |
|---|---|---|
| `7E0 → 7E8` | `22F4A6`, `22F45E` | Odometer and fuel rate, respectively. |
| `7E0 → 7E8` | `221E1C`, `221E14`, `221E1A` | Transmission temperature, converter slip and commanded line pressure. **Keep the working `7E1 → 7E9` routes.** |
| `7E0 → 7E8` | `221E12`, `220542` | Current gear candidate and an additional diagnostic read. |
| `7E0 → 7E8` and `7E1 → 7E9` | `221E19` | Commanded transmission ratio candidate. |

## No data

These requests produced no usable reply. Recheck the route and operating conditions before retrying; do not poll them continuously.

| TX → expected RX | Request | Candidate |
|---|---|---|
| `7E0 → 7E8` | `015C`, `015E`, `01A6` | Oil temperature, fuel rate and odometer. Also absent from the advertised support map. |
| `720 → 728` | `22404C` | Cluster odometer; no reply in two sessions. |
| `730 → 738` | `22DD01` | Steering module odometer. |
| `764 → 76C` | `22DD01`, `22A224` | Forward sensing module odometer and cruise target speed. |

## Not advertised, not individually tested

The PCM support maps on `7E0 → 7E8` did not advertise `0162`/`0163` (actual/reference torque), `0167`/`0168` (additional coolant/intake temperatures), `018E` (friction torque), `019D` (alternate fuel rate) or `019E` (exhaust flow). The `0180` map did not advertise a continuation to `01A0`. The direct `01A6` test is listed separately above.

## Responses excluded from routine polling

| TX → RX | Request | Reason |
|---|---|---|
| `726 → 72E` | `224027` | Battery age exceeded the published range. Verify scaling and reset behavior. |
| `726 → 72E` | `224029` | Battery temperature interpretation remains uncertain. |
| `7E1 → 7E9` | `221E12` | Reply did not establish actual gear. Do not substitute the selector code. |
| `7E0 → 7E8` | `22F42F` | Matched standard `012F` in two idle comparisons. No evidence of better filtering. |
| `7E0 → 7E8` | `0151` | Fuel type responded; no need for continuous polling. |
| `7E0 → 7E8` | `019F` | Multi-frame reply. Do not decode with a single-frame byte offset. |

See the [installed profile and validation notes](README.md) and the [OBDb Ford F-150 definitions](https://github.com/OBDb/Ford-F-150/blob/main/signalsets/v3/default.json). Record a new confirmed route separately rather than replacing a rejection on a different ECU.
