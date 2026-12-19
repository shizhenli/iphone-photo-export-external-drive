---
title: "iPhone Export Finished but Files Are Missing: Reconcile the Count"
description: "Compare iPhone library counts against the drive, find missing HEIC, MOV, and Live Photo pairs, and repair the export without losing originals."
seo_title: "iPhone Export Missing Files or Live Photos: Reconcile the Count"
seo_description: "Compare iPhone library counts against the drive, find missing HEIC, MOV, and Live Photo pairs, and repair the export without losing originals."
keywords:
  - "iphone photos to external drive"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

An export that reports completion while the destination folder holds fewer items than the iPhone library is almost always a counting problem, not a data-loss problem: Live Photos split into two files, HEIC and MOV pairs are counted differently by Finder and by Photos, and hidden or partially written files are excluded from the visible total. When you copy **iphone photos to external drive**, establish what the phone actually holds and what the drive actually received before you re-export anything.

## Quick triage: match the symptom to the mechanism

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Folder count is roughly half the Photos count | Live Photos exported as stills only, or `.MOV` companions filtered out | Count `.HEIC`/`.JPG` and `.MOV` separately with `find` |
| Count matches but some files are 0 bytes or a few KB | Copy interrupted mid-write; drive disconnected or ran out of space | `find . -size -100k -type f` and check free space |
| Export stops with "not writable" or permission errors | Drive formatted exFAT/NTFS with ownership or journal issues | Check `diskutil info` and mount options |
| Files present but dates or albums look wrong | Metadata written to sidecars or lost in conversion | Compare EXIF `DateTimeOriginal` against Finder dates |
| Photos app shows "Preparing" indefinitely | Library indexing or iCloud download backlog | Watch for CPU/network activity and iCloud status |

## Establish the true source count on the iPhone

Do not trust a single number. Photos shows an item count, but a Live Photo is one item and two files, and a burst is one item and many files. Get the file-level truth first.

On macOS, open Photos, select all items in the library, then use **File > Export > Export Unmodified Original For N Photos**. In the export dialog, tick **Export IPTC as XMP** only if you need sidecars; leave **File Name** set to `Use Title` or `Use Filename` consistently so later comparisons are possible. Note the destination folder.

For a file-level inventory without the Photos app, use Image Capture or a direct mount. With the iPhone connected and trusted, list the DCIM tree:

```bash
# macOS: mount point varies; find it first
ls /Volumes
# then inventory the camera roll
find "/Volumes/iPhone/DCIM" -type f \( -iname '*.heic' -o -iname '*.jpg' -o -iname '*.mov' -o -iname '*.mp4' \) | wc -l
find "/Volumes/iPhone/DCIM" -type f -iname '*.mov' | wc -l
```

On Windows, the phone appears under **This PC > Apple iPhone > Internal Storage > DCIM**. Run the equivalent count in PowerShell:

```powershell
Get-ChildItem -Path "E:\DCIM" -Recurse -File |
  Where-Object { $_.Extension -match '\.(heic|jpg|mov|mp4)$' } |
  Group-Object Extension | Select-Object Name, Count
```

Record three numbers: total stills, total videos, and total Live Photo companions. Those are the targets the destination must meet.

## Count what actually landed on the external drive

Run the same inventory against the destination. The point is to compare like with like, so use the same extension filter.

```bash
cd "/Volumes/Archive/iPhone Export"
find . -type f \( -iname '*.heic' -o -iname '*.jpg' \) | wc -l
find . -type f \( -iname '*.mov' -o -iname '*.mp4' \) | wc -l
# flag suspiciously small files (partial writes)
find . -type f -size -100k -print
# flag duplicates from a repeated export
du -a . | sort -n | tail -20
```

If stills match but videos are short, the Live Photo companions were dropped. If both are short by a similar amount, the export was interrupted and resumed from a different point, or a subset was filtered out by date range or album selection. If totals match but small files appear, you have partial writes rather than missing items.

