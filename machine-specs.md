# Machine specs – Toshiba Satellite C50-B

Recorded 2026-12-13 on Linux Mint 22.3.

## Summary

| | |
|---|---|
| **System** | Toshiba Satellite C50-B (PSCLUC-009001), board ZSWAA |
| **Firmware** | Toshiba UEFI 1.40 (2014-11-27) |
| **Distro** | Linux Mint 22.3 "Zena", kernel 7.0.0-44-generic, x86_64 |
| **CPU** | Intel Core i3-4005U — 2 cores / 4 threads, 1.7 GHz max / 800 MHz min, Haswell-ULT |
| **RAM** | 5.7 GiB total (~4.5 GiB available), 2 GiB swap |
| **GPU** | Intel Haswell-ULT integrated graphics (i915 driver, Mesa 25.2.8, llvmpipe) |
| **Disk** | 698.6 GB Toshiba MQ01ABD075 HDD (rotational) |
| **Optical** | TSSTcorp SU-208FB DVD-RW drive |
| **Display** | 1366x768, X.org 1.21.1.11 |
| **Network** | Realtek RTL810xE ethernet, Qualcomm Atheros AR9565 Wi-Fi |
| **Bluetooth** | Toshiba BT 4.0 |
| **Audio** | Intel 8 Series HD Audio, PipeWire 1.0.5 |
| **Battery** | BAT1, 37.0 Wh at 100%, health ~96% |

## Storage layout

| Device | Size | Filesystem | Mount | Used |
|---|---|---|---|---|
| /dev/sda1 | 512 MB | vfat | /boot/efi | 6.2 MB |
| /dev/sda2 | 698.1 GB | ext4 | / | 23 GB (4%) |

## Notes

- Low-spec dual-core Haswell laptop with a spinning disk and no dedicated
  GPU; that is the main performance constraint.
- Battery condition is still good (~96% of design capacity).
- Wi-Fi (ath9k) is in use; ethernet was down at the time of recording.
