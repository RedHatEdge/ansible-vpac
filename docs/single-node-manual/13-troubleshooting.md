# 13 — Troubleshooting

Entries are organized by symptom. Most issues trace back to a value that must agree across several steps; confirm that the isolated cores, VM pinning, and cache assignment all name the same cores.

## PTP alternates between SLAVE and UNCALIBRATED

**Cause:** a process other than `ptp4l` is consuming inbound frames on the PTP NIC. The common case is a VM macvtap passthrough and the host `ptp4l` on the same NIC. macvtap delivers the NIC's frames to the guest, so the host `ptp4l` rarely receives a Sync/Announce message and the clock does not settle.

**Fix:** keep PTP on a dedicated NIC (step 05). The process-bus macvtap must be on a different NIC (`ens2f0`), not the PTP NIC (`ens2f1`). Verify nothing else is bound to the PTP interface:

```bash
sudo virsh domiflist ssc600-01     # the macvtap 'direct' source must NOT be the PTP NIC
ip -br link                        # PTP NIC must not be enslaved to any bridge
```

## PTP never sees the grandmaster

**Cause:** NIC hardware. Some adapters do not correctly provide PTP hardware timestamps, or the port is cabled to a segment with no grandmaster.

**Fix:** confirm hardware timestamping and the link:

```bash
sudo ethtool -T ens2f1     # PTP Hardware Clock present? hardware rx/tx timestamping?
sudo ethtool ens2f1        # Link detected: yes
```

If timestamping is software-only or the PHC is missing, move PTP to a NIC with a hardware PHC. If the link is down or on the wrong segment, correct the cabling/VLAN.

## ptp4l logs `received PDELAY_RESP without timestamp` and never locks

**Cause:** a PTP version mismatch on the peer-delay exchange. linuxptp 4.x sends PTP v2.1 by default. With peer-to-peer delay the transparent clock answers in the version the host sent, and some NICs (Intel X710/i40e among them) do not hardware-timestamp received v2.1 frames. ptp4l cannot measure the path delay, and chrony's PTP source stays unreachable (`Reach 0` in `chronyc sources`).

**Fix:** send PTP v2.0. Add `ptp_minor_version 0` to the `[ptp4l.conf]` section of `/etc/timemaster.conf` (Option B: the `[global]` section of `/etc/ptp4l.conf`), then restart:

```bash
sudo systemctl restart timemaster     # or ptp4l on the Option B path
chronyc sources                       # Option A — the PTP source selected: #*
```

## The host and relay share an IP address

**Cause:** the station-bus bridge was assigned the same IP as the SSC600 appliance. The host answers ARP for the relay's address, and the relay becomes unreachable.

**Fix:** the bridge's host address and the relay's address must be different addresses in the same subnet. Remove the conflicting address from the bridge:

```bash
ip -br addr show br-station
sudo nmcli connection modify br-station ipv4.addresses <host-addr>/24   # NOT the relay's
sudo nmcli connection up br-station
```

## Management and station bus share one NIC (4-NIC PRP layout)

**Situation:** a host with four usable ports running PRP needs two process-bus NICs and a dedicated
PTP NIC, which leaves one port for both management and the station bus. This is a supported
deviation from the step 01 layout, with three consequences.

**1. The management address moves onto the station-bus bridge.** Step 05 converts the management NIC
into a bridge port, and the SSH session over it drops. Do this from the server console (iDRAC/iLO/
local), and put the host's management address, gateway and DNS on the bridge itself:

```bash
sudo nmcli connection add type bridge con-name br-station ifname br-station \
     ipv4.method manual ipv4.addresses <mgmt-ip>/<prefix> ipv4.gateway <gw> ipv4.dns <dns>
sudo nmcli connection add type ethernet con-name br-station-port-<nic> ifname <nic> master br-station
sudo nmcli connection delete <installer-profile-of-nic>
sudo nmcli connection up br-station
```

