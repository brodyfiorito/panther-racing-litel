# LiTel

**Li**ve **Tel**emetry: a CAN-to-RF telemetry relay board for Panther Racing (University of Pittsburgh Formula SAE Electric).

LiTel sits on the vehicle CAN bus, picks up broadcast frames from the MoTeC M150 and other nodes, and streams them over a 900 MHz link to a ground station in the pits for live monitoring. It's a relay, not a logger. The M150's internal datalog is still the record we use for post-session analysis, which keeps this board simple, light, and easy to bring up.

---

## Scope

**What's here:** a writeup of the vehicle-side board: architecture, firmware behavior, and why things were done the way they were.

**What's not here:** the source. Firmware, the Altium project, and fab outputs are in Panther Racing's internal repos and aren't published. The ground station (Raspberry Pi ingest service, database schema, Wi-Fi AP config, dashboard) is a separate system and isn't covered here either.

---

## System Design Goals

**Lightweight:** LiTel should add telemetry and testing capability without adding much weight. The full system, including electronics, wiring, antennas, enclosures, and mounting hardware, shall weigh less than 500 g.

**Low-latency:** End-to-end latency shall be under 200 ms from measurement to display under normal conditions, for at least 95% of telemetry data. That's about 5× better than PR-036, which ran around 1 s.

**Concurrent data access:** The system shall support at least 10 dashboard instances at once while still meeting the latency and data-rate requirements, without hurting collection or data integrity.

**Reliability:** LiTel shall not depend on outside infrastructure like cellular or internet. The link shall ride through temporary RF interference or packet loss without affecting the car or needing someone to step in. Losing the telemetry link shall not interfere with CAN or any other vehicle system.

---

## Hardware Overview

<!-- 3D render: isometric top view of the assembled board -->
<p align="center">
  <img src="relay.png" alt="LiTel 3D render, isometric view" width="700">
</p>
<p align="center"><em>Fig. 1: Assembled board in Altium.</em></p>

### Key specifications
| | |
|---|---|
| MCU | STM32H533 (Cortex-M33, 250 MHz max core) |
| Stackup | 4-layer, mixed-signal (SIG / GND / PWR / SIG) |
| Input voltage | Vehicle LV bus |
| Regulation | ADP2303 buck |
| CAN | TCAN3404 transceiver, classic CAN, 1 Mbit/s |
| Radio | RFD900ux (SMT module), 900 MHz ISM |
| Debug | SWD |

---

## Architecture

The vehicle side is one straight path: CAN frames come in on an interrupt, go into a ring buffer, get COBS-framed, and go out the UART to the radio. On the other end, an RFD900x on a Raspberry Pi 4 receives the stream, decodes it, and serves a dashboard over a local Wi-Fi access point.

```
  ┌──────────────┐   CAN 1 Mbit/s   ┌──────────────────────────┐   UART   ┌────────────┐
  │  MoTeC M150  │ ───────────────► │          LiTel           │ ───────► │  RFD900ux  │ ))) 900 MHz
  │  + LV nodes  │                  │  FDCAN RX → ring buffer  │          └────────────┘
  └──────────────┘                  │  → COBS framer → UART    │
                                    └──────────────────────────┘
                                                                     ┌──────────────────────────┐
                                                         ((( 900 MHz │  RFD900x + FTDI → Pi 4   │
                                                                     │  Wi-Fi AP → dashboard    │
                                                                     └──────────────────────────┘
```

Telemetry goes up continuously. There may also be a low-rate command path that relays approved frames from the pit onto the vehicle CAN bus, but only through an explicit whitelist. It should never be turned on with an empty or wide-open allowlist. The board has no persistent storage.

---

## RF Link

The vehicle side uses an RFD900ux (the SMT version) and the ground side uses an RFD900x. They run the same SiK-based firmware on 902–928 MHz with frequency hopping, and pair like any other RFD set.

As far as the MCU is concerned, the radio is just a UART. Firmware pushes COBS frames out and the module handles packetizing, hopping, and the link CRC.

### Layout
The RFD900ux has two antenna ports for diversity, and both are brought out to U.FL connectors. Each feed is a short 50 Ω CBCPW trace on the top layer, referenced to the ground plane on L2. The bends are arcs instead of corners. Both sides of each trace have a via fence down to L2, the rest of the RF area is stitched heavily, and the module's ground pad has a via array under it.

<!-- Layout screenshot: CBCPW antenna feeds, via fencing, and U.FL connectors -->
<p align="center">
  <img src="cbcpw.png" alt="LiTel RF layout: CBCPW antenna feeds with via fencing to dual U.FL connectors" width="700">
</p>
<p align="center"><em>Fig. 2: CBCPW antenna feeds from the RFD900ux to the U.FL connectors.</em></p>

Antennas are two 2.1 dBi 900 MHz quarter-wave monopoles.

### Range
The radio runs at 224 kbps air rate and 1 W (30 dBm). Sensitivity at 224 kbps is −94 dBm per the RFD900x datasheet, so with 2.1 dBi on each end and about 1 dB of pigtail loss per side, there's roughly 126 dB of path loss to work with.

Free-space math turns that into tens of kilometers, which doesn't mean much for a car with its antenna a meter off the ground. With both antennas that low, ground reflection takes over after about 25 m and loss climbs at 40 dB/decade (plane-earth model, assuming a 1 m car antenna and a 2 m pit mast). Leaving 20 dB of fade margin for the car and driver blocking the antenna, multipath, and clutter in the pits gives about 600 m. With 10 dB of margin it's closer to 1 km. Either one is enough for an FSAE autocross or endurance course.

The biggest factors in range beyond the radio settings are pit mast height and keeping the car antenna clear of the carbon bodywork and the accumulator.

### Link loss
If the link drops, nothing backs up into the car. The ring buffer keeps overwriting the oldest frames, and the ground station picks back up at the next COBS delimiter once the link returns. CAN traffic isn't affected either way.

---

## Firmware Design

### CAN ingest
FDCAN runs in interrupt-driven RX mode. Each interrupt drains the whole RX FIFO instead of reading one frame, so the FIFO doesn't overrun when several nodes transmit back-to-back. Frames are classic CAN only with a fixed 8-byte DLC, so every record is the same size and nothing downstream has to deal with variable lengths.

### Ring buffer
A fixed-size, lock-free single-producer/single-consumer ring buffer sits between the CAN ISR (producer) and the main-loop transmit path (consumer).

When the buffer fills up, it drops the oldest frame to make room for the newest. For a live view, recent data matters more than complete data, and the M150 log fills in any gaps.

### Timestamping
The VCU periodically broadcasts sync messages over CAN. The ground station uses them to build a common vehicle timebase, so telemetry from a session can be lined up and shown against consistent timestamps.

### Wire format
Outbound records are COBS-framed before they go out the UART. COBS gives clean packet boundaries and lets the receiver find the next packet after dropped bytes. For now the protocol relies on the RFD's link CRC.

---

## Acknowledgments

Built for **Panther Racing**, University of Pittsburgh Formula SAE Electric.
