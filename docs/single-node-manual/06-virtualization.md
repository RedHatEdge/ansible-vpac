# 06 — Virtualization

This step starts libvirt/KVM, applies the real-time tuned profile, and reserves memory (hugepages) and CPUs (isolation) for the relay. It sets the values; step 08 reboots into them and adds the remaining kernel-level tuning.

## Enable libvirt

RHEL 9 and 10 run libvirt as modular, socket-activated daemons: `virtqemud` for virtual machines and `virtnetworkd` for networks. This guide uses only those two. Do not enable the monolithic `libvirtd` service: it is deprecated, and it conflicts with the modular daemons (starting one stops the other).

Check whether the host runs the monolithic daemon:

```bash
systemctl is-active libvirtd.service       # inactive on a modular host
```

If it prints `active`, stop and disable `libvirtd` and its sockets first:

```bash
sudo systemctl stop libvirtd.socket libvirtd-ro.socket libvirtd-admin.socket libvirtd.service   # sockets and service together
sudo systemctl disable libvirtd.service libvirtd.socket libvirtd-ro.socket libvirtd-admin.socket
sudo systemctl reset-failed libvirtd.service      # clears "failed" if the stop needed a forced shutdown
```

Enable and start the modular daemons. Enabling each service also enables its sockets, and the enabled `virtqemud.service` starts at boot so that autostart guests start with the host:

```bash
sudo systemctl enable --now virtqemud.service virtnetworkd.service
systemctl is-active virtqemud.socket virtnetworkd.socket    # active, active
systemctl is-active libvirtd.service                        # inactive
sudo virsh version
```

The daemons exit after two minutes without clients and restart on demand through their sockets, so check the sockets rather than the services.

### Define a libvirt network for station-bus

Define a **libvirt network** on the bridge. The VM XML references the network by name (`net-station`), which decouples it from the bridge device name. Create the network definition with an editor:

```bash
vi /tmp/net-station.xml
```

Enter this content and save:

```xml
<network>
  <name>net-station</name>
  <forward mode='bridge'/>
  <bridge name='br-station'/>
</network>
```

Define, start, and autostart the network:

```bash
sudo virsh net-define /tmp/net-station.xml
sudo virsh net-start net-station
sudo virsh net-autostart net-station
sudo virsh net-list --all
```


### Remove the libvirt default network

libvirt defines a `default` NAT network (`virbr0`, 192.168.122.0/24) and starts it with the libvirt network service. While a NAT network runs, libvirt enables IPv4 forwarding on the host. A protection host does not route or NAT for its guests, so remove the network:

```bash
sudo virsh net-destroy default
sudo virsh net-autostart default --disable
sudo virsh net-undefine default
sudo virsh net-list --all          # net-station only
```

Forwarding that libvirt enabled can remain on until the next reboot. Step 08 verifies that it is off.

## Apply the real-time host tuned profile

`realtime-virtual-host` is the tuned profile for running RT guests on a KVM host. It configures CPU isolation, disables a range of background jitter sources, and prepares the host for `kernel-rt`. This guide applies it through a custom profile, `vpac-rt-host`, which includes `realtime-virtual-host` and adds the 1 GiB hugepage reservation. tuned then manages every kernel boot argument the relay depends on in one place.

It is parameterized by a variables file declaring which CPUs to isolate. Isolate the cores the VM will be pinned to plus the emulator cores, and leave the low-numbered cores for the host (housekeeping, interrupts, the OS).

## Plan your core layout

**Every value in the rest of this guide is derived from your CPU's core count.** The examples
below use a 16-core part; a 24-core part produces different numbers everywhere. Work through this
section once, write your numbers in the table at the end, and use *those* — do not copy the
example indices.

### 1. Read your topology

```bash
lscpu | grep -E '^CPU\(s\)|^Core|^Thread|^Socket|^Model name|^L3'
lscpu -e            # per-CPU listing: core, socket, online state
```

Three things to confirm before going further:

