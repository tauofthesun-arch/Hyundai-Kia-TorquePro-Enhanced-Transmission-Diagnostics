# Reference vehicle test — 2026-12-03

Owner-reported results for v0.2.0, carried forward unchanged in v0.3.0-beta equations. US 2018 Hyundai Sonata LF SEL 2.4 GDI six-speed automatic; Veepeak OBDCheck BLE; Torque Pro on Android. Exact transmission code, app version, Android version and device model not recorded. No raw road-test logs supplied for this test.

| Sensor | Result | Observation |
|---|---|---|
| ATF temperature | Pass | Warmed/cooled as expected; within 2°F of infrared surface reading |
| TCM engine RPM | Pass | Matched standard Torque engine RPM |
| Vehicle speed | Pass | Owner reports pass |
| Relative accelerator | Pass | Owner reports pass |
| Turbine RPM | Pass | Owner reports pass |
| Output RPM | Pass | Owner reports pass |
| Converter slip RPM | Pass | Owner reports pass |
| Actual gear | Pass | Followed full forward gear range |
| Selector | Unresolved | Values 18–20 rather than expected selector mapping |
| Commanded gear | Unresolved | First two appeared correct, then values 9–18 |
| Brake | Fail | Constant 241/high with no response to pedal |

Eight functional passes, two unresolved, one fail. These are observational tests, not precision calibration. External IR measures case surface, not internal fluid. Repackaged CSV files structurally checked, not imported or vehicle-tested anew.
