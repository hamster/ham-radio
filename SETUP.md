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

### Software to install
| Software | Purpose |
|---|---|
| [FLrig](http://www.w1hkj.com/files/flrig/) | Rig control backend |
| [wsjtx](https://wsjt.sourceforge.io/wsjtx.html) | FT8 / digital modes |
| [GridTracker](https://gridtracker.org) | DX map alongside wsjtx |
| [WLGate](https://github.com/wavelog/WaveLogGate) | CAT + wsjtx → Wavelog bridge |
| [Meinberg NTP](https://www.meinbergglobal.com/english/sw/ntp.htm) | Accurate time sync (required for FT8) |
| [JTSync](https://www.dxshell.com/jtsync.html) | Fallback time sync using wsjtx decoded FT8 signals — use if NTP unavailable. Also supports manual clock offset to compensate for a remote station that is poorly synced, useful for completing a QSO with a station others are missing. |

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
