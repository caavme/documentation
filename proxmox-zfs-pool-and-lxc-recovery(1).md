# Proxmox ZFS Pool and LXC Recovery Runbook

This guide walks through restoring existing ZFS pools, Proxmox storage definitions, LXC containers, and VM disks after reinstalling Proxmox VE on a new boot drive.

It is written for a common recovery scenario:

- Proxmox VE was reinstalled on a new OS disk.
- Existing ZFS data disks were left intact.
- `zpool import` can still see the old pools.
- VM and container configuration files under `/etc/pve/` may be missing because the old Proxmox OS install was lost.

> **Important:** This guide is for importing existing ZFS pools. It is not for creating new pools, wiping disks, or repairing severely damaged pools.

---

## Placeholder Values

Replace these placeholders with values from your environment.

| Placeholder | Meaning | Example |
|---|---|---|
| `<DATA_POOL>` | ZFS pool containing VM/LXC disks | `tank`, `data`, `rpool-data` |
| `<BACKUP_POOL>` | ZFS pool or dataset containing backups | `backup`, `tank-backup` |
| `<NODE_NAME>` | Current Proxmox node name | `pve`, `pve-storage` |
| `<BRIDGE>` | Proxmox Linux bridge | `vmbr0` |
| `<CTID>` | LXC container ID | `100`, `127` |
| `<VMID>` | QEMU VM ID | `104`, `200` |
| `<GATEWAY>` | Network gateway | `192.168.1.1` |
| `<STATIC_IP/CIDR>` | Static container IP with subnet | `192.168.1.100/24` |
| `<VLAN_ID>` | Optional VLAN tag for the container interface | `20` |

Confirm your node name with:

```bash
hostname
ls /etc/pve/nodes
```

Use the exact node name returned by Proxmox.

---

## Safety Rules

Do **not** run destructive storage commands during recovery unless you are completely certain you intend to destroy data.

Avoid these commands during recovery:

```bash
zpool create
zpool destroy
zpool labelclear
wipefs
sgdisk --zap-all
rm -rf /<pool-mountpoint>
zpool upgrade
zpool import -F
zpool import -X
```

The normal recovery flow is:

1. Identify the pools.
2. Import read-only first.
3. Verify data is visible.
4. Export and re-import read/write.
5. Add Proxmox storage definitions.
6. Recreate LXC and VM config files.
7. Start services one at a time.

---

## Step 1 — Confirm the Disks Are Visible

List disks, filesystems, and device identifiers:

```bash
lsblk -o NAME,SIZE,FSTYPE,TYPE,MOUNTPOINT,MODEL,SERIAL
```

Then ask ZFS which pools are importable:

```bash
zpool import
```

You may see a message similar to:

```text
status: The pool was last accessed by another system.
action: The pool can be imported using its name or numeric identifier and the '-f' flag.
```

That is common after reinstalling Proxmox or moving disks to a new host. It means ZFS sees the pool but knows it was not cleanly exported from this exact system.

---

## Step 2 — Import Pools Read-Only First

Import the data pool without mounting datasets and without allowing writes:

```bash
zpool import -N -o readonly=on -f <DATA_POOL>
```

If you also have a backup pool:

```bash
zpool import -N -o readonly=on -f <BACKUP_POOL>
```

Verify pool health:

```bash
zpool status -v
```

List datasets and volumes:

```bash
zfs list -r <DATA_POOL>
zfs list -t volume -r <DATA_POOL>
```

If the pool status is `ONLINE` and your datasets are visible, continue.

---

## Step 3 — Re-Import Pools Read/Write

After verifying the pools are intact, export them:

```bash
zpool export <DATA_POOL>
zpool export <BACKUP_POOL>
```

If you do not have a backup pool, skip the second command.

Import normally:

```bash
zpool import -f <DATA_POOL>
zpool import -f <BACKUP_POOL>
```

Verify the pools are not read-only:

```bash
zpool get readonly <DATA_POOL>
zpool get readonly <BACKUP_POOL>
```

Expected result:

```text
readonly  off
```

Mount datasets:

```bash
zfs mount -a
```

Check mountpoints:

