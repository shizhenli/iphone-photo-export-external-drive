---
title: "iPhone Photo Transfer Stuck at 47%? Find the Stall and Finish the Copy"
description: "Trace why an iPhone photo transfer stalls mid-copy, isolate the failing file or drive, and verify the export before you delete anything from the phone."
seo_title: "iPhone Photo Transfer Stuck: Diagnose the Stall and Finish the Copy"
seo_description: "Trace why an iPhone photo transfer stalls mid-copy, isolate the failing file or drive, and verify the export before you delete anything from the phone."
keywords:
  - "iphone photo transfer stuck"
date: "2026-11-15T19:26:40+08:00"
publishDate: "2026-11-15T19:26:40+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

An **iPhone photo transfer stuck** at the same percentage, sitting on "Copying…" for twenty minutes, or freezing the progress bar is almost always a file-level stall rather than a phone failure. The most common root cause is a single unreadable or zero-byte asset — often a Live Photo, an iCloud-only original, or a HEIC with a damaged sidecar — that the copy engine retries indefinitely instead of skipping. The second most common cause is the destination volume itself: an ExFAT drive that has filled its allocation table, dropped off the USB bus, or gone read-only after an unclean eject.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Progress bar frozen at one percentage for 5+ minutes | One asset retrying repeatedly (Live Photo pair, iCloud-only original) | Watch the destination folder for new files with `ls -lt` or Finder's Date Modified column |
| Transfer restarts from 0% after a pause | Phone locked, screen off, or USB connection renegotiated | Keep the iPhone unlocked on the Photos screen; check cable and port |
| "Cannot copy" or silent skip with no error dialog | Destination full, read-only, or filename collision | Check free space and mount flags on the external drive |
| Copy finishes but file count is short | Partial export; skipped assets were never reported | Compare source count in Photos against destination count |
| Drive disappears mid-copy, then reappears | Power delivery or USB hub dropout | Move to a direct port; avoid unpowered hubs |
| Stall begins right after a large video | Insufficient free space for the temp file | Confirm free space exceeds the largest single asset by 2x |

## Reproduce the stall before you change anything

You need a repeatable failure to fix it. Do not start deleting or reformatting until you can make the stall happen on demand.

1. Note the exact percentage or file count where the transfer stops. Write it down; you will compare against it later.
2. On the Mac, open Terminal and watch the destination in a second window while the copy runs:

```bash
# Watch new files land, newest first, refreshed every 2 seconds
watch -n 2 'ls -lt /Volumes/PHOTO_DRIVE/iPhoneExport | head -20'

# On macOS without watch, use a loop
while true; do ls -lt /Volumes/PHOTO_DRIVE/iPhoneExport | head -5; sleep 2; done
```

3. When the progress bar freezes, note the last file that appeared. That filename is your prime suspect.
4. Check the destination volume state at the moment of the stall:

```bash
df -h /Volumes/PHOTO_DRIVE
diskutil info /Volumes/PHOTO_DRIVE | grep -E 'File System|Read-Only|Free Space'
```

5. On Windows, the equivalent check is `Get-Volume -DriveLetter E` in PowerShell, plus `dir E:\iPhoneExport /o-d` to list newest files first.
6. If the freeze coincides with the phone screen locking, that is a different fault — see the lock and power notes below.

If the stall is at "Preparing" rather than mid-copy, the failure is upstream of the file loop; work through [iPhone Photo Export Hangs at Preparing: Clear the Stall and Start the Copy](/guides/iphone-photo-export-external-drive-iphone-photo-export-hangs-at-preparing-1794661369-4/) first, then return here.

## Isolate the failing asset

The goal is to prove which file stops the copy. Two methods work reliably.

**Method A — binary split by album.** Create a new album in Photos, add half your library, export that album only. If it completes, the fault is in the other half. Repeat until you are down to a handful of assets. This is slow but non-destructive.

**Method B — export by date range.** Export one month at a time. A stall that always lands in the same month narrows the search to that window without touching the library structure.

Once you have a suspect, inspect it on the phone: open the asset, check whether it shows the cloud-download icon (meaning the original is not on the device), and check whether it is a Live Photo. Live Photos are two files — a HEIC and a MOV — and a missing or corrupt MOV is a frequent cause of a silent retry loop. If your export is losing Live Photo motion data, the reconciliation steps in [Reconciling an Interrupted iPhone Photo Export When Live Photos Are Missing](/guides/iphone-photo-export-external-drive-iphone-export-interrupted-or-live-phot-1794652490-2/) cover the pairing check.

## Safe repair steps

Work through these in order and stop as soon as the transfer completes cleanly.

