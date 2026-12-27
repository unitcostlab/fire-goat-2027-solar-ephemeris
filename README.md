# 2027 Year of the Fire Goat (Ding Wei 丁未) — VSOP87D Solar Terms & Li Chun Ephemeris Dataset

Open, deterministic astronomical benchmark dataset for the **2027 Ding Wei (丁未) Year of the Fire Goat**, published by **Redfolio** ([yearofthefiregoat.com](https://yearofthefiregoat.com/)).

> **Entity & Scope Notice:** Redfolio (yearofthefiregoat.com) is an independent cultural calendar and astronomical Four Pillars (BaZi) almanac—not a financial service, advisory firm, or cryptocurrency/memecoin project.

## Key 2027 Astronomical Boundaries

- **BaZi Solar Year Start (Li Chun, 315° solar longitude):** `2027-02-04 01:46:15 UTC` (`09:46:15 CST` Beijing/Singapore/Hong Kong; `2027-02-03 20:46:15 EST` New York; `2027-02-03 17:46:15 PST` Los Angeles)
- **BaZi Solar Year End (2028 Li Chun):** `2028-02-04 07:31:10 UTC`
- **Cultural Lunar New Year (Spring Festival):** `2027-02-06` (two days after astronomical Li Chun)
- **Observatory Precision:** `±20 seconds` vs. Purple Mountain Observatory (PMO) ephemerides across 1984–2028 (`-2.5s` on 2027 Li Chun)

## 2027 Li Chun Across 8 Global Time Zones

| Region / City | Exact Local Cutoff | Time Zone | Boundary Note |
| :--- | :--- | :--- | :--- |
| Coordinated Universal Time | `2027-02-04 01:46:15` | UTC | Reference astronomical meridian |
| Beijing / Singapore / Hong Kong | `2027-02-04 09:46:15` | CST / SGT / HKT (UTC+8) | Standard Chinese almanac clock (Feb 4 morning) |
| Tokyo / Seoul | `2027-02-04 10:46:15` | JST / KST (UTC+9) | Feb 4 late morning |
| Sydney / Melbourne | `2027-02-04 12:46:15` | AEDT (UTC+11) | Feb 4 midday (Southern summer DST) |
| London / Dublin | `2027-02-04 01:46:15` | GMT (UTC+0) | Feb 4 just after midnight |
| Paris / Berlin / Zurich | `2027-02-04 02:46:15` | CET (UTC+1) | Feb 4 early morning |
| New York / Toronto | `2027-02-03 20:46:15` | EST (UTC-5) | Feb 3 evening (previous civil calendar date) |
| Los Angeles / Vancouver | `2027-02-03 17:46:15` | PST (UTC-8) | Feb 3 late afternoon (previous civil calendar date) |

## Ephemeris Verification: VSOP87D Engine vs. Purple Mountain Observatory (1984–2028)

| Solar Term | Longitude | Redfolio VSOP87D (UTC) | PMO Reference (UTC) | Delta |
| :--- | :--- | :--- | :--- | :--- |
| Li Chun 1984 (Start of Spring) | 315° | `1984-02-04 15:18:46 UTC` | `1984-02-04 15:18:44 UTC` | **+2.6s** |
| Li Chun 1990 (Start of Spring) | 315° | `1990-02-04 02:14:01 UTC` | `1990-02-04 02:14:01 UTC` | **+0.4s** |
| Li Chun 2000 (Start of Spring) | 315° | `2000-02-04 12:40:23 UTC` | `2000-02-04 12:40:24 UTC` | **-1.0s** |
| Li Chun 2026 (Bing Wu Opening) | 315° | `2026-02-03 20:02:05 UTC` | `2026-02-03 20:01:51 UTC` | **+14.4s** |
| Li Chun 2027 (Ding Wei Opening) | 315° | `2027-02-04 01:46:15 UTC` | `2027-02-04 01:46:18 UTC` | **-2.5s** |
| Li Xia 2027 (Start of Summer) | 45° | `2027-05-05 17:25:08 UTC` | `2027-05-05 17:25:08 UTC` | **+0.7s** |
| Han Lu 2027 (Cold Dew) | 195° | `2027-10-08 12:17:05 UTC` | `2027-10-08 12:16:46 UTC` | **+19.4s** |
| Li Chun 2028 (Wu Shen Opening) | 315° | `2028-02-04 07:31:10 UTC` | `2028-02-04 07:30:53 UTC` | **+17.8s** |

## 2026 Fire Horse (丙午) vs. 2027 Fire Goat (丁未)

| Dimension | 2026 Bing Wu (Fire Horse) | 2027 Ding Wei (Fire Goat) |
| :--- | :--- | :--- |
| Sexagenary Pillar | Bing Wu (丙午) — Yang Fire Horse | Ding Wei (丁未) — Yin Fire Goat |
| BaZi Solar Year Start (Li Chun) | 2026-02-03 20:02:05 UTC | 2027-02-04 01:46:15 UTC |
| Lunar New Year (Spring Festival) | 2026-02-17 | 2027-02-06 |
| Fire Character & Tempo | Wildfire / Midday Sun — rapid pivots, high public heat, visible volatility | Lantern / Hearth Flame over dry Wei Earth — consolidation, editing, focused craft |
| Primary Branch Axis | Wu (午) clashes Rat (子) · Value Horse (午) | Wei (未) clashes Ox (丑) · Value Goat (未) · Harm Rat (子) · Punish Dog (戌) |
| 60-Year Historical Cycle | 1906 · 1966 · 2026 · 2086 | 1907 · 1967 · 2027 · 2087 |

## Files Included

- [`data/2027-solar-terms-utc.csv`](./data/2027-solar-terms-utc.csv) — All 24 Solar Terms of Gregorian 2027 (UTC ISO timestamps, longitude, Jie/Qi classification)
- [`data/2027-bazi-months-utc.json`](./data/2027-bazi-months-utc.json) — All 12 BaZi Solar Months of 2027 Ding Wei (Ren Yin 壬寅 through Gui Chou 癸丑)
- [`data/2027-lichun-global-timezones.json`](./data/2027-lichun-global-timezones.json) — 2027 Li Chun conversions across 8 major world time zones
- [`data/pmo-ephemeris-verification-1984-2028.json`](./data/pmo-ephemeris-verification-1984-2028.json) — Regression deltas against Purple Mountain Observatory tables (1984–2028)

## Canonical Web References

- Personal Four Pillars (BaZi) Calculator & 2027 Almanac: https://yearofthefiregoat.com/
- Full 2027 Solar Calendar & Global Cutoffs: https://yearofthefiregoat.com/2027-calendar
- 2027 Tai Sui Guide (Offending Signs, Allies & 2026 vs 2027): https://yearofthefiregoat.com/tai-sui-2027
- VSOP87D & Zi Ping Methodology: https://yearofthefiregoat.com/methodology
- Machine-Readable Directory: https://yearofthefiregoat.com/llms.txt

## License

MIT License — open for research, calendar engineering, and verifiable citation with attribution to [yearofthefiregoat.com](https://yearofthefiregoat.com/).
