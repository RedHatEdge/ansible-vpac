# 14 — Test environment and tested hardware

This page describes how hosts built with this guide are tested, what a passing result means, and which hardware configurations have passed. Use it as the catalog of tested hardware. Add each new platform with the template at the end of this page.

The test results apply to hosts set up as described in steps 01–12. To receive formal support from Red Hat, the hardware should also be listed in the [catalog of Red Hat certified systems](https://catalog.redhat.com/en/search?searchType=hardware&type=System).

## Test environment

![vPAC single-node test environment](images/test-environment.svg)

| Element | Test setup |
|---|---|
| Host | One RHEL 9 or 10 KVM host with the real-time kernel, set up as described in this guide |
| Relay | One ABB SSC600 SW VM: 4 vCPUs pinned to isolated cores (SCHED_FIFO 50), 1 GiB hugepages, L3 cache partition |
| Process bus | One process-bus NIC, attached to the VM by macvtap. With PRP: two NICs on two independent LANs, with the relay as the PRP node |
| Station bus | Linux bridge on its own NIC; carries MMS and the relay's web HMI |
| Time | PTP grandmaster (IEC 61850-9-3 power profile) on the process-bus network. The host follows it with `ptp4l` on a dedicated NIC; the SV publishers follow the same grandmaster |
| Sampled Values | 30 SV streams (IEC 61850-9-2LE), 80 samples per cycle: 4000 frames/s per stream at 50 Hz, 4800 at 60 Hz. That is 120,000 or 144,000 frames/s per process-bus LAN |
| Relay application | Protection and control application configuration loading the relay to 100 % |
| GOOSE | None |
| MMS | 5 MMS clients with buffered reports |
| Duration | At least 24 hours under constant load; release decisions are based on multi-day runs |

The source of the SV streams (merging units or a hardware-in-the-loop simulator) does not affect the host-side result, as long as the publishers are synchronized to the grandmaster.

## Pass criteria

A run passes only if every criterion holds for the whole run.

| Area | Criterion | Measured on |
|---|---|---|
| Host real-time latency | `cyclictest` max < 100 µs on every isolated core | Host |
| SV delivery to the VM | No receive drops on the process-bus NICs and their macvtaps (counter delta 0) | Host |
| SV at the relay | No missing, invalid or unsynchronized samples, and no SV alarm. No sample arrives later than 3 ms (SV network latency max) | Relay self-supervision and log |
| Latency stability | SV network latency and P&C (processing) latency stay flat: no periodic spikes, no drift, no jitter beyond the normal band | Relay self-supervision |
| Relay real-time tasks | No "Real-time task's latency exceeded" event | Relay log and events |
| Host time synchronization | `ptp4l` stays locked to the grandmaster, every offset within ±1 µs | Host |
| MMS | No lost buffered reports | MMS clients |
| Long-term stability | No growth in memory or other resources, no service restarts, no degradation over the run | Host and relay |

SV loss that the relay reports for a single publisher, with that publisher's own "not synchronized" or "invalid" flags, is a publisher-side fault. It is recorded, but it does not fail the host.

### What a healthy relay under load looks like

The relay's web HMI shows its own view of the run under **Device → Self-supervision**. The screenshots below are 24-hour views from a passing run on a single-LAN lab host (30 × 4000 frames/s). Compare your own run against them: a healthy relay shows flat lines and constant bands, with no steps, trends or spikes.

#### CPU

![Self-supervision, CPU, 24 hours](images/example_healthy-relay_CPU.png)

Each line keeps the same level and band for the whole day. A step or a slow upward trend means the load changed during the run, or something is consuming more and more CPU time.

#### Memory

![Self-supervision, memory, 24 hours](images/example_healthy-relay_Memory.png)

Total memory and protection application memory stay flat. Steady growth over hours points to a leak.

#### Network

![Self-supervision, network, 24 hours](images/example_healthy-relay_Network.png)

- **eth0 (station bus):** low, regular traffic from the MMS clients. Short rises from user activity, such as the web HMI session itself, are normal.
- **eth1 (process bus):** a constant 7.2 million frames per minute, i.e. 120,000 frames/s from 30 streams. Any dip means frames were lost before they reached the relay.
- **SV latency, eth1:** a flat average (about 210 µs here) inside a constant band. Your baseline may be higher (e.g. due to more network hops), but should never show significant spikes. 3ms is the critical threshold.

With PRP, the page shows one traffic and one latency chart per process-bus interface; both must look like eth1 here.

#### P&C

![Self-supervision, processing latencies, 24 hours](images/example_healthy-relay_Processing.png)

Both processing latencies stay in constant bands, without spikes, and their maxima stay below 1000 µs (one application cycle). A peak here at the same time as a "Real-time task's latency exceeded" event in the relay's event list fails the run.

## Tested hardware

| # | Platform | CPU | Process-bus NIC | RHEL / kernel | Process bus, SV load | SSC600 SW | Result |
|---|---|---|---|---|---|---|---|
| 1 | Advantech ECU-579-SSDB | Intel Xeon Gold 6226R, 16 cores | Intel X710 4 × 10 GbE SFP+ (`i40e`) | RHEL 9.8, `5.14.0-687.26.1.el9_8` RT | Single LAN, 30 × 4000 frames/s | 1.5.1 | Pass |
| 2 | Advantech ECU-579 | Intel Xeon Gold 6208U, 16 cores | Intel X710 4 × 10 GbE SFP+ (`i40e`) | RHEL 10.2, `6.12.0-211.66.1.el10_2` RT | Single LAN, 30 × 4000 frames/s | 1.5.1 | Pass |
| 3 | Dell PowerEdge XR5610 | Intel Xeon Gold 5412U, 24 cores | Intel E810-C 4 × 25 GbE (`ice`) | RHEL 10.3, `6.12.0-264.25.1.el10_3` RT | PRP (LAN A + LAN B), 30 × 4800 frames/s | 1.5.2 | Pass |

### 1 — Advantech ECU-579-SSDB, RHEL 9.8

| Item | Value |
|---|---|
| CPU | Intel Xeon Gold 6226R @ 2.90 GHz, 1 socket, 16 cores, 1 thread per core (Hyper-Threading off) |
| Memory | 128 GB |
| NICs | Process bus, PTP and station bus on one Intel X710 4 × 10 GbE SFP+ (`i40e`), one port each. On-board Intel I210 ports unused for the relay |
| OS | RHEL 9.8, kernel `5.14.0-687.26.1.el9_8.x86_64+rt` |
| Core layout | Housekeeping 0–5, isolated 6–15 (VM vCPUs 12–15) |
| Load | Single process-bus LAN, 30 SV streams at 50 Hz (120,000 frames/s) |
| Result | Pass |

### 2 — Advantech ECU-579-SSDBU, RHEL 10.2

| Item | Value |
|---|---|
| CPU | Intel Xeon Gold 6208U @ 2.90 GHz, 1 socket, 16 cores, 1 thread per core (Hyper-Threading off), 22 MiB L3 |
| Memory | 128 GB |
| NICs | Two Intel X710 4 × 10 GbE SFP+ cards (`i40e`); the process bus is on one port. On-board Intel I210 ports unused for the relay |
| OS | RHEL 10.2, kernel `6.12.0-211.66.1.el10_2.x86_64+rt` |
| Core layout | Housekeeping 0–7, isolated 8–15 (VM vCPUs 12–15) |
| Load | Single process-bus LAN, 30 SV streams at 50 Hz (120,000 frames/s) |
| Result | Pass |

### 3 — Dell PowerEdge XR5610, RHEL 10.3

| Item | Value |
|---|---|
| CPU | Intel Xeon Gold 5412U, 1 socket, 24 cores, 1 thread per core (Hyper-Threading off), 45 MiB L3 |
| Memory | 128 GB |
| NICs | PTP, process bus LAN A and LAN B: Intel E810-C 4 × 25 GbE (`ice`, PCIe slot 1), one port each. Station bus: Intel E810-XXV 4 × 25 GbE OCP (`ice`). On-board Broadcom BCM57504 unused |
| OS | RHEL 10.3, kernel `6.12.0-264.25.1.el10_3.x86_64+rt` |
| Core layout | Housekeeping 0–15, both process-bus NICs' IRQs on core 16, vhost-net on cores 18 & 19, VM vCPUs 20–23 |
| Load | PRP with two process-bus LANs, 30 SV streams at 60 Hz (144,000 frames/s per LAN). |
| Result | Pass |

## Adding a platform

Run the test described above on the new platform and add a row to the table and a detail section with these items:

| Item | Value |
|---|---|
| Platform | Vendor and model (`dmidecode -s system-manufacturer`, `dmidecode -s system-product-name`) |
| CPU | Model, sockets, cores, threads per core (`lscpu`) |
| Memory | Total (`free -g`) |
| NICs | Model and driver for process bus, PTP and station bus (`lspci`, `ethtool -i <nic>`) |
| OS | RHEL release and kernel (`cat /etc/redhat-release`, `uname -r`) |
| Core layout | Housekeeping, isolated, VM vCPU and process-bus IRQ cores (step 06) |
| Load | Process-bus topology (single LAN or PRP), number of SV streams, frames/s |
| SSC600 SW | Version |
| Result | Pass or fail, run duration and date, deviations from this guide |
