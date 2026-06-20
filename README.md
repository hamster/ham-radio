# Ham Radio Field Ops Docs

Working documentation for a portable ham radio and camper setup — hardware configs, software stack, network architecture, and field day procedures. Everything here is a work in progress.

---

## Docs

### [TODO.md](TODO.md)
Hardware inventory and software stack reference, plus a running setup checklist tracking what's installed, configured, and still pending. Covers the EliteDesk server (Wavelog, Home Assistant, GPS/NTP, Docker stack), client software (wsjtx, WLGate, FLrig, GridTracker), and the UMR Ultra telemetry project.

### [FIELD DAY SETUP.md](FIELD%20DAY%20SETUP.md)
Step-by-step field day setup guide — what to run on the server at arrival, how to update the GPS gridsquare, and how to bring up each client station (Windows/Mac). Includes the full service table for what's running on the server and how to reach it on the local network.

### [NETWORK.md](NETWORK.md)
Camper network architecture: UMR Ultra router/firewall, WAN options (cell via US Mobile/Verizon + home WiFi fallback), LAN layout, and Tailscale subnet routing for Home Assistant connectivity back to home.

### [SATELLITE.md](SATELLITE.md)
Satellite tracking setup — NOAA APT weather satellite reception on 137 MHz via RTL-SDR and rotator dish. Covers hardware status (rotator dish currently not operational), satdump software stack, target satellites with frequencies, and the full setup checklist.

### [POWER.md](POWER.md)
Camper electrical system reference — 24V LiFePO4 battery bank, Victron inverter/charger (AC out 1 + 2), 24→12V converter, 1,500W roof solar + portable ground array, CerboGX monitoring.

### [UMR-TELEMETRY.md](UMR-TELEMETRY.md)
Discovery notes on the UMR Ultra's local JSON-RPC API (`InfoHighDump` endpoint) — how to authenticate, what telemetry fields are available, and the plan to log cell signal, data usage, and latency to SQLite via a Python poller.

---

## Callsigns / Grid

- **W7DSW** — Field Day station callsign
- **KD5WGW** — Admin/operator callsign
- **DN41EH** — Field Day grid square (Weber County, UT)
