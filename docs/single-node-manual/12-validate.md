# 12 — Validate

A relay that boots does not necessarily run deterministically. These checks confirm the real-time guarantees hold. Run them after the VM is running and the host has settled.

These are the single-node subset of the checks the `validate` role performs on the three-node cluster, excluding the Ceph, Pacemaker, and STONITH checks, which do not apply.

## Real-time kernel and isolation

```bash
uname -r                                   # ...rt... kernel
cat /sys/devices/system/cpu/isolated       # the isolated set, e.g. 10-15
tuned-adm active                           # vpac-rt-host
cat /proc/cmdline | tr ' ' '\n' | grep -E 'isolcpus|nohz_full|rcu_nocbs|hugepages'
cat /sys/kernel/debug/sched/rt_runtime_us 2>/dev/null || sysctl kernel.sched_rt_runtime_us  # -1
sysctl kernel.nmi_watchdog                 # 0
grep -H . /sys/module/kvm_intel/parameters/{nested,enable_apicv,ple_gap,ple_window}   # Y, N, 0, 0 (step 08)
cat /sys/module/vhost_net/parameters/experimental_zcopytx                            # 1 (step 08)
```

All six isolated cores (`10-15` in the example) should be absent from the general scheduler.

The **RT cache class** should contain `RT_CORES` — the relay's *protection* cores only. In the
step-09 example that is **`13-15`** (three cores): SSC600 vCPU 0, on host core 12, runs the relay's
OS/WebHMI and is deliberately excluded so its activity cannot evict the protection cores' cache
lines. Confirm with `sudo pqos -s`; the RT class must not list core 12.

Check the partition is large enough **for this CPU**, not by copying a mask. A cache bitmask is a
fraction of the L3, not a quantity of it, so the same mask is a different number of MiB on every
part:

```bash
lscpu | grep -i '^L3'                     # total L3
cat /sys/fs/resctrl/info/L3/cbm_mask      # bit count = number of ways
sudo pqos -s                              # current masks and core assignment
```

MiB per way = L3 total ÷ ways. Multiply by the set bits in the RT mask; the relay's vendor
requirement is **at least 6 MiB**. On a 22 MiB / 11-way part a way is 2 MiB, so 3 ways gives
exactly 6 MiB; on a 45 MiB / 12-way part a way is 3.75 MiB and 2 ways already clears it. A mask
carried over from another machine can silently land below the floor.

## Latency

`cyclictest` measures scheduling latency on the isolated cores. Run it on the isolated cores while the VM is running, so the measurement reflects operating conditions:

```bash
# One measuring thread per isolated core (adjust the range to yours), 5-minute run.
# -t with no number starts one thread per core in the -a range, each pinned to its core.
sudo cyclictest -m -p 95 -t -a 10-15 -i 200 -D 5m
```

At priority 95 the measuring thread on each vCPU core preempts the relay's vCPU (priority 50) once per interval. Run the measurement while commissioning, before the relay is in service.

