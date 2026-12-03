# Wiko View 2 Pro (W_C860) — TWRP Development & Data-Partition Investigation

> **Project status: EXPERIMENTAL / NOT FULLY TESTED.**  
> Any recovery image in this repository, including `twrp_c860_v2.img`, must be treated as **UNVERIFIED and NOT SAFE TO FLASH** until its origin, contents, device compatibility, boot behavior, partition handling, and data-decryption behavior have been independently checked.

## 1. Project purpose

This project aims to develop and validate a custom TWRP recovery for the **Wiko View 2 Pro (W_C860)**. The immediate priority is to diagnose the reported `/data` partition problem and identify its actual root cause before making changes. The project must not treat a successful compile as proof that the recovery is compatible with the phone.

The intended result is a recovery that boots on the exact device, identifies the correct partitions, mounts `/data` when supported, handles the device's actual encryption configuration, and performs backup/restore operations reliably without putting user data at risk.

## 2. Device information currently available

| Item | Current information | Status |
|---|---|---|
| Manufacturer / model | Wiko View 2 Pro | Confirmed by device identity and manufacturer documentation |
| Device / board name | `W_C860` | Reported from `getprop ro.product.device` and `getprop ro.product.board` |
| SoC | Qualcomm Snapdragon 450 (`SDM450`) | Listed in Wiko's official View2 Pro technical sheet |
| CPU / GPU | Octa-core Cortex-A53, 1.8 GHz / Adreno 506 | Manufacturer specification |
| Architecture | ARM64 | Previously identified for this build target; confirm from the actual boot/recovery environment |
| Original Android version | Android 8.0.0 Oreo | Reported from the device |
| Build display ID | `OPR1.170623.032 release-keys` | Reported from the device |
| Kernel | `3.18.71-perf` | Reported from the device |
| Security patch | `2019-01-05` | Reported from the device |
| RAM / internal storage | 4 GB / 64 GB | Manufacturer specification; exact storage layout still needs inspection |
| Bootloader state | Not conclusively established | Must be checked on the actual phone before any boot/flash test |

### Important platform-name discrepancy

A firmware archive previously identified by its filename as `Wiko_View_2_Pro_MSM8953_V109_040119_8.0_QPST.zip` contains the string `MSM8953`, while Wiko's official product sheet identifies the View 2 Pro chipset as **Snapdragon 450 / SDM450**. Do **not** assume that the filename proves the phone's SoC or that the archive is compatible. Verify the package contents, hardware ID, board configuration, and device identity before using it. The archive was reported to be about 1.5 GB, but its integrity and compatibility have not been established.

## 3. Repository and build context

- Earlier repository: `https://github.com/maff6467-jpg/W_C860_TWRP`
- A separate repository was subsequently created/planned for isolated data-partition work. Its visible name in the upload page was `Wiko-View-2-Pro-W_C860-TWRP-Development-Data-Partition-Fix`.
- Recovery image filename shown during upload: `twrp_c860_v2.img`.
- Build automation: GitHub Actions.
- Previous build attempts used the TWRP `android-9.0` line and a Qualcomm common tree on `android-9.0`.
- Previously mentioned source archives: `W_C860_twrp_device_tree_v3.zip` and `W_C860_blobs.tar.gz`. Their actual contents, provenance, completeness, and compatibility must be checked before relying on them.

The upload screenshot showed the image upload in progress. Unless a successful commit is visible in the repository, do not describe that upload as completed.

## 4. Reported build errors and warnings

The following messages appeared in previous build attempts and need to be checked against the **complete, current** logs:

1. `libcryptfs_hw_intermediates/export_includes` was reported missing.
2. Warning: `device/wiko/W_C860/omni.dependencies` was not found.
3. Earlier logs/screenshots also showed dependency, Qualcomm common-tree, linker/overlay, and vendor-blob checks. Their final status and relevance must be read from the full logs rather than inferred from partial screenshots.

These build-system messages are not, by themselves, proof of the `/data` failure. Keep build failures separate from runtime recovery failures unless evidence connects them.

## 5. Main investigation: `/data`

Do not guess the cause. First identify the exact symptom and collect evidence. Investigate the following areas:

### Partition identification and layout
- Determine the actual partition table and block-device paths on this device.
- Verify the `/data` block-device mapping in the recovery fstab.
- Check whether the device uses a by-name path, a logical/dynamic partition, or another layout; do not assume one.
- Compare the recovery configuration with the stock boot/recovery/vendor configuration and firmware partition metadata.

### Filesystem and mounting
- Identify the real `/data` filesystem from device evidence.
- Check fstab flags, filesystem support in the recovery kernel, required fsck/tools, mount options, and encryption-related flags.
- Capture the exact mount error and kernel messages. Do not change filesystem type or format the partition as an experiment.