Skip step 05's temporary `192.168.2.100/24` if the site's station-bus subnet is already
192.168.2.0/24. The host address must still differ from the relay's (see the entry above).

**2. SSH and the web console face the station bus.** Step 04 says to expose Cockpit on management
only. With one shared segment, restrict by source instead of by interface:

```bash
sudo firewall-cmd --permanent --zone=public --remove-service=ssh --remove-service=cockpit
sudo firewall-cmd --permanent --zone=public --add-rich-rule='rule family=ipv4 source address=<admin-subnet> service name=ssh accept'
sudo firewall-cmd --permanent --zone=public --add-rich-rule='rule family=ipv4 source address=<admin-subnet> service name=cockpit accept'
sudo firewall-cmd --reload
```

**3. Host management traffic shares the relay's station-bus link** (MMS, web HMI, PCM600). Keep bulk
transfers (image copies, backups, `dnf`) out of protection-critical periods. The process bus and PTP
are unaffected.

## A bridge enslaved the wrong NICs

**Cause:** a bridge was created enslaving more interfaces than intended, including management or other critical NICs. A bridge port profile created without `ifname` has no interface binding and can attach whichever NIC is available.

**Fix:** the station-bus bridge must enslave only the station-bus port. Check for and detach any others:

```bash
bridge link show                                                 # look for "master br-station"
nmcli -g connection.interface-name connection show br-station-port-<nic>   # must print the station-bus NIC
sudo ip link set <wrong-nic> nomaster      # remove a NIC mistakenly enslaved
```

If the port profile prints nothing for `connection.interface-name`, delete it and add it again with `ifname` (step 05).

## Hugepages disappear after a reboot

**Cause:** 1 GiB hugepages were reserved at runtime (`sysctl vm.nr_hugepages=...`) instead of on the kernel command line. Runtime reservation of 1 GiB pages does not survive reboot and often cannot satisfy the request once memory is fragmented, so the VM fails to start after a power event.

**Fix:** reserve them on the kernel command line through the `vpac-rt-host` tuned profile (step 06), so they exist from boot:

```bash
cat /proc/cmdline | tr ' ' '\n' | grep hugepages   # default_hugepagesz=1G hugepagesz=1G hugepages=N
grep Huge /proc/meminfo
```

If the count is wrong, edit `hugepages=` on the `cmdline_vpac` line in the profile's `tuned.conf` (`/etc/tuned/profiles/vpac-rt-host/` on RHEL 10, `/etc/tuned/vpac-rt-host/` on RHEL 9), re-apply with `sudo tuned-adm profile vpac-rt-host`, and reboot.

## The VM will not start — `virsh start` errors

Review the error. Common causes:

- **`unable to map backing store ... hugepages`** — insufficient free 1 GiB hugepages. Check `grep Huge /proc/meminfo`; the reservation may be smaller than the VM requests, or another VM took them.
- **`cpuset ... not a valid CPU`** — a `<vcpupin>` names a core that does not exist or is offline. Match the pins to `lscpu -e`.
- **`Network not found: net-station`** — the libvirt network is not defined/started (step 05/06).
- **`unable to access ... ssc600-01.img`** — wrong path or ownership, or, when SELinux is enabled, the SELinux label. Confirm ownership (`qemu:qemu`); if SELinux is enabled, run `sudo restorecon -v` on the image.

## cyclictest Max latency is too high

Check each of the following jitter sources:

1. **Hyper-threading still enabled** — a sibling thread shares the core. Disable HT in BIOS (step 01).
2. **C-states / Turbo enabled** — re-clocking and deep idle add latency. Disable in BIOS (step 01).
3. **Governor not `performance`** — `cpupower frequency-info`; re-set it (step 08) (if CPU throtteling via the OS is not completely disabled on BIOS level).
4. **Isolation mismatch** — the measured cores are not the isolated/pinned cores. Make `isolcpus`, `<vcpupin>`, `RT_CORES`, and the cyclictest `-a` range name the same cores.
5. **RT throttle still on** — `sysctl kernel.sched_rt_runtime_us` should be `-1`.
6. **`irqbalance` running** — it can move IRQs onto isolated cores; ensure it is inactive and `irqaffinity` is set (step 08).
7. **A NIC IRQ landed on an isolated core** — see the dedicated entry below. This is the usual cause of a run that is clean for a long time and then spikes once traffic is heavy.
8. **vhost-net threads unpinned** — under heavy GOOSE/SV they steal cycles; confirm they are pinned (step 11).

