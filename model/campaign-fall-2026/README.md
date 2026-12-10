# campaign-fall-2026 — 5C88's SD logs from the end of the summer campaign

| Field | Value |
|---|---|
| Unit | **5C88** (unit_id 23688), the production controller at Herenboeren Willemshoeve |
| Data | 46 SD logs, 2026-09-17 22:17 → 2026-12-10 04:03 local, 232 690 samples at 30 s, continuous at every file boundary; 23 boots, listed below |
| Plots | `plot_2026-09-17.png` … `plot_2026-12-10.png` (84 days), `plot_summary.txt`; regenerated 2026-12-10 |
| Regenerate | `python model/campaign-summer-2026/plot_daily.py --dir model/campaign-fall-2026` (about 3 minutes for the whole directory; one `YYYY-MM-DD` after it renders a single day) |

## Why this directory exists

The summer campaign is closed: **2026-06-04 → 2026-09-17, 296 678 samples**, the figure every campaign document quotes (`campaignResults_summer2026.md`, `thermalProfileCampaign.md` §9.12, `closedloop/README.md`).

**Its directory is a glob, not a date range.** `closedloop/logdata.py` globs `campaign-summer-2026/*.log` and `closedloop/settings.py` reads every SETPT row it finds there, so a new log dropped in extends the campaign silently. With these three files still in it, `dataset.build()` returned **312 099 samples to 2026-09-23** instead of 296 678 to 09-17 — over a period the campaign has no outdoor data for. Moving them here restores it; the `gate-control` row for "All, Jun 4 – Sep 17" means Jun 4 – Sep 17 again.

## Where the boundary is

At the **summer campaign's last log**, so no file is split. The logs are continuous: each one starts where the previous ended, and `2026-09-17_201800.log` (summer's last) ends at 2026-09-17 22:17:42, which is where `2026-09-19_152025.log` starts.

The file **name** is the rotation time in UTC; the **rows** are the controller's local time, about two hours later. So a file's data ends around its own name and starts at the previous file's end.

**This is not the astronomical boundary.** The September equinox falls on 2026-09-23, so by that measure only the last file would belong here, and only its last few hours. The campaign boundary keeps whole files and matches where the summer analysis actually stops.

## What is here, and what is not

- **The logs.** 46 files, each starting at the second the previous one ends, from 2026-09-17 22:17 to 2026-12-10 04:03. The gaps are inside files, where the unit was powered down: see the boots below. `powerOutage28-9.md` is the analysis of the 2026-09-28 reboot.
- **`config.json` is the summer campaign's, with two corrections to the keys the plots draw.** `rh_min_day` is 60, not 50: 5C88's `rh_min_day` went from 50 to 60 on 2026-06-11 at 10:47:02 (web, `campaign-summer-2026/2026-06-11_142416.log:22541`). **`rh_max_day` is 70, not 75, since 2026-12-10:** it went from 75 to 70 on 2026-09-26 at 12:05:09 (web, `2026-09-26_192910.log:19214`) and stayed there, so 70 held for 75 of the 84 days. `plot_daily.py` draws `config.json`'s values as flat lines, so **the plots of 2026-09-17 to the noon of 09-26 show `rh_max_day` at 70 while 5C88 still used 75.** Until 2026-12-10 the opposite was true: every plot from 09-26 on drew 75. Only the keys the plots draw (`t_*`, `rh_*`, `v_max`) were checked against the logs; `t_*` and `v_max` did not change in the period. The rest of the file is the summer snapshot as it was (its `ap_ssid` is 2344's).
- **The other setpoint rows, none of them drawn:** `wind_prot_en` off at 2026-10-30 09:43 and on again at 11:53 (the sensor commissioning), `cr_priority` 0 → 1 at 2026-10-30 12:02, and the M3 window-sensor keys (`wpos_fitted_m3`, `ctrl_mode_m3`, `deadzone_src_m3`) on 10-28, 10-30 and 11-07, ending with `wpos_fitted_m3` 1 → 0 and `ctrl_mode_m3` 1 → 0 at 2026-11-07 11:36. The four geolocation rows (param 21) that every boot writes are not setpoint changes.
- **No LoRa exports.** The campaign's outdoor T/RH/lux (`lht65_20`), door (`lds01_5`/`-6`) and indoor cross-check series all end 2026-09-17. **The closed-loop simulator cannot run on this period until they are fetched** (`model/fetch_lora_data.py`), because `dataset.py` joins the SD samples to them.
- **`plot_2026-09-17.png` is a part day:** 1 h 43 min, the tail after the summer campaign's last log ends. The rest of 2026-09-17 belongs to the summer campaign.
- **`plot_2026-12-10.png` is a part day too:** the last log ends at 04:03.
- **`SYSTEM 34` rows (one per failed bus transaction) exist only from 2026-11-07 10:24, firmware 2.18.0.** Before that the bus is visible in the hourly KPI rows (`SYSTEM 31`) only.

## What the week shows (2026-09-17 22:17 → 2026-09-23 07:30)

Daytime maxima 29.0–30.8 °C on 09-18 to 09-22, nights down to 11.4 °C, humidity hitting 91–94 % on the cool nights at either end. M3 moved once, on 09-21: open at 12:59, shut again at 13:27. M1 drove 14 times and M2 10. There was no wind override and no reboot. `plot_summary.txt` has the per-day numbers.

