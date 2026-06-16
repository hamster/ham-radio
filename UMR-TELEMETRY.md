# UMR Ultra Telemetry

## API Discovery

The UMR Ultra (firmware 1.17.11) exposes a local JSON-RPC endpoint that returns rich telemetry without needing Ubiquiti's cloud API.

### Endpoint

```
POST https://192.168.105.1/overview
Content-Type: application/json
```

Requires authentication (browser session cookie from logging into the UMR local portal at `https://192.168.105.1`).

### Method

```json
{"jsonrpc":"2.0","method":"InfoHighDump","params":{}}
```

### Fields of interest

| Field | Description |
|---|---|
| `network_source` | WAN type: `lte` at campsite, `wifiwan` at home |
| `rssi` | Cellular RSSI (dBm) |
| `rsrp` | LTE Reference Signal Received Power |
| `rsrq` | LTE Reference Signal Received Quality |
| `signal_level` | Signal bars (0–4) |
| `band` | Active LTE band |
| `operator_name` | Carrier name |
| `lte_state` | Modem state |
| `download_usage` | Cumulative download bytes (resets with `reset_usage_timestamp`) |
| `upload_usage` | Cumulative upload bytes |
| `total_usage` | Cumulative total bytes |
| `download_speed` | Current download speed |
| `upload_speed` | Current upload speed |
| `latency_avg_ms` | Average latency (ms) |
| `latency_max_ms` | Max latency (ms) |
| `latency_packet_loss_count` | Packet loss count in sample window |
| `wifi_wan_ssid` | WiFi WAN SSID (when `network_source` is `wifiwan`) |
| `wifi_wan_signal_level` | WiFi WAN signal strength |
| `cpu` | CPU usage % |
| `memory` | Memory usage % |
| `client_numbers` | Total connected clients |
| `geo_ip` | Current WAN IP |
| `geo_isp` | Current ISP name |

Note: Cellular fields (`rssi`, `rsrp`, `rsrq`, `band`, `operator_name`) will be 0/empty when `network_source` is `wifiwan`. They will populate at the campsite when on LTE.

### Sample response (at home, on WiFi WAN)

```json
{
  "network_source": "wifiwan",
  "rssi": 0, "rsrp": 0, "rsrq": 0, "signal_level": 4,
  "band": "", "operator_name": "",
  "download_usage": 4923324517,
  "upload_usage": 403411331,
  "latency_avg_ms": 20, "latency_max_ms": 20,
  "latency_packet_loss_count": 0,
  "cpu": 13, "memory": 41,
  "wifi_wan_ssid": "se", "wifi_wan_signal_level": 2
}
```

## What's needed to automate

The login flow for the local portal has not been captured yet. To automate polling:

1. Open `https://192.168.105.1` in a browser with the Network tab open
2. Log in and observe the login request — note the URL, payload, and response cookie
3. Replicate the login in Python using `requests`, store the session cookie
4. Poll `/overview` with `InfoHighDump` every 60 seconds, log to SQLite

### Planned SQLite schema

```sql
CREATE TABLE umr_telemetry (
    ts          INTEGER PRIMARY KEY,  -- Unix timestamp
    net_source  TEXT,
    rssi        INTEGER,
    rsrp        INTEGER,
    rsrq        INTEGER,
    signal      INTEGER,
    band        TEXT,
    operator    TEXT,
    dl_usage    INTEGER,
    ul_usage    INTEGER,
    dl_speed    INTEGER,
    ul_speed    INTEGER,
    latency_avg INTEGER,
    latency_max INTEGER,
    pkt_loss    INTEGER,
    cpu         INTEGER,
    memory      INTEGER,
    wan_ip      TEXT,
    isp         TEXT
);
```

## Other notes

- SSH is not available on the UMR Ultra (port 22 refused)
- Port 8443 exists but does not serve the standard UniFi Controller API
- `/ubus` JSON-RPC endpoint exists; `network.interface` and `system` objects are present but access-denied without auth
- `InfoHighDump` is the only confirmed working method; found via browser dev console
- Firmware version: 1.17.11
- einstein (CerboGX) visible at 192.168.105.228 (DHCP) — needs static IP before Field Day