| Field | Required | Why |
|---|---|---|
| `Thread(s) per core` | **1** | Hyper-threading must be off (step 01). If this reads 2, stop and disable it in BIOS — a sibling thread shares the physical core with a pinned vCPU and the isolation is not real. |
| `Socket(s)` | 1 preferred | On a two-socket host every isolated core must be on the *same* socket as the guest's memory (step 10 `<numatune>`), or you pay a cross-socket penalty on every access. |
| `CPU(s)` | your total | Call this **N**. With HT off, CPU numbers 0…N−1 are physical cores. |

### 2. Count what the workload needs

The SSC600SW reference profile requires **six cores**:

| Role | Cores | Purpose |
|---|---|---|
| Relay vCPUs | 4 | The guest's virtual CPUs. vCPU 0 runs the relay's OS and WebHMI; vCPUs 1–3 run protection. |
| Emulator / vhost-net thread | 1 per Process-bus NIC | QEMU's own threads and guest I/O. Must not share with a vCPU. |
| Process-bus IRQs | 1  | Services the process-bus NIC interrupts. These sit on **isolated** cores, not in the housekeeping block — see below. |

Everything else is **housekeeping**: the host OS, all other device interrupts, your SSH session,
monitoring, and the storage stack. Leave it a real share — **at least 4 cores, and more on a
larger part.** A host starved of housekeeping cores produces latency spikes that look like
isolation failures.

> Deployments running many parallel Sampled-Values streams may additionally give each
> process-bus vhost-net thread **its own isolated core** — budget one extra isolated core per
> process-bus NIC if you plan for that. Step 10's scaling section describes when and how.

### 3. Allocate from the top down

Take the isolated block from the **high-numbered end** and leave the low numbers to the host.
Within that block, assign in this order:

```
   0 … (N-7)     HOUSEKEEPING        host OS, storage, your shell, and ALL device
                                     interrupts including the process-bus NICs
   ---- isolated block (six cores) below this line ----
   N-6, N-5      emulator + iothread
   N-4 … N-1     relay vCPUs 0-3
```

A larger part can widen the isolated block by one core between the housekeeping range and the
emulator pair; leave that core out of every pin so it stays empty as headroom.

Pick the process-bus IRQ core(s) from the **top of the housekeeping range** — the highest-numbered
cores that are still outside the isolated block. They are furthest from core 0, which carries the
boot CPU's timer and a share of the host's other work.

Worked on two different parts, to show the indices are *not* portable:

| | 16-core part | 24-core part |
|---|---|---|
| Total cores (N) | 16 | 24 |
| Housekeeping | **0–7** | **0–15** |
| Isolated block | **8–15** | **16–23** |
| &nbsp;&nbsp;emulator + iothread | 11, or 10–11 for PRP | 19, or 18–19 for PRP |
| &nbsp;&nbsp;relay vCPUs 0–3 | 12, 13, 14, 15 | 20, 21, 22, 23 |
| &nbsp;&nbsp;RT cache class (`RT_CORES`) | **13–15** | **21–23** |
| Process-bus IRQ core(s) | 9, also just 9 for PRP | 16, also just 16 for PRP |

> **`RT_CORES` is the vCPUs *minus vCPU 0*.** The relay's first vCPU runs its OS and WebHMI; giving
> it the protected cache partition lets that activity evict the protection cores' cache lines. On
> the 16-core part the vCPUs are 12–15 and `RT_CORES` is 13–15.

> **NIC IRQs require a core of their own.** The relay vendor's engineering manual states that
> *"the interrupts and interrupt handlers must be isolated to their own CPU core"*. The part that is
> not open to interpretation is **dedicated** — the process-bus interrupts must not share a CPU with
> other work, and must never sit on an emulator or vCPU core.
>
> **Whether that core sits inside the `isolcpus` block is a site decision, and the default here is
> on an isolated core.** This depends on traffic profile, the default is cautious until further testing.

> **With two process-bus NICs (PRP), reserve two cores for vhost-net threads.** Both LANs carry Sampled Values at the
> same time, which makes them contend under exactly the load that matters.

### 4. Derive the values that follow from it

Four later steps need this layout expressed in different forms. Compute them now:

