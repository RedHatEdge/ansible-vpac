# 10 — Define the SSC600SW domain

> **The `<vcpupin>` and `<emulatorpin>` cores below must match the layout from
> [step 06](06-virtualization.md#plan-your-core-layout)** — the same cores you isolated,
> and the same ones step 09 assigns the cache class to. The XML shown uses the guide's
> 16-core example; substitute your own numbers.

This step defines the libvirt domain XML that applies the host tuning to the relay VM. Each element is documented in the comments.

This is the **single-node** domain: a **local file-backed disk** (no Ceph RBD), **no sanlock lease** (no cluster), and **virtio** disk and NICs (the SSC600 guest kernel includes virtio drivers). The three-node automated path adds RBD, leases, and Pacemaker to this same structure.

## Adjust these to the host before defining

| Placeholder in the XML | Replace with | Must match |
|---|---|---|
| vCPU pins `12`,`13`,`14`,`15` | The VM's isolated cores | Step 06 `isolated_cores` / step 09 `RT_CORES` |
| emulator pin `0-7,11` | Range of housekeeping cores and one isolated core per process bus NIC | Inside the `isolated_cores` set |
| `memory` `8` | Guest RAM in GiB | A whole number of 1 GiB hugepages reserved in step 06/08 |
| disk `source file` | Where the image was placed (step 09) | The actual path |
| `source network='net-station'` | The libvirt network name | Step 05 |
| `source dev='ens2f0'` | The process-bus NIC's **interface name**, as `ip -br link` shows it — not the NetworkManager connection name (`eth-process-…`) from step 05. Interface names are at most 15 characters; a longer name fails at `virsh start` with `invalid interface name`. | Step 05 |
| `source dir` (virtiofs) | Host PTP-status dir (`PTP_STATUS_FOLDER`) | Step 09 |

## The XML

Save as `~/ssc600-01.xml`:

```xml
<!-- Single-node ABB SSC600 protection relay -->
<domain type='kvm'>
  <name>ssc600-01</name>

  <!-- Guest RAM, backed entirely by 1 GiB hugepages so it never pages.
       locked        = memory cannot be swapped (determinism).
       nosharepages  = exclude from KSM page-merging (KSM scanning is jitter).
       access shared = required so virtiofs (the PTP-status share below) can
                       map guest memory. -->
  <memory unit='GiB'>8</memory>
  <currentMemory unit='GiB'>8</currentMemory>
  <memoryBacking>
    <hugepages>
      <page size='1' unit='GiB'/>
    </hugepages>
    <locked/>
    <nosharepages/>
    <access mode='shared'/>
  </memoryBacking>

  <vcpu placement='static'>4</vcpu>

  <!-- CPU pinning and real-time scheduling. -->
  <cputune>
    <!-- Each vCPU pinned 1:1 to an isolated physical core. These four cores
         are part of the isolated set from step 06 (applied to the cmdline by
         tuned) and are assigned the RT cache class in step 09. -->
    <vcpupin vcpu='0' cpuset='12'/>
    <vcpupin vcpu='1' cpuset='13'/>
    <vcpupin vcpu='2' cpuset='14'/>
    <vcpupin vcpu='3' cpuset='15'/>

    <!-- QEMU's emulator threads run on separate isolated cores so they never
         steal cycles from a vCPU. -->
    <emulatorpin cpuset='0-7,11'/>

    <!-- The vCPUs run SCHED_FIFO at priority 50 so the relay's protection
         computation outranks every per-core kernel thread (ksoftirqd and
         ktimers at FIFO 2, rcuc at FIFO 4 under this tuned profile) and the
         process-bus vhost-net thread (FIFO 6, set by the hook later in this
         step). ABB ships this value in its reference XML, and it is standard
         KVM-RT practice. (The NovaTech Orion/VPR relay uses 40.)
         The emulator threads keep default scheduling — as in ABB's reference
         XML, and deliberately so here: they do no latency-critical work, and
         a fixed-priority emulator can starve whatever shares its cores
         without limit, because RT throttling is off on this host
         (kernel.sched_rt_runtime_us = -1, step 08). -->
    <vcpusched vcpus='0' scheduler='fifo' priority='50'/>
    <vcpusched vcpus='1' scheduler='fifo' priority='50'/>
    <vcpusched vcpus='2' scheduler='fifo' priority='50'/>
    <vcpusched vcpus='3' scheduler='fifo' priority='50'/>
  </cputune>

  <!-- Strict NUMA pinning: hugepages must come from the node the cores live
       on, never silently from a remote node. Single-socket reference is
       node 0; set to the node the isolated cores belong to (lscpu shows it). -->
  <numatune>
    <memory mode='strict' nodeset='0'/>
  </numatune>

  <!-- q35 machine, BIOS boot (the SSC600 image is a BIOS guest, not UEFI). -->
  <os>
    <type arch='x86_64' machine='q35'>hvm</type>
    <boot dev='hd'/>
  </os>

  <!-- Real-time feature block.
       apic eoi=on   : Intel APIC end-of-interrupt optimization.
       hint-dedicated: tell the guest its vCPUs are dedicated (it can spin
                       instead of yielding).
       poll-control off: disable adaptive halt-polling (a jitter source).
       pv-ipi on     : paravirtual inter-processor interrupts (lower latency).
       vmport off    : disable the legacy VMware backdoor port (jitter).
       pmu off       : no guest perfmon counters — prevents PMI storms on the
                       isolated cores. -->
  <features>
    <acpi/>
    <apic eoi='on'/>
    <kvm>
      <hint-dedicated state='on'/>
      <poll-control state='off'/>
      <pv-ipi state='on'/>
    </kvm>
    <vmport state='off'/>
    <pmu state='off'/>
  </features>

  <!-- host-passthrough exposes every host CPU feature the relay software may
       need. invtsc advertises an invariant TSC so the guest can pin its clock
       to the TSC. Explicit single-thread topology so the guest sees 4 plain
       cores (no in-guest hyperthread split), matching whole-core isolation. -->
  <cpu mode='host-passthrough' check='none' migratable='on'>
    <cache mode='passthrough'/>
    <topology sockets='1' cores='4' threads='1'/>
    <feature policy='require' name='invtsc'/>
  </cpu>

  <!-- Clock: UTC, no HPET (HPET reads are ~3.6 µs each and dominate jitter),
       kvmclock + native TSC so the guest reads time without trapping into the
       hypervisor. -->
  <clock offset='utc'>
    <timer name='rtc' tickpolicy='catchup'/>
    <timer name='pit' tickpolicy='delay'/>
    <timer name='hpet' present='no'/>
    <timer name='kvmclock' present='yes'/>
    <timer name='tsc' present='yes' mode='native'/>
  </clock>

  <!-- No guest-initiated suspend — a relay must not suspend. -->
  <pm>
    <suspend-to-mem enabled='no'/>
    <suspend-to-disk enabled='no'/>
  </pm>

  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>restart</on_crash>

  <devices>
    <emulator>/usr/libexec/qemu-kvm</emulator>

    <!-- The SSC600 disk: the raw image extracted in step 09, local file.
         cache=none bypasses the host page cache (predictable, no double
         buffering); io=threads uses a worker pool for I/O. virtio bus —
         the SSC600 guest kernel includes virtio drivers. -->
    <disk type='file' device='disk'>
      <driver name='qemu' type='raw' cache='none' io='threads'/>
      <source file='/var/lib/libvirt/images/ssc600-01.img'/>
      <target dev='vda' bus='virtio'/>
    </disk>

    <!-- NIC 1 — station bus. Attached to the libvirt 'net-station' network
         (the bridge from step 05). Carries MMS, engineering tools, and the
         relay's web HMI. virtio model. -->
    <interface type='network'>
      <source network='net-station'/>
      <model type='virtio'/>
    </interface>

    <!-- NIC 2 — process bus. macvtap direct passthrough on the reserved
         process-bus NIC, bridge mode: Bridge mode drops a switch-reflection dependency and lets the host macvtap forward directly. This NIC has no host IP (step 05). -->
    <interface type='direct' trustGuestRxFilters='yes'>
      <source dev='ens2f0' mode='bridge'/>
      <model type='virtio'/>
    </interface>

    <!-- PRP variant (see steps 01/05): add a THIRD interface — one macvtap
         per PRP LAN, each on its own physical NIC. The relay performs the
         PRP duplicate-discard across the two; assign LAN A / LAN B inside
         the relay per ABB's PRP configuration.

    <interface type='direct' trustGuestRxFilters='yes'>
      <source dev='ens2f1' mode='bridge'/>
      <model type='virtio'/>
    </interface>
    -->

    <!-- No memory ballooning — a relay's memory footprint is fixed; balloon
         inflate/deflate is not used. -->
    <memballoon model='none'/>

    <!-- q35 auto-injects an ITCO watchdog if nothing is emitted. An ITCO
         watchdog with action='reset' can cause false-positive reboots under
         load, so it is emitted explicitly with action='none': present
         (required by the q35 schema) but inactive. -->
    <watchdog model='itco' action='none'/>

    <serial type='pty'>
      <target type='isa-serial' port='0'>
        <model name='isa-serial'/>
      </target>
    </serial>
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>

    <!-- qemu-guest-agent channel: lets `virsh shutdown` signal a graceful
         stop instead of a hard kill. -->
    <channel type='unix'>
      <source mode='bind'/>
      <target type='virtio' name='org.qemu.guest_agent.0'/>
    </channel>

    <!-- virtio RNG so the guest does not block on entropy right after boot. -->
    <rng model='virtio'>
      <backend model='random'>/dev/urandom</backend>
    </rng>

    <!-- virtiofs PTP-status share. ABB's ptp_status service (step 09)
         writes the relay's status file into its PTP_STATUS_FOLDER
         (/var/lib/libvirt/images/ptp in SSC600 SW 1.5.1); the guest mounts
         it via the 'ptp' tag and reads host time status.
         Requires the <access mode='shared'/> set in memoryBacking above. -->
    <filesystem type='mount' accessmode='passthrough'>
      <driver type='virtiofs'/>
      <source dir='/var/lib/libvirt/images/ptp'/>
      <target dir='ptp'/>
    </filesystem>

    <!-- Local console for the relay's first-boot network setup. -->
    <graphics type='vnc' port='-1' autoport='yes' listen='127.0.0.1'/>
  </devices>
</domain>
```

## If the process-bus interfaces show RX errors or drops

Sampled Values is high-rate L2 multicast (≈4000–4800 frames/s per stream). **Before acting on a
counter, establish whether it is still moving.** A macvtap's `rx_dropped` accumulates several
million frames at every guest boot — the relay discards Sampled Values for roughly the first 40 s,
until its driver starts consuming — and then stops. A large but static count is that boot window,
not ongoing loss, and tuning against it changes nothing. Sample the counter twice under load:

```bash
DEV=$(sudo virsh domiflist ssc600-01 | awk '/direct/{print $1}' | head -1)   # the macvtap device
ip -s link show "$DEV" | awk '/RX:/{getline; print $4}'; sleep 60
ip -s link show "$DEV" | awk '/RX:/{getline; print $4}'
```

Equal numbers mean the drops are the boot window; nothing below applies. If the count is climbing,
diagnose which counter first — it points at the cause — then work down the mitigations:

1. **Use `mode='bridge'`, not `mode='vepa'`.** VEPA forces all guest frames out to the adjacent switch and depends on it doing reflective relay (802.1Qbg hairpin); most switches don't, which drops frames. The XML above already specifies bridge mode.
2. **Keep NIC IRQs and vhost-net threads off the isolated cores.** If either lands on an isolated core you get RX drops and RT jitter from the same cause — verify per step 12.
3. **Raise the NIC ring buffers** on the host: `sudo ethtool -G <nic> rx 4096`. (A ring/queue change re-spreads the NIC's IRQs — re-apply the placement afterwards with `sudo systemctl restart ssc600-startup.service`; see step 09.)
4. **Virtio multiqueue** — `<driver name='vhost' queues='N'/>` on the interface (N up to the vCPU count) — only if the guest supports it: inside the VM, `ethtool -l` on the process-bus interface must show a `Combined` maximum above 1, or the host-side change does nothing. Applying it costs a relay restart, so confirm the guest's capability first. Each extra queue adds a vhost thread that must fit on the emulator cores (step 11).

Diagnose which counter is incrementing first — it points at the cause:

```bash
ip -s -s link show <nic>                       # errors vs dropped vs fifo/overrun
ethtool -S <nic> | grep -iE 'drop|err|fifo|miss|over'
ethtool -g <nic>                               # current vs max ring
```

- `rx_fifo` / `overrun` / `missed` → rate / ring-buffer / IRQ placement.
- `rx_dropped` at low rate → multicast filtering or a VEPA-mode reflection dependency.

## Define the domain

This registers the domain with libvirt; it does not start it:

```bash
sudo virsh define ~/ssc600-01.xml
sudo virsh list --all      # ssc600-01 should appear as "shut off"
```

If `virsh define` rejects the XML, review the error. Common causes are a pin to a nonexistent core, a hugepage size with no matching reservation, or a referenced network or NIC that is not present. Correct the value — which will trace back to an earlier step — and define again.

**Keep the domain's identity from here on.** The XML above has no `<uuid>` and no `<mac address>`; libvirt generates them at this first define. The relay's license (step 11) is requested from the running guest, and ABB's documentation does not list which VM identifiers it binds to. Keep every identifier the guest can see unchanged once the license is requested:
- Make later changes (pinning, scheduling, memory) with `sudo virsh edit ssc600-01`, which keeps the UUID and MAC addresses.
- Do not undefine the domain and define it again from `~/ssc600-01.xml`: a fresh define generates a new UUID and new MAC addresses.

Save the defined XML, with its generated identifiers, as the reference copy:

```bash
sudo virsh dumpxml ssc600-01 > ~/ssc600-01.defined.xml
grep -E '<uuid>|<mac address' ~/ssc600-01.defined.xml
```


## Install the qemu hook: persist the VM-start tunings

A VM start is the moment host tuning gets undone: it recreates the macvtap (which can re-spread the NIC's IRQs), it **resets the parent NIC's interrupt coalescing** (step 05), and it creates brand-new vhost-net threads that carry no scheduling policy. The only mechanism that runs at exactly that moment is libvirt's qemu hook — so the hook owns everything that must be re-asserted per VM start:

1. **Restart the host setup service** (step 09) — re-pins the process-bus NIC IRQs.
2. **Re-apply the fixed process-bus coalescing** — after everything else that could touch the NIC; the last writer wins.
3. **Set the process-bus vhost-net thread(s) to SCHED_FIFO 6** — on an isolated core, above the kernel's RCU threads. The thread does not exist until the VM runs and its TID changes at every start, so no boot-time mechanism can do this.

The hook below is an extended replacement for ABB's shipped `qemu.hook` (step 09 table). Behavior differences from ABB's version, both deliberate: the station-bus vhost-net thread keeps **default scheduling** (it is not latency-critical, and it already runs on the emulator cores via the cgroup — only the process-bus thread needs real-time treatment), and `kvm-pit` placement is left to the setup service, which the hook restarts anyway. The hook **never kills the domain**: every failure is a logged WARNING and the VM keeps running — step 12 reads the results off the wire and the thread list. It logs each run to `/var/log/qemu-vhost-hook.log`.

Site values in the hook, from your step 06 write-down sheet:

| Variable | Meaning | Example | From |
|---|---|---|---|
| `PB_VHOST_MAP` | Process-bus macvtap source devs, as "<dev>" or "<dev>:<isolated core>" | `ens2f0:11` | Step 05 |
| `PB_VHOST_PRIO` | SCHED_FIFO priority of the process-bus vhost-net thread(s): above the kernel's RCU threads | `6` | — |
| `PB_COALESCE` | Fixed interrupt moderation, re-applied every VM start. Empty = NICs left alone (site carries it in its setup service instead — one home per host) | `adaptive-rx off … tx-usecs 40` | Step 05 |
| `SETUP_SERVICE` | The host setup unit step 09 installed on THIS host | `ssc600-startup.service` | Step 09 |
| `HK_CPUS` | Housekeeping cores for emulator threads, non-process-bus vhost-net threads and kvm-pit | `0-7` | Step 06 |

libvirt executes only the single script at `/etc/libvirt/hooks/qemu`, so installing this file replaces
anything already at that path. If the host already carries a hook supplied with another workload, that
hook may set the CPU affinity or scheduling policy its guest depends on. Check before overwriting.

First, detect any hook already at that path and preserve it. Run this on its own before continuing.

```bash
# create hooks directory if it does not exist yet
sudo mkdir -p /etc/libvirt/hooks/

# if a hook is already present, show what it does and keep a timestamped copy
if [ -f /etc/libvirt/hooks/qemu ]; then
    grep -nE 'chrt|taskset|numactl|renice|cgroup|sched' /etc/libvirt/hooks/qemu
    sudo cp -a /etc/libvirt/hooks/qemu \
        "/etc/libvirt/hooks/qemu.bak.$(date +%Y-%m-%d@%H:%M:%S)"
fi
```

If that printed nothing, no hook is present, or the one present does no scheduling or affinity work.
Continue.

If it printed any lines, a hook is already installed and it sets CPU affinity or scheduling policy
for a guest. Merge that behaviour into the installed hook before continuing — libvirt runs only this
one file. There are two exceptions: a hook carrying the `#libvirt qemu hook script for ssc600`
header is ABB's hook from an earlier run of this step, and one carrying `# Managed by ansible-vpac`
was written by the `virtualization` role. Replacing either is expected.

Install the hook (`xmllint` is required — `sudo dnf install libxml2` if missing):

```bash
sudo tee /etc/libvirt/hooks/qemu >/dev/null <<'HOOK'
#!/bin/env bash
# libvirt qemu hook for ssc600 (/etc/libvirt/hooks/qemu).
# Enhances the ABB provided hook with per-NIC vhost placement on isolated cores and NIC coalescing settings.
#
# At every 'started' of an ssc600 domain (VM), in this order:
#   1. [optional] restart vpac-ssc600-setup.service: re-assert the cache
#      partition + NIC IRQ affinity that the macvtap (re)creation can undo.
#   2. Re-apply fixed coalescing on the process-bus NICs. The VM's macvtap
#      setup RESETS it after NetworkManager has applied the profile, so this
#      hook must be the last
#      writer. The NM profile still declares the same values.
#   3. Process-bus vhost-net thread(s): SCHED_FIFO $PB_VHOST_PRIO.
#   4. [optional] Placement: each process-bus vhost-net thread on its own
#      isolated core; emulator threads, other vhost-net threads and kvm-pit on
#      HK_CPUS (vhost/kvm-pit at SCHED_RR 1, as ABB ships it).
#      Needs <emulatorpin> = HK_CPUS + all PB_VHOST_MAP cores: libvirt
#      enforces it as the emulator cgroup's cpuset, the vhost-net threads live
#      in that cgroup, and taskset cannot move them outside it. The hook checks
#      this and skips placement (WARN) if the domain XML doesn't match.
#
# By default this hook NEVER exits non-zero: a failed 'started' hook makes
# libvirt stop the just-started domain, and the box is remote. Problems are
# logged and the affected stage is skipped; verify by read-back. Log output
# (set -x trace, WARNs) goes to stdout/stderr, which libvirt
# captures: journalctl -u libvirtd -u virtqemud.
# STRICT=1 turns every problem into a refused VM start instead.

# ---- Site layout - keep in agreement with <emulatorpin> and isolated_cores ----
# Process-bus macvtap source devs, as "<dev>" or "<dev>:<isolated core>".
# The cores are only used when PLACE_THREADS=1. One entry per process-bus NIC
# (two for PRP, e.g. "ens1f0np0:10 ens1f1np1:11"). With virtio multiqueue
# (queues=N) give that NIC N comma-separated cores, e.g. "ens1f0np0:10,11".
PB_VHOST_MAP="ens2f0:11"
# SCHED_FIFO priority of the process-bus vhost-net threads: above the kernel RCU
# threads (rcuc/rcub: FIFO 4 from tuned RHEL, rcutree.kthread_prio).
PB_VHOST_PRIO=6
# Fixed coalescing for the process-bus NICs ("" = leave coalescing alone).
PB_COALESCE="adaptive-rx off adaptive-tx off rx-usecs 40 tx-usecs 40"
# 1 = do stage 4 (placement), 0 = leave all CPU affinities as libvirt set them.
PLACE_THREADS=1
# Housekeeping cores for emulator threads, non-process-bus vhost-net threads and
# kvm-pit (the process-bus IRQ and vhost-net cores are isolated, not listed here).
HK_CPUS="0-7"
# Service re-run at VM start ("" = no restart).
SETUP_SERVICE="ssc600-startup.service"
# 0 = fail open (log WARN, skip the stage), 1 = refuse the VM start on any problem.
STRICT=0
# -------------------------------------------------------------------------------

set -x
set -u
exec >>/var/log/qemu-vhost-hook.log 2>&1

vm_name=$1
vm_action=$2
[ "$vm_action" = started ] || exit 0
[[ $vm_name == *ssc600* ]] || exit 0

echo "qemu hook: name=$vm_name action=$vm_action"

# libvirt passes the live domain XML on stdin (a hook must never call virsh,
# that deadlocks libvirt).
domxml=$(cat)
xp() { xmllint --xpath "$1" - <<<"$domxml" 2>/dev/null; }

place_ok=$PLACE_THREADS   # cleared when a placement precondition fails
threads_ok=1              # cleared when threads can't be matched to NICs

# problem <scope> <message>: scope place|threads disables that stage, info only logs.
problem() {
    local scope=$1; shift
    echo "WARN: $*"
    if [ "$STRICT" = 1 ]; then echo "STRICT=1: refusing the domain start"; exit 1; fi
    case $scope in
        place)   [ "$place_ok" = 1 ] && echo "WARN: -> skipping thread placement"; place_ok=0 ;;
        threads) echo "WARN: -> not touching any vhost thread"; threads_ok=0 ;;
    esac
}

# Expand a libvirt cpuset ("0-7,10-11,^3") into " 0 1 2 ... ".
expand_cpus() {
    local out=" " part a b c neg
    local -a parts
    IFS=, read -ra parts <<<"$1"
    for part in "${parts[@]}"; do
        neg=0
        if [[ $part == ^* ]]; then neg=1; part=${part#^}; fi
        a=${part%-*}; b=${part#*-}
        for ((c = a; c <= b; c++)); do
            if [ $neg = 1 ]; then out=${out/ $c / }
            elif [[ $out != *" $c "* ]]; then out+="$c "
            fi
        done
    done
    echo "$out"
}

# Parse PB_VHOST_MAP.
declare -A pb_cores_of
pb_devs=()
all_pb_cores=" "
for entry in $PB_VHOST_MAP; do
    d=${entry%%:*}
    pb_devs+=("$d")
    if [[ $entry == *:* ]]; then pb_cores_of[$d]=${entry#*:}; else pb_cores_of[$d]=""; fi
    IFS=, read -ra cores <<<"${pb_cores_of[$d]}"
    for c in "${cores[@]}"; do
        if [ "$PLACE_THREADS" = 1 ] && [[ $all_pb_cores == *" $c "* ]]; then
            problem place "PB_VHOST_MAP: core $c assigned twice"
        fi
        all_pb_cores+="$c "
    done
done

# ---- Stage 1: re-assert cache partition + NIC IRQ affinity -------------------
if [ -n "$SETUP_SERVICE" ]; then
    systemctl restart "$SETUP_SERVICE" || problem info "restart of $SETUP_SERVICE failed"
fi

# ---- Stage 2: process-bus coalescing (after the macvtap reset and stage 1) ---
# "|| true" tolerates ethtool's benign exit code when the values already match;
# the read-back is the real check.
if [ -n "$PB_COALESCE" ]; then
    for pb in "${pb_devs[@]}"; do
        ethtool -C "$pb" $PB_COALESCE || true
        ethtool -c "$pb" | grep -q 'Adaptive RX: off' \
            || problem info "coalescing did not apply on $pb"
    done
fi

# ---- Find the qemu PID (up to 10 s) -------------------------------------------
qemu_pid=""
for _ in $(seq 10); do
    qemu_pid=$(ps axo pid,command | grep [q]emu- | grep "$vm_name" | awk '{print $1}')
    [ -n "$qemu_pid" ] && break
    sleep 1
done
if [ -z "$qemu_pid" ]; then
    problem threads "no qemu process found"
    exit 0
fi

# ---- Expected vhost threads, in XML interface order (one per queue) ----------
# QEMU creates vhost threads in -netdev order = libvirt XML order = TID order.
# Entry format "<role>:<cpus>:<dev>", role pb = process bus, hk = other.
expected=()
matched=" "
n_if=$(xp 'count(/domain/devices/interface)')
for ((i = 1; i <= n_if; i++)); do
    ifx="/domain/devices/interface[$i]"
    iftype=$(xp "string($ifx/@type)")
    dev=$(xp "string($ifx/source/@dev)")
    is_pb=0
    for pb in "${pb_devs[@]}"; do [ "$dev" = "$pb" ] && is_pb=1; done
    if [ $is_pb = 1 ] && [ "$iftype" != direct ]; then
        problem info "$dev is in PB_VHOST_MAP but its interface is type='$iftype', not a macvtap"
    fi
    # only virtio NICs on the in-kernel vhost backend get a vhost thread
    if [ "$(xp "string($ifx/model/@type)")" != virtio ] \
       || [ "$(xp "string($ifx/driver/@name)")" = qemu ] \
       || [ "$iftype" = vhostuser ]; then
        [ $is_pb = 1 ] && problem info "process-bus interface $dev has no vhost-net backend"
        continue
    fi
    queues=$(xp "string($ifx/driver/@queues)"); queues=${queues:-1}
    if [ $is_pb = 0 ]; then
        for ((q = 0; q < queues; q++)); do expected+=("hk:$HK_CPUS:${dev:-$iftype}"); done
        continue
    fi
    matched+="$dev "
    IFS=, read -ra pb_cores <<<"${pb_cores_of[$dev]}"
    if [ "$place_ok" = 1 ] && [ ${#pb_cores[@]} -lt "$queues" ]; then
        problem place "$dev has $queues queue(s) but PB_VHOST_MAP gives it ${#pb_cores[@]} core(s)"
    fi
    for ((q = 0; q < queues; q++)); do expected+=("pb:${pb_cores[q]}:$dev"); done
done
for pb in "${pb_devs[@]}"; do
    [[ $matched == *" $pb "* ]] || problem info "PB_VHOST_MAP lists $pb but the domain has no vhost-backed macvtap on it"
done

# Placement precondition: HK_CPUS and every process-bus core inside <emulatorpin>.
if [ "$place_ok" = 1 ]; then
    epin=$(xp 'string(/domain/cputune/emulatorpin/@cpuset)')
    if [ -n "$epin" ]; then
        allowed=$(expand_cpus "$epin")
        for c in $(expand_cpus "$HK_CPUS") $all_pb_cores; do
            if [[ $allowed != *" $c "* ]]; then
                problem place "core $c (HK_CPUS/PB_VHOST_MAP) is not in <emulatorpin cpuset='$epin'>"
                break
            fi
        done
    fi
fi

# ---- Wait for the vhost threads (up to 10 s), then match the count exactly ----
# Depending on the kernel they are kthreads or QEMU threads; ps -eL lists both.
for _ in $(seq 10); do
    mapfile -t vhost_tids < <(ps -eLo tid=,comm= \
        | awk -v c="vhost-$qemu_pid" '$2 == c {print $1}' | sort -n)
    [ ${#vhost_tids[@]} -ge ${#expected[@]} ] && break
    sleep 1
done
if [ ${#vhost_tids[@]} -ne ${#expected[@]} ]; then
    problem threads "expected ${#expected[@]} vhost-$qemu_pid threads, found ${#vhost_tids[@]}"
fi
[ "$threads_ok" = 1 ] || exit 0
echo "qemu $qemu_pid, vhost ${vhost_tids[*]}"

# ---- Stage 4a: emulator threads -> housekeeping -------------------------------
# vCPU threads keep libvirt's <vcpupin>; vhost threads are placed below. Threads
# QEMU creates later inherit the housekeeping affinity from their creator.
if [ "$place_ok" = 1 ]; then
    for task in /proc/$qemu_pid/task/*; do
        tid=${task##*/}
        comm=$(cat "$task/comm" 2>/dev/null) || continue    # thread exited
        case $comm in
            CPU\ */KVM|"vhost-$qemu_pid") ;;
            *) taskset -pc "$HK_CPUS" "$tid" || [ ! -d "$task" ] \
                   || problem info "taskset $HK_CPUS failed on emulator TID $tid ($comm)" ;;
        esac
    done
fi

# ---- Stage 3 + 4b: vhost threads ---------------------------------------------
# Process bus: SCHED_FIFO $PB_VHOST_PRIO (+ own isolated core if placing).
# Others: untouched, or HK_CPUS + SCHED_RR 1 if placing.
for i in "${!vhost_tids[@]}"; do
    tid=${vhost_tids[i]}
    IFS=: read -r role cpus dev <<<"${expected[i]}"
    echo "vhost $tid ($dev) -> $role, cpus $([ "$place_ok" = 1 ] && echo "$cpus" || echo unchanged)"
    if [ "$place_ok" = 1 ]; then
        taskset -pc "$cpus" "$tid" || problem info "taskset $cpus failed on vhost TID $tid ($dev)"
    fi
    if [ "$role" = pb ]; then
        chrt -f -p "$PB_VHOST_PRIO" "$tid" || problem info "chrt failed on vhost TID $tid ($dev)"
    elif [ "$place_ok" = 1 ]; then
        chrt -r -p 1 "$tid" || problem info "chrt failed on vhost TID $tid ($dev)"
    fi
done

# ---- Stage 4c: kvm-pit -> housekeeping, SCHED_RR 1 ----------------------
if [ "$place_ok" = 1 ]; then
    for kppid in $(pgrep "kvm-pit/$qemu_pid"); do
        taskset -pc "$HK_CPUS" "$kppid" && chrt -r -p 1 "$kppid" \
            || problem info "placing kvm-pit $kppid failed"
    done
fi

echo "qemu hook done (placement: $([ "$place_ok" = 1 ] && echo yes || echo no))"
exit 0
HOOK
sudo chmod +x /etc/libvirt/hooks/qemu
sudo bash -n /etc/libvirt/hooks/qemu && echo HOOK-SYNTAX-OK

# libvirt detects a newly added hook script when its daemon starts:
sudo systemctl restart virtqemud
```

After the next VM start, read the hook's own account of what it did:

```bash
sudo tail -20 /var/log/qemu-vhost-hook.log
```

### Scaling up: a dedicated core per process-bus vhost-net thread

Under many parallel Sampled-Values streams, the process-bus vhost-net thread can contend with the emulator threads for its core: a 30-stream test of that shared-core arrangement produced packet loss and late arrival, and the tested answer is to give **each process-bus vhost-net thread its own isolated core** and move the emulator threads off to the housekeeping cores. If step 12's checks are clean under your real traffic, you do not need this. If you deploy it:

- **Budget one extra isolated core per process-bus NIC** in the step 06 layout (the vhost core, next to that NIC's IRQ core).
- **`<emulatorpin>` must list the housekeeping cores PLUS the vhost core(s)** (e.g. `cpuset='0-7,11'`): libvirt applies it as the emulator cgroup's cpuset, the vhost-net threads live in that cgroup, and `taskset` can only move them onto cores inside it. Never run live `virsh emulatorpin` afterwards — it re-affines every thread and undoes the placement.
- **Extend the hook**: give each entry in `PB_NICS` its core, `taskset -pc <core>` the PB thread before the `chrt`, and move every non-vCPU QEMU thread to the housekeeping cores (iterate `/proc/<qemu_pid>/task`, skip `CPU */KVM` and vhost threads).
- **Verify under load** with step 12: the PB thread alone on its core, emulator threads on housekeeping, and the per-thread load check confirming which thread is which.

### Macvtap tuning for multicast traffic

In macvtap bridge mode, multicast (all SV/GOOSE) is handed from the NIC IRQ thread (FIFO 50, IRQ core) to the per-CPU `system_wq`, i.e. a SCHED_OTHER `kworker/<irq-core>:N` (`macvlan_process_broadcast`, queue `bcqueuelen 1000`). Only after that does it reach the vhost-net thread.
`bclim -1` (kernel `IFLA_MACVLAN_BC_CUTOFF = -1`) empties the broadcast filter, so multicast is delivered inline in the IRQ thread. This has to be applied with and without PRP in the setup to every process-bus NIC.

`bclim` belongs to the lower NIC (the macvlan "port"), not to one macvtap. The kernel creates the port with `bc_cutoff = 1` (hard-coded, no module parameter or sysctl) when the first macvtap on that NIC appears, and removes it again with the last one, i.e. at every VM stop. A udev rule sets it again on every macvtap creation (VM start, restart, interface hotplug), independent of libvirt and the hook:

```bash
sudo tee /etc/udev/rules.d/90-macvtap-bclim.rules >/dev/null <<'EOF'
# Deliver multicast (IEC 61850 SV/GOOSE) inline in the NIC IRQ thread instead of
# via the macvlan broadcast-queue kworker. bclim is per lower NIC and resets
# when its last macvtap goes away, so it is set on every macvtap creation.
ACTION=="add", SUBSYSTEM=="net", KERNEL=="macvtap*", RUN+="/usr/sbin/ip link set dev %k type macvtap bclim -1"
EOF
sudo udevadm control --reload
```

The rule only affects macvtaps created after it is loaded. Restart the VM (or run `sudo ip link set dev <macvtap> type macvtap bclim -1` once) for a VM that is already running. It applies to all macvtaps; on a non-process-bus macvtap the only effect is slightly more work in that NIC's IRQ thread on a housekeeping core.

Validate the change got applied via:
```bash
for mt in $(ls /sys/class/net | grep ^macvtap); do echo "$mt $(ip -d link show $mt | grep -oE 'bclim [-0-9]+' || echo 'bclim 1 (default)')"; done   # every PB macvtap: bclim -1
```


Continue to [11 — Start and license](11-start-and-license.md).
