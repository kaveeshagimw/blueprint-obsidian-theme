---
project: Orbital relay
revision: C
drawn: K. W.
date: 2026-12-23
tags:
  - architecture
  - spec
---

A relay node that buffers telemetry between the ground station and the archive. The [[Interface Control Document|interface document]] fixes the message formats, and the [vendor datasheet](https://example.org) gives the power limits. The [[Thermal Model]] is not written yet.

## System architecture

Text can be **bold**, *italic*, ==highlighted==, ~~struck through~~, or `inline code`. #draft #rev-c

> Every subsystem must fail into a state the operator can see.

### Interfaces

| Interface | Protocol | Rate      | Latency | Status   |
| --------- | -------- | --------- | ------- | -------- |
| Uplink    | CCSDS    | 2 Mbit/s  | 120 ms  | Approved |
| Downlink  | CCSDS    | 16 Mbit/s | 120 ms  | Approved |
| Archive   | HTTPS    | 1 Gbit/s  | 4 ms    | Review   |
| Console   | WebSocket| 10 kbit/s | 30 ms   | Draft    |

#### Power bus

- Primary: 28 V regulated
	- Brown-out at 24 V
- Secondary: 5 V logic rail

1. Power on
2. Self-test
3. Join the network

### Failure modes

- [x] Watchdog resets the buffer
- [x] Loss of uplink raises an alarm
- [ ] Archive outage spills to local disk
- [ ] Operator override from the console

## Data flow

##### Drawing notes

###### Sheet 1 of 1

---

> [!spec] Buffer
> Holds 72 hours of telemetry at the full downlink rate.

> [!dimension]
> Rack unit: 482.6 mm × 44.45 mm × 600 mm.

> [!revision] Rev C
> Added the archive spill path.

> [!redline]
> The console latency budget is wrong: 30 ms, not 3 ms.

> [!approved]
> Uplink and downlink interfaces signed off.

> [!warning]
> The secondary rail has no current limit yet.

```python
def buffer_hours(capacity_gb: float, rate_mbit: float) -> float:
    """Hours of telemetry a buffer holds at a given rate."""
    return capacity_gb * 8_000 / rate_mbit / 3600
```

A footnote on the figures.[^1]

[^1]: Rates are line rates, before framing overhead.
