# Demand-signal snapshot: Taiwan monthly revenue + Korea exports + Japan + U.S. trade

_Generated 2027-01-02 by `signals/compute_signals.py`._
_Derived data; the underlying records in `data/` are the source of truth._

## Taiwan monthly revenue — 2026-11

| Group | n | Agg YoY % | Median YoY % | Breadth % |
|---|---:|---:|---:|---:|
| ai_compute | 5 | 64.91 | 118.52 | 100.0 |
| ai_server_odm | 5 | 66.93 | 77.08 | 100.0 |
| power_cooling | 5 | 42.11 | 38.82 | 100.0 |
| robotics_motion | 3 | 26.72 | 22.84 | 100.0 |
| network_interconnect | 3 | 93.07 | 68.88 | 100.0 |
| photonics_epi | 2 | 122.78 | 133.24 | 100.0 |
| photonics_cpo | 8 | 59.32 | 58.39 | 100.0 |
| all_listed | 1979 | 46.00 | 15.82 | 70.4 |

_2026-10 ai_compute agg YoY: 55.69%_

_2026-09 ai_compute agg YoY: 49.72%_

_2026-08 ai_compute agg YoY: 54.13%_

## Korea trade (KCS)

| Period | Window | Item | USD k | YoY % |
|---|---|---|---:|---:|
| 2026-12 | FULL | exp:중국 | 31981085 | 146.67 |
| 2026-12 | FULL | exp:철강제품 | 4728606 | 17.59 |
| 2026-12 | FULL | exp:컴퓨터주변기기 | 10796573 | 395.31 |
| 2026-12 | FULL | exp:홍콩 | 7007040 | 51.53 |
| 2026-12 | FULL | imp:TOTAL | 79720063 | 38.96 |
| 2026-12 | FULL | imp:가스 | 5665668 | 95.43 |
| 2026-12 | FULL | imp:기계류 | 2972733 | 8.92 |
| 2026-12 | FULL | imp:대만 | 5448781 | 89.56 |
| 2026-12 | FULL | imp:러시아 | 918309 |  |
| 2026-12 | FULL | imp:말레이시아 | 1945362 | 27.05 |
| 2026-12 | FULL | imp:무선통신기기 | 829425 | -24.02 |
| 2026-12 | FULL | imp:미국 | 8102122 | 19.61 |
| 2026-12 | FULL | imp:반도체 | 15342110 | 98.52 |
| 2026-12 | FULL | imp:반도체제조용장비 | 4035793 | 41.98 |
| 2026-12 | FULL | imp:베트남 | 3684858 | 24.95 |
| 2026-12 | FULL | imp:사우디아라비아 | 4394378 | 129.40 |
| 2026-12 | FULL | imp:석유제품 | 2337060 | 66.99 |
| 2026-12 | FULL | imp:석탄 | 1822950 | 68.18 |
| 2026-12 | FULL | imp:승용차 | 1515035 | 20.65 |
| 2026-12 | FULL | imp:원유 | 10257437 | 75.94 |
| 2026-12 | FULL | imp:유럽연합 | 7083400 | 6.97 |
| 2026-12 | FULL | imp:일본 | 5164247 | 10.50 |
| 2026-12 | FULL | imp:정밀기기 | 1753738 | -1.00 |
| 2026-12 | FULL | imp:중국 | 21558954 | 57.03 |
| 2026-12 | FULL | imp:호주 | 3713183 | 25.22 |

## Japan trade (MOF / Customs) — supply side

_YoY in yen is what MOF publishes. YoY in USD restates the same series at the reference rate for that window; FX pt is the difference, the share of the published growth that is the currency rather than the trade._

