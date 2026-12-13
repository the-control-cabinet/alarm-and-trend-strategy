# Alarm and Trend Strategy: One Philosophy Across Every System
**A BMS-style alarm and trend philosophy applied across the whole portfolio: alarm priorities with defined responses, routing and escalation, shelving and suppression, a nuisance-alarm review, and a trend-logging policy (what is logged, how often, how long it's kept). Every other repo raises alarms or logs data; this one makes them consistent, and it's updated as each system goes live.**

[![YouTube](https://img.shields.io/badge/YouTube-The%20Control%20Cabinet-red?logo=youtube)](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)
[![Portfolio](https://img.shields.io/badge/Portfolio-the--control--cabinet-24292f?logo=github)](https://github.com/the-control-cabinet)
![Domain](https://img.shields.io/badge/BMS-alarms%20%26%20trends-blue)
![Status](https://img.shields.io/badge/Status-Living%20document-yellow)

> **The short version:**
> - **Priorities P1-P4**, each with a defined response time and route (phone push, critical alert, dashboard, weekly review).
> - **An alarm register:** every alarm in the house, with its source, condition, delay, priority and owner repo.
> - **Hygiene rules:** delays on every analogue alarm, suppression when the parent system is down (no alarm floods), shelving with expiry, and a monthly nuisance-alarm review.
> - **Trend policy:** sample on change or by interval with deadbands, a retention tier per point class, and long-term storage for M&V.
>
> **Where it stands (13 Dec 2026):** 52 alarms, 47 live: A051 (FDD F23 phantom underfloor call, live 11 Dec, first firing true) and A052 (weekly cylinder pasteurisation, live from 20 Dec); A029 'zone calling but not warming' gained a 6 h hold after a controller returns to Auto (a cold-floor recovery isn't a fault); P1 critical routing, parent suppression and the monthly nuisance review still to do.

**Portfolio position:** Management level · alarm and trend strategy. Feeds from: [plant monitoring](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome) · [leak detection](https://github.com/the-control-cabinet/layered-leak-detection) · [fire/CO interface](https://github.com/the-control-cabinet/aico-ei413-shelly-ha) · [supervisory layer](https://github.com/the-control-cabinet/ha-node-red-supervisory-layer) · [BLE network](https://github.com/the-control-cabinet/esp32-ble-presence-network) · [OpenTherm control](https://github.com/the-control-cabinet/opentherm-boiler-control-esphome)

---

## Status at a glance

| Item | Status |
|---|---|
| Alarm philosophy: priorities, routes, responses, acknowledgement | ✅ Written ([doc 01](docs/01-alarm-philosophy.md)) |
| Alarm hygiene rules | ✅ Written ([doc 02](docs/02-alarm-hygiene.md)) |
| Trend policy | ✅ Written ([doc 03](docs/03-trend-policy.md)); recorder exclusions for high-churn entities in use; a database-writer audit (rows per day per entity) found the worst writers and fixed them at source, then a repack (6.7 → 5.6 GB) ([HA housekeeping](https://github.com/the-control-cabinet/ha-areas-dashboards-automations/blob/main/docs/08-housekeeping-audit-and-recorder.md)) |
| Alarm register | ✅ **52 alarms, 47 live** (13 Dec 2026): 5 × P1, 17 × P2, 23 × P3, 7 × P4. New 13 Dec: A051 phantom underfloor call (FDD F23, P4) and A052 weekly pasteurisation (P3, from 20 Dec); A029 held for 6 h after a return to Auto. Earlier: A050 leak sensor silent for 25 h (10 Dec); A048 zone valve letting by (FDD F21) and A049 single-zone manifold overshoot (F22), 9 Dec; A047 water meter health in long draws (4 Dec); A001 debounced (v5) after a damp cord sent ~40 critical alerts in 33 s; A040/A041 responses updated (manifold overshoot cause, the pump follows the HCC80R). Earlier, 4 Dec: New 4 Dec: five UFH manifold alarms (A040-A044) and two cold mains alarms (L8 and frost, A045-A046); A001 tightened after its exception turned out to hide sensors that stay unknown after a restart. All live alarms reach the phone as push notifications; the leak alarms (A001, A038) now use **critical** routing (sounds through silent), the other P1s still to do. A001 was listed live but had no automation until 3 Dec: registers need auditing against what actually listens ([data/alarm-register.csv](data/alarm-register.csv)) |
| Gateway, Wi-Fi, plant (30 alerts), water and gas/CO alarms | ✅ In the register |
| P1 critical routing, parent suppression on every board, monthly nuisance review, long-term trend store | ⏳ To do |

## Why an alarm strategy

The fastest way to make alarms useless is to have too many of them. Process and building operators learned (EEMUA 191, ISA-18.2) that an alarm must need an action, have an owner and arrive at the right priority, and that nuisance alarms must be removed, not tolerated. This strategy applies that to every system in the house, and the **trend policy** makes sure the data needed to diagnose an alarm is actually kept.

## Priorities

| Priority | Meaning | Examples | Route | Response |
|---|---|---|---|---|
| **P1** Life safety / property | Act now | Fire/CO interface fault, water on the floor, tundish discharge | Critical phone alert (bypasses silent mode) + dashboard | Immediately |
| **P2** Plant fault | Act today | Boiler pressure < 1.0 bar, boiler fault, steady low water flow 10 min, **heating gateway silent** | Phone push + dashboard | Same day |
| **P3** Degraded | Act this week | Board offline > 10 min, supervisor heartbeat missed, sensor stale, battery low, **access point offline** | Dashboard + daily digest | This week |
| **P4** Advisory | Review | Pressure decay above baseline, boiler cycles above target, **weak Wi-Fi signal** | Weekly review | Monthly |

## Alarm lifecycle

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Active: condition true for its delay
    Active --> Acknowledged: operator acknowledges (P1/P2)
    Active --> Active: unacknowledged P2 re-alerts after 2 h
    Acknowledged --> Normal: clears past its deadband
    Active --> Normal: clears (logged)
    Active --> Shelved: manual shelve (max 24 h, logged)
    Shelved --> Active: expiry
```

## Hygiene rules

| Technique | Rule | Why |
|---|---|---|
| On-delay | Every analogue alarm has a duration (pressure < 1.0 bar **for 10 min**) | Ignore transients |
| Deadband | Clear at a different value from the trip (trip < 1.0, clear > 1.1 bar) | Stop chattering |
| Parent suppression | Board offline → suppress its sensor alarms, raise **one** alarm | Prevent floods |
| Mode suppression | No "cylinder cold" alarm while hot water is scheduled off | Context |
| Shelving | Manual, with an expiry (max 24 h), logged | Silence known issues without losing them |
| Nuisance review | Monthly: the top 10 most frequent, each fixed, retuned or justified | Counts trend down |

**Lessons already learned:**
- Zigbee availability tracking raised false "offline" alarms; it was replaced by event-based detection ([Zigbee repo](https://github.com/the-control-cabinet/zigbee-network-migration-z2m)).
- The heating gateway's MQTT "online" status never changed during real outages; the alarm now runs on **radio traffic**, and an automatic restart runs first so the down alert only fires if the restart failed ([gateway case](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B6-gateway-reliability.md)).

## Trend policy

| Point class | Examples | Logging | Retention |
|---|---|---|---|
| Plant analogue | Flow/return temps, pressures, currents | On change with a deadband (0.2 °C, 0.02 bar, 0.05 A) + every 5 min | 10 days in HA; long-term store planned |
| Plant digital | Demands, boiler states | On change | Same |
| Zone | Room temp, setpoint, heat demand | On change | Same |
| Energy and water | Meters, costs | Totals + statistics | Permanent (long-term statistics) |
| High-churn | BLE RSSI/distance, device lists, per-packet timestamps | **Excluded** from the recorder | n/a |

**Rule:** no point is logged without a purpose; long-term storage is for measurement and verification (before/after reports).

## Documents

| Doc | Contents |
|---|---|
| [01 Alarm philosophy](docs/01-alarm-philosophy.md) | Priorities, responses, routing, escalation, acknowledgement |
| [02 Alarm hygiene](docs/02-alarm-hygiene.md) | Delays, deadbands, suppression, shelving, nuisance review |
| [03 Trend policy](docs/03-trend-policy.md) | What is logged, how often, how long, where |
| [04 Alarm register](docs/04-alarm-register.md) | Every alarm in the estate (living table) |

## Roadmap
- [ ] Alarm register populated from existing automations
- [ ] Priority routing implemented (critical alerts for P1)
- [ ] Parent suppression for every ESP board
- [ ] Monthly nuisance-alarm review started
- [ ] Long-term trend store (InfluxDB) for M&V

## Skills demonstrated (as built)
| Skill | Evidence |
|---|---|
| Alarm philosophy | P1-P4 priorities with responses and escalation |
| Alarm hygiene | Delays, deadbands, suppression, shelving, nuisance review |
| Trend policy | Point classes, deadbands, retention tiers |
| Estate-wide consistency | One register covering every repo |

📺 [The Control Cabinet on YouTube](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)

*Built and documented by James · part of [The Control Cabinet BMS portfolio](https://github.com/the-control-cabinet/the-control-cabinet). MIT Licence.*
