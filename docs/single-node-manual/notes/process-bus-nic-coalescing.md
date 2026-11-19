# Working note — fixed interrupt coalescing on the process-bus NIC

**Status: under test, not part of the guide.** This note exists only on the
`single-node-nic-coalescing` branch while the setting is evaluated. If it is
adopted, guide text in steps 09/12/13 replaces this note; if not, the branch is
discarded.

## The setting

```bash
ethtool -C <process-bus NIC> adaptive-rx off adaptive-tx off rx-usecs 40 tx-usecs 40
```

Rationale: the driver's default interrupt moderation is adaptive, which retunes
the interrupt rate with load — so interrupt timing shifts exactly when
process-bus traffic peaks. Fixed, non-adaptive values keep process-bus RX
latency bounded and predictable. In the PRP variant it applies to both
process-bus NICs.

Source: operating practice from an existing SSC600 deployment, where it is
applied at every boot from the host setup script. No ABB document reference is
known for this setting.

## Baseline (driver default)

On an Intel X710 (i40e) under RHEL, before any change:

```
Adaptive RX: on  TX: on
rx-usecs: 50
tx-usecs: 50
tx-frames-irq: 256   (left untouched by the command above)
```

## Where host-side coalescing applies

Only where the **host** services the NIC's interrupts. With the relay attached
through a macvtap (`direct`) interface — this guide's model — the host takes the
interrupts, so `ethtool -C` on the host applies directly. With PCI/VF
passthrough the guest owns the device and host `ethtool` does not govern it.

## Persistence and the `set -e` restart risk (unverified)

The setting lives in the running driver only; a reboot, driver reload or NIC
reset returns the adaptive default. Two candidate carriers:

- A line appended to the end of `ssc600-setup.sh`. The script runs under
  `set -e`, and some older ethtool builds exit non-zero when `-C` is given
  values already in effect ("unmodified, ignoring"), which would fail the
  service at that line. Not yet reproduced; a
  `systemctl restart ssc600-startup.service` check is part of the test below.
- An `ExecStartPost=-/usr/sbin/ethtool -C ...` line per NIC in the
  `ssc600-startup.service` drop-in, which keeps ABB's script as shipped (the
  guide's standing rule); the `-` prefix tolerates the non-zero exit.

## Test plan and status

- Applied live to the process-bus NIC on a reference single-node host; read
  back `Adaptive RX: off TX: off`, `rx-usecs 40`, `tx-usecs 40`, all other
  parameters unchanged. Relay VM running, PTP offset nominal, no kernel or
  NIC-reset messages.
- Soak run in progress with the setting applied: per-core cyclictest and
  `/proc/interrupts` deltas compared against a baseline taken before the
  change, plus the service-restart check above.
- Adoption decision follows the results.
