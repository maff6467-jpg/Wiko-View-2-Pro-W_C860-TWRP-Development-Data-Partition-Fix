Wiko View2 Pro (W_C860) — Unofficial TWRP Development

<p align="center">
  <strong>Community TWRP Development Project</strong><br>
  Dedicated to the Wiko View2 Pro (W_C860)
</p><p align="center">
  <img src="https://img.shields.io/badge/Device-W_C860-blue" />
  <img src="https://img.shields.io/badge/Recovery-TWRP-orange" />
  <img src="https://img.shields.io/badge/Android-8.0.0-orange" />
  <img src="https://img.shields.io/badge/Status-Data%20support%20in%20development-yellow" />
</p>Project Overview

This repository contains an unofficial TWRP development project for the Wiko View2 Pro (W_C860).

The main goal is to complete and verify support for the "/data" partition, including correct partition detection, mounting, filesystem handling, and encryption compatibility where possible.

An existing recovery image, "twrp_c860_v2.img", is included in this repository. The project owner has reported that it boots on the target device. However, the available project history contains earlier warnings about incomplete testing. Therefore, boot reliability, basic recovery functionality, and image safety should be independently confirmed before anyone relies on or flashes this image.

Important: This is a development project, not an officially supported TWRP release. The current priority is investigating and completing "/data" support.

Current Project Status

Component| Status
Existing recovery image| Available in the repository
Recovery boot| Reported to boot by the project owner; needs reproducible verification
Basic recovery functions| Require further testing and documentation
"/data" partition mounting| Under investigation
Filesystem support| Needs verification against stock firmware
Encryption / decryption| Not yet confirmed
Backup and restore of "/data"| Not yet confirmed
Safe installation and recovery procedure| Needs verification and documentation

These statuses deliberately distinguish owner-reported results from independently verified functionality. No claim is made that all recovery features currently work.

Device Information

