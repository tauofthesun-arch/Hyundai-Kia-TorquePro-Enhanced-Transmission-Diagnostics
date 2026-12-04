# Installation and troubleshooting

v0.3.0-beta

1. Install Torque Pro separately from its official Android distribution. Connect a supported Bluetooth OBD-II adapter following its manufacturer instructions. Veepeak OBDCheck BLE is the tested adapter.
2. Download one CSV from `pids/`. Use the eight-sensor file for a new setup, or the seven-sensor file if the ATF PID already exists.
3. In Android's file manager enable hidden files and copy the CSV into `.torque/extendedpids/` under internal shared storage; create the folder if necessary. Android storage restrictions and Torque versions can change the accessible folder. If your app exposes a file import option, use it; otherwise consult its documentation for the installed version. Do not grant untrusted file managers broad access.
4. In Torque Pro open Settings > Manage extra PIDs/Sensors > menu > Add predefined set, then select the CSV. See https://wiki.torque-bhp.com/view/PIDs for the documented format and legacy folder method.
5. Check each imported definition. If import fails, add manually with the eight CSV fields, scale x1, blank start/stop commands. Do not change the proven ATF equation merely to balance its parentheses.
6. Open Realtime Information, long-press an empty area, Add display, choose Digital Display, select the imported sensor and size it. CSV files add sensors, not dashboard layouts.
7. Test one sensor at a time while stationary. The PID editor TEST button may show raw responses. A positive reply begins 62 01 A0 after transport framing. A value of zero or a plausible number alone is not validation. If no data, check adapter connection, the exact header and request; do not send unknown write commands.
8. Compare engine RPM and speed with standard gauges; check output speed at rest; compare ATF against cold ambient and a suitable reference scanner; check slip against engine minus turbine speed, allowing for sign, sampling and operating conditions. Actual gear should follow shifts. Log automatically or use a passenger during driving.
9. If a sensor is wrong, stop relying on it and delete that custom entry. Keep a backup of existing settings. Avoid duplicate imports; remove only the added entries to roll back. Disconnect the adapter if communications become abnormal.

The tested ATF equation is exactly `(N*9)/5)-40` (one opening parenthesis, two closing parentheses). Its unusual syntax was accepted on the reference installation; other versions may reject it. The mathematically equivalent intended conversion is raw N times 9 divided by 5 minus 40. If needed, test a balanced variant separately and report the result; do not silently replace the field-tested expression.
