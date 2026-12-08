# Demand-signal snapshot: Taiwan monthly revenue + Korea exports + Japan + U.S. trade

_Generated 2026-12-08 by `signals/compute_signals.py`._
_Derived data; the underlying records in `data/` are the source of truth._

## Taiwan monthly revenue — 2026-10

| Group | n | Agg YoY % | Median YoY % | Breadth % |
|---|---:|---:|---:|---:|
| ai_compute | 5 | 55.69 | 126.96 | 100.0 |
| ai_server_odm | 5 | 64.73 | 80.94 | 100.0 |
| power_cooling | 5 | 30.03 | 30.12 | 80.0 |
| robotics_motion | 3 | 33.11 | 32.17 | 100.0 |
| network_interconnect | 3 | 84.22 | 79.99 | 100.0 |
| photonics_epi | 2 | 87.06 | 107.81 | 100.0 |
| photonics_cpo | 8 | 52.75 | 72.89 | 100.0 |
| all_listed | 1978 | 45.42 | 14.38 | 70.3 |

_2026-09 ai_compute agg YoY: 49.72%_

_2026-08 ai_compute agg YoY: 54.13%_

_2026-07 ai_compute agg YoY: 42.67%_

## Korea trade (KCS)

| Period | Window | Item | USD k | YoY % |
|---|---|---|---:|---:|
| 2026-11 | FULL | exp:중국 | 30619660 | 154.31 |
| 2026-11 | FULL | exp:철강제품 | 4241023 | 21.85 |
| 2026-11 | FULL | exp:컴퓨터주변기기 | 7271983 | 375.25 |
| 2026-11 | FULL | exp:홍콩 | 6603849 | 75.53 |
| 2026-11 | FULL | imp:TOTAL | 73029153 | 42.40 |
| 2026-11 | FULL | imp:가스 | 3709321 | 82.94 |
| 2026-11 | FULL | imp:기계류 | 2861131 | 12.81 |
| 2026-11 | FULL | imp:대만 | 6384527 | 128.88 |
| 2026-11 | FULL | imp:러시아 연방 | 904527 | 50.26 |
| 2026-11 | FULL | imp:말레이시아 | 1561119 | 31.53 |
| 2026-11 | FULL | imp:무선통신기기 | 849613 | -15.38 |
| 2026-11 | FULL | imp:미국 | 8492234 | 39.17 |
| 2026-11 | FULL | imp:반도체 | 14117652 | 118.70 |
| 2026-11 | FULL | imp:반도체제조용장비 | 3312819 | 53.29 |
| 2026-11 | FULL | imp:베트남 | 3423369 | 34.09 |
| 2026-11 | FULL | imp:사우디아라비아 | 3093062 | 54.67 |
| 2026-11 | FULL | imp:석유제품 | 1858825 | 23.86 |
| 2026-11 | FULL | imp:석탄 | 1381076 | 25.20 |
| 2026-11 | FULL | imp:승용차 | 1438715 | 35.79 |
| 2026-11 | FULL | imp:원유 | 9632294 | 72.28 |
| 2026-11 | FULL | imp:유럽연합 | 6780183 | 19.57 |
| 2026-11 | FULL | imp:일본 | 4886838 | 24.20 |
| 2026-11 | FULL | imp:정밀기기 | 1686940 | 15.26 |
| 2026-11 | FULL | imp:중국 | 18800993 | 57.16 |
| 2026-11 | FULL | imp:호주 | 2904012 | -3.12 |

## Japan trade (MOF / Customs) — supply side

_YoY in yen is what MOF publishes. YoY in USD restates the same series at the reference rate for that window; FX pt is the difference, the share of the published growth that is the currency rather than the trade._