cyclictest prints one `T:` line per core, in the order of the `-a` range. Read the **Max** on every line. For a protection host the target is below approximately **100 µs** worst-case (the architecture pattern's real-time guarantee). A Max in the low tens of microseconds is acceptable; a Max in the hundreds indicates contention on the cores. Review isolation (step 08), the governor, C-states (BIOS, step 01), and confirm hyper-threading is disabled.

> Run cyclictest **with the relay running and process-bus traffic flowing**, for long enough to catch intermittent spikes — an idle, short run hides the most important failure mode (a periodic event landing on an isolated core). A clean run for minutes that then spikes to milliseconds points at the device-IRQ and helper-thread checks below, not at the kernel tuning above.

## Device IRQs and helper threads

These are the runtime sources that pass every static check above and still produce occasional millisecond spikes once real traffic flows.

```bash
# 1. irqbalance must be inactive (it re-spreads IRQs onto isolated cores):
systemctl is-active irqbalance        # inactive

# 1b. The periodic maintenance timers must be disabled (step 04):
systemctl is-enabled dnf-makecache.timer fwupd-refresh.timer   # disabled / disabled

# 2. The process-bus NIC IRQs must be on the process-bus IRQ core(s) — ABB's
#    setup service places them at boot (step 09, CPUMASK); a queue/ring change
#    can re-spread them. "set" must be a CPUMASK core on every line, never an
#    emulator or vCPU core:
for irq in $(grep -E 'ens2f0|ens2f1' /proc/interrupts | cut -d: -f1); do   # your NICS
  echo "irq$irq -> set $(cat /proc/irq/$irq/smp_affinity_list), effective $(cat /proc/irq/$irq/effective_affinity_list)"
done
systemctl is-active ssc600-startup.service   # active

# 2b. Process-bus NIC coalescing must be fixed, not adaptive — read the WIRE,
#     not the stored config (a VM start resets it; the step 10 hook re-applies):
for nic in ens2f0 ens2f1; do   # your process-bus NICs
  echo "== $nic"; ethtool -c $nic | grep -E 'Adaptive|^(rx|tx)-usecs:'
done
# every process-bus NIC: Adaptive RX: off  TX: off, rx-usecs: 40, tx-usecs: 40.
# Adaptive back on means the hook did not run or its PB_COALESCE is empty while
# no other carrier is set up: check the virtqemud journal for the hook's trace.

# 3. The process-bus vhost-net thread must run SCHED_FIFO 6 (step 10 hook),
#    on the emulator cores — never on a vCPU core. Station bus: default
#    scheduling is expected (deliberate, step 10):
qpid=$(pgrep -f 'guest=ssc600-01,')
ps -eLo tid,psr,cls,rtprio,pcpu,comm | awk -v c="vhost-$qpid" 'NR==1 || $6==c'
# expect: process-bus thread FF 6 (the busy one under SV traffic); station TS.
# The kernel's RCU threads must stay BELOW the vhost priority:
ps -eLo cls,rtprio,comm | grep -E 'rcu[bc]' | sort -u    # FF, rtprio < 6 (profile-dependent — check, don't assume)

# 4. The RDMA driver must not be bound — while it is, NIC channel changes are
#    silently refused (step 08):
lsmod | grep -w irdma                 # no output
```

In check 2, `set` is the placement the service wrote and `effective` is the core the interrupt is delivered to. `effective` can lag: a queue that has taken no interrupt since the service ran can still show its old core. Where the interrupts land is in `/proc/interrupts`. Run `grep -E 'CPU|ens2f0' /proc/interrupts` twice, a few seconds apart; the counts should grow only in the CPUMASK core's column.

Cross-check the IRQ affinities against the step 06 layout: a process-bus IRQ off its `CPUMASK` core, or any device IRQ on an emulator or vCPU core, injects jitter into the relay. Re-apply the placement with `sudo systemctl restart ssc600-startup.service` (step 09).

## Memory

```bash
grep Huge /proc/meminfo
# HugePages_Total should equal the reservation (e.g. 8 of 1 GiB);
# HugePages_Free should have dropped by the VM's share while it runs.

# No swap activity for the locked guest:
vmstat 1 3        # si and so columns should stay 0
```

## Time synchronization

```bash
# PTP offset from the grandmaster on the dedicated NIC:
sudo pmc -u -b 0 -s /var/run/timemaster/ptp4l.0.socket 'GET CURRENT_DATA_SET' | grep offsetFromMaster
# (Option B, ptp4l service: omit -s and its path.)
# Should be below one microsecond and stable.

# Disciplined system clock (timemaster/chrony path):
chronyc tracking        # Leap status: Normal, small Last offset
```

The PTP port should be in `SLAVE` state and should not alternate to `UNCALIBRATED`. Alternation generally indicates another process is using the PTP NIC (step 13).

Confirm the relay can see host PTP health through the share:

```bash
cat /var/lib/libvirt/images/ptp/ptp_status   # <PTP_STATUS_FOLDER>/ptp_status (step 09), refreshed every second
```

## The VM itself

```bash
sudo virsh dominfo ssc600-01               # running, autostart enabled
sudo virsh vcpuinfo ssc600-01              # each vCPU pinned to its assigned core as in the XML

# Confirm the RT XML invariants rendered into the live domain:
sudo virsh dumpxml ssc600-01 | grep -E 'hugepages|locked|nosharepages|vcpusched|pmu|memballoon|watchdog'
# Expect: 1 GiB hugepages, <locked/>, <nosharepages/>, vcpusched fifo priority 50,
#         pmu state='off', memballoon model='none', watchdog action='none'.
```

## The network paths

```bash
# Station bus — host can reach the relay's HMI address:
ping -c3 <relay-station-bus-ip>

# Process bus — confirm the macvtap is attached and the NIC carries no host IP:
sudo virsh domiflist ssc600-01             # one interface of type 'direct' (macvtap)
ip -br addr show ens2f0                     # process-bus NIC: UP, still NO host IP

# Macvtap - confirm macvtap is tuned for multicast traffic
for mt in $(ls /sys/class/net | grep ^macvtap); do echo "$mt $(ip -d link show $mt | grep -oE 'bclim [-0-9]+' || echo 'bclim 1 (default)')"; done   # every PB macvtap: bclim -1

```

In the PRP variant (steps 01/05/10): `domiflist` shows **two** `direct` interfaces on two different physical NICs, and both process-bus NICs must show UP with no host IP.

Confirm the host network stack is keeping up under load. `time_squeeze` counts softirq runs that hit
their budget with frames still queued; on the process-bus IRQ cores it should be 0 and stay 0. If it
climbs there, the receive budget is the limit and that is the knob to look at — if it does not, no
budget setting will change anything:

```bash
# columns are hex: processed, dropped, time_squeeze — one row per CPU
awk '{printf "cpu%-3d processed %-12d dropped %-6d time_squeeze %d\n", NR-1,
      strtonum("0x"$1), strtonum("0x"$2), strtonum("0x"$3)}' /proc/net/softnet_stat
```

And read the macvtap drop counter as a **delta**, not a total — the boot-window discard makes the
absolute number meaningless (step 10, "If the process-bus interfaces show RX errors or drops").

Confirmation of the GOOSE/SV path is performed from the protection side (PCM600 or the relay's diagnostics showing receipt of subscribed GOOSE and Sampled Values) rather than from RHEL; the frames do not surface to the host by design.

## Platform health seen from the relay

On an HIL bench, the relay itself is the last word on platform health: the acceptance signal is its **SV-supervision alarm points staying inactive** — on the SSC600, the "SV Packet Drop occurred" ALARM/Warning pair in the general alarm list, plus the per-bay SV packet-loss alarms. Two reading rules: these points **latch** (a red indicator holds until reset — judge by the event log, not the LED), and protection START/OPERATE events during HIL runs are the test model's simulated faults — expected, not platform trouble.

## Completion criteria

The deployment is complete when:

- `uname -r` is the RT kernel and the cores are isolated
- `cyclictest` Max is under ~100 µs **sustained while the VM runs and traffic flows** (not just an idle snapshot)
- `irqbalance` is inactive, the periodic maintenance timers are disabled (step 04), and no process-bus NIC IRQ is on an isolated core
- the process-bus vhost-net thread runs SCHED_FIFO 6 off the vCPU cores, and the process-bus NIC reads fixed coalescing **off the wire** (step 10 hook, both)
- hugepages are reserved and the guest's are locked, no swap
- PTP is `SLAVE`, sub-microsecond, not alternating
- the VM is running, autostarting, pinned, with every RT XML invariant live
- host↔relay station bus works and the process-bus NIC has no host IP

If any of these conditions is not met, [13 — Troubleshooting](13-troubleshooting.md) maps the symptom to the cause.
