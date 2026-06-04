# Rocky Linux USB – Fixing Missing WiFi Plugin via Chroot

## Problem
After installing Rocky Linux 9.8 on a USB drive with LUKS encryption, WiFi would not work. `nmcli device wifi list` returned nothing, and `nmcli` showed `wlp2s0: unmanaged, plugin missing`.

The issue: the `NetworkManager-wifi` plugin was not installed during the minimal installation.

## Solution
Booted from an Ubuntu Live USB, unlocked the encrypted Rocky partition, chrooted into the Rocky installation, and installed the missing package.

### Steps Performed

#### 1. Identify the USB partitions
```bash
lsblk
```
- `sdb1`: 600M – EFI partition
- `sdb2`: 1G – `/boot`
- `sdb3`: 56.1G – LUKS encrypted root

#### 2. Decrypt the root partition
```bash
sudo cryptsetup luksOpen /dev/sdb3 rocky-root
```

#### 3. Mount the decrypted logical volumes
```bash
sudo mkdir -p /mnt/rocky
sudo mount /dev/mapper/rlm_empiricalconnections-root /mnt/rocky
sudo mount /dev/sdb2 /mnt/rocky/boot
sudo mount /dev/sdb1 /mnt/rocky/boot/efi
```

#### 4. Mount virtual filesystems
```bash
sudo mount --bind /dev /mnt/rocky/dev
sudo mount --bind /proc /mnt/rocky/proc
sudo mount --bind /sys /mnt/rocky/sys
sudo cp /etc/resolv.conf /mnt/rocky/etc/
```

#### 5. Chroot into Rocky
```bash
sudo chroot /mnt/rocky /bin/bash
```

#### 6. Install the missing WiFi plugin
```bash
dnf install -y NetworkManager-wifi
```

Installed packages:
- `NetworkManager-wifi`
- `iw`
- `wireless-regdb`
- `wpa_supplicant`

#### 7. Clean up
```bash
exit
sudo umount /mnt/rocky/dev
sudo umount /mnt/rocky/proc
sudo umount /mnt/rocky/sys
sudo umount /mnt/rocky/boot/efi
sudo umount /mnt/rocky/boot
sudo umount /mnt/rocky
sudo cryptsetup luksClose rocky-root
```

## Result
- Rocky Linux USB now has full WiFi functionality.
- `nmcli device wifi list` works.
- Can connect to networks via `nmtui` or `nmcli`.

## Lessons Learned
- Minimal Rocky Linux install does **not** include WiFi drivers/plugins by default.
- Encrypted LUKS partitions can be unlocked from any Linux live environment.
- Chroot is a powerful tool to repair non‑booting or broken Linux installations without reinstalling.
- Always keep the encryption passphrase – without it, the data is gone.

## Commands Reference
```bash
# Unlock LUKS partition
cryptsetup luksOpen /dev/sdX3 my-root

# Mount LVM volumes inside encrypted container
mount /dev/mapper/rl-root /mnt/rocky

# Chroot into existing install
chroot /mnt/rocky /bin/bash

# Install missing packages from inside chroot
dnf install -y NetworkManager-wifi
```

## Related
- [Rocky Linux Installation on USB] – persistence and encryption choices
- [Network Troubleshooting] – WiFi plugin missing diagnosis

---
*Fixed without reinstalling – a real sysadmin move.*
