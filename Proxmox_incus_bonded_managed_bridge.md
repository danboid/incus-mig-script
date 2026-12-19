# Configuring a bonded, DHCP managed incus bridge under proxmox

## Overview

This guide outlines the process of configuring a fresh Proxmox VE 9.3 install into something closer to a plain Debian 13 host running Incus instead of proxmoxVE and how to create a bonded, managed incus network bridge with DHCP managed by incus that is suitable for use with incus-mig. Proxmox’s kernel and ZFS features (such as proxmox's custom bootloader) stay; its hypervisor stack goes. In this guide we use four NICs which become one LACP bond, and an Incus-managed bridge uses that bond as its uplink to the LAN.

Target layout:

```
enp1s0f0 ┐
enp1s0f1 ├─ bond0 (802.3ad, ifupdown, no IP) ── incusbr0 (Incus-managed, host IP) ── containers / VMs on the LAN
enp1s0f2 │
enp1s0f3 ┘
```

Assumptions used in every example below. Replace them with your own values:

| Item | Example value |
| --- | --- |
| NIC names | enp1s0f0, enp1s0f1, enp1s0f2, enp1s0f3 |
| Host LAN address | 192.168.1.10/24 |
| LAN gateway | 192.168.1.1 |
| Root filesystem | ZFS pool `rpool` (the Proxmox installer’s ZFS option) |
| Switch | Four ports in one LACP (802.3ad) port-channel |

The bridge is created by Incus, which starts after the boot-time network setup has run. So the host’s own IP lives on `incusbr0` and is assigned by Incus. A small systemd unit then adds the default route. If the Incus daemon fails to start, the host has no network. **Do the network steps at a local or IPMI/iKVM console, not over SSH.**

Proxmox VE 9.3 is built on Debian 13.8 “Trixie” and ships kernel 7.0 and ZFS 2.4 ([release announcement](https://forum.proxmox.com/posts/876710/), [release notes summary](https://forum.proxmox.com/goto/post?id=876715)).

## 1. Before you start

Do steps 1 to 3 while the original Proxmox network (`vmbr0`) still works. They need internet access.

1. Confirm you have a console on the machine, either a local keyboard and screen or IPMI/iKVM.
2. Record the NIC names and the current network settings:

   ```
   ip -br link
   ip -br addr
   ip route
   cat /etc/network/interfaces
   cat /etc/resolv.conf
   ```
3. Switch APT from the enterprise repositories to the no-subscription one. You keep a Proxmox repository so the Proxmox kernel and ZFS packages keep getting updates.

   ```
   mv /etc/apt/sources.list.d/pve-enterprise.sources /root/
   mv /etc/apt/sources.list.d/ceph.sources /root/ 2>/dev/null
   cat > /etc/apt/sources.list.d/proxmox.sources <<'EOF'
   Types: deb
   URIs: http://download.proxmox.com/debian/pve
   Suites: trixie
   Components: pve-no-subscription
   Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
   EOF
   apt update && apt full-upgrade
   ```
4. Configure the four switch ports as one LACP (802.3ad) port-channel, but leave it disabled for now. If your switch cannot do LACP, use `balance-alb` or `active-backup` in section 4 instead. Neither of those needs any switch configuration.

## 2. Remove the Proxmox VE hypervisor, keep the kernel and ZFS

You remove the management stack: web UI, cluster filesystem, QEMU and LXC tooling, and the firewall. The Proxmox kernel, ZFS, firmware and boot tooling stay, because they are why you installed Proxmox.

1. Mark the packages to keep as manually installed, so autoremove leaves them alone:

   ```
   apt-mark manual proxmox-default-kernel proxmox-kernel-helper pve-firmware \
     zfsutils-linux zfs-zed zfs-initramfs proxmox-archive-keyring ifupdown2
   ```

   Also run `dpkg -l 'proxmox-kernel-*'` and `apt-mark manual` the kernel image you are booted on (`uname -r`). `proxmox-kernel-helper` provides `proxmox-boot-tool`, which keeps the EFI partitions in sync on a ZFS root. Don’t remove it.
2. Remove the `proxmox-ve` meta-package. Proxmox installs an APT hook that blocks this until a marker file exists ([pve-devel patch](https://pve.proxmox.com/pipermail/pve-devel/2018-March/031322.html)):

   ```
   touch /please-remove-proxmox-ve
   apt purge proxmox-ve
   ```
3. Remove the hypervisor packages:

   ```
   apt purge pve-manager pve-ha-manager pve-container qemu-server \
     pve-firewall pve-cluster corosync pve-qemu-kvm lxc-pve \
     spiceterm vncterm pve-docs pve-i18n
   apt autoremove --purge
   ```

   Read apt’s removal list before you say yes. It must not include `proxmox-kernel-*`, `zfsutils-linux`, `zfs-initramfs`, `proxmox-kernel-helper` or `ifupdown2`. If any appear, answer no and `apt-mark manual` them first. apt may report that some names in the purge list aren’t installed. That’s harmless.
4. Check what’s left:

   ```
   dpkg -l | grep -Ei 'pve|proxmox'
   ```

   The remaining entries should be the kernel, firmware, boot helper, keyring and libraries those depend on. A Proxmox staff member notes that kernel updates keep arriving as long as the Proxmox repository stays configured ([forum](https://forum.proxmox.com/goto/post?id=790814)).
5. Reboot once, while `vmbr0` still exists, to confirm the system boots cleanly on the Proxmox kernel with ZFS:

   ```
   reboot
   # afterwards
   uname -r
   zpool status
   ```

## 3. Install Incus and prepare its storage

Install Incus while the old network still works. Don’t initialise it yet.

1. Install Incus from Debian 13’s own archive. That gives you the 6.0 LTS series. If you want the newer feature releases, use the Zabbly repository instead.

   ```
   apt install incus
   # optional, for virtual machines (pve-qemu-kvm was removed in section 2):
   apt install qemu-system-x86 ovmf
   ```

   If apt offers to remove any Proxmox leftovers that conflict with the Debian LXC or QEMU packages, accept it. If it offers to remove anything kernel- or ZFS-related, decline.
2. Make the Incus daemon start at every boot. Out of the box it is socket-activated and starts at boot only when instances need it, so on a host with no instances incusbr0 is never created. Enabling incus.service doesn’t fix that, because the unit has no boot target of its own. Add it to multi-user.target directly:

   ```
   systemctl add-wants multi-user.target incus.service && systemctl start incus.service
   ```
3. Create an empty ZFS dataset for Incus storage on the existing pool:

   ```
   zfs create rpool/incus
   ```

   If your root disk isn’t ZFS, create a dedicated pool on other disks first (for example `zpool create tank mirror /dev/disk/by-id/... /dev/disk/by-id/...`), then use `tank/incus`.
4. Optionally, add your admin user to the `incus-admin` group: `usermod -aG incus-admin <user>`.

## 4. Configure the four-NIC bond with ifupdown

The bond is defined in `/etc/network/interfaces` with no IP address, because Incus will attach it to `incusbr0`. Proxmox installs ifupdown2, a reimplementation of ifupdown that reads the same file. The stanza below also works with classic ifupdown.

1. Back up the current file: `cp /etc/network/interfaces /root/interfaces.pve`
2. Replace `/etc/network/interfaces` with this. **Write the file now but don’t apply it yet.** Applying it takes the host off the network until section 6 is done.

   ```
   auto lo
   iface lo inet loopback
   
   auto enp1s0f0
   iface enp1s0f0 inet manual
   
   auto enp1s0f1
   iface enp1s0f1 inet manual
   
   auto enp1s0f2
   iface enp1s0f2 inet manual
   
   auto enp1s0f3
   iface enp1s0f3 inet manual
   
   auto bond0
   iface bond0 inet manual
       bond-slaves enp1s0f0 enp1s0f1 enp1s0f2 enp1s0f3
       bond-mode 802.3ad
       bond-miimon 100
       bond-lacp-rate fast
       bond-xmit-hash-policy layer3+4
       # Keep bond0 free of IPv6 addresses (SLAAC). Incus refuses to bridge an
       # interface that has a global address; bridged IPv6 traffic is unaffected.
       post-up sysctl -w net.ipv6.conf.bond0.disable_ipv6=1
   
   source /etc/network/interfaces.d/*
   ```

   The `vmbr0` stanza is gone, and so is the host IP. Both move to Incus in sections 5 and 6.
3. Optional: switch to classic ifupdown. This replaces ifupdown2. Do it now, while the network still works:

   ```
   apt install ifupdown ifenslave
   ```

   With classic ifupdown, apply the bond in section 5 by rebooting instead of with `ifreload -a`.

Bond modes if LACP isn’t possible:

| bond-mode | Switch config needed | Notes |
| --- | --- | --- |
| 802.3ad | LACP port-channel on all four ports | Recommended. Aggregates bandwidth across flows and detects failed links. |
| balance-alb | None | Load-balances both directions without switch support. Some switches handle the MAC changes poorly. |
| active-backup | None | One link active at a time. Simplest and most compatible, but no extra bandwidth. |

## 5. Write the Incus preseed for the managed bridge

The interactive `incus admin init` can’t attach a bond, so this runbook uses a preseed file. In one step it creates the storage pool, the managed bridge `incusbr0` with `bond0` as its uplink, and the default profile. Write the file now; you apply it in section 6.

Save as `/root/incus-preseed.yaml`:

```
config: {}
storage_pools:
- name: default
  driver: zfs
  config:
    source: rpool/incus
networks:
- name: incusbr0
  type: bridge
  config:
    bridge.external_interfaces: bond0
    ipv4.address: 192.168.1.10/24
    ipv4.nat: "false"
    ipv4.firewall: "false"
    ipv4.dhcp: "true"
    ipv4.dhcp.ranges: 192.168.1.100-192.168.1.199
    ipv4.dhcp.gateway: 192.168.1.1
    raw.dnsmasq: dhcp-option=option:dns-server,192.168.1.1
    ipv6.address: none
    dns.mode: none
profiles:
- name: default
  devices:
    root:
      type: disk
      path: /
      pool: default
    eth0:
      type: nic
      name: eth0
      network: incusbr0
```

What the network keys do:

| Key | Value | Why |
| --- | --- | --- |
| bridge.external\_interfaces | bond0 | Makes the bond a port of the Incus bridge, so instances sit directly on the LAN |
| ipv4.address | 192.168.1.10/24 | The host’s own LAN address, placed on the bridge |
| ipv4.dhcp | true | Incus’s dnsmasq hands out addresses to instances |
| ipv4.dhcp.ranges | 192.168.1.100-192.168.1.199 | The pool instances get addresses from. It must not include the host IP, the gateway or any statically addressed device on the LAN |
| ipv4.dhcp.gateway | 192.168.1.1 | Instances route straight to the LAN gateway. Without this, Incus would advertise the host as their gateway |
| raw.dnsmasq | dhcp-option=option:dns-server,192.168.1.1 | Gives instances a DNS server. With dns.mode none the host doesn’t answer DNS itself |
| ipv4.nat | false | Instances use real LAN addresses, so no masquerading |
| ipv4.firewall | false | Incus adds no nftables rules for this bridge |
| ipv6.address / dns.mode | none | No Incus-run IPv6 router advertisements or DNS on the LAN |

**The DHCP server answers on the whole LAN segment, not just for instances.** Because bond0 is a port of the bridge, any device on that LAN or VLAN can get a lease from Incus. Section 7 adds a filter that stops this, and you need it whenever more than one Incus server shares the segment. Make sure no other DHCP server serves this segment, or the two will hand out conflicting leases. Also keep the range clear of addresses that devices configure on themselves by hand, which dnsmasq can’t see. Incus DHCP reservations (ipv4.address on an instance NIC) are fine, because dnsmasq knows about them and won’t lease them to anyone else. If the LAN already has a DHCP server, set `ipv4.dhcp: "false"` and drop the three DHCP-related keys.

If your gateway is outside the host’s subnet (the `onlink` case in section 6), Incus still advertises it. Some DHCP clients won’t install a default route to an off-subnet gateway, though, so test with the images you use.

To do it without a preseed, run `incus admin init` and answer **no** to both “create a new local network bridge” and “use an existing bridge or host interface”. Then run the equivalent command:

```
incus network create incusbr0 bridge.external_interfaces=bond0 \
  ipv4.address=192.168.1.10/24 ipv4.nat=false ipv4.firewall=false \
  ipv4.dhcp=true ipv4.dhcp.ranges=192.168.1.100-192.168.1.199 \
  ipv4.dhcp.gateway=192.168.1.1 \
  raw.dnsmasq="dhcp-option=option:dns-server,192.168.1.1" \
  ipv6.address=none dns.mode=none
incus profile device add default eth0 nic network=incusbr0 name=eth0
```

## 6. Add the default route, then cut over at the console

Incus puts the host’s address on `incusbr0`, but it never adds a default gateway. A one-shot systemd unit does that after Incus has brought the bridge up.

1. Create `/etc/systemd/system/incusbr0-gateway.service`:

   ```
   [Unit]
   Description=Default route via the Incus bridge incusbr0
   Wants=incus.service
   After=incus.service
   
   [Service]
   Type=oneshot
   RemainAfterExit=yes
   # Wait up to 60 s for Incus to create the bridge, then add the route.
   ExecStart=/bin/sh -c 'for i in $(seq 60); do ip -4 addr show dev incusbr0 | grep -q inet && break; sleep 1; done; ip route replace default via 192.168.1.1 dev incusbr0'
   
   [Install]
   WantedBy=multi-user.target
   ```
2. Check that `/etc/resolv.conf` still lists your DNS server, for example `nameserver 192.168.1.1`. Proxmox writes it statically, so it survives the change. Also check that `/etc/hosts` maps the hostname to 192.168.1.10.
3. Enable the unit: `systemctl daemon-reload && systemctl enable incusbr0-gateway.service`
4. **At the console**, enable the switch port-channel, then cut over:

   ```
   ifreload -a                                 # brings up bond0, removes vmbr0 (classic ifupdown: reboot instead)
   cat /proc/net/bonding/bond0                 # all four slaves up, LACP partner MAC filled in
   incus admin init --preseed < /root/incus-preseed.yaml
   systemctl start incusbr0-gateway.service
   ping -c3 192.168.1.1 && ping -c3 debian.org
   ```

   If `ifreload -a` leaves `vmbr0` behind, remove it with `ip link del vmbr0`, or reboot.
5. Reboot once and confirm the host comes back on 192.168.1.10 with no manual steps. Do this from the console, so you can watch.

## 7. Keep Incus DHCP on this server only

An nftables filter on the bridge stops this server’s dnsmasq from answering DHCP requests that arrive over bond0, and stops this server’s instances’ DHCP requests from leaving over bond0. Each server then leases addresses only to its own containers and VMs. Do this on every Incus server that shares the LAN segment; otherwise their DHCP servers answer each other’s instances. Instances still reach the LAN normally, because only DHCP requests (UDP port 67) are filtered.

1. Install nftables if it isn’t already there: `apt install nftables`
2. Create `/etc/nftables.d/incus-dhcp-isolate.nft`. Create the folder first with mkdir -p /etc/nftables.d. The first two lines make the file safe to load again without duplicating rules:

   ```
   table bridge incus_dhcp_isolate {}
   delete table bridge incus_dhcp_isolate
   
   table bridge incus_dhcp_isolate {
     chain input {
       type filter hook input priority 0; policy accept;
       # Don't let this server's dnsmasq answer DHCP requests from the LAN
       iifname "bond0" udp dport 67 drop
     }
     chain forward {
       type filter hook forward priority 0; policy accept;
       # Don't let local instances' DHCP requests reach other servers
       oifname "bond0" udp dport 67 drop
     }
   }
   ```
3. Edit `/etc/nftables.conf`. Comment out the `flush ruleset` line, so that restarting nftables doesn’t wipe the rules Incus manages. Then add this line at the end:

   ```
   include "/etc/nftables.d/*.nft"
   ```
4. Load the rules now and at every boot:

   ```
   mkdir -p /etc/nftables.d
   nft -c -f /etc/nftables.conf      # syntax check only
   systemctl enable --now nftables
   nft list table bridge incus_dhcp_isolate
   ```
5. Confirm that only this server answers its own instances. While a container starts, watch the uplink:

   ```
   tcpdump -ni bond0 port 67 or port 68
   ```

   You should see no DHCP traffic from local instances leave bond0. Requests from other servers’ instances still arrive, but this host doesn’t reply to them.

If an instance is migrated from another server, create its DHCP reservation (ipv4.address on its NIC) on the destination server. That server’s dnsmasq is now the only one that will answer it.

## 8. Verify and troubleshoot

Run these checks after a reboot, once sections 6 and 7 are done:

```
cat /proc/net/bonding/bond0          # Mode 802.3ad, 4 slaves "up", same Aggregator ID
bridge link show master incusbr0     # bond0 listed as a port
ip -br addr show incusbr0            # 192.168.1.10/24
ip route                             # default via 192.168.1.1 dev incusbr0
incus network show incusbr0          # managed: true, external_interfaces: bond0
incus storage list                   # default, zfs, rpool/incus
incus launch images:debian/13 t1
incus list t1                        # t1 has an address from the ipv4.dhcp.ranges pool
incus network list-leases incusbr0   # t1's lease is listed
```

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Partner MAC in /proc/net/bonding/bond0 is 00:00:00:00:00:00 | Switch ports aren’t in an LACP port-channel | Configure LACP on the switch, or change bond-mode (section 4) |
| Preseed fails with “Only unconfigured network interfaces can be bridged” | bond0 has an IP address, often an IPv6 address from SLAAC | Check `ip addr show bond0`, confirm the `post-up sysctl` line ran, then `ip addr flush dev bond0` |
| No network after reboot | Incus daemon didn’t start, or the gateway unit ran too early | `systemctl status incus incusbr0-gateway`, then `journalctl -u incus` |
| Instances get no address | ipv4.dhcp is off, dnsmasq isn’t running, another DHCP server answered first, or the instance NIC isn’t on incusbr0 | `incus config show t1 --expanded`; incus network list-leases incusbr0; pgrep -a dnsmasq |
| Need the host online while Incus is broken | The host IP depends on Incus | At the console: `ip link set bond0 nomaster`, `ip addr add 192.168.1.10/24 dev bond0`, `ip route add default via 192.168.1.1` |

If you’d rather the host’s own address didn’t depend on the Incus daemon, use a different design. Define a `br0` bridge over `bond0` in `/etc/network/interfaces`, give it the host IP and gateway there, and attach instances with `nictype=bridged parent=br0`. That bridge is unmanaged, so you lose Incus-side features like ACLs and network forwards on it.

## Sources

- [Proxmox VE 9.3 release announcement](https://forum.proxmox.com/posts/876710/)
- [Proxmox APT hook that guards proxmox-ve removal](https://pve.proxmox.com/pipermail/pve-devel/2018-March/031322.html)
- [Proxmox forum: uninstalling proxmox-ve and keeping kernel updates](https://forum.proxmox.com/goto/post?id=790814)
- [Incus: how to initialise (preseed)](https://linuxcontainers.org/incus/docs/main/howto/initialize/)
- [Incus: bridge network reference](https://linuxcontainers.org/incus/docs/main/reference/network_bridge)
