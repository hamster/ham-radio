## Hardware

### Server (HP EliteDesk 800 Mini — Ubuntu)
- Wavelog contact logger (Apache + PHP + MariaDB)
- UMR Ultra telemetry logging
- On LAN via Ubiquiti UMR Ultra

### Network
- Ubiquiti UniFi Mobile Router (UMR Ultra)

## Software Stack

### EliteDesk Server
| Component | Tool | Notes |
|---|---|---|
| Media player | Kodi | Auto-launches at boot via GDM3 kodi.desktop session |
| Home automation | Home Assistant Container (Docker) | Port 8123 |
| Matter server | python-matter-server (Docker) | Port 5580 |
| Thread border router | otbr-agent (native) | SONOFF MGM21 dongle, Thread network: campmeow |
| Smart home | IKEA Thread/Matter devices | Commissioned via campmeow Thread network |
| Remote HA link | Remote Home Assistant (HACS) | Campmeow ↔ home HA via Tailscale VPN |
| Contact logger | [Wavelog](https://wavelog.org) | Self-hosted web app; wsjtx auto-logging + browser UI for voice |
| GPS | gpsd + VK-162 (UBX-G7020KT) | `/dev/ttyACM0`; feeds chrony for time discipline |
| NTP server | chrony | GPS-disciplined; serves LAN on 192.168.105.20; local stratum 10 fallback |
| Router telemetry | Python + UniFi REST API | SQLite log of latency, RSSI, cell network, data used |

### Client Software (Windows / Mac)
| Component | Tool | Notes |
|---|---|---|
| Rig CAT + wsjtx logging | [WLGate](https://github.com/wavelog/WaveLogGate) | Connects FLrig → Wavelog; receives wsjtx UDP on port 2333 |
| Rig control backend | FLrig | IC-7300 on Windows via localhost:12345 |
| Digital modes | wsjtx | Primary UDP → GridTracker (2237); secondary UDP → WLGate (2333) |
| DX mapping | GridTracker | Listens on wsjtx primary UDP port 2237 |


## Setup Checklist

### GPS — EliteDesk (Ubuntu)
- [x] Purchase USB GPS receiver — VK-162 (UBX-G7020KT)
- [x] VK-162 physically installed on EliteDesk
- [ ] Run antenna cable to roof/exterior for sky view
- [x] Confirm VK-162 enumerates as `/dev/ttyACM0` (`lsusb` + `dmesg`)
- [x] Install `gpsd` and `gpsd-clients`
- [x] Configure `/etc/default/gpsd` — `DEVICES="/dev/ttyACM0"`, `GPSD_OPTIONS="-n"`
- [x] Confirm fix with `cgps` or `gpsmon`

### NTP — EliteDesk (Ubuntu)
- [x] Install chrony, disable systemd-timesyncd
- [x] Configure chrony: GPS via SHM 0, pool.ntp.org fallback, `allow 192.168.10.0/24`, `local stratum 10`
- [ ] Test LAN client NTP sync against 192.168.105.20

### EliteDesk — Base Setup
- [x] Ubuntu 24.04 LTS
- [x] Kodi installed, auto-launches at boot via GDM3 kodi.desktop session
- [x] Docker installed
- [x] Home Assistant Container running (`~/homeassistant/docker-compose.yml`)
- [x] Matter server running (Docker, port 5580)
- [x] SONOFF MGM21 dongle flashed with OpenThread RCP firmware
- [x] OTBR installed natively, Thread network named `campmeow`
- [x] Matter integration added to HA
- [x] Tailscale installed and connected
- [x] HACS installed on campmeow HA
- [x] Remote Home Assistant integration connected to home HA via Tailscale
- [ ] Fix the Thread network in the camper and re-join the sensors

### Wavelog — EliteDesk (Ubuntu)
- [x] Install Apache, PHP, MariaDB on EliteDesk
- [x] Install and configure Wavelog at `http://192.168.105.20/`
- [x] Create admin account (KD5WGW)
- [x] Station location configured — W7DSW, DN41EH, Weber County UT
- [x] Set up WLGate + FLrig on Windows laptop (IC-7300 CAT + wsjtx auto-logging)
- [x] Test voice contact entry from Windows PC browser on LAN
- [x] Test voice contact entry from Mac browser on LAN
- [x] Test FT8 auto-logging from wsjtx via WLGate
- [ ] Set up WLGate on Mac

### UMR Ultra Telemetry — EliteDesk (Ubuntu)
- [x] Confirm UniFi OS firmware version on UMR Ultra — 1.17.11
- [x] Investigate whether REST API exposes cellular stats — YES, see [UMR-TELEMETRY.md](UMR-TELEMETRY.md)
- [ ] Capture login flow from browser dev console to enable automated auth
- [ ] Write Python script to poll `/overview` (InfoHighDump) and log to SQLite
- [ ] Add systemd service to run every 60 seconds

## Other TODOs (Unrelated)

### (tr)uSDX — Windows Setup
- [ ] Install USB drivers (CH340/CH341 or CP210x — confirm which chip the unit uses)
- [ ] Check for firmware update and flash if needed
- [ ] Configure wsjtx for (tr)uSDX — rig CAT port, PTT method, audio device
- [ ] Test FT8 decode and TX

### Bluetooth Headphones — Windows (monitoring only, not TX)
- [ ] Figure out how to route rig/wsjtx audio to BT headphones while IC-7300 USB audio remains the active audio device for wsjtx TX
- [ ] Test that BT and IC-7300 USB audio can coexist without Windows switching default devices

### Pi Pico — DMR Hat
- [ ] Update firmware/software on Pi Pico with DMR hat

## Notes

- Operating location: Weber Memorial Park near Causey Reservoir, east of Ogden UT — Weber County, ARRL section UT, gridsquare DN41EH
- Wavelog supports the [ADIF](https://www.adif.org/) export format — useful for submitting Field Day score
- **WLGate wsjtx config**: wsjtx `STATION_CALLSIGN` must be `W7DSW` (not operator callsign); `MY_GRIDSQUARE` must be `DN41EH` (6-char, not 4-char `DN40`) — Wavelog rejects mismatches
- **Field Day startup**: run `/usr/local/bin/get-grid.sh` on campmeow to get current GPS gridsquare; update Wavelog station profile, wsjtx My Grid, and WLGate if location changed
- **NTP**: chrony uses GPS as primary; falls back to pool.ntp.org if internet available; falls back to local hardware clock at stratum 10 if offline — point all LAN clients at 192.168.105.20
- The UMR Ultra's cell module does not expose a GPS/location API; use the USB GPS dongle instead
- UMR Ultra local API: `POST https://192.168.105.1/overview` with `{"jsonrpc":"2.0","method":"InfoHighDump","params":{}}` returns signal, data usage, latency, and client stats — requires browser session auth; see [UMR-TELEMETRY.md](UMR-TELEMETRY.md)
- UMR Ultra is operational; needs external antenna and better data plan before field day
- Camper network architecture: UMR Ultra (cell/wifi WAN) → Site Magic VPN to home UDM Pro; Tailscale overlaid for reliable HA-to-HA connectivity regardless of WAN type
- **Tailscale subnet routing**: campmeow runs `tailscale up --advertise-routes=192.168.105.0/24 --accept-routes`; home UDM Pro runs `tailscale up --advertise-routes=192.168.10.0/24 --accept-routes`; both subnets approved in Tailscale admin. `--accept-routes` is required on BOTH ends — without it the return path for cross-subnet traffic is missing.
- IKEA Thread devices are on campmeow fabric only — home HA controls them via Remote HA integration over Tailscale, not direct Thread
- NOAA satellites to track: NOAA 15 (137.620 MHz), NOAA 18 (137.9125 MHz), NOAA 19 (137.100 MHz)