### Encryption and decryption
- Establish whether the stock system uses file-based encryption (FBE), full-disk encryption (FDE), metadata encryption, or no encryption; do not assume any of these.
- Inspect relevant `ro.crypto.*` properties, stock fstab entries, encryption metadata, and the matching Android/TWRP decryption implementation.
- Verify whether required Qualcomm/crypto libraries and services exist and are compatible.
- Never format `/data` or remove encryption metadata to make a test appear successful.

### Kernel and vendor components
- Check kernel configuration and drivers needed for the actual filesystem, device-mapper/crypto, and storage controller.
- Verify vendor blobs and libraries against the exact stock firmware build and architecture.
- Confirm that recovery init services, uevent rules, permissions, and symlinks expose the expected block devices.

## 6. Files and evidence needed for a reliable diagnosis

Collect the following where available. Redact personal information and never share account credentials, device unlock codes, or private keys.

- Complete GitHub Actions log for the latest failed build, not only the final error line.
- Full repository tree and the actual extracted contents of the device-tree and vendor-blob archives.
- `BoardConfig.mk`, device makefiles, product makefiles, `recovery.fstab`, and any relevant `fstab.*` files.
- Stock firmware partition metadata such as `rawprogram*.xml`, `patch*.xml`, partition lists, and stock ramdisk/vendor fstab files, if present.
- TWRP `/tmp/recovery.log` from a failed `/data` mount/decryption attempt.
- `dmesg` output from recovery after the failure.
- Relevant device properties such as `ro.product.device`, `ro.product.board`, `ro.build.fingerprint`, `ro.build.version.release`, and `ro.crypto.*`.
- Actual partition names and filesystem identifiers from read-only inspection tools, where available.
- A precise description of the symptom: for example, `/data` missing, mount failure, 0 MB internal storage, password rejected, decryption unsupported, or recovery reboot.

Do not publish private user data, decrypted file contents, IMEI, serial number, or other personal identifiers in logs.

## 7. Required diagnostic workflow

1. **Inventory:** list repository files, branches, workflow files, archives, and image artifacts. Record hashes for input files.
2. **Source review:** inspect the device tree and build configuration without changing anything.
3. **Build diagnosis:** reproduce and classify the current build errors using complete logs.
4. **Runtime diagnosis:** determine whether the image boots and collect recovery logs before attempting `/data` operations.
5. **Root-cause report:** separate confirmed facts, likely causes, unknowns, and evidence needed.
6. **Minimal fix:** propose the smallest change that addresses a demonstrated cause. Explain the exact file and expected effect.
7. **Review:** preserve original files and show a diff before applying or committing changes.
8. **Rebuild and validate:** check build success, image format, ramdisk contents, fstab, partition mappings, and runtime logs.
9. **Device testing:** only recommend a non-destructive test after confirming the correct image, exact device target, bootloader capabilities, and recovery method. Do not recommend flashing until compatibility and recovery/restore paths are established.

## 8. Safety rules

- **Do not flash `twrp_c860_v2.img` yet.** It is not confirmed as fully tested or safe.
- A successful GitHub Actions build does not prove the image boots or can mount/decrypt `/data`.
- Never format `/data`, wipe partitions, alter partition tables, or flash boot/recovery/vendor partitions as a diagnostic shortcut.
- Do not use files from another Wiko or Qualcomm device unless compatibility is demonstrated.
- Do not invent missing fstab entries, partition names, kernel settings, proprietary blobs, or dependencies.
- Keep untouched backups of original files and record checksums.
- Do not commit or push modifications without review and explicit approval.
- Clearly label all generated images with their source revision, build status, and test status.

## 9. Definition of done

The project is not complete merely because it compiles. Completion requires documented evidence that:

- The image is built from traceable, reviewed source files.
- The recovery boots on the exact W_C860 device without unexpected failures.
- All relevant partitions are identified correctly.
- `/data` mounts using the correct filesystem and options.
- Decryption works if the stock device is encrypted and the recovery supports its encryption scheme; otherwise, the limitation is clearly documented.
- Backup and restore behavior has been tested safely.
- No destructive operation is required just to make the recovery recognize storage.

## 10. References and provenance

- Wiko official View2 Pro technical sheet: https://data.wikomobile.com/ft/2123-view2-pro.pdf
- Earlier device and build details in this README that are marked as “reported” came from owner-provided device output, screenshots, repository context, or prior build attempts. They must be rechecked against the current files and device before making flashing decisions.

---

**First task for any assistant or contributor:** inspect the repository and available logs, then produce a read-only diagnostic report. Do not modify files or recommend flashing until the evidence supports a specific fix.