## cyclictest is clean for hours, then spikes to milliseconds

**Cause:** a process-bus NIC's RX interrupt is being serviced on an **isolated** core, so heavy GOOSE/Sampled-Value multicast injects jitter into the relay's cores. `isolate_managed_irq=Y` only keeps managed IRQs off the isolated cores **at device probe time**; a later queue/ring change — `ethtool -L`/`-G`, an interface down/up, or tuned's `netdev_queue_count` — recreates the queues and re-spreads the IRQs across all CPUs, including isolated ones. `irqbalance` cannot move a managed IRQ back, so disabling it is not enough on its own.

**Diagnose:**

```bash
cat /sys/devices/system/cpu/isolated        # the isolated set, e.g. 10-15
for nic in ens2f0 ens2f1; do
  for irq in /sys/class/net/$nic/device/msi_irqs/*; do
    i=$(basename "$irq"); echo "$nic irq$i -> $(cat /proc/irq/$i/effective_affinity_list)"
  done
done
# Any affinity inside the isolated set is the fault.
```

**Fix:** re-apply the placement with `sudo systemctl restart ssc600-startup.service` (step 09). The service places the IRQs only when it runs, so run it again after every `ethtool -L`/`-G` or link reset on a process-bus NIC.

## NIC channel or queue changes have no effect — `ethtool -L` fails, tuned's `netdev_queue_count` is ignored

**Cause:** the `irdma` RDMA driver is bound to the port. Intel `ice`/`i40e` ports expose an RDMA
auxiliary device and RHEL autoloads `irdma` onto it; while bound, the port refuses channel changes
and logs `Cannot change channels when RDMA is active` in `dmesg` — nothing else reports it, so tuned
appears to have applied a queue count that never took.

**Diagnose:**

```bash
lsmod | grep -w irdma                       # bound if present
ls /sys/class/infiniband/                   # one device per affected port
sudo dmesg | grep -i 'RDMA is active'
ethtool -l <nic>                            # "Combined" current vs what was configured
```

**Fix:** blacklist the driver (step 08, "Keep the RDMA driver off the NICs") and reboot. Then confirm
`ethtool -l` reports the intended queue count.

## SV latency spikes on all streams at once under high SV load — host drop counters clean

**Cause:** in macvtap bridge mode multicast is passed from the NIC IRQ thread to a SCHED_OTHER
kworker on the IRQ core (`macvlan_process_broadcast`) before it reaches vhost-net. Under high SV
rates the FIFO IRQ threads starve it (RT throttling is off on this host); every stream is delayed
together, and beyond the 1000-entry queue frames are dropped (`rx_dropped` on the lower NIC). The
relay sets its process-bus port(s) promiscuous, which forces every multicast frame onto this path.

**Diagnose:** measure the wait between queueing and execution (`dnf -y install bpftrace`):

​```bash
#macvlan is a module: kaddr() cannot resolve it, take the address from kallsyms (as root)
ADDR=$(sudo awk '$3=="macvlan_process_broadcast" {print "0x"$1; exit}' /proc/kallsyms)
sudo bpftrace -e '
tracepoint:workqueue:workqueue_queue_work /args->function == '"$ADDR"'/
{ @q[args->work] = nsecs; @queued = count(); }
tracepoint:workqueue:workqueue_execute_start /args->function == '"$ADDR"' && @q[args->work]/
{ @wait_us = hist((nsecs - (uint64)@q[args->work]) / (uint64)1000); delete(@q[args->work]); }'
​```

