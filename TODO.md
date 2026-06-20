## Hardware

### Server (HP EliteDesk 800 Mini — Ubuntu)
- Wavelog contact logger (Apache + PHP + MariaDB)
- UMR Ultra telemetry logging
- On LAN via Ubiquiti UMR Ultra

### Raspberry Pi 3 — WFView Server
- Ubuntu Server (headless)
- WFView server connected to IC-7300 via USB
- Windows client connects over LAN for remote rig control and audio

### Power
- See [POWER.md](POWER.md) for full electrical system reference
- **New 20A outlet** on opposite side of trailer — dedicated breaker installed; fed by Victron AC out 2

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

### Client Software (Windows — Field Day operating config)
| Component | Tool | Notes |
|---|---|---|
| Rig CAT + voice logging | [WLGate](https://github.com/wavelog/WaveLogGate) | Connects FLrig → Wavelog; receives wsjtx UDP on port 2333; auto-logs rig freq/mode on voice QSOs |
| Rig control backend | FLrig | IC-7300 direct USB/COM on Windows; localhost:12345 |
| Digital modes | wsjtx | Primary UDP → GridTracker (2237); secondary UDP → WLGate (2333) |
| DX mapping | GridTracker | Listens on wsjtx primary UDP port 2237 |

### Client Software (Windows — wfview remote access, for testing)
| Component | Tool | Notes |
|---|---|---|
| Rig control backend | hamlib (rigctld via wfview) | wfview exposes rigctld on localhost:4533; only one client at a time |
| Audio routing | VB-Cable | Routes wfview audio output → wsjtx input |
| Digital modes | wsjtx | Direct Wavelog posting; UDP → GridTracker (2237) |


## Setup Checklist

### Power — Victron / New Outlet
- [x] Install dedicated 20A breaker for new outlet
- [x] Run wiring and install 20A outlet on opposite side of trailer
- [ ] Verify Victron AC out 2 is active and feeding the new outlet (check Victron config / CerboGX)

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
- [ ] Test full Field Day chain: IC-7300 direct USB → FLrig → wsjtx → WLGate → Wavelog (voice QSO auto-logging)

### UMR Ultra Telemetry — EliteDesk (Ubuntu)
- [x] Confirm UniFi OS firmware version on UMR Ultra — 1.17.11
- [x] Investigate whether REST API exposes cellular stats — YES, see [UMR-TELEMETRY.md](UMR-TELEMETRY.md)
- [x] Capture auth flow — reverse-engineered from JS bundle; Bearer token via `/ubus/call/session` (username hardcoded `ui`); data at `/ubus/call/uimqtt`; see [UMR/README.md](UMR/README.md)
- [x] Write Python polling script — [UMR/umr_logger.py](UMR/umr_logger.py); logs to CSV; `InfoHighDump` + `InfoClientDump` + `GetSimProfile`
- [ ] Test umr_logger.py live against UMR (need UMR password; verify InfoClientDump and GetSimProfile field names)
- [ ] Add systemd service to run umr_logger.py on campmeow at boot
- [ ] Build Home Assistant custom component (HACS) for UMR sensors

## Other TODOs (Unrelated)

### WFView — RPi3 Server (IC-7300 remote access)
- [x] Install Ubuntu Server on RPi3
- [x] Build and install WFView from source using [fullbuild-wfview.sh](https://gitlab.com/eliggett/scripts/-/blob/master/fullbuild-wfview.sh) — handles deps (Qt5, Opus, PortAudio, RtAudio), clone, compile, and install — note: `librtaudio6` is `librtaudio7` on RPi OS Bookworm; install manually before running script
- [x] Connect IC-7300 via USB; confirm serial port (`ls /dev/ttyUSB*`) — enumerates as `/dev/ttyUSB0`
- [x] Configure WFView: Radio → IC-7300, `/dev/ttyUSB0`, 19200 baud — note: enable CI-V Transceive on the radio (MENU → SET → Connectors → CI-V → CI-V Transceive = ON), CI-V address 94h
- [x] Configure WFView audio: USB Audio CODEC (card 2) for both input and output
- [x] Enable WFView server mode (Settings → Server)
- [x] Set server port, username, and password
- [x] Build and install wfserver (headless companion binary) — separate build from same source tree: `mkdir ~/wfserver-build && cd ~/wfserver-build && qmake ../wfview--*/wfserver.pro && make -j2 && sudo make install`, then `wfserver --setup` for initial config
- [x] Configure wfserver to run at boot (systemd service) — ALSA/Jack warnings in log are harmless noise
- [x] Install WFView on Windows client
- [x] Connect Windows WFView to RPi3 server IP
- [x] Test audio RX and TX over network
- [x] Test CAT/rig control over network
- [x] Enable RigCtld in Windows WFView client (Settings → Enable RigCtld, port 4533) — exposes local rigctld on localhost:4533; only one client at a time
- [x] Install VB-Cable; route wfview audio output → VB-Cable input → wsjtx audio input
- [x] Configure wsjtx: rig = Hamlib NET rigctl, host = localhost, port 4533; direct Wavelog posting enabled
- [x] Test wfview → hamlib → wsjtx → Wavelog chain (FLrig was a bust; hamlib works)

### Remote Rig Test — IC-7300 in camper via Tailscale
Goal: validate the full wfview remote stack with IC-7300 in the camper, operated from home lab over Tailscale — for integration testing only, not Field Day operating.
- [ ] Move IC-7300 to camper, connect to RPi3 WFView server via USB
- [ ] Confirm wfserver is running and RPi3 is reachable on campmeow network (192.168.105.x)
- [ ] Connect Windows WFView client from home lab over Tailscale (RPi3 Tailscale IP or subnet route via campmeow)
- [ ] Confirm audio RX and rig control work end-to-end over Tailscale
- [ ] Test wsjtx decode with VB-Cable audio routing
- [ ] Test Wavelog logging (direct posting from wsjtx)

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

## Field Day Prep — Non-Technical

- [ ] Write and laminate voice exchange reference cards to place next to the radio — example of a complete Field Day QSO exchange (callsign, category, section)

## Notes

- Operating location: Weber Memorial Park near Causey Reservoir, east of Ogden UT — Weber County, ARRL section UT, gridsquare DN41EH
- Wavelog supports the [ADIF](https://www.adif.org/) export format — useful for submitting Field Day score
- **WLGate wsjtx config**: wsjtx `STATION_CALLSIGN` must be `W7DSW` (not operator callsign); `MY_GRIDSQUARE` must be `DN41EH` (6-char, not 4-char `DN40`) — Wavelog rejects mismatches
- **Field Day startup**: run `/usr/local/bin/get-grid.sh` on campmeow to get current GPS gridsquare; update Wavelog station profile, wsjtx My Grid, and WLGate if location changed
- **NTP**: chrony uses GPS as primary; falls back to pool.ntp.org if internet available; falls back to local hardware clock at stratum 10 if offline — point all LAN clients at 192.168.105.20
- The UMR Ultra's cell module does not expose a GPS/location API; use the USB GPS dongle instead
- UMR Ultra local API: `POST https://192.168.105.1/overview` with `{"jsonrpc":"2.0","method":"InfoHighDump","params":{}}` returns signal, data usage, latency, and client stats — requires browser session auth; see [UMR-TELEMETRY.md](UMR-TELEMETRY.md)
- UMR Ultra is operational; US Mobile SIM active (pooled plan); still needs Wilson high-gain antenna before field day
- Camper network architecture: UMR Ultra (cell/wifi WAN) → Site Magic VPN to home UDM Pro; Tailscale overlaid for reliable HA-to-HA connectivity regardless of WAN type
- **Tailscale subnet routing**: campmeow runs `tailscale up --advertise-routes=192.168.105.0/24 --accept-routes`; home UDM Pro runs `tailscale up --advertise-routes=192.168.10.0/24 --accept-routes`; both subnets approved in Tailscale admin. `--accept-routes` is required on BOTH ends — without it the return path for cross-subnet traffic is missing.
- IKEA Thread devices are on campmeow fabric only — home HA controls them via Remote HA integration over Tailscale, not direct Thread
- NOAA satellites to track: NOAA 15 (137.620 MHz), NOAA 18 (137.9125 MHz), NOAA 19 (137.100 MHz)