```bash
zfs get mountpoint -r <DATA_POOL>
zfs get mountpoint -r <BACKUP_POOL>
```

---

## Step 4 — Add the Data Pool to Proxmox Storage

Add the ZFS pool as Proxmox storage for VM disks and LXC root filesystems:

```bash
pvesm add zfspool <DATA_POOL> -pool <DATA_POOL> -content images,rootdir -nodes <NODE_NAME>
```

Example:

```bash
pvesm add zfspool data -pool data -content images,rootdir -nodes pve
```

Verify:

```bash
pvesm status
cat /etc/pve/storage.cfg
```

Expected storage entry:

```text
zfspool: <DATA_POOL>
        pool <DATA_POOL>
        content images,rootdir
        nodes <NODE_NAME>
```

### If the Storage Is Already Defined

If Proxmox reports that the storage is already defined, update the node assignment:

```bash
pvesm set <DATA_POOL> -nodes <NODE_NAME>
```

Then verify again:

```bash
pvesm status
cat /etc/pve/storage.cfg
```

You can also edit the file directly:

```bash
nano /etc/pve/storage.cfg
```

If the node name changed after reinstall, update:

```text
nodes old-node-name
```

to:

```text
nodes <NODE_NAME>
```

Restart the Proxmox status service:

```bash
systemctl restart pvestatd
pvesm status
```

---

## Step 5 — Add Backup Storage

If you have a separate backup ZFS pool or dataset, it is usually best added as a **Directory** storage, not as a `zfspool`, because Proxmox backups are files.

Check the backup pool mountpoint:

```bash
zfs get mountpoint -r <BACKUP_POOL>
```

If the backup pool is mounted at `/backup`, add it like this:

```bash
pvesm add dir <BACKUP_POOL> -path /backup -content backup,iso,vztmpl,snippets -nodes <NODE_NAME>
```

If it is mounted somewhere else, use the actual path.

Verify:

```bash
pvesm status
cat /etc/pve/storage.cfg
```

Expected entry:

```text
dir: <BACKUP_POOL>
        path /backup
        content backup,iso,vztmpl,snippets
        nodes <NODE_NAME>
```

If the storage already exists:

```bash
pvesm set <BACKUP_POOL> -nodes <NODE_NAME>
```

---

## Step 6 — Identify LXC Containers and QEMU VMs

Proxmox stores LXC containers and QEMU VM disks differently on ZFS.

| ZFS object name | Type | Proxmox tool |
|---|---|---|
| `subvol-<CTID>-disk-0` | LXC container root filesystem | `pct` |
| `vm-<VMID>-disk-0` | QEMU VM disk/zvol | `qm` |

List LXC container subvolumes:

```bash
zfs list -r <DATA_POOL> | grep subvol
```

Or:

```bash
zfs list -H -o name -r <DATA_POOL> | grep 'subvol-[0-9]\+-disk-0'
```

List VM zvols:

```bash
zfs list -t volume -r <DATA_POOL>
```

Do not attach a `subvol-*` dataset to a QEMU VM. A `subvol-*` dataset is for LXC containers only.

---

## Step 7 — Recreate One LXC Container Manually

Start with one container first. Do not mass-start everything immediately.

Assume the recovered dataset is:

```text
<DATA_POOL>/subvol-<CTID>-disk-0
```

Inspect the container filesystem:

```bash
cat /<DATA_POOL>/subvol-<CTID>-disk-0/etc/hostname
cat /<DATA_POOL>/subvol-<CTID>-disk-0/etc/os-release
stat -c '%u:%g %n' /<DATA_POOL>/subvol-<CTID>-disk-0
```

If ownership is similar to this:

```text
100000:100000
```

it was likely an **unprivileged** container.

If ownership is similar to this:

```text
0:0
```

it was likely a **privileged** container.

Create the LXC config:

```bash
nano /etc/pve/lxc/<CTID>.conf
```

### Example: Unprivileged Container

