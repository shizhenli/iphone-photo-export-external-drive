---
title: "iPhone Export to External Drive: Fix the ExFAT 'Not Writable' Error"
description: "Diagnose why an iPhone export to an exFAT external drive fails as not writable, then repair the volume, verify the copy, and roll back safely."
seo_title: "iPhone Export to ExFAT Drive: Fix 'Not Writable' Errors"
seo_description: "Diagnose why an iPhone export to an exFAT external drive fails as not writable, then repair the volume, verify the copy, and roll back safely."
keywords:
  - "iphone export external drive exfat"
date: "2026-11-15T19:26:40+08:00"
publishDate: "2026-11-15T19:26:40+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

## Why the exFAT drive refuses the export

You select an album or a date range, tap Save to Files, pick the external drive, and iOS returns a message that the destination is not writable, or the copy starts and then fails with a generic error. The most common root cause is not the iPhone at all: it is the exFAT volume itself, which was left dirty by an unplugged cable, mounted read-only by macOS or Windows, or formatted with a partition table or cluster size the iPhone's Files app cannot write to. A smaller share of cases come from the Files app holding a stale mount, or from a drive that is genuinely full.

This guide covers the **iPhone export external drive exFAT** failure specifically: how to confirm which layer is refusing the write, how to repair the volume without losing the photos already on it, and how to prove the export actually completed before you erase anything.

## Quick triage: match the symptom to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Files app shows the drive but Save is greyed out or errors instantly | Volume mounted read-only (dirty exFAT flag, write-protect, or macOS read-only mount) | Run `diskutil info` on macOS or `chkdsk` on Windows and read the read-only state |
| Copy begins, then fails partway with "not writable" or a generic error | Free space exhausted, or cluster size / partition scheme mismatch | Compare free space to the selection size; check the partition map type |
| Drive works on the computer but never appears in Files | exFAT volume not ejected cleanly, or the iPhone cannot power the drive | Reconnect through a powered hub or a Lightning/USB-C adapter with pass-through power |
| Export succeeds but files are 0 bytes or missing | Interrupted write, cable drop, or Files app cache stale | Eject, remount, and compare file counts against the iPhone selection |
| Error appears only for large videos or Live Photos | Per-file size limit or free-space fragmentation on the volume | Export a single small photo as a test write |

## Confirm the volume state before touching the iPhone

Work from the computer side first. The iPhone is the least informative place to debug this, because Files app surfaces one generic error for several different conditions.

On macOS, identify the disk and read its writable state:

```bash
# List all external volumes with their identifiers
diskutil list external

# Read the mount state, file system, and read-only flag
diskutil info /Volumes/PHOTO_DRIVE | grep -E "File System|Read-Only|Mounted|Volume Free Space"

# Verify the exFAT volume and repair it if the dirty bit is set
sudo fsck_exfat -y /dev/disk4s1
```

On Windows, open an elevated Command Prompt and run:

```bat
chkdsk E: /f
```

Replace `E:` with the drive letter assigned to the exFAT volume. If `chkdsk` reports it cannot run because the volume is in use, close Explorer windows and any sync client pointed at that drive, then retry.

On Linux, check the mount options and run a read-only check first:

```bash
lsblk -o NAME,FSTYPE,LABEL,MOUNTPOINT
sudo fsck.exfat -n /dev/sdb1
```

Three findings change the plan immediately:

- **Read-only mount.** The volume is dirty or the adapter is write-protected. Repair the file system before retrying the export.
- **Partition scheme.** exFAT on a Master Boot Record (MBR) partition usually mounts on iOS, but GUID Partition Table (GPT) is the safer choice for drives above 2 TB. If the drive was formatted as MBR with a very large cluster size, reformat as GPT/exFAT with a default allocation unit.
- **Free space.** If free space is below the size of the selection plus roughly 10 percent headroom, stop and free space first. A near-full exFAT volume is a common trigger for mid-copy failures; the steps in [iPhone Photo Export Storage Full: Diagnose and Resume the Export](/guides/iphone-photo-export-external-drive-iphone-photo-export-storage-full-1794661365-3/) apply here.

## Reproduce the failure with a controlled test

Before repairing anything, reproduce the error with the smallest possible write so you know when it is fixed.

1. Create a folder on the drive named `_writetest` from the computer.
2. Eject the drive properly, reconnect it to the iPhone through the adapter, and open Files.
3. Navigate to the drive, open `_writetest`, and save one screenshot from Photos into it.
4. If that single small file saves, the volume is writable and the original failure was capacity or a per-file issue. If it fails, the volume or the mount is the problem.
5. Delete `_writetest` from the computer afterward so it does not pollute the export folder.

