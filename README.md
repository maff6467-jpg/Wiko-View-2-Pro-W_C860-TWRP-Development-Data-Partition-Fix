Wiko View 2 Pro (W_C860) — TWRP Development

<p align="center">
  **Community TWRP Development Project**
  <br>
  Dedicated to the Wiko View 2 Pro (W_C860)
</p><p align="center">
  <img src="https://img.shields.io/badge/Device-W_C860-blue" />
  <img src="https://img.shields.io/badge/Recovery-TWRP-success" />
  <img src="https://img.shields.io/badge/Android-8.0.0-orange" />
  <img src="https://img.shields.io/badge/Development-Active-yellow" />
</p>Project Overview

This project focuses on TWRP recovery development for the Wiko View 2 Pro (W_C860).

The recovery image included in this repository has been tested on the actual target device by the project owner. It successfully boots and works on the device.

The remaining development task is to investigate and complete support for the "/data" partition.

«Important: The recovery image is tested and working on the W_C860. The incomplete part is "/data" support, not basic device compatibility.»

---

Current Project Status

Component| Status
TWRP recovery image| Tested and working
Device compatibility| Confirmed by project owner
Recovery boot| Working
Basic recovery operation| Working
"/data" partition support| Still under development
Encryption / decryption| Requires further verification
Backup and restore of "/data"| Requires further verification

These statuses distinguish confirmed device testing from functionality that still needs investigation.

Device Specifications

Property| Information
Manufacturer| Wiko
Model| Wiko View 2 Pro
Device codename| "W_C860"
Board| "W_C860"
SoC| Qualcomm Snapdragon 450
Platform| Qualcomm
Android version| 8.0.0 Oreo
Build ID| "OPR1.170623.032 release-keys"
Kernel| "3.18.71-perf"
Security patch| 2019-01-05

Device information is based on properties reported by the device owner.

---

Recovery Download

"twrp_c860_v2.img"

The recovery image provided in this repository has been tested on the Wiko View 2 Pro (W_C860).

Download: "twrp_c860_v2.img" (./twrp_c860_v2.img)

Before flashing:

- Confirm that your device is the Wiko View 2 Pro (W_C860).
- Back up important data.
- Make sure you have a suitable stock firmware recovery method.
- Understand the risks of modifying recovery partitions.

Do not flash this image on other devices.

---

Main Development Focus: "/data" Partition

The primary objective is to complete and verify "/data" partition functionality.

The investigation includes:

1. Partition Layout

- Verify the device partition table.
- Confirm the correct block-device path.
- Inspect the recovery fstab configuration.

2. Filesystem and Mounting

- Identify the stock "/data" filesystem.
- Check filesystem support in the recovery environment.
- Investigate mount options and exact mount errors.

3. Encryption and Decryption

- Identify the stock firmware encryption configuration.
- Verify compatibility with the device's encryption implementation.
- Check required kernel and userspace components.

4. Kernel and Vendor Support

- Inspect relevant kernel configuration.
- Verify storage and filesystem drivers.
- Compare required vendor components with the stock firmware.

No specific root cause is claimed until diagnostic evidence confirms it.

---

Diagnostic Information Needed

To continue development, the following information is useful:

- TWRP recovery log: "/tmp/recovery.log"
- Kernel log: "dmesg"
- Recovery fstab
- Stock firmware fstab files
- Relevant "ro.crypto.*" properties
- Partition layout information
- Build logs, when investigating build issues

Please remove personal information and sensitive device identifiers before sharing logs publicly.

---

Development Roadmap

- [x] Create a TWRP recovery image for W_C860.
- [x] Test the recovery image on the target device.
- [x] Confirm that the recovery boots and works.
- [ ] Investigate "/data" partition limitations.
- [ ] Collect and analyze recovery logs.
- [ ] Verify partition and filesystem configuration.
- [ ] Investigate encryption and decryption support.
- [ ] Implement evidence-based fixes.
- [ ] Build and test an updated recovery image.
- [ ] Document verified "/data" functionality.

---

Important Safety Notes

- Keep a copy of the original working recovery image.
- Always make backups before experimenting.
- Do not format "/data" as a troubleshooting shortcut.
- Do not erase encryption metadata without understanding the consequences.
- Test modifications individually.
- Keep previous working builds available.

A successful recovery boot does not automatically mean that every recovery feature is functional.

---

Project Links

- GitHub Repository: "Wiko View 2 Pro W_C860 TWRP Development" (https://github.com/maff6467-jpg/Wiko-View-2-Pro-W_C860-TWRP-Development-Data-Partition-Fix)
- Recovery Image: "twrp_c860_v2.img" (./twrp_c860_v2.img)
- Wiko View 2 Pro Technical Sheet: "Official Technical PDF" (https://data.wikomobile.com/ft/2123-view2-pro.pdf)

---

Final Status

The "twrp_c860_v2.img" recovery image is tested and working on the project owner's Wiko View 2 Pro (W_C860).

The current development challenge is completing and verifying "/data" partition support.

Contributions, diagnostic logs, technical findings, and tested fixes are welcome.