Waits in the milliseconds at the relay's spike times confirm it. `@queued` staying at 0 under SV
load means multicast is already delivered inline (lower NIC not promiscuous); this entry does not apply.

**Fix:** the step 10 udev rule `90-macvtap-bclim.rules` (`bclim -1`, inline delivery), then restart
the VM. 


## PTP port goes FAULTY after maintenance and does not recover

**Cause:** a driver reload, firmware update, or reconfiguration of the PTP NIC re-initialises its
hardware clock. `ptp4l` can remain in `FAULTY` or `LISTENING` afterwards, and the system clock then
free-runs on chrony's last estimate. Service-level checks stay green throughout, because
`timemaster` and `chronyd` are still running; only the port state shows the loss.

**Diagnose:**

```bash
sudo pmc -u -b 0 -s /var/run/timemaster/ptp4l.0.socket 'GET PORT_DATA_SET' | grep portState   # must be SLAVE (Option B: omit -s)
chronyc tracking                                                  # Reference ID should be the PTP source
cat /var/lib/libvirt/images/ptp/ptp_status                        # what the relay is being told (PTP_STATUS_FOLDER, step 09)
```

**Fix:** restart the PTP stack and re-verify lock (step 07, "Verify lock"):

```bash
sudo systemctl restart timemaster      # or ptp4l + phc2sys on the Option B path
```

Add the `portState` check to the routine after **any** maintenance that touches the PTP NIC or its
driver, including kernel and firmware updates.

## `ssc600-startup.service` failed / no cache partition / process-bus IRQs not placed

ABB's setup script stops at the first error from the cache partition onwards, so one cause leaves both the cache partition and the process-bus IRQ placement undone.

**Causes, in order of likelihood:**
1. **L3 cache allocation is off in the kernel.** `/sys/fs/resctrl/info/` has no `L3` directory, even though the CPU flags include `cat_l3`, and `sudo pqos -d` lists only memory bandwidth allocation. The kernel turns L3 cache allocation off by default on Skylake-SP and Cascade Lake Xeons (family 6, model 85); `rdt=l3cat` is missing from the kernel command line (step 06 profile, step 08 check).
2. **A cache mask does not fit the CPU.** `RT_CACHE` or `NON_RT_CACHE` sets a bit outside `/sys/fs/resctrl/info/L3/cbm_mask`.
3. **`/sys/fs/resctrl` is not mounted**, or the drop-in's `Requires=sys-fs-resctrl.mount` is missing (step 09).

**Diagnose:**

```bash
systemctl status ssc600-startup.service --no-pager
journalctl -u ssc600-startup.service -b --no-pager | tail -40   # the last command run is the one that failed
mount | grep resctrl                        # must be mounted (step 08)
ls /sys/fs/resctrl/info/                    # must include L3
cat /sys/fs/resctrl/info/L3/cbm_mask        # both cache masks must fit inside this
grep -o -w cat_l3 /proc/cpuinfo | head -1   # the CPU supports L3 cache allocation
systemctl cat ssc600-startup.service        # the drop-in values in effect
```

**Fix:** correct the cause, then `sudo systemctl restart ssc600-startup.service` (no reboot needed, except for a kernel command-line change). A CPU without `cat_l3` cannot run ABB's cache partition.

## Periodic SV packet-drop alarms on ALL merging units at once — host counters clean

**Symptom:** the relay raises its SV-supervision WARNING/ALARM on **every subscribed stream in the same instant**, roughly periodically (often near-hourly), each episode a few seconds, then clear — while every host counter says nothing was lost: no macvtap drops, no NIC discards, no softnet squeeze.

**Cause:** a scheduled job is probing the host's hardware. A firmware-metadata refresh (`fwupd-refresh.timer` → `fwupd.service`) reads device EEPROMs — the process-bus NIC's among them — and tools like `sos report`, `lshw` or `dmidecode` do the same on demand. The probe stalls the host's packet **delivery** for a few milliseconds without dropping anything; every stream shares that delivery path, so every merging unit alarms together. The frames arrive late, not never — which is why the counters stay clean and why the alarms latch red while the dashboard shows nothing active.