Property| Information
Manufacturer| Wiko
Model| Wiko View2 Pro
Device codename| "W_C860"
Board / device identifier| "W_C860" (as reported by the owner)
SoC| Qualcomm Snapdragon 450
Platform identifier| "SDM450" (shown by the owner's device information application; low-level platform strings still need confirmation)
GPU| Qualcomm Adreno 506
Original Android version| Android 8.0 Oreo
Build ID| "OPR1.170623.032 release-keys"
Kernel| "3.18.71-perf"
Security patch| 2019-01-05

Device properties above are based on information supplied by the device owner. The exact board configuration and platform strings should be confirmed from device properties and stock firmware before making device-tree changes.

Official references:

- "Wiko View2 Pro technical specifications" (https://data.wikomobile.com/ft/2123-view2-pro.pdf)
- "Wiko View2 Pro user guide" (https://data.wikomobile.com/documents/fichiers/cdc21b96b4320fa3f29b6d0959b01b6d.pdf)

Existing Recovery Image

File: ""twrp_c860_v2.img"" (./twrp_c860_v2.img)

The image is provided for development and diagnostic purposes. The project owner has reported that it boots on a Wiko View2 Pro (W_C860), but its complete functionality and safety have not yet been independently established.

Do not treat this image as a verified, ready-to-flash release. Before testing it, confirm the exact device variant, partition layout, image provenance, and a reliable method of restoring the original stock firmware/recovery. Do not flash it on other devices.

Main Development Goal: Complete "/data" Support

The primary objective is to identify why "/data" is not yet fully supported and implement fixes based on diagnostic evidence.

1. Device Tree and Recovery Configuration

- Review the existing device tree and TWRP configuration.
- Confirm the correct Qualcomm platform and device-specific settings.
- Review and correct "recovery.fstab".
- Check compatibility with the actual Wiko stock firmware.

2. Partition Layout

- Identify the correct userdata block-device path.
- Verify partition names, sizes, and layout from the actual device.
- Confirm that the recovery uses the correct block device.

3. Filesystem and Mounting

- Identify the filesystem used by the stock "/data" partition.
- Verify that the recovery kernel and userspace support it.
- Investigate mount options and capture the exact mount errors.

4. Encryption and Decryption

- Determine whether the stock firmware uses full-disk encryption (FDE) or file-based encryption (FBE).
- Verify the encryption implementation used by this Android 8.0 firmware.
- Identify the required kernel, userspace, and vendor components.
- Do not assume an encryption type until the device's configuration has been inspected.

5. Kernel and Vendor Components

- Review kernel configuration and storage/filesystem drivers.
- Identify any missing libraries or vendor dependencies.
- Compare relevant components with the original stock firmware.
- Use other Snapdragon 450 devices only as technical references; do not copy their device-specific files without verifying compatibility.

6. Backup and Restore

- Verify whether TWRP can correctly back up and restore "/data".
- Confirm how encryption metadata and user data are handled.
- Test backup and restore only after the partition and encryption configuration are understood.

No specific root cause is claimed until diagnostic evidence confirms it.

Stock Firmware Information

The firmware package located by the project owner is named:

"Wiko_View_2_Pro_MSM8953_V109_040119_8.0_QPST.zip"

The package filename contains "MSM8953", while the owner's device information application reports "SDM450" / Snapdragon 450. The filename alone is not sufficient to establish the phone's actual SoC or board platform. The firmware contents and device properties must be checked before using files from this package in the recovery.

Diagnostic Information Requested

Developers willing to help can request or review the following information collected from the actual W_C860 device:

- TWRP "/tmp/recovery.log"
- Kernel log ("dmesg")
- Current recovery "recovery.fstab"
- Stock firmware fstab files
- Relevant "ro.crypto.*" properties
- Partition layout and block-device paths
- Device properties, including "ro.board.platform"
- Kernel configuration and version
- Build logs and relevant device-tree files

Please specify the exact commands and files required. Before posting logs publicly, remove personal information and sensitive identifiers.

Development Roadmap

- [x] Create an initial recovery image for W_C860.
- [ ] Reproduce and document recovery boot on the target device.
- [ ] Verify basic recovery functions.
- [ ] Collect recovery and kernel diagnostic logs.
- [ ] Confirm the partition layout and userdata block-device path.
- [ ] Identify the stock "/data" filesystem.
- [ ] Determine the stock encryption configuration (FDE/FBE, if enabled).
- [ ] Review and correct the device tree and "recovery.fstab".
- [ ] Implement fixes supported by diagnostic evidence.
- [ ] Build and test an updated recovery image.
- [ ] Verify "/data" mounting, decryption, backup, and restore.
- [ ] Document a tested and safe installation/recovery procedure.

Safety Notes

- Keep a copy of the original stock firmware and a known recovery method.
- Do not flash an unverified image or assume that a successful boot proves full functionality.
- Do not format "/data" as a shortcut for troubleshooting.
- Do not erase encryption metadata or perform destructive partition operations without understanding their consequences.
- Verify the target partition and device variant before any write operation.
- Test changes individually and preserve known-good files.

A recovery image that boots is not necessarily capable of mounting, decrypting, backing up, or restoring every partition.

Project Links

- "GitHub repository" (https://github.com/maff6467-jpg/Wiko-View-2-Pro-W_C860-TWRP-Development-Data-Partition-Fix)
- "Existing recovery image" (./twrp_c860_v2.img)
- "Open a GitHub issue to discuss development or contribute" (https://github.com/maff6467-jpg/Wiko-View-2-Pro-W_C860-TWRP-Development-Data-Partition-Fix/issues/new)
- "Official Wiko technical specifications" (https://data.wikomobile.com/ft/2123-view2-pro.pdf)

How to Contribute

If you have experience with TWRP, Qualcomm SDM450 / Snapdragon 450, Android 8.0, device trees, kernel configuration, or Android encryption, contributions are welcome.

Useful contributions include:

- Reviewing the existing device tree and recovery configuration.
- Analyzing logs from the actual device.
- Identifying the correct partition and filesystem configuration.
- Investigating encryption compatibility.
- Submitting tested fixes and documenting reproducible results.

Thank you to everyone willing to help bring reliable TWRP support to the Wiko View2 Pro (W_C860).