## What the next nine days show (2026-09-23 07:30 → 2026-10-02 06:22)

- **Warm days, cold nights.** Daytime maxima 29.6–31.9 °C every day from 09-23 to 10-01, nights down to 7.5 °C (09-25), humidity at 94 % every night.
- **Far more switching.** 5–27 MODE rows a day, against 2–10 the week before. M1 opened 13 times, M2 52 and M3 18 (6 of them on 09-29, 7 on 09-30), against 7, 5 and 1 the week before.
- **A power cut on 2026-09-28.** 5C88 lost power for about 2¼ minutes and booted at 15:10 (a power-on reset); the boot calibration closed all three windows, and a T/RH sensor fault followed at 15:39–15:40. `plot_2026-09-28.png` has 2 859 samples instead of 2 864. `powerOutage28-9.md` has the analysis.
- **No wind override.** The setpoint change of 09-26 is above.

## What October to December show (2026-10-02 06:22 → 2026-12-10 04:03)

Read 2026-12-10 from the 38 logs added since 10-02. `plot_summary.txt` has the per-day numbers.

**Climate.** The greenhouse went from a summer to a frost house in ten weeks:

| Month | T min / median / max °C | RH min / median / max % | Samples |
|---|---|---|---:|
| September, from 09-17 | 7.5 / 18.2 / 31.9 | 39 / 90 / 94 | 37 432 |
| October | 4.8 / 13.5 / 31.1 | 37 / 92 / 100 | 83 159 |
| November | **−5.1** / 6.5 / 20.9 | 63 / 93 / 96 | 85 691 |
| December, to 12-10 | 4.2 / 7.9 / 13.5 | 81 / 95 / 96 | 26 279 |

- **Frost inside on eight days:** 11-15, and 11-22 to 11-28, with the minimum −5.1 °C at 08:35 on 11-27, a day that spent 17.7 h below zero. Humidity sat at 93–96 % from November on.
- **Window moves (MOVING_OPEN starts) by month:** M1 18 / 20 / 23 / 0, M2 50 / 38 / 0 / 0, M3 17 / 20 / 10 / 0 for September (from 09-17), October, November, December. **From 2026-11-07 11:35 no window moved at all**: the last M3 row is its boot calibration at 11:34:56 that day, and December's daytime maximum of 13.5 °C never reached `t_min_day`. All ten M3 starts of November are the commissioning and the two characterisation runs of 11-07.
- **Wind.** The averaged wind reached `v_max` (6 m/s) six times, on 10-08 (13:18 and 13:38), 10-17 (13:47) and the night of 10-24/25 (22:14, 23:30, 01:19): six genuine overrides, 0.4 h in all. Gusts went higher without one, 9.3 m/s on 09-20 and 8.7 on 10-08 and 10-25, because the average decides.

**The Modbus episode, 2026-10-28 → 2026-11-07.** The full record is `temp/unit-5c88/research.md`; the hardware question is gh#108.

- **10-28 09:57:** the controller's RS485 transceiver failed; every slave went silent and a sensor-fault wind override closed the windows. 2.17.0 was pushed on site at 11:09 (the first OTA rows of the period), and **the unit was powered down from 11:15 on 10-28 to 09:27 on 10-30** while a replacement part was fetched: `plot_2026-10-28.png` and `plot_2026-10-30.png` are part days, and the "47.5 h" override that `plot_summary.txt` counts from 10-28 09:57 is mostly that power-off.
- **10-30:** transceiver replaced, the M3 window sensor commissioned (teach; nine power cycles between 09:27 and 11:48, `wind_prot_en` off for the work and on again at 11:53). The characterisation runs of 10-31 failed; M3 did not move again until 11-07.
- **11-02 16:00 → 11-07:** the bus degraded with the unit at rest: all three addresses failing together, worst in the cold evening and night hours, clean in the early afternoon. **1 078 wind-fault overrides (46.7 h) and 1 447 T/RH faults in November to 11-07**, every override false (wind 0 to 3.7 m/s at the onset). The hourly KPI rows peak on 11-06 (3 270 / 2 456 / 4 416 failed requests on addresses 1 / 40 / 44).
- **11-07, on site:** 2.18.0 pushed at 10:24 (a wind fault now needs the sensor unread for the whole averaging window, and every failed transaction is logged). The load on the bus (both lines idling at 0.8 V instead of 1.5 V) was traced with a meter to the window-sensor leg, after a second controller transceiver had been replaced for nothing. **The leg was disconnected at 11:35 and `wpos_fitted_m3` set to 0: 5C88 has run on M3 TIMED, mode 1, without the window sensor since.** Nine boots that day, the OTA's `SW` reset and eight power cycles for the work.
- **After 11-07 12:00: clean.** No sensor fault, no wind override, no reboot through 12-10. `SYSTEM 34` shows 1 to 6 failed T/RH transactions a day (the retry answered each time; 2 or so of about 2 900 requests), none on the wind sensor.

**Boots, 23 in all.** 09-28 15:10 (the power cut above), **10-12 09:13 (a power-on reset with 5 minutes without samples, cause not recorded)**, 10-28 (10:28, 11:07, and the OTA's software reset 11:09), 10-30 (nine power cycles, 09:26 to 11:48), 11-07 (nine: 10:18, the OTA's software reset 10:24, then 10:56, 11:00, 11:10, 11:10, 11:16, 11:18, 11:34). Only 09-28 and 10-12 were unplanned.
