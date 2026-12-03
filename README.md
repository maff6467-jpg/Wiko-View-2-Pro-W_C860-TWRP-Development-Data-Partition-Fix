Wiko View 2 Pro (W_C860) — TWRP Recovery Development

A community development project for TWRP recovery on the Wiko View 2 Pro (W_C860), with a focus on completing and documenting "/data" partition support.

Project status

Recovery image: Device-tested and confirmed working by the project owner.

The image "twrp_c860_v2.img" has been tested on the target Wiko View 2 Pro (W_C860) device. The project owner confirms that the recovery boots and works on the device, and that device compatibility has been verified through testing.

Remaining issue: "/data" partition support is incomplete.

The main development goal is to investigate and resolve the remaining "/data" partition issue. Its exact cause and the complete range of affected operations still need to be documented using recovery logs and device evidence.

«Important: The recovery's successful boot and basic operation do not automatically prove that "/data" mounting, encryption/decryption, backup, and restore are fully functional.»

1. Device information

Item| Information
Manufacturer| Wiko
Model| Wiko View 2 Pro
Device name| "W_C860"
Board name| "W_C860"
SoC| Qualcomm Snapdragon 450
Platform| Qualcomm
Original Android version| Android 8.0.0 Oreo
Build ID| "OPR1.170623.032 release-keys"
Kernel| "3.18.71-perf"
Security patch| "2019-01-05"

Device properties were reported by the device owner. Hardware and firmware details should be checked against the actual device before making low-level changes.

2. Available recovery image

File| Description
"twrp_c860_v2.img"| TWRP recovery image tested on the W_C860 by the project owner

The image is provided for development and testing purposes.

Before using any recovery image, make sure you have:

- The correct target device: Wiko View 2 Pro (W_C860).
- A reliable backup of important data.
- A recovery or restore method appropriate for your device.
- A clear understanding of the risks of modifying recovery or boot partitions.

Do not use this image on other devices merely because they have a Qualcomm processor.

3. Main development goal: "/data"

The remaining work is focused on investigating and improving "/data" support.

The investigation should cover:

Partition layout

- Verify the actual partition table and block-device paths.
- Check the "/data" entry in the recovery fstab.
- Confirm that the recovery points to the correct data partition.

Filesystem and mounting

- Identify the filesystem used by the stock system.
- Review mount options and filesystem support.
- Capture the exact mount error from recovery logs.

Encryption and decryption

- Determine the encryption configuration used by the stock firmware.
- Check whether the recovery supports the device's encryption method.
- Verify the required libraries, services, and kernel support.

Kernel and vendor components

- Review the recovery kernel configuration.
- Check required storage, filesystem, and encryption components.
- Verify that vendor files match the actual device firmware.

No specific cause should be assumed until it is supported by evidence.

4. Evidence needed for further development

Useful diagnostic material includes:

- TWRP "/tmp/recovery.log".
- Recovery "dmesg" output.
- The device's recovery fstab.
- Stock firmware fstab files, if available.
- Relevant "ro.crypto.*" properties.
- Partition layout information.
- Complete build logs when investigating build-related errors.

Remove personal information and device identifiers before publishing logs.

5. Development principles

- Preserve the working recovery image.
- Keep original files and backups before making changes.
- Investigate the actual cause before changing fstab, kernel settings, or vendor files.
- Make small, traceable changes.
- Document each change and its test results.
- Distinguish confirmed results from assumptions and unfinished work.
- Do not format "/data" or erase encryption metadata as a shortcut for troubleshooting.

6. Current limitations

The recovery image has been confirmed to boot and work on the project owner's W_C860 device.

However, "/data" support is not yet considered complete. The exact remaining limitation, its root cause, and the status of encryption/decryption and backup/restore require further verification.

A successful boot must not be confused with complete recovery functionality.

7. Project roadmap

1. Preserve the currently working "twrp_c860_v2.img".
2. Collect recovery logs related to "/data".
3. Inspect the device tree and recovery fstab.
4. Compare recovery configuration with the stock firmware.
5. Identify the actual cause of the "/data" issue.
6. Apply the smallest justified correction.
7. Build a new image while keeping the previous working version.
8. Test the new image on the W_C860.
9. Document the results, including any remaining limitations.

8. Project references

- Repository: https://github.com/maff6467-jpg/Wiko-View-2-Pro-W_C860-TWRP-Development-Data-Partition-Fix
- Wiko View2 Pro technical sheet: https://data.wikomobile.com/ft/2123-view2-pro.pdf

---

Project status summary: "twrp_c860_v2.img" is a device-tested working recovery image according to the project owner. Development is continuing to complete "/data" partition support.