| Period | Window | Source | Item | JPY m | YoY % (yen) | YoY % (USD) | FX pt | YoY % (MOF) |
|---|---|---|---|---:|---:|---:|---:|---:|
| 2026-11 | D20 | press_release | BAL:Grand Total | -1108567 | 208.49 | 200.05 | 8.44 | 175.50 |
| 2026-11 | D20 | press_release | E:Grand Total | 7326130 | 16.44 | 13.26 | 3.18 | 16.50 |
| 2026-11 | D20 | press_release | I:Grand Total | 8434697 | 26.82 | 23.35 | 3.47 | 26.10 |
| 2026-11 | MONTH | press_release | BAL:Grand Total | -1221972 | -485.85 | -476.40 | -9.45 |  |
| 2026-11 | MONTH | press_release | E:(IC) | 655203 | 53.46 | 49.71 | 3.75 | 53.60 |
| 2026-11 | MONTH | press_release | E:ELECTRICAL MEASURING | 216991 | 22.11 | 19.12 | 2.99 | 22.10 |
| 2026-11 | MONTH | press_release | E:Grand Total | 10823562 | 11.47 | 8.75 | 2.72 | 11.50 |
| 2026-11 | MONTH | press_release | E:SCIENTIFIC, OPTICAL INST | 255780 | 8.85 | 6.19 | 2.66 | 8.90 |
| 2026-11 | MONTH | press_release | E:SEMICON MACHINERY ETC | 492559 | 29.89 | 26.71 | 3.18 | 29.90 |
| 2026-11 | MONTH | press_release | E:SEMICONDUCTORS ETC | 849001 | 47.13 | 43.53 | 3.60 | 47.20 |
| 2026-11 | MONTH | press_release | E:TELEPHONY, TELEGRAPHY | 36392 | 26.71 | 23.61 | 3.10 | 26.70 |
| 2026-11 | MONTH | press_release | I:(IC) | 564085 | 64.78 | 60.75 | 4.03 | 64.70 |
| 2026-11 | MONTH | press_release | I:ELECTRICAL MEASURING | 108732 | 11.68 | 8.95 | 2.73 | 11.40 |
| 2026-11 | MONTH | press_release | I:Grand Total | 12045534 | 28.24 | 25.10 | 3.14 | 27.50 |
| 2026-11 | MONTH | press_release | I:SCIENTIFIC, OPTICAL INST | 235636 | 8.94 | 6.27 | 2.67 | 8.70 |
| 2026-11 | MONTH | press_release | I:SEMICONDUCTORS ETC | 621324 | 58.32 | 54.45 | 3.87 | 58.30 |
| 2026-11 | MONTH | press_release | I:TELEPHONY, TELEGRAPHY | 435451 | -3.05 | -5.42 | 2.37 | -3.10 |
| 2026-12 | D10 | press_release | BAL:Grand Total | -957769 | 31.94 | 27.71 | 4.23 | 29.50 |
| 2026-12 | D10 | press_release | E:Grand Total | 3841496 | 15.08 | 11.39 | 3.69 | 15.10 |
| 2026-12 | D10 | press_release | I:Grand Total | 4799265 | 18.09 | 14.30 | 3.79 | 17.70 |
| 2026-11 | MONTH | timeseries:world_exports_by_commodity | E:半導体等製造装置 | 492559 | 29.89 | 26.71 | 3.18 |  |
| 2026-11 | MONTH | timeseries:world_exports_by_commodity | E:半導体等電子部品 | 849001 | 47.22 | 43.62 | 3.60 |  |
| 2026-11 | MONTH | timeseries:world_exports_by_commodity | E:科学光学機器 | 255780 | 8.85 | 6.19 | 2.66 |  |
| 2026-11 | MONTH | timeseries:world_exports_by_commodity | E:総額 | 10823562 | 11.48 | 8.75 | 2.73 |  |
| 2026-11 | MONTH | timeseries:world_imports_by_commodity | I:半導体等電子部品 | 621324 | 58.31 | 54.43 | 3.88 |  |
| 2026-11 | MONTH | timeseries:world_imports_by_commodity | I:科学光学機器 | 235636 | 8.77 | 6.11 | 2.66 |  |
| 2026-11 | MONTH | timeseries:world_imports_by_commodity | I:総額 | 12045534 | 28.10 | 24.97 | 3.13 |  |
| 2026-11 | MONTH | estat_hs:DETAILED | E:HS280461 | 3533 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:DETAILED | E:HS3818 | 67057 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:DETAILED | E:HS8486 | 492559 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:DETAILED | E:HS8517 | 29203 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:DETAILED | E:HS8541 | 137813 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:DETAILED | E:HS8542 | 707929 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:DETAILED | E:HS854470 | 6239 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:DETAILED | E:HS9001 | 37996 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:DETAILED | E:HS9013 | 10802 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:PROV9 | I:HS280461 | 10892 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:PROV9 | I:HS3818 | 19874 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:PROV9 | I:HS8486 | 96036 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:PROV9 | I:HS8517 | 408612 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:PROV9 | I:HS8541 | 50499 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:PROV9 | I:HS8542 | 568613 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:PROV9 | I:HS854470 | 3031 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:PROV9 | I:HS9001 | 38934 |  |  |  |  |
| 2026-11 | MONTH | estat_hs:PROV9 | I:HS9013 | 13300 |  |  |  |  |

_Reference rate, newest window stored: 160.76 yen per USD (2026-12)._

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