| Period | Window | Source | Item | JPY m | YoY % (yen) | YoY % (USD) | FX pt | YoY % (MOF) |
|---|---|---|---|---:|---:|---:|---:|---:|
| 2026-10 | MONTH | press_release | BAL:Grand Total | -480722 | 112.64 | 103.94 | 8.70 | 59.20 |
| 2026-10 | MONTH | press_release | E:(IC) | 708150 | 50.24 | 44.09 | 6.15 | 50.20 |
| 2026-10 | MONTH | press_release | E:ELECTRICAL MEASURING | 236451 | 31.30 | 25.92 | 5.38 | 31.30 |
| 2026-10 | MONTH | press_release | E:Grand Total | 11765501 | 20.47 | 15.54 | 4.93 | 20.50 |
| 2026-10 | MONTH | press_release | E:SCIENTIFIC, OPTICAL INST | 268287 | 20.98 | 16.03 | 4.95 | 21 |
| 2026-10 | MONTH | press_release | E:SEMICON MACHINERY ETC | 544155 | 49.68 | 43.55 | 6.13 | 49.70 |
| 2026-10 | MONTH | press_release | E:SEMICONDUCTORS ETC | 929565 | 49.68 | 43.55 | 6.13 | 49.70 |
| 2026-10 | MONTH | press_release | E:TELEPHONY, TELEGRAPHY | 38697 | 43.42 | 37.55 | 5.87 | 43.40 |
| 2026-10 | MONTH | press_release | I:(IC) | 521594 | 67.57 | 60.71 | 6.86 | 67.50 |
| 2026-10 | MONTH | press_release | I:ELECTRICAL MEASURING | 113291 | 7.78 | 3.36 | 4.42 | 7.70 |
| 2026-10 | MONTH | press_release | I:Grand Total | 12246223 | 22.56 | 17.54 | 5.02 | 21.60 |
| 2026-10 | MONTH | press_release | I:SCIENTIFIC, OPTICAL INST | 244310 | 11.00 | 6.46 | 4.54 | 10.80 |
| 2026-10 | MONTH | press_release | I:SEMICONDUCTORS ETC | 580332 | 60.03 | 53.48 | 6.55 | 60 |
| 2026-10 | MONTH | press_release | I:TELEPHONY, TELEGRAPHY | 546552 | -10.04 | -13.72 | 3.68 | -10 |
| 2026-11 | D10 | press_release | BAL:Grand Total | -541506 | 371.32 | 357.95 | 13.37 | 273.70 |
| 2026-11 | D10 | press_release | E:Grand Total | 3418332 | 20.05 | 16.64 | 3.41 | 20.20 |
| 2026-11 | D10 | press_release | I:Grand Total | 3959838 | 33.67 | 29.88 | 3.79 | 32.40 |
| 2026-11 | D20 | press_release | BAL:Grand Total | -1108567 | 208.49 | 200.05 | 8.44 | 175.50 |
| 2026-11 | D20 | press_release | E:Grand Total | 7326130 | 16.44 | 13.26 | 3.18 | 16.50 |
| 2026-11 | D20 | press_release | I:Grand Total | 8434697 | 26.82 | 23.35 | 3.47 | 26.10 |
| 2026-10 | MONTH | timeseries:world_exports_by_commodity | E:半導体等製造装置 | 544155 | 49.68 | 43.55 | 6.13 |  |
| 2026-10 | MONTH | timeseries:world_exports_by_commodity | E:半導体等電子部品 | 929565 | 49.68 | 43.55 | 6.13 |  |
| 2026-10 | MONTH | timeseries:world_exports_by_commodity | E:科学光学機器 | 268287 | 20.98 | 16.03 | 4.95 |  |
| 2026-10 | MONTH | timeseries:world_exports_by_commodity | E:総額 | 11765501 | 20.47 | 15.54 | 4.93 |  |
| 2026-10 | MONTH | timeseries:world_imports_by_commodity | I:半導体等電子部品 | 580332 | 60.03 | 53.47 | 6.56 |  |
| 2026-10 | MONTH | timeseries:world_imports_by_commodity | I:科学光学機器 | 244310 | 10.85 | 6.31 | 4.54 |  |
| 2026-10 | MONTH | timeseries:world_imports_by_commodity | I:総額 | 12246223 | 22.35 | 17.34 | 5.01 |  |
| 2026-10 | MONTH | estat_hs:DETAILED | E:HS280461 | 3735 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:DETAILED | E:HS3818 | 75518 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:DETAILED | E:HS8486 | 544155 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:DETAILED | E:HS8517 | 32259 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:DETAILED | E:HS8541 | 155440 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:DETAILED | E:HS8542 | 770772 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:DETAILED | E:HS854470 | 12484 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:DETAILED | E:HS9001 | 36357 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:DETAILED | E:HS9013 | 11445 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:PROV9 | I:HS280461 | 17724 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:PROV9 | I:HS3818 | 17808 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:PROV9 | I:HS8486 | 110287 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:PROV9 | I:HS8517 | 521406 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:PROV9 | I:HS8541 | 50980 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:PROV9 | I:HS8542 | 526290 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:PROV9 | I:HS854470 | 3964 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:PROV9 | I:HS9001 | 34295 |  |  |  |  |
| 2026-10 | MONTH | estat_hs:PROV9 | I:HS9013 | 14495 |  |  |  |  |

