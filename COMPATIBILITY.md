# Candidate vehicle compatibility

v0.3.0-beta — United States model years unless noted. These are recruitment targets, not a fitment guarantee or exhaustive worldwide list. Only conventional six-speed automatic variants are in scope for this release. Confirm engine, transmission and market; exclude manual, DCT, CVT/IVT, hybrid and eight-speed versions even within listed years. Older ECUs may require different commands such as 21A0; this release does not implement that alternative.

## A. Field-tested

| Make/model | Year | Engine | Transmission | Result |
|---|---|---|---|---|
| Hyundai Sonata SEL (LF) | 2018 | 2.4 GDI | Conventional 6AT | 8 functional passes; 3 unresolved |

## B. Priority candidates: matching model-level OBDb 2201A0 definitions

The source databases contain the same request/header and ATF offset/scaling. The year ranges below are recruitment ranges from prior research, not statements that every year supports the request. Some upstream entries explicitly flag these years for debugging; see SOURCES.md. No other vehicle has been tested by this project.

| Make/model | Candidate years | Engine/configuration |
|---|---|---|
| Hyundai Sonata LF | 2015–2019 | 2.4 GDI 6AT |
| Hyundai Sonata YF | 2011–2014 | 2.4 GDI 6AT; older protocol likely |
| Hyundai Santa Fe Sport | 2013–2018 | 2.4 GDI 6AT |
| Hyundai Tucson LM | 2010–2015 | 2.4 6AT |
| Hyundai Tucson TL | 2018–2021 | 2.4 6AT |
| Kia Optima JF | 2016–2020 | 2.4 GDI 6AT |
| Kia Optima TF/QF | 2011–2015 | 2.4 GDI 6AT; older protocol likely |
| Kia Sportage SL | 2011–2016 | 2.4 6AT |
| Kia Sportage QL | 2017–2022 | 2.4 6AT |
| Kia Sorento XM | 2011–2015 | 2.4 6AT |
| Kia Sorento UM | 2016–2020 | 2.4 6AT |

## C. Broader exploration: related six-speed hardware only

These are lower-confidence leads from transmission application and parts-fitment sources, not evidence of the same diagnostic response. Year windows are intentionally limited to source-covered examples; verify individual trim and gearbox. Other markets and years welcome as separate test reports.

| Make/model | Candidate years | Candidate configurations |
|---|---|---|
| Hyundai Accent | 2012–2017 | 1.6 6AT |
| Hyundai Azera | 2012–2017 | 3.3 6AT |
| Hyundai Elantra | 2012–2016 | 1.8/2.0 6AT |
| Hyundai Elantra GT | 2014–2018 | 6AT variants |
| Hyundai Elantra Coupe | 2014 | 6AT variants |
| Hyundai Kona | 2018 | 2.0 6AT |
| Hyundai Santa Fe | 2010–2018 | conventional 6AT variants |
| Hyundai Sonata / Kia Optima | 2011–2017 | other gasoline 6AT configurations, verify trim |
| Hyundai Veloster | 2013–2015 | conventional 6AT only, not DCT |
| Kia Cadenza | 2014–2016 | 3.3 6AT |
| Kia Forte | 2011–2018 | conventional 6AT variants |
| Kia Forte5 | 2014–2018 | conventional 6AT variants |
| Kia Forte Koup | 2011–2016 | conventional 6AT variants |
| Kia Rio / Rio5 | 2012–2017 | 1.6 6AT |
| Kia Sedona | 2011–2017 | conventional 6AT variants |
| Kia Soul | 2012–2019 | conventional 6AT variants |

International leads include Hyundai Avante/i30/Verna and Kia Cerato/K3/cee'd/Carens with applicable A6-series gearboxes; model-year and engine combinations vary by market and require separate verification. No blanket compatibility claim is made.

For all candidates, report each sensor individually, including no-data and incorrect readings. Shared mechanical parts cannot establish ECU compatibility. See [sources](SOURCES.md).