```text
arch: amd64
cores: 2
features: nesting=1
hostname: recovered-<CTID>
memory: 2048
net0: name=eth0,bridge=<BRIDGE>,hwaddr=02:00:00:00:01:00,ip=dhcp,type=veth
ostype: debian
rootfs: <DATA_POOL>:subvol-<CTID>-disk-0,size=8G
swap: 512
unprivileged: 1
```

### Example: Privileged Container

```text
arch: amd64
cores: 2
features: nesting=1
hostname: recovered-<CTID>
memory: 2048
net0: name=eth0,bridge=<BRIDGE>,hwaddr=02:00:00:00:01:00,ip=dhcp,type=veth
ostype: debian
rootfs: <DATA_POOL>:subvol-<CTID>-disk-0,size=8G
swap: 512
unprivileged: 0
```

Notes:

- `features: nesting=1` is useful for modern systemd-based containers.
- `hwaddr` should be present. Missing MAC addresses can cause Proxmox GUI network errors.
- `rootfs` must reference the existing recovered ZFS subvolume.
- `size=8G` should match or exceed the original container rootfs size. You can check size with `zfs list`.

### Static IP During Initial Container Setup

The examples above use DHCP so the container can be started quickly. To assign a static IP immediately, replace the `net0` line in the container config with this form:

```text
net0: name=eth0,bridge=<BRIDGE>,hwaddr=02:00:00:00:01:00,ip=<STATIC_IP/CIDR>,gw=<GATEWAY>,type=veth
```

Example:

```text
net0: name=eth0,bridge=vmbr0,hwaddr=02:00:00:00:01:00,ip=192.168.1.100/24,gw=192.168.1.1,type=veth
```

If the container belongs on a VLAN, include `tag=<VLAN_ID>`:

```text
net0: name=eth0,bridge=<BRIDGE>,hwaddr=02:00:00:00:01:00,ip=<STATIC_IP/CIDR>,gw=<GATEWAY>,type=veth,tag=<VLAN_ID>
```

Example with VLAN tagging:

```text
net0: name=eth0,bridge=vmbr0,hwaddr=02:00:00:00:01:00,ip=192.168.20.100/24,gw=192.168.20.1,type=veth,tag=20
```

You can also set or change the static IP later with `pct set`:

```bash
pct stop <CTID>
pct set <CTID> --net0 name=eth0,bridge=<BRIDGE>,hwaddr=02:00:00:00:01:00,ip=<STATIC_IP/CIDR>,gw=<GATEWAY>,type=veth
pct start <CTID>
```

---

## Step 8 — Start and Test the Container

Start the container:

```bash
pct start <CTID>
```

Check status:

```bash
pct status <CTID>
pct exec <CTID> -- hostname
pct exec <CTID> -- ip a
pct exec <CTID> -- systemctl is-system-running
```

Enter the container:

```bash
pct enter <CTID>
```

Inside the container, check services:

```bash
systemctl --failed
ip a
df -h
```

If startup fails:

```bash
pct start <CTID> --debug
journalctl -xe --no-pager | tail -100
```

---

## Step 9 — Set DHCP, Static IP, or VLAN

Use DHCP:

```bash
pct stop <CTID>
pct set <CTID> --net0 name=eth0,bridge=<BRIDGE>,hwaddr=02:00:00:00:01:00,ip=dhcp,type=veth
pct start <CTID>
```

Use a static IP:

```bash
pct stop <CTID>
pct set <CTID> --net0 name=eth0,bridge=<BRIDGE>,hwaddr=02:00:00:00:01:00,ip=<STATIC_IP/CIDR>,gw=<GATEWAY>,type=veth
pct start <CTID>
```

Use a VLAN tag:

```bash
pct stop <CTID>
pct set <CTID> --net0 name=eth0,bridge=<BRIDGE>,hwaddr=02:00:00:00:01:00,ip=<STATIC_IP/CIDR>,gw=<GATEWAY>,type=veth,tag=<VLAN_ID>
pct start <CTID>
```

Verify:

```bash
pct config <CTID>
pct exec <CTID> -- ip a
pct exec <CTID> -- ip route
```

---

## Step 10 — Generate Basic Configs for Multiple Containers

After manually recovering and testing one container, you can generate basic config files for all recovered `subvol-*` datasets.