```bash
# Set these to YOUR numbers from the table above, then the rest is derived.
ISOLATED="8-15"           # step 06 (this step) + step 08
VCPUS="12 13 14 15"       # step 10 <vcpupin>
EMULATOR="11"             # step 10 <emulatorpin>
RT_CORES="13-15"          # step 09 cache class (vCPUs minus vCPU 0)
IRQ_CORE=9                # step 09 process-bus IRQ core — ISOLATED
HK_LAST=7                 # highest housekeeping core (housekeeping = 0-HK_LAST)

# CPUMASK and NON_RT_CORES for step 09 are HEX BITMASKS, not core numbers:
printf 'CPUMASK=%x\n' $((1 << IRQ_CORE))          # core 9  -> 200
                                                  # core 16 -> 10000
printf 'NON_RT_CORES=%x\n' $(( (1 << (HK_LAST + 1)) - 1 ))   # 0-7 -> ff

# L3 cache ways, for the step 09 pqos masks:
lscpu | grep -i '^L3'                             # total L3, e.g. 22 MiB
cat /sys/fs/resctrl/info/L3/cbm_mask              # bit count = number of ways
```

**The cache mask is a fraction of the L3, not a quantity of it.** MiB per way = L3 total ÷ ways.
The relay requires **at least 6 MiB**, so ways needed = 6 ÷ MiB-per-way, rounded up:

| Part | L3 | Ways | MiB/way | Ways for 6 MiB | RT mask | Gives |
|---|---|---|---|---|---|---|
| 22 MiB / 11-way | 22 | 11 | 2.00 | 3 | `0x700` | 6.00 MiB |
| 45 MiB / 12-way | 45 | 12 | 3.75 | 2 | `0xc00` | 7.50 MiB |

A mask copied from another machine can land **below** the floor with nothing to report it — the
partition is applied successfully, it is simply too small. Compute it for the part in front of you.

### 5. Write it down

Fill this in and keep it beside you for steps 08, 09, 10 and 12 — all four must agree. The step 10 hook's site values (`PB_NICS`, `SETUP_UNIT`) come from this sheet and step 09 too:

```
  My CPU: ____________________  cores N = ____  L3 = ____ MiB / ____ ways

  housekeeping   0 - ____         RT_CORES         ____ - ____
  isolated    ____ - ____         RT cache mask    0x______ = ____ MiB
  emulator    ____ - ____         non-RT mask      0x______
  vCPUs 0-3   ____________

  housekeeping mask  NON_RT_CORES = ______
  process-bus NIC(s) ________ ________ (PRP)  on core(s) ____  -> CPUMASK = ______
```

Set the isolated set in the tuned variables file (replace the range with the chosen cores):

```bash
sudo tee /etc/tuned/realtime-virtual-host-variables.conf >/dev/null <<'EOF'
# Cores handed to the RT guest (vCPUs + emulator). Adjust to YOUR topology.
# These cores are removed from the kernel's general scheduling and IRQ
# balancing so the guest owns them.
isolated_cores=8-15

# Leave isolated CPUs out of the managed IRQ set so device interrupts do
# not land on the guest's cores.
isolate_managed_irq=Y
EOF
```

Create the `vpac-rt-host` profile. It reads `isolated_cores` from the variables file above, through `realtime-virtual-host`. The directory for custom profiles depends on the tuned release, which follows the RHEL major version: RHEL 10 uses `/etc/tuned/profiles/<name>/`, RHEL 9 uses `/etc/tuned/<name>/`. If tuned does not find the profile, check `profile_dirs` (shown commented out in `/etc/tuned/tuned-main.conf`).

```bash
# RHEL 10:
sudo mkdir -p /etc/tuned/profiles/vpac-rt-host
sudo vi /etc/tuned/profiles/vpac-rt-host/tuned.conf
```

```bash
# RHEL 9:
sudo mkdir -p /etc/tuned/vpac-rt-host
sudo vi /etc/tuned/vpac-rt-host/tuned.conf
```

Enter this content and save:

