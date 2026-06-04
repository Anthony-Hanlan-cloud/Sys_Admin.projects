# Rocky Linux USB – Fixing Missing WiFi Plugin and dbus-broker

## Problem
After installing Rocky Linux 9.8 on a USB drive with LUKS encryption, WiFi would not work. `nmcli device wifi list` returned nothing, and `nmcli` showed `wlp2s0: unmanaged, plugin missing`.

The root cause was twofold:
1. The `NetworkManager-wifi` plugin was not installed during minimal installation.
2. The `dbus-broker` service failed to start with `Permission denied` and `Failed to locate executable` errors.

## Solution
Booted from an Ubuntu Live USB (later from the existing Ubuntu server), unlocked the encrypted Rocky partition, chrooted into the Rocky installation, and installed the missing packages. However, the dbus-broker issue persisted even after installation, requiring a reinstall from a live internet connection.

### Steps Performed

#### 1. Identify the USB partitions
```bash
lsblk
```
- `sdb1`: 600M – EFI partition
- `sdb2`: 1G – `/boot`
- `sdb3`: 56.1G – LUKS encrypted root

#### 2. Decrypt and mount
```bash
sudo cryptsetup luksOpen /dev/sdb3 rocky-root
sudo vgscan && sudo vgchange -ay
sudo mkdir -p /mnt/rocky
sudo mount /dev/mapper/rlm_empiricalconnections-root /mnt/rocky
sudo mount /dev/sdb2 /mnt/rocky/boot
sudo mount /dev/sdb1 /mnt/rocky/boot/efi
sudo mount --bind /dev /mnt/rocky/dev
sudo mount --bind /proc /mnt/rocky/proc
sudo mount --bind /sys /mnt/rocky/sys
sudo cp /etc/resolv.conf /mnt/rocky/etc/
sudo chroot /mnt/rocky /bin/bash
```

#### 3. Inside chroot (install packages)
```bash
dnf install -y NetworkManager-wifi wpa_supplicant dbus-daemon
systemctl enable NetworkManager
systemctl enable dbus-broker.service
```

### The dbus-broker Failure
After rebooting into Rocky, `dbus-broker` failed with:
```
Failed to locate executable /usr/bin/dbus-broker-launch: Permission denied
```

Despite the file being present and executable, the service would not start. This required a reinstall of `dbus-broker` with an active internet connection.

#### 4. Final fix (with internet on Rocky)
Once internet was obtained via Ethernet or USB tethering:
```bash
sudo dnf reinstall -y dbus-broker
sudo systemctl restart dbus-broker
sudo systemctl restart NetworkManager
```

## Result
- Rocky Linux USB now has full WiFi functionality.
- `dbus-broker` runs correctly.
- `nmcli device wifi list` works.
- Can connect to networks via `nmtui` or `nmcli`.

## Lessons Learned
- Minimal Rocky Linux install does **not** include WiFi drivers/plugins by default.
- Encrypted LUKS partitions can be unlocked from any Linux live environment.
- Chroot is powerful but has limitations – `systemctl start` does not work inside chroot.
- `dbus-broker` failures can be cryptic; reinstalling the package often fixes them.
- Always test service startup after a real boot, not just from chroot.

## Commands Reference
```bash
# Unlock LUKS
cryptsetup luksOpen /dev/sdX3 rocky-root

# Activate LVM
vgscan && vgchange -ay

# Mount root
mount /dev/mapper/rlm_empiricalconnections-root /mnt/rocky

# Chroot
chroot /mnt/rocky /bin/bash

# Install missing packages
dnf install -y NetworkManager-wifi wpa_supplicant

# Fix dbus-broker (with internet)
dnf reinstall -y dbus-broker
```

## Related
- [Rocky Linux Installation on USB](rocky-usb-install.md)
- [Network Troubleshooting](network-debug.md)

---
*Fixed after multiple attempts – a real sysadmin journey.*