> Review this before running it. It creates missing `/etc/pve/lxc/<CTID>.conf` files but skips IDs that already have config files.

Preview detected containers:

```bash
for ds in $(zfs list -H -o name -r <DATA_POOL> | grep 'subvol-[0-9]\+-disk-0'); do
  id=$(echo "$ds" | sed -E 's/.*subvol-([0-9]+)-disk-0/\1/')
  path="/<DATA_POOL>/subvol-${id}-disk-0"
  hostname=$(cat "$path/etc/hostname" 2>/dev/null || echo "recovered-$id")
  owner=$(stat -c '%u' "$path")
  echo "ID=$id HOSTNAME=$hostname OWNER=$owner DATASET=$ds"
done
```

Generate missing configs:

```bash
for ds in $(zfs list -H -o name -r <DATA_POOL> | grep 'subvol-[0-9]\+-disk-0'); do
  id=$(echo "$ds" | sed -E 's/.*subvol-([0-9]+)-disk-0/\1/')
  path="/<DATA_POOL>/subvol-${id}-disk-0"
  conf="/etc/pve/lxc/${id}.conf"

  if [ -f "$conf" ]; then
    echo "Skipping $id because $conf already exists"
    continue
  fi

  hostname=$(cat "$path/etc/hostname" 2>/dev/null | tr -d '[:space:]')
  if [ -z "$hostname" ]; then
    hostname="recovered-$id"
  fi

  owner=$(stat -c '%u' "$path")
  if [ "$owner" = "100000" ]; then
    unpriv="1"
  else
    unpriv="0"
  fi

  mac=$(printf '02:00:00:00:%02x:%02x' $((id / 256)) $((id % 256)))

  cat > "$conf" <<EOF_CONF
arch: amd64
cores: 2
features: nesting=1
hostname: $hostname
memory: 2048
net0: name=eth0,bridge=<BRIDGE>,hwaddr=$mac,ip=dhcp,type=veth
ostype: debian
rootfs: <DATA_POOL>:subvol-${id}-disk-0,size=8G
swap: 512
unprivileged: $unpriv
EOF_CONF

  echo "Created $conf"
done
```

The generated configs use DHCP by default. To generate static IP assignments instead, change the generated `net0` line inside the script from:

```text
net0: name=eth0,bridge=<BRIDGE>,hwaddr=$mac,ip=dhcp,type=veth
```

to a static pattern appropriate for your network. For example, to use the container ID as the final IP octet on `192.168.1.0/24`:

```text
net0: name=eth0,bridge=<BRIDGE>,hwaddr=$mac,ip=192.168.1.${id}/24,gw=192.168.1.1,type=veth
```

Only use that pattern if those IPs are actually valid and unused on your network. For VLAN-tagged containers, append `,tag=<VLAN_ID>`.

List recovered containers:

```bash
pct list
```

Start containers one at a time:

```bash
pct start <CTID>
pct status <CTID>
pct exec <CTID> -- hostname
pct exec <CTID> -- ip a
```

Do not start all containers at once until you have confirmed that network settings, IP addresses, memory limits, and storage mounts are correct.

---

## Step 11 — Recreate QEMU VM Configs

VM disks are ZFS volumes named like:

```text
<DATA_POOL>/vm-<VMID>-disk-0
```

List VM disks:

```bash
zfs list -t volume -r <DATA_POOL>
```

Create a new VM shell and attach the existing disk:

```bash
qm create <VMID> --name recovered-vm-<VMID> --memory 4096 --cores 2 --net0 virtio,bridge=<BRIDGE>
qm set <VMID> --scsihw virtio-scsi-single
qm set <VMID> --scsi0 <DATA_POOL>:vm-<VMID>-disk-0
qm set <VMID> --boot order=scsi0
```

For a VM with multiple disks:

```bash
qm create <VMID> --name recovered-vm-<VMID> --memory 4096 --cores 2 --net0 virtio,bridge=<BRIDGE>
qm set <VMID> --scsihw virtio-scsi-single
qm set <VMID> --scsi0 <DATA_POOL>:vm-<VMID>-disk-0
qm set <VMID> --scsi1 <DATA_POOL>:vm-<VMID>-disk-1
qm set <VMID> --scsi2 <DATA_POOL>:vm-<VMID>-disk-2
qm set <VMID> --boot order=scsi0
```

