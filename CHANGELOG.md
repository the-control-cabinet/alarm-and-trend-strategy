# Changelog

## [0.4.0] - 2026-12-13 (batch 38)
- A051 phantom underfloor call (FDD F23, P4, live 11 Dec); A052 weekly cylinder pasteurisation (P3, live from 20 Dec); A029 'zone calling but not warming' suppressed for 6 h after a controller returns to Auto. 52 alarms, 47 live.

## [0.3.1] - 2026-12-10 (batch 35)
- A050 leak-sensor silence alarm (P3, live); A048 response updated after the head-off test; 50 alarms, 46 live.

## [0.3.0] - 2026-12-09 (batch 34)
- **New alarms A048** (cylinder zone valve letting by, FDD F21, P3, once per cylinder per day) **and A049** (single-zone manifold overshoot, F22, P4 trend only), live from the heating repo package `plant_fdd_f21_f22.yaml`. Register 49 alarms, 45 live. README where it stands.

## [0.2.3] - 2026-12-06 (batch 29)
- **New alarm A047:** water meter travel-time ratio in long, fast draws outside 102.5-106 % (mains-water-metering-modbus-rtu `water_meter_health.yaml`). 47 alarms, 43 live.
- **A001** debounced (20 s wet, a new event needs 30 min dry; v5) after a damp cord flickered ~40 critical alerts in 33 s: a nuisance alarm removed at source, not tolerated.
- **A040/A041** responses: manifold overshoot is expected on single-zone calls until the manifold bypass is fitted; the pump follows the HCC80R's outputs.

## [0.2.2] - 2026-12-04 (batch 28)
- **New alarms:** A040-A044 UFH manifold (flow > 60 °C, pump not running on a call, pump running with a cold manifold, probe fault, understairs board offline) and A045-A046 cold mains (L8 ≥ 20 °C after 2 min of flow, frost < 3 °C). **A001** condition updated for leak_alerts v4. 46 alarms, 42 live.

## [0.2.1] - 2026-12-03 (batch 24)
- **A001 corrected:** "point sensor wet" was listed live, but no automation referenced the sensors; live from 3 Dec with critical routing. New A038 (wet found at restart, not previously known) and A039 (leak sensor battery low). 39 alarms, 35 live.

## [0.2.0] - 2026-12-02 (batch 23)
- **Alarm register rebuilt:** 37 alarms, 33 live (4 × P1, 13 × P2, 15 × P3, 5 × P4) from the plant alerts package, gateway, Wi-Fi and gas/CO alarms; trend policy evidence from the database-writer audit.

## [0.1.2] - 2026-12-01 (batch 22)
- README: status moved from the title to the status badge; portfolio numbering replaced by the programme steps (A-F) and levels; portfolio badge links to the account page.

## [0.1.1] - 2026-11-03
- README expanded: status, why, priorities with new alarms, lifecycle diagram, hygiene rules, lessons (Zigbee, gateway), trend policy.

## [0.1.0] - 2026-10-28 (design stage)
- Initial design: 01 Alarm philosophy, 02 Alarm hygiene, 03 Trend policy, 04 Alarm register. Includes: head-end and weather-warning alarms in the register.