If the test write succeeds but the full export still fails, the failure is size-related. Export in batches by year or by album rather than one selection, and watch for the point where it stops. A stall that looks identical to a write error is covered in [iPhone Photo Transfer Stuck? Diagnose the Stall Before Completion](/guides/iphone-photo-export-external-drive-iphone-photo-transfer-stuck-1794652600-1/).

## Safe repair sequence

Run these in order and stop as soon as the controlled test write passes.

1. **Back up what is already on the drive.** Copy the drive's existing contents to another disk before any repair. `fsck_exfat` and `chkdsk` are usually safe, but a volume with a corrupt directory can lose entries during repair.
2. **Eject cleanly from every host.** On macOS use `diskutil eject /Volumes/PHOTO_DRIVE`; on Windows use the Safely Remove Hardware icon. Pulling the cable is what sets the dirty flag in the first place.
3. **Repair the file system.** Run `sudo fsck_exfat -y /dev/disk4s1` on macOS or `chkdsk E: /f` on Windows. Read the output: a clean result ends with no errors; a repaired result lists the corrected structures.
4. **Reformat only if repair fails twice.** Back up, then erase as exFAT with a GUID partition map and default allocation size. Do not use a quick format on a drive that has failed repair repeatedly.
5. **Remount on the iPhone and rerun the controlled test.** Only after the single-file write passes should you start the real export.
6. **Export in batches.** Select one year or one album at a time, confirm the folder contents after each batch, then continue.

### Verification pass condition

The export is complete only when all of these are true:

- The destination folder on the drive contains the expected number of files, matching the count shown in Photos for the selection.
- Spot-check three files: one photo, one video, and one Live Photo pair. Each opens from the drive on the computer.
- No file is 0 bytes, and no file has a modification date of the moment the copy failed.
- The drive ejects cleanly from the computer with no pending writes.

If Live Photos arrive as still images only, that is a separate reconciliation problem, not a write failure. See [iPhone Export Interrupted or Live Photos Missing: How to Reconcile](/guides/iphone-photo-export-external-drive/) for the pairing check.

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

### Rollback if the repair goes wrong

Keep the pre-repair backup until the export is verified. If the repaired volume mounts but shows missing folders, do not write to it. Restore the backup to a second drive, re-run the export there, and treat the original drive as suspect until it passes a full surface scan. If the drive is the only copy of older photos, stop and get a second physical copy before any further repair attempts.

## When the drive is fine but the export still fails

If the volume checks clean, the test write passes, and the full export still errors, the problem is usually the Files app's cached mount or the adapter. Force-quit Files, disconnect the adapter, wait ten seconds, and reconnect. Swap the cable before swapping the drive; cables fail more often than exFAT volumes do. If the drive needs external power and your adapter has no pass-through port, the iPhone may drop the mount mid-copy under load.

For environments with multiple drives, shared computers, or managed devices where you cannot run repair tools freely, the [diagnostic kit](/diagnostic-kit/) covers the collection steps that make the failure reproducible for support. If you have already run the checks above and the volume still refuses writes, you can [request a consultation](/#consult) with the drive model, the `diskutil info` or `chkdsk` output, and the point in the export where it fails.

## FAQ

### Why does my exFAT drive show as not writable on iPhone but works on my Mac?

Because macOS mounted it read-only after an unclean eject, or the iPhone's Files app is holding a stale mount. Run `diskutil info` and check the Read-Only line, repair with `fsck_exfat`, eject cleanly, then reconnect to the iPhone and repeat the single-file test write.

### Does iPhone support exFAT external drives for photo export?

Yes. iOS reads and writes exFAT volumes through the Files app when the drive is connected with a compatible adapter and has adequate power. Failures are almost always volume state, partition scheme, cluster size, or free space rather than a missing exFAT capability.

### Should I format the drive as exFAT or APFS for iPhone exports?

exFAT if you need the drive to work on both Windows and macOS. APFS if you only use Apple devices and want journaling, which reduces the chance of a dirty volume after a bad eject. Do not use NTFS, because iOS cannot write to it.

### The export fails only on videos. What is different?

Videos are large single files, so they expose free-space limits, fragmentation, and power drops that small photos hide. Check free space against the largest file, export videos in smaller batches, and use a powered adapter. If the copy stalls rather than errors, follow the stall diagnosis steps linked above before reformatting anything.