If the VM used UEFI, add OVMF and an EFI disk:

```bash
qm set <VMID> --bios ovmf
qm set <VMID> --efidisk0 <DATA_POOL>:1,efitype=4m,pre-enrolled-keys=1
```

If the VM used legacy BIOS, this may not be necessary.

---

## Step 12 — Common Issues

### Pool says it was last accessed by another system

Use `-f` during import only after confirming the disks are not attached to another running host:

```bash
zpool import -f <DATA_POOL>
```

### Proxmox GUI crashes when editing LXC network settings

Check the container config:

```bash
pct config <CTID>
```

Make sure `net0` includes a MAC address:

```text
net0: name=eth0,bridge=<BRIDGE>,hwaddr=02:00:00:00:01:00,ip=dhcp,type=veth
```

Fix with:

```bash
pct stop <CTID>
pct set <CTID> --net0 name=eth0,bridge=<BRIDGE>,hwaddr=02:00:00:00:01:00,ip=dhcp,type=veth
pct start <CTID>
```

### `qm set` fails with a `subvol-*` disk

A `subvol-*` dataset is an LXC root filesystem, not a QEMU VM disk. Use `pct`, not `qm`.

Correct:

```text
rootfs: <DATA_POOL>:subvol-<CTID>-disk-0,size=8G
```

Incorrect:

```bash
qm set <VMID> --scsi0 <DATA_POOL>:subvol-<CTID>-disk-0
```

### Container warns: `Systemd 255 detected. You may need to enable nesting.`

Stop the container and enable nesting:

```bash
pct stop <CTID>
pct set <CTID> -features nesting=1
pct start <CTID>
```

### Storage is defined but assigned to the wrong node

Check:

```bash
cat /etc/pve/storage.cfg
```

Update node assignment:

```bash
pvesm set <STORAGE_ID> -nodes <NODE_NAME>
```

Or edit manually:

```bash
nano /etc/pve/storage.cfg
systemctl restart pvestatd
pvesm status
```

---

## Step 13 — Final Verification

Check Proxmox storage:

```bash
pvesm status
```

Check ZFS health:

```bash
zpool status -v
```

List containers:

```bash
pct list
```

List VMs:

```bash
qm list
```

Check each recovered container:

```bash
pct status <CTID>
pct exec <CTID> -- hostname
pct exec <CTID> -- ip a
pct exec <CTID> -- systemctl --failed
```

Check each recovered VM:

```bash
qm config <VMID>
qm start <VMID>
```

After everything is visible and backed up, scrub the pools:

```bash
zpool scrub <DATA_POOL>
zpool scrub <BACKUP_POOL>
```

Monitor scrub progress:

```bash
zpool status -v
```

---

## Quick Reference

```bash
# Find importable pools
zpool import

# Import read-only first
zpool import -N -o readonly=on -f <DATA_POOL>

# Verify
zpool status -v
zfs list -r <DATA_POOL>
zfs list -t volume -r <DATA_POOL>

# Re-import read/write
zpool export <DATA_POOL>
zpool import -f <DATA_POOL>
zfs mount -a

# Add Proxmox ZFS storage
pvesm add zfspool <DATA_POOL> -pool <DATA_POOL> -content images,rootdir -nodes <NODE_NAME>

# Add backup directory storage
pvesm add dir <BACKUP_POOL> -path /backup -content backup,iso,vztmpl,snippets -nodes <NODE_NAME>

# List LXC datasets
zfs list -r <DATA_POOL> | grep subvol

# List VM zvols
zfs list -t volume -r <DATA_POOL>

# LXC config path
/etc/pve/lxc/<CTID>.conf

# VM config path
/etc/pve/qemu-server/<VMID>.conf
```

---

## Key Rule

```text
subvol-<CTID>-disk-0 = LXC container root filesystem = use pct
vm-<VMID>-disk-*     = QEMU VM disk/zvol           = use qm
```
