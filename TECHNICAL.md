# Technical notes — v0.3.0-beta

All entries use header `7E1`, request `2201A0`, expected response `62 01 A0` from `7E9`. The reference vehicle returned a multi-frame payload reported as 47 bytes. Torque byte labels are inferred from the working N anchor and upstream bit positions, then tested qualitatively by the owner. The CSV fields follow Torque's eight-column format; no scale or start/stop fields are encoded.

| Signal | Equation | Reference result |
|---|---|---|
| ATF °F | `(N*9)/5)-40` | Pass |
| TCM engine RPM | `(E*256+F)/4` | Pass |
| Vehicle speed km/h | `G` | Pass |
| Relative accelerator % | `(I*100)/255` | Pass |
| Turbine RPM | `(J*256+K)/4` | Pass |
| Output RPM | `(L*256+M)/4` | Pass |
| Converter slip RPM | `(Q*256+R)/4-512` | Pass |
| Actual gear raw | `V` | Pass in forward gears |
| Selector raw | `U` | Unresolved |
| Commanded gear raw | `W` | Unresolved |
| Brake raw | `Y` | Failed |

The three unresolved entries are retained only for reproducible debugging, not as valid sensors. Actual gear's P/R/N codes remain unverified. Do not infer lockup command from slip alone. No TCC command or solenoid duty definition is included. No active tests, security access, resets, or programming.

ATF conversion: upstream raw minus 40 yields Celsius; Fahrenheit is raw times 9/5 minus 40. Exact user-tested parser syntax retained. No new equation begins with double opening parentheses.