**Diagnose:** correlate the relay's event log against the journal:

```bash
journalctl -u fwupd -u fwupd-refresh -u dnf-makecache --since -48h -o short-iso
# line the start timestamps up against the relay's SVRECEIVE event times
# (mind any clock offset between relay and host)
```

A start within seconds of each episode, repeatedly, is the trigger.

**Fix:** the step 04 timer disable (both timers, disable not mask) — and the standing rule that hardware-probing tools run only in maintenance windows, never while the relay is in service. If episodes persist with the timers confirmed disabled and the journal quiet at episode times, the gap is arriving from upstream — look at the SV source and the switch path, not the host.

## Random spikes / stray multicast on a host installed "Server with GUI"

**Cause:** the guide specifies a minimal/server install (step 02), but hosts installed with the **Server with GUI** environment carry a set of services that inject traffic and scheduling noise a protection host should not have. Observed on a field install: `avahi-daemon` holding the mDNS multicast group **on the relay's process-bus macvtap devices**, live IPv6 link-local stacks on the process-bus parent NICs (host-originated NDP/MLD multicast on the Sampled-Values LANs), `cups`/`cups-browsed`, `ModemManager`, `wpa_supplicant`, and a full GNOME console session — plus `tuned-ppd` reverting the tuned profile (its own entry above). The `dnf-makecache`/`fwupd-refresh` timers are **not** GUI-specific — they ship active on minimal installs too, which is why disabling them is a required step (step 04), not part of this entry's fix.

**Fix (in order; the structural fix is reinstalling minimal/server):**

```bash
# Stop the network-active desktop services:
sudo systemctl disable --now avahi-daemon.socket avahi-daemon.service \
  cups.socket cups.path cups.service cups-browsed ModemManager wpa_supplicant

# The periodic download timers are the required step 04 — verify it was done:
systemctl is-enabled dnf-makecache.timer fwupd-refresh.timer   # disabled / disabled

# Host IPv6 OFF on the process-bus parent NICs (no NDP/MLD on the SV LANs).
# The guide's step 05 already sets this; GUI installs may have it enabled:
sudo nmcli connection modify eth-process-<nic> ipv6.method disabled

# Boot to multi-user (GUI only on demand):
sudo systemctl set-default multi-user.target
```

Then correlate: if latency/loss events line up with `journalctl -u dnf-makecache -u fwupd-refresh` timestamps, the timer jobs were the trigger.

## Intel NIC (ice driver) misbehaves — no PHC, flaky timestamps, DDP errors in dmesg

**Cause:** E810-class NICs load a DDP (Dynamic Device Personalization) package at probe; an outdated DDP package or firmware can produce missing/erratic PTP hardware clocks, timestamping failures, or `ice: DDP` load errors in `dmesg`.

**Fix, in order of preference:**

1. **Update the DDP package** consumed by the in-box driver: place the newer package under `/lib/firmware/intel/ice/ddp/` and point the `ice.pkg` symlink at it (keep the old file to roll back), then reload the driver or reboot. This stays within the supported RHEL driver.
2. **Update the NIC firmware** via the vendor's tooling.
3. **Open a Red Hat support case** — in-box `ice` fixes land via z-stream updates; on a protection host, a supported driver beats a newer one.
4. **Out-of-tree `ice` driver from Intel — last resort only.** It must be rebuilt for every kernel update *including `kernel-rt` z-streams*, must be signed and MOK-enrolled on a Secure Boot host, and places the host outside the supported Red Hat driver set. If a site accepts that trade, document it as a deviation.

## Relay lost its license / config after a disk swap

**Cause:** the disk image was restored to the pristine factory copy. License activation and all in-VM configuration are stored on the disk.

**Fix:** restore the post-licensing backup from step 11, not the factory image. If only the factory image is available, re-activate via PCM600 and re-import the configuration.

