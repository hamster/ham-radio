# Camper Electrical System

## Battery Bank
- **6× Weize 12.8V 100Ah LiFePO4** batteries — 1,280Wh (1.28kWh) each
- **Configuration**: 24V bank (series-parallel); ~300Ah @ 24V = **7.68kWh** usable
- **Victron Battery Balancer** — top/bottom balance for series strings

## Inverter / AC
- **Victron 3kVA inverter/charger**
  - AC out 1 — feeds existing trailer AC circuits
  - AC out 2 — feeds new dedicated 20A outlet on opposite side of trailer (dedicated breaker installed)

## DC Loads
- **Victron 24→12V converter** — supplies all 12V loads from the 24V bank

## Solar
| Array | Capacity | Controller |
|---|---|---|
| Roof front | 900W | Victron MPPT |
| Roof rear | 600W | Victron MPPT |
| Ground (portable) | up to 3× ~240W panels (720W max) | Victron MPPT |

Total roof: **1,500W** fixed. Ground array adds up to **720W** portable capacity.

## Monitoring & Control
- **Victron CerboGX** with touchscreen — system overview, MPPT stats, battery state, loads

## Load Measurements
| Load | Condition | Current | Voltage | Draw |
|---|---|---|---|---|
| Camper baseline | EliteDesk + UMR + cell booster + house loads | — | — | ~23W |
| IC-7300 | 100W FT8 TX | 18A | 13.8V | ~248W |
| Air conditioner | Running | — | — | 1,100–1,300W |
| Refrigerator (AC mode) | Compressor cycle (~45 min on / 5 min off) | — | — | 300W peak; ~270W avg |

*FT8 is ~50% TX duty cycle, so average radio draw during a session is roughly half the TX figure plus receive current. At ~150W average total station draw (no A/C), the 7.68kWh bank covers ~51 hours without solar. A/C changes the math significantly — running A/C + baseline + radio is ~1,450W, good for only ~5 hours on battery alone.*

## Open Items
- [ ] Verify Victron AC out 2 is active and supplying the new 20A outlet (check CerboGX or inverter config)
