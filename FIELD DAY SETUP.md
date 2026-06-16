# Field Day Client & Server Setup

Callsign: **W7DSW** | Grid: **DN41EH** | Wavelog server: **http://192.168.105.20/**

---

## Server (campmeow — already configured)

Nothing to install at Field Day. At arrival, run the grid check and update if needed:

```bash
/usr/local/bin/get-grid.sh
```

If the gridsquare differs from DN41EH, update:
1. Wavelog: Admin → Station Locations → W7DSW → update gridsquare
2. Tell each operator to update wsjtx My Grid and WLGate accordingly

### What's running on campmeow
| Service | How | URL / Port |
|---|---|---|
| Wavelog (contact logger) | Native (Apache + PHP + MariaDB) | http://192.168.105.20/ |
| Home Assistant | Docker container | http://192.168.105.20:8123/ |
| Matter server | Docker container | port 5580 |
| Thread border router | Native (otbr-agent) | SONOFF MGM21 dongle, Thread network: campmeow |
| Kodi (movie player) | Native | Auto-launches at boot, HDMI out |
| NTP server | chrony (GPS-disciplined) | 192.168.105.20 UDP 123 |

---

## Windows Client

### Drivers

| Rig / Device | Driver | Notes |
|---|---|---|
| IC-7300 | [Icom USB driver](https://www.icomjapan.com/support/firmware_driver/2417/) | Covers CAT serial (CP210x) and USB audio for digital modes |
| (tr)uSDX | [CH341SER.EXE](https://cdn.sparkfun.com/assets/learn_tutorials/8/4/4/CH341SER.EXE) | CAT serial only; USB audio uses Windows built-in USB audio class driver |
| SDRPlay Uno | SDRPlay API — from sdrplay.com/downloads | Must be installed before any SDR application; includes hardware driver |

**Note on (tr)uSDX firmware:** Firmware is tied to the unit's serial number — see [dl2man.de/3b-trusdx-firmware/](https://dl2man.de/3b-trusdx-firmware/) before flashing. Don't flash a firmware image built for a different unit.

No other drivers needed — GridTracker, WLGate, FLrig, wsjtx, NTP, and JTSync are all pure software.

### Software to install
| Software | Version | Installer |
|---|---|---|
| FLrig | 2.0.10 | [flrig-2.0.10_setup.exe](https://www.w1hkj.org/files/flrig/flrig-2.0.10_setup.exe) |
| SDRuno | latest | from sdrplay.com/sdruno — SDRPlay's own SDR application; install SDRPlay API first |
| wsjtx | 3.0.1 | [wsjtx-3.0.1-win64.exe](https://sourceforge.net/projects/wsjt/files/wsjtx-3.0.1/wsjtx-3.0.1-win64.exe) |
| GridTracker | 2.260613.0 | [GridTracker2-2.260613.0-setup.exe](https://download2.gridtracker.org/GridTracker2-2.260613.0-setup.exe) |
| WLGate | 2.0.5 | [WavelogGate-windows-amd64-x64.exe](https://github.com/wavelog/WaveLogGate/releases/download/v2.0.5/WavelogGate-windows-amd64-x64.exe) |
| Meinberg NTP | 4.2.8p18a2 | [ntp-4.2.8p18a2-win32-setup.exe](https://www.meinbergglobal.com/download/ntp/windows/ntp-4.2.8p18a2-win32-setup.exe) |
| JTSync | latest | [JTSyncSetup64.zip](https://www.dxshell.com/downloads/JTSyncSetup64.zip) |

**Note on wsjtx + Wavelog:** wsjtx 3.x supports native Wavelog logging, but we use WLGate instead — it decouples rig control from logging and makes swapping radios easier.

### Configuration

#### Meinberg NTP
- Point at `192.168.105.20` as the NTP server
- Includes a client to show what is going on

#### FLrig
- Select rig (IC-7300 or uSDX)
- IC-7300: USB serial port, 19200 baud
- Verify rig connects before starting wsjtx or WLGate

#### wsjtx — Radio tab
- Rig: **FLrig FLrig**
- Network Server: **localhost:12345**
- PTT Method: **CAT**

#### wsjtx — General tab
- My Call: **W7DSW**
- My Grid: **DN41EH** (must be 6 characters — Wavelog rejects 4-character grids)

#### wsjtx — Reporting tab
- UDP Server: `127.0.0.1`, port `2237` (for GridTracker)
- ✅ Accept UDP requests
- ✅ Enable logged contact ADIF broadcast
- Secondary server: `127.0.0.1`, port `2333` (for WLGate)

#### wsjtx — Colors tab (GridTracker)
- ✅ Show DXCC, grid, continent, CQ/ITU zone colors — GridTracker reads these to highlight worked/confirmed entities on the map

#### GridTracker
- Settings → Logging → LoTW: enter LoTW username and password to enable real-time upload and confirmation lookups
- Settings → Network: confirm UDP listener port matches wsjtx primary UDP (`2237`)

#### WLGate
- Wavelog URL: `http://192.168.105.20/index.php`
- API Key: *(get from Wavelog Admin → API Keys)*
- Station: **W7DSW (Weber Memorial)**
- Radio name: **W7DSW** *(must be station callsign, not operator callsign)*
- Radio Control: FLrig, host `127.0.0.1`, port `12345`
- Advanced → UDP Listener: ✅ enabled, port `2333`

#### Browser (voice logging)
- Navigate to **http://192.168.105.20/**
- Log in with your operator account
- Frequency and mode auto-populate from WLGate CAT data

---

## Mac Client

### Software to install
| Software | Purpose |
|---|---|
| [FLrig](http://www.w1hkj.com/files/flrig/) | Rig control backend |
| [WLGate](https://github.com/wavelog/WaveLogGate) | CAT + wsjtx → Wavelog bridge |
| [wsjtx](https://wsjt.sourceforge.io/wsjtx.html) | FT8 / digital modes (if running digital) |
| [GridTracker](https://gridtracker.org) | DX map (if running digital) |

### Configuration

#### System NTP
- System Settings → General → Date & Time
- Set time server to `192.168.105.20`

#### FLrig, wsjtx, WLGate
- Same configuration as Windows above

---

## Wavelog Operator Accounts

Each operator needs a Wavelog account. Admin creates accounts at:
**http://192.168.105.20/index.php/user/create**

Each account needs:
- Username / callsign
- API key (Admin → API Keys, or operator generates their own)

All operators log to station profile **W7DSW (Weber Memorial)**, station ID **2**.

---

## Useful Resources

| Site | Purpose |
|------|---------|
| [pskreporter.info](https://pskreporter.info) | Propagation reports — see where your signal is being heard in real time |
