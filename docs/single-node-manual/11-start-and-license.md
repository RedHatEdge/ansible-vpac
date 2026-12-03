# 11 — Start and license

The domain is defined. This step boots it, enables persistence, sets its station-bus identity, and activates its ABB license. The first three are RHEL/libvirt operations; license activation is an ABB workflow, summarized here.

## Start the VM

```bash
sudo virsh start ssc600-01
sudo virsh list                 # ssc600-01 should be "running"
```

Enable automatic start when the host boots, so the relay restarts after a power event:

```bash
sudo virsh autostart ssc600-01
```

## Check the relay's vhost-net threads

Now that the VM is running, its `vhost-net` kernel threads exist — they move the network traffic (including the GOOSE/Sampled-Values multicast) between host and guest, and they were created fresh at this start. The step 10 hook has already set the **process-bus** thread(s) to SCHED_FIFO 6; the station-bus thread keeps default scheduling (deliberate — step 10). Both run on the emulator cores via the cgroup. Check:

```bash
qpid=$(pgrep -f 'guest=ssc600-01,')
ps -eLo tid,psr,cls,rtprio,pcpu,comm | awk -v c="vhost-$qpid" 'NR==1 || $6==c'
# expect (TID order = XML interface order — station first, then process bus):
#   station bus    TS  -     (default scheduling)
#   process bus    FF  6     (set by the hook; the busy one once SV traffic flows)

sudo tail -5 /var/log/qemu-vhost-hook.log    # the hook's own account of this start
```

If the hook is not installed, set the priority by hand — the process-bus thread is the later TID (XML order), and the busy one under SV traffic:

```bash
sudo chrt -f -p 6 "<pb-tid>"
```

The by-hand setting dies with the threads: after **any** VM restart or host reboot it must be redone before the relay carries protection traffic. It cannot run from the boot-time host setup — at boot the threads do not exist yet, and their TIDs change with every VM start. Only a VM-start mechanism can place them, which is what the step 10 hook is for; install it, and this page's check is all that remains.

## Watch it boot

Attach to the serial console (detach with `Ctrl+]`):

```bash
sudo virsh console ssc600-01
```

or open the graphical console over the local VNC (from the host's desktop, or via a tunnel). First find the VNC port libvirt assigned — autoport starts at 5900:

```bash
# On the host — prints e.g. 127.0.0.1:0  (display :0 = TCP port 5900)
sudo virsh vncdisplay ssc600-01

# From a workstation, tunnel that port (5900 + display number) to the host:
ssh -L 5900:127.0.0.1:5900 <admin>@<host-mgmt-ip>
# then point a VNC viewer at localhost:5900
```

Confirm the guest sees its devices as the XML intended:

```bash
# From the host:
sudo virsh dominfo ssc600-01
sudo virsh vcpuinfo ssc600-01      # each vCPU pinned to its core
sudo virsh domiflist ssc600-01     # two interfaces: net-station network + macvtap
```

## Set the relay's station-bus address

The SSC600 starts with its station-bus port at its factory address, **192.168.2.10/24** (ABB SSC600 Engineering Manual 1.5, "Setting up IP addresses"); the default credentials are in ABB's documentation. Set the site's address through the relay's own web HMI, not from RHEL. The host does not configure the guest's IP.

1. Reach the relay at the factory address. With the temporary bridge address from step 05 in place, the host reaches it directly:

   ```bash
   ping -c3 192.168.2.10
   ```

   The web HMI is served over HTTPS only. From a workstation that can SSH to the host, forward a local port through the host, then browse to `https://localhost:8443`:

   ```bash
   ssh -L 8443:192.168.2.10:443 <user>@<host-management-ip>
   ```

   Alternatively, give the PCM600 workstation a second address in 192.168.2.0/24 on its station-bus NIC.
2. In the SSC600 **web HMI**, set the station-bus address for the site (and the service port's address, if it is used).
3. The chosen address must be in the **same subnet as the station-bus bridge** (step 05) but **distinct from the bridge's host address**; the host and the relay must not use the same IP (see step 13).
4. Remove the temporary bridge address from step 05:

   ```bash
   sudo nmcli connection modify br-station -ipv4.addresses 192.168.2.100/24
   sudo nmcli device reapply br-station
   ip -br addr show br-station      # the site address only
   ```

Confirm reachability from the host once set:

```bash
ping -c3 <relay-station-bus-ip>
```

## Activate the ABB license

SSC600 licensing is **per-VM** and is activated **after** the VM is running, using ABB's tools:

1. Open **PCM600** on the Windows workstation and connect to the running SSC600 over the station bus.
2. Activate the license for this instance per ABB's procedure (the relay's serial/instance identity is what the license binds to).
3. Complete the protection configuration — settings, SCADA bindings, GOOSE/SV datasets — in PCM600 and the web HMI. This engineering is ABB-specific and customer-specific, and is out of scope for this host-build guide.

Once the license is requested, change the domain only with `sudo virsh edit ssc600-01`, so its UUID and MAC addresses stay as they were (step 10, "Keep the domain's identity").

> The license is stored on the disk. Activation and all in-VM configuration are written into `ssc600-01.img`. Restoring the pristine factory image from step 09 requires repeating activation and configuration. Keep a post-licensing backup of the disk once the relay is configured:
> ```bash
> sudo virsh shutdown ssc600-01           # graceful stop (qemu-guest-agent)
> # wait for it to power off, then:
> sudo cp --sparse=always /var/lib/libvirt/images/ssc600-01.img \
>                         /var/lib/libvirt/images/ssc600-01.licensed.img
> sudo virsh start ssc600-01
> ```

With the relay running, reachable, and licensed, verify the host. Continue to [12 — Validate](12-validate.md).