---

If a symptom is not listed here, check `journalctl -xe`, `sudo virsh dumpxml ssc600-01` (compare the live domain to the intended XML), and `dmesg` for RCU stalls or hung tasks on the isolated cores. The general project [TROUBLESHOOTING.md](../TROUBLESHOOTING.md) and [OPERATIONS.md](../OPERATIONS.md) cover the broader stack.


## L3 Cache Partitioning with Intel Cache Allocation Technology (CAT)

### Prerequisites

- CPU must support Intel CAT (check with `sudo pqos -d` or `cpuid`)
- `intel-cmt-cat` package installed
- Root access

### Step 1: Determine available cache ways

```bash
sudo pqos -s
```

Look at the default COS0 mask. This is the bitmask of all available LLC ways. For example, `0x7ff` means 11 ways (bits 0-10).

### Step 2: Determine per-way cache size

```bash
cat /sys/devices/system/cpu/cpu0/cache/index3/ways_of_associativity
cat /sys/devices/system/cpu/cpu0/cache/index3/size
```

Divide total L3 size by the number of ways to get the size per way. For example, 22 MiB / 11 ways = 2 MiB per way.

### Step 3: Calculate required bitmasks

Partition the available ways into non-overlapping contiguous bitmasks. Each bit corresponds to one cache way. The number of bits set determines the cache size allocated (bits set x per-way size).

Example for an 11-way (0x7ff) cache at 2 MiB/way, targeting a 6 MiB isolated partition (as required by ABB SSC600SW):

| Partition | Ways needed | Bits | Mask |
|-----------|-------------|------|------|
| General (16 MiB) | 8 | 0-7 | `0x0ff` |
| Isolated (6 MiB) | 3 | 8-10 | `0x700` |

To compute a mask: for ways M through N, the mask is `((1 << (N - M + 1)) - 1) << M`.

**Constraints:**

- Masks must not exceed the available ways (must be a subset of the default COS0 mask)
- Masks should be non-overlapping for true isolation
- Masks must have contiguous bits set (hardware requirement on most platforms)

### Step 4: Apply configuration

```bash
sudo pqos -R                                   # reset to defaults
sudo pqos -e "llc:0=<mask0>;llc:1=<mask1>"     # set COS bitmasks
sudo pqos -a "llc:1=<core_list>"               # assign cores to COS
```

All cores default to COS0 after reset. Only reassign cores that belong to non-default partitions.

### Step 5: Verify

```bash
sudo pqos -s
```

Confirm each COS shows the expected mask and core assignments.

### Samples

For an Intel Xeon Gold 6226R CPU @ 2.90GHz (1 socket, 16 cores) with a 22 MiB,
11-way L3 (2 MiB per way), vCPUs of SSC600SW on cores 12-15 and a 6 MiB RT
partition (3 ways) for cores 13-15:

```bash
sudo pqos -e "llc:0=0x0ff;llc:1=0x700"    # general: ways 0-7 (16 MiB) | RT: ways 8-10 (6 MiB)
sudo pqos -a "llc:1=13,14,15"
```

(`0x600` would be only 2 ways = 4 MiB on this part — below the 6 MiB the relay
requires. Non-overlap matters: the general mask must not include the RT ways.)


For an Intel Xeon Gold 5412U (1 socket, 24 cores) with a 45 MiB, 12-way L3
(3.75 MiB per way), vCPUs of SSC600SW on cores 20-23 and a 7.5 MiB RT
partition (2 ways) for cores 21-23:

```bash
sudo pqos -e "llc:0=0x3ff;llc:1=0xc00"    # general: ways 0-9 (37.5 MiB) | RT: ways 10-11 (7.5 MiB)
sudo pqos -a "llc:1=21,22,23"
```

(`0x800` would be one way = 3.75 MiB — below the 6 MiB floor. Matching step 09
drop-in: `RT_CORES=21-23`, `RT_CACHE=0xc00`, `NON_RT_CACHE=0x3ff`.)
