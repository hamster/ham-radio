# Camper Network

## Architecture

### Router / Firewall
- **Ubiquiti UMR Ultra** — camper router and firewall
- Internal camper network: **192.168.105.0/24**
- Home network (for reference): **192.168.10.0/24**

### WAN — Cell
- **US Mobile SIM** (Verizon network) ✅ installed and working — pooled data plan; unlimited plan did not work
  - ⚠️ SIM required activation in a regular cell phone before the UMR would accept it; if SIM acts dead in UMR, pop it in a phone first
- **Wilson high-gain antenna** for cell signal — ordered, pending installation
- **Wilson Electronics 5-band IOT booster** connected to one UMR antenna port — drops UMR to single antenna channel when in use
- **Starlink** — under consideration as backup WAN; would rent for Field Day weekend

### WAN — Home WiFi (when parked in yard)
- UMR Ultra joins home **'<home net>' 2.4GHz** network as WAN

### WiFi
- Current: UMR stub antenna
- Planned: **MobileMark roof antenna** for better coverage
  - ⚠️ MobileMark is SMA, UMR wants RP-SMA — need adapter

## Wired Clients (on 192.168.105.0/24)
| Device | Name | Current IP | Target |
|---|---|---|---|
| HP EliteDesk 800 Mini | campmeow | **192.168.105.20** (static) | ✅ Done |
| Victron CerboGX | einstein | DHCP | Static |

## WiFi Clients
All other clients connect via WiFi.

⚠️ **Cell data usage** — ask all WiFi users to mark the connection as metered on their device (prevents background updates, large downloads). Consider whether UMR client bandwidth throttling is needed.

- Windows: Settings → WiFi → connection properties → Set as metered connection
- Mac: no native metered setting; rely on user discipline or UMR rate limiting

## Open Items
- [x] Install US Mobile SIM in UMR Ultra (pooled plan; activate in phone first if UMR doesn't pick it up)
- [ ] Install Wilson high-gain cell antenna (ordered)
- [ ] Test cell signal at campground location (may drive up this weekend)
- [ ] Decide: rent Starlink for Field Day weekend as WAN backup
- [ ] Source SMA → RP-SMA adapter for MobileMark WiFi antenna
- [ ] Install MobileMark antenna on roof
- [ ] Decide: UMR bandwidth throttling policy for WiFi clients on cell

## Tailscale Subnet Routing
- campmeow: `tailscale up --advertise-routes=192.168.105.0/24 --accept-routes`
- UDM Pro (home): `tailscale up --advertise-routes=192.168.10.0/24 --accept-routes`
- Both subnets approved in Tailscale admin console
- `--accept-routes` required on both ends — the return path for cross-subnet traffic breaks without it
- UDM Pro Tailscale installed via SierraSoftworks package; survives reboots via `/data/on_boot.d/`; may need reinstall after firmware upgrades