Check the filesystem before drawing conclusions. exFAT handles large files but has no journaling, and a drive that was unplugged mid-copy can leave directory entries that look complete but are not. Use `diskutil info /Volumes/Archive` on macOS or `fsutil fsinfo volumeinfo E:` on Windows to confirm the format and free space.

## Repair the export without touching the originals

Work in a new destination folder. Never overwrite the first attempt; you lose the ability to compare.

1. Confirm free space on the drive exceeds the phone's used photo storage by at least 20 percent. A full drive produces silent truncation on some filesystems.
2. Reconnect the phone with a direct cable, not a hub, and keep the machine awake. Disable sleep for the duration.
3. In Photos, select the exact range you exported before, then **File > Export > Export Unmodified Original**. Unmodified export preserves the HEIC and the paired MOV; converted export does not.
4. If the export stalls, stop it, eject cleanly, and restart rather than letting it sit. A stalled copy that is force-quit leaves partial files that later look like missing ones.
5. For Live Photos specifically, verify that both the still and the `.MOV` exist with the same base filename. A Live Photo exported as a still alone is a conversion setting, not a failure.

If the drive refuses writes with a permission or "not writable" error, resolve that first; the [exFAT not-writable fix](/guides/iphone-photo-export-external-drive-iphone-export-external-drive-exfat-1794661361-2/) covers the ownership and mount steps. If the copy stops partway through, the [interrupted export resume procedure](/guides/iphone-photo-export-external-drive-iphone-photo-export-interrupted-1794652501-4/) explains how to restart from a known point instead of guessing.

## Verification pass condition

The export is reconciled when all three of these hold:

- The still count on the drive equals the still count from the phone inventory, within the tolerance of any items you deliberately excluded.
- The video count on the drive equals the phone's `.MOV`/`.MP4` count, and every Live Photo still has a matching companion file with the same base name.
- No file on the drive is under 100 KB unless the source file was that small, and `find . -size 0` returns nothing.

If the counts still diverge after a clean re-export, the problem is upstream of the copy: a filtered selection, an iCloud library that has not fully downloaded, or a Photos library that needs repair. Check iCloud download status before exporting again.

## Backup and rollback

Keep the original phone library untouched until verification passes. Do not delete from the iPhone, and do not run "optimize storage" during an export. Before any repair attempt, snapshot the destination folder:

```bash
# macOS: preserve the first attempt for comparison
cp -R "/Volumes/Archive/iPhone Export" "/Volumes/Archive/iPhone Export.attempt1"
```

On Windows, use `robocopy E:\"iPhone Export" E:\"iPhone Export.attempt1" /E /COPY:DAT`. If the second export produces a worse result, delete the new folder and restore from the snapshot. Never delete the snapshot until the verification pass condition is met and you have opened a sample of files from each extension group.

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

## FAQ

### Why does my export have half as many files as Photos shows?

Because Photos counts a Live Photo as one item while the export writes two files, a still and a `.MOV`. A 1,000-item library with many Live Photos can legitimately produce 1,400 or more files. Compare stills to stills and videos to videos, not item count to file count.

### Are my Live Photos missing, or just exported as stills?

Check for a `.MOV` with the same base filename as each `.HEIC` or `.JPG`. If the MOV is absent, the export used a conversion setting rather than unmodified original. Re-export with **Export Unmodified Original** to get the paired video.

### Can I recover files that show as 0 bytes on the drive?

The originals are still on the iPhone, so recovery means re-exporting those specific items. Delete the zero-byte files first so the new copy does not skip them, then export the affected date range again and re-run the size check.

### The counts match but some photos have wrong dates. Is that a missing-file problem?

No, that is a metadata problem. Unmodified export preserves EXIF, but some filesystems and copy tools drop creation dates. The [date shift fix](/guides/iphone-photo-export-external-drive-iphone-photo-dates-changed-after-expor-1794661420-14/) walks through restoring `DateTimeOriginal` from EXIF.

If the library is large, spans multiple devices, or the drive is shared across operating systems, the [diagnostic kit](/diagnostic-kit/) has inventory scripts that produce comparable counts in one pass. For a one-off reconciliation on a complex setup, you can [request a review](/#consult) with your counts and filesystem details.
