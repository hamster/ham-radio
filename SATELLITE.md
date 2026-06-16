# Satellite Tracking

NOAA APT weather satellite reception using a rotator dish and RTL-SDR, decoded on a Raspberry Pi kiosk.

---

## Hardware

### Rotator Dish
- **Make/model:** <!-- fill in -->
- **Status: NOT OPERATIONAL** — needs significant work before use

#### Rotator Dish Work Log
| Status | Item |
|--------|------|
| [ ] | <!-- describe issue/task --> |

### RTL-SDR
- Attached to Raspberry Pi 3
- Used for NOAA APT reception on VHF

### Raspberry Pi 3
- Planned role: satellite decode kiosk (satdump + display)
- See [TODO.md](TODO.md) for full Pi kiosk scope

---

## Software

| Component | Tool | Notes |
|-----------|------|-------|
| APT decoder | [satdump](https://github.com/SatDump/SatDump) | Not yet installed |
| Rotator control | <!-- rotor controller software --> | |
| Pass prediction | <!-- e.g. Gpredict, satdump built-in --> | |

---

## Target Satellites — NOAA APT (137 MHz)

| Satellite | Downlink Freq | Status |
|-----------|--------------|--------|
| NOAA 15 | 137.620 MHz | Active |
| NOAA 18 | 137.9125 MHz | Active |
| NOAA 19 | 137.100 MHz | Active |

APT passes are ~15 minutes; best results with elevation > 20°. Max-elevation passes > 60° give full-swath imagery.

---

## Setup Checklist

### Rotator Dish
- [ ] Document current condition and what needs repair/replacement
- [ ] Identify rotator controller interface (serial / USB / network)
- [ ] Test rotator movement (azimuth + elevation)
- [ ] Mount and cable dish at field site

### RTL-SDR / Pi
- [ ] Install satdump on Pi
- [ ] Confirm RTL-SDR recognized (`rtl_test`)
- [ ] Test static receive on 137 MHz (no dish, stub antenna)
- [ ] Configure satdump for NOAA APT pipeline
- [ ] Wire rotator control into satdump or Gpredict for auto-tracking
- [ ] Test full pass decode end-to-end

---

## Notes

- NOAA APT is a wide-beam signal — even a fixed V-dipole or turnstile can receive it; rotator dish is for best imagery and future higher-frequency satellites
- satdump handles pass scheduling, Doppler correction, and image decoding in one tool