_Reference rate, newest window stored: 158.88 yen per USD (2026-11)._

## U.S. trade by HTS code (Census) — demand side

| Period | I/E | Code | Country | USD k | YoY % | Share of code % |
|---|---|---|---|---:|---:|---:|
| 2026-10 | I | 381800 | TAIWAN | 82350 | 287.77 | 35.5 |
| 2026-10 | I | 381800 | JAPAN | 55733 | -5.18 | 24.0 |
| 2026-10 | I | 381800 | KOREA, SOUTH | 25163 | 33.64 | 10.8 |
| 2026-10 | I | 381800 | LAOS | 12385 | 735.84 | 5.3 |
| 2026-10 | I | 381800 | GERMANY | 10193 | 27.36 | 4.4 |
| 2026-10 | I | 381800 | CHINA | 8939 | 21.98 | 3.9 |
| 2026-10 | I | 848620 | NETHERLANDS | 359357 | 1585.50 | 23.3 |
| 2026-10 | I | 848620 | CHINA | 324929 | 1826.74 | 21.0 |
| 2026-10 | I | 848620 | JAPAN | 215848 | 109.89 | 14.0 |
| 2026-10 | I | 848620 | SINGAPORE | 158252 | 272.48 | 10.3 |
| 2026-10 | I | 848620 | KOREA, SOUTH | 153255 | 234.69 | 9.9 |
| 2026-10 | I | 848620 | MALAYSIA | 149469 | 405.43 | 9.7 |
| 2026-10 | I | 8517620090 | THAILAND | 3120223 | 80.95 | 35.5 |
| 2026-10 | I | 8517620090 | VIETNAM | 2642963 | 54.80 | 30.1 |
| 2026-10 | I | 8517620090 | TAIWAN | 841284 | 88.31 | 9.6 |
| 2026-10 | I | 8517620090 | MALAYSIA | 620370 | 34.04 | 7.1 |
| 2026-10 | I | 8517620090 | MEXICO | 511808 | -26.51 | 5.8 |
| 2026-10 | I | 8517620090 | CHINA | 389345 | -14.17 | 4.4 |
| 2026-10 | I | 854141 | JAPAN | 12802 | 12.61 | 26.4 |
| 2026-10 | I | 854141 | CHINA | 8990 | -2.58 | 18.6 |
| 2026-10 | I | 854141 | GERMANY | 5760 | 72.05 | 11.9 |
| 2026-10 | I | 854141 | MALAYSIA | 4621 | -51.82 | 9.5 |
| 2026-10 | I | 854141 | TAIWAN | 4522 | -18.63 | 9.3 |
| 2026-10 | I | 854141 | THAILAND | 2996 | 25.12 | 6.2 |
| 2026-10 | E | 381800 | MALAYSIA | 23381 | -54.81 | 20.1 |
| 2026-10 | E | 381800 | TAIWAN | 21019 | 39.16 | 18.1 |
| 2026-10 | E | 381800 | JAPAN | 13824 | -25.52 | 11.9 |
| 2026-10 | E | 381800 | SINGAPORE | 11124 | 19.15 | 9.6 |
| 2026-10 | E | 381800 | CHINA | 9102 | -0.02 | 7.8 |
| 2026-10 | E | 381800 | KOREA, SOUTH | 6641 | -62.72 | 5.7 |
| 2026-10 | E | 848620 | TAIWAN | 744167 | 71.17 | 47.7 |
| 2026-10 | E | 848620 | KOREA, SOUTH | 307831 | 7.14 | 19.7 |
| 2026-10 | E | 848620 | SINGAPORE | 133048 | -34.58 | 8.5 |
| 2026-10 | E | 848620 | JAPAN | 127212 | 14.54 | 8.2 |
| 2026-10 | E | 848620 | CHINA | 65438 | -20.23 | 4.2 |
| 2026-10 | E | 848620 | IRELAND | 59416 | 61.33 | 3.8 |
| 2026-10 | E | 854141 | GERMANY | 17032 | -12.02 | 18.8 |
| 2026-10 | E | 854141 | THAILAND | 14458 | 258.25 | 16.0 |
| 2026-10 | E | 854141 | MEXICO | 13550 | -5.49 | 15.0 |
| 2026-10 | E | 854141 | HONG KONG | 13366 | 46.83 | 14.8 |
| 2026-10 | E | 854141 | MALAYSIA | 5708 | 74.28 | 6.3 |
| 2026-10 | E | 854141 | CHINA | 5265 | -31.02 | 5.8 |
| 2026-10 | E | 381800 | ALL COUNTRIES | 116064 | -26.30 | 100.0 |
| 2026-10 | E | 848620 | ALL COUNTRIES | 1558823 | 23.69 | 100.0 |
| 2026-10 | E | 851762 | ALL COUNTRIES | 3198471 | 29.42 | 100.0 |
| 2026-10 | E | 854141 | ALL COUNTRIES | 90480 | 6.33 | 100.0 |
| 2026-10 | E | 854149 | ALL COUNTRIES | 87120 | 14.07 | 100.0 |
| 2026-10 | I | 280461 | ALL COUNTRIES | 8938 | -56.39 | 100.0 |
| 2026-10 | I | 381800 | ALL COUNTRIES | 232112 | 69.69 | 100.0 |
| 2026-10 | I | 848610 | ALL COUNTRIES | 326725 | 1030.15 | 100.0 |
| 2026-10 | I | 848620 | ALL COUNTRIES | 1543762 | 348.40 | 100.0 |
| 2026-10 | I | 848640 | ALL COUNTRIES | 192894 | 163.33 | 100.0 |
| 2026-10 | I | 848690 | ALL COUNTRIES | 581505 | 47.81 | 100.0 |
| 2026-10 | I | 851762 | ALL COUNTRIES | 15725843 | 69.94 | 100.0 |
| 2026-10 | I | 8517620090 | ALL COUNTRIES | 8784481 | 47.06 | 100.0 |
| 2026-10 | I | 851779 | ALL COUNTRIES | 301186 | 67.35 | 100.0 |
| 2026-10 | I | 854110 | ALL COUNTRIES | 49991 | 53.15 | 100.0 |
| 2026-10 | I | 854141 | ALL COUNTRIES | 48423 | 0.77 | 100.0 |
| 2026-10 | I | 854149 | ALL COUNTRIES | 75294 | -12.47 | 100.0 |
| 2026-10 | I | 854470 | ALL COUNTRIES | 709033 | 131.30 | 100.0 |
| 2026-10 | I | 900110 | ALL COUNTRIES | 61607 | 78.17 | 100.0 |
| 2026-10 | I | 901320 | ALL COUNTRIES | 88452 | 3.11 | 100.0 |
| 2026-10 | I | 901380 | ALL COUNTRIES | 178662 | 82.99 | 100.0 |

---
Validation status (constitution §21): raw government data, mechanically aggregated. Tier 1 screening input only; not a thesis, not advice.