```ini
[main]
summary=vPAC RT KVM host: realtime-virtual-host + 1G hugepages + RT sysctls
include=realtime-virtual-host

[bootloader]
# 1 GiB hugepages for the relay's memory, and L3 cache allocation for the
# relay's cache partition (step 09).
cmdline_vpac=+default_hugepagesz=1G hugepagesz=1G hugepages=8 rdt=l3cat

[sysctl]
# Let SCHED_FIFO RT threads (the guest vCPUs) use 100% of their isolated cores.
kernel.sched_rt_runtime_us = -1
# No NMI watchdog interrupts on the isolated cores.
kernel.nmi_watchdog = 0
```

Step 08 explains the `[sysctl]` values.

`rdt=l3cat` turns on L3 cache allocation, which ABB's setup service (step 09) needs to partition the cache. On Intel Xeon Scalable CPUs of family 6, model 85 (Skylake-SP and Cascade Lake), the kernel turns L3 cache allocation off by default even though the CPU supports it, and `rdt=l3cat` turns it back on. On other CPUs the argument changes nothing, so keep it in the profile on every host. To see which CPU you have:

```bash
lscpu | grep -E '^(CPU family|Model):'     # CPU family: 6 and Model: 85 = Skylake-SP / Cascade Lake
grep -o -w -m1 cat_l3 /proc/cpuinfo        # cat_l3: the CPU supports L3 cache allocation
```

Step 08 checks the result after the reboot.

Apply the profile and confirm the boot arguments tuned will set:

```bash
tuned-adm list | grep vpac-rt-host                # tuned finds the profile
sudo tuned-adm profile vpac-rt-host
tuned-adm active                                  # Current active profile: vpac-rt-host
sudo grub2-editenv list | grep tuned_params       # isolcpus, nohz_full, rcu_nocbs, hugepages=8 and rdt=l3cat together
```

> Record the `isolated_cores` value. It is reused three times: the VM's `<vcpupin>`/`<emulatorpin>` (step 10), the L3 cache partitioning (step 09), and the validation checks (step 12). All three must agree.

> `isolate_managed_irq=Y` keeps kernel-managed IRQs off the isolated cores, but **only at device probe time**. A later change to a NIC's queues or rings re-spreads those IRQs across all CPUs again. ABB's setup service (step 09) places the process-bus NIC IRQs at every boot, and is re-run after such a change. This setting is necessary but not sufficient on its own.

## Reserve 1 GiB hugepages

The SSC600SW backs its memory with **1 GiB hugepages**, locked so it does not swap. Reserve enough whole 1 GiB pages for the guest's memory (8 GiB → 8 pages) plus any additional RT VM.

1 GiB hugepages must be reserved at boot via the kernel command line; runtime allocation of 1 GiB pages is unreliable once memory is fragmented. The `cmdline_vpac` line of the `vpac-rt-host` profile (above) carries the reservation: `default_hugepagesz=1G hugepagesz=1G hugepages=8` reserves eight 1 GiB pages and makes 1 GiB the default huge page size. Do not also add these arguments with `grubby`.

To change the number of pages, edit `hugepages=` on the `cmdline_vpac` line in the profile's `tuned.conf`, re-apply the profile, and reboot:

```bash
sudo vi /etc/tuned/profiles/vpac-rt-host/tuned.conf   # RHEL 9: /etc/tuned/vpac-rt-host/tuned.conf
sudo tuned-adm profile vpac-rt-host
sudo reboot
```

> Verify the memory budget. `hugepages=8` with `hugepagesz=1G` reserves **8 GiB** of RAM at boot; it is not lazily allocated. Ensure the host has that 8 GiB available in addition to its own requirements. Reserving more than is available will prevent the host from booting correctly.

The reservation takes effect after the reboot in step 08. Confirm it then with `grep Huge /proc/meminfo`.

## Confirm KVM is healthy

```bash
virt-host-validate qemu
```

Expect mostly `PASS`. Warnings about IOMMU apply only to PCI passthrough; the SSC600SW reference uses macvtap and virtio, not PCI passthrough, so an IOMMU warning is acceptable here. A `FAIL` on hardware virtualization means VT-x is disabled in the BIOS.

Continue to [07 — Time synchronization (PTP)](07-time-sync-ptp.md).
