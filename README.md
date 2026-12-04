# Hyundai-Kia Enhanced Diagnostics for Torque Pro

**v0.3.0-beta | 2026-12-04 | Community testing release**

Free, importable manufacturer-specific transmission sensor definitions for Android Torque Pro. Created by a vehicle owner with ChatGPT-assisted research, conversion and packaging. Independent project; not affiliated with Hyundai, Kia, Torque, Veepeak or OBDb.

## Why this exists

I needed to read transmission fluid temperature on my 2018 Hyundai Sonata SEL without buying another expensive scan tool. Many free diagnostic apps I tried were difficult to use because of intrusive promotions or subscription prompts. The separate Advanced EX for Hyundai add-on for Torque Pro was incompatible with the newer Android devices used in our testing. This is a firsthand observation, not a claim about every Android version. Our CSV packages use native Torque Pro functionality and require no Hyundai add-on or additional paid plugins. Rather than depend on that plugin, we used Torque Pro's built-in custom PID support and an existing Veepeak OBDCheck BLE adapter.

Torque Pro is a separately purchased third-party Android application. It supports custom sensor definitions imported as ordinary CSV files, so an entire sensor set can be added in one operation instead of typing each equation. It also offers customizable displays and data logging. This project provides the CSV data free of charge; it does not distribute Torque Pro, promise that it is free, or add active tests, coding, resets or flashing.

## Download and install

- [Eight field-tested sensors](pids/Hyundai_Kia_Transmission_v0.3.0-beta.csv) — recommended for a fresh installation.
- [Seven additional sensors](pids/Hyundai_Kia_Additional_7_v0.3.0-beta.csv) — use if you already have our working ATF PID.
- [Three experimental sensors](pids/Hyundai_Kia_Experimental_3_v0.3.0-beta.csv) — optional debugging only; known unresolved readings on the reference car.

Import only one of the first two files. Do not import the ZIP itself. See [installation and troubleshooting](INSTALL.md).

## What works

Eight sensors passed owner testing on a US-market 2018 Sonata SEL 2.4L GDI with conventional six-speed automatic, Veepeak OBDCheck BLE and Torque Pro on Android: ATF temperature, TCM engine RPM, vehicle speed, relative accelerator position, turbine RPM, output shaft RPM, torque converter slip and actual gear. The owner reported engine RPM matched the standard Torque reading and actual gear followed the full gear range. ATF temperature warmed and cooled as expected and agreed within 2°F with an infrared surface measurement; this is not a calibration of internal fluid temperature. Other passes are qualitative owner reports, not independent instrument calibration.

See [test record](test-results/2018-sonata.md) and [technical definitions](TECHNICAL.md). The new release files preserve the tested equations; the repackaged CSVs have passed structural checks but have not been re-imported on Android.

## Which cars might work?

See the [compatibility matrix](COMPATIBILITY.md) for Hyundai and Kia model/year candidates. Only the reference Sonata is field-tested. Related transmission hardware or a matching public diagnostic definition does not establish compatibility. Test individual sensors on your own car before relying on them.

## Help us expand coverage

Please open a GitHub issue using the vehicle-test template. Successful, unsuccessful and partial results are all useful. Do not post VINs, license plates, serial numbers, account details or location-bearing logs. See [contribution guidelines](CONTRIBUTING.md).

## Support the project

If these definitions saved you time or the cost of another diagnostic scanner, please consider a voluntary contribution: **[Support Tau of the Sun on Ko-fi](https://ko-fi.com/tauofthesun)**.

Donations help fund adapter compatibility testing, access to reference diagnostic instruments and service documentation, vehicle testing, and continued development. All PID downloads and documentation are available without donation or subscription to this project. Testing, feedback and corrections are equally welcome. Contributions are not represented as tax-deductible charitable gifts.

## Independence and disclaimer

This independent community project is not affiliated with, sponsored by, or endorsed by the developers of Torque Pro, Hyundai Motor Company, Kia Corporation, Veepeak, Foxwell, or OBDb. Torque Pro is a separately developed commercial application. Product names and trademarks belong to their respective owners and are used only for identification and compatibility. Donations support this independent project, not those companies.

## Safety and license

All included requests are read-only (service 22, identifier 01A0). Read-only does not guarantee correct interpretation or risk-free communication. Test stationary first; do not interact with the tablet while driving. Verify readings against appropriate reference instruments before fluid servicing or repair decisions. Follow the service procedure for your exact vehicle. No warranty.

The adapted PID data and release documentation are offered under [CC BY-SA 4.0](LICENSE.md). See [sources and attribution](SOURCES.md). No proprietary Foxwell files are included. OBDb requests contact before launching products incorporating its data; contact support@clutch.engineering and see the upstream repository notice before publication.