1. **Force iCloud originals to download first.** On the iPhone, open Settings > Photos and confirm "Download and Keep Originals" is selected. Then open the Photos app, scroll the suspect album to the bottom, and wait for the cloud icons to clear. An asset that never downloads will stall any export.
2. **Free destination space.** Keep at least twice the size of your largest single video free on the drive. A 4 GB video needs 8 GB of headroom because the copy engine writes a temp file before renaming.
3. **Eliminate the hub.** Connect the drive directly to the computer, and connect the iPhone directly to a different port. Unpowered USB hubs are the single most common cause of a drive that vanishes mid-copy.
4. **Keep the phone awake and unlocked.** Set Settings > Display & Brightness > Auto-Lock to Never for the duration of the export, and leave the Photos app in the foreground. A locked phone can suspend the transfer.
5. **Remove the suspect asset from the batch.** If Method A or B identified a specific file, deselect it and re-run the export. Export that one asset separately afterward and inspect it.
6. **Rebuild the destination folder.** If the drive shows read-only or the copy fails immediately, run a first-aid pass (`diskutil verifyVolume` and `diskutil repairVolume` on macOS; `chkdsk E: /f` on Windows) before retrying. Never repair a drive that holds your only copy of anything.

If the drive is ExFAT and reports "not writable" rather than stalling, that is a permissions and filesystem fault with its own fix: [iPhone Export to External Drive: Fixing the ExFAT 'Not Writable' Error](/guides/iphone-photo-export-external-drive-iphone-export-external-drive-exfat-1794661361-2/).

## Verification pass condition

A transfer is only complete when all three checks pass:

- **Count match.** The number of files in the destination equals the number of assets you selected, allowing for Live Photos counting as two files. Compare with `find /Volumes/PHOTO_DRIVE/iPhoneExport -type f | wc -l` against the selection count shown in Photos.
- **Zero-byte check.** No file in the destination is 0 bytes: `find /Volumes/PHOTO_DRIVE/iPhoneExport -type f -size 0`. An empty result is a pass.
- **Spot-open check.** Open three files at random — one HEIC, one video, one Live Photo pair — and confirm they render. A file that lists correctly but will not open indicates a truncated write.

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

Do not delete anything from the iPhone until all three checks pass.

## Backup and rollback before you retry

Before any repair that touches the destination drive:

1. Copy the partial export to a second location if you have space. A partial export is still evidence and still recoverable data.
2. Note the drive's filesystem and free space so you can confirm the state changed as expected.
3. If you reformat the drive, do it last, and only after the partial copy is safe elsewhere.

Rollback is straightforward: if a repair makes things worse, restore the drive from the partial copy, reconnect the phone, and return to the last configuration that produced a repeatable stall. From there, change one variable at a time — cable, port, album selection, free space — and re-test. Changing three things at once tells you nothing.

If the export was interrupted rather than stalled and you need to resume without duplicating files, [iPhone Photo Export Interrupted: Resume Safely When the Copy Stalls](/guides/iphone-photo-export-external-drive-iphone-photo-export-interrupted-1794652501-4/) covers the resume procedure and the duplicate-detection pass.

## FAQ

### Why does my iPhone photo transfer stop at the same percentage every time?

Because the copy engine is hitting the same asset in the same order and retrying it. The percentage is a position in the queue, not a measure of progress. Isolate the file at that position using the album-split or date-range method, then deselect or repair it.

### Is it safe to unplug the drive when the transfer appears frozen?

Not immediately. Wait at least five minutes with the phone unlocked and the app in the foreground; some stalls resolve when a large video finishes writing. If the drive activity light is dark and the file count has not changed for five minutes, eject the volume properly before disconnecting. Pulling a drive mid-write is how you get a read-only ExFAT volume.

### Does the transfer stall because my iPhone storage is full?

It can. If the phone cannot stage the asset for transfer, the copy hangs rather than erroring. Check Settings > General > iPhone Storage and free several gigabytes before retrying. The full-storage path is covered in [iPhone Photo Export Storage Full: Diagnose and Resume the Export](/guides/iphone-photo-export-external-drive-iphone-photo-export-storage-full-1794661365-3/).

### Will the exported files keep their original dates and Live Photo pairing?

Dates usually survive, but some export paths rewrite the modification time to the export time, which breaks sort order. Live Photo pairing depends on the HEIC and MOV sharing a base filename; if one half is skipped, the pair is broken. Verify both before deleting originals, and see [iPhone Photo Dates Changed After Export: Fix the Date Shift](/guides/iphone-photo-export-external-drive-iphone-photo-dates-changed-after-expor-1794661420-14/) if timestamps look wrong.

## When the stall persists across drives and cables

If you have swapped cables, ports, drives, and album selections and the transfer still stalls at a repeatable point, the fault is likely in the library index rather than the hardware. That is the point to stop guessing. Run the checks in the [diagnostic kit](/diagnostic-kit/) to capture a clean log of the failure, and if you need a second pair of eyes on a large or unusual setup, [book a short consult](/#consult) with the details of where the copy stops.
