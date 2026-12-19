---
title: "iPhone Export Interrupted, Live Photos Missing: Reconcile the Copy"
description: "Diagnose an interrupted iPhone photo export with missing Live Photo pairs, verify what actually copied, and repair the folder without overwriting good files."
seo_title: "Reconcile an Interrupted iPhone Export With Missing Live Photos"
seo_description: "Diagnose an interrupted iPhone photo export with missing Live Photo pairs, verify what actually copied, and repair the folder without overwriting good files."
keywords:
  - "iPhone Export Interrupted or Live Photos Missing: How to Reconcile"
date: "2026-11-14T20:07:16+08:00"
publishDate: "2026-11-14T20:07:16+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

An export that stops partway through often leaves the destination folder with still images but no matching `.MOV` halves, because Live Photos are written as two separate files and the motion component is frequently the last thing to arrive. The result is a folder that looks complete in Finder or Explorer but holds orphaned HEIC or JPEG files and a handful of zero-byte or truncated videos. **iPhone Export Interrupted or Live Photos Missing: How to Reconcile** is the process of comparing what the phone holds against what the drive received, then repairing only the gaps.

## Quick triage: match the symptom to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Still images present, no `.MOV` files at all | Export cancelled before the video pass, or Live Photos filtered out | Count `.HEIC`/`.JPG` versus `.MOV` in the destination folder |
| Some `.MOV` files are 0 bytes or a few KB | Drive disconnected or ran out of space mid-write | Sort by size in Finder/Explorer and inspect the smallest files |
| Export stops at the same photo every retry | One corrupt asset or an unsupported codec blocking the queue | Note the last filename written, then check that item on the phone |
| Folder shows fewer items than the Photos app count | Hidden files, `.AAE` sidecars, or a partial copy that never resumed | Enable hidden-file display and compare totals |
| Drive mounts read-only after the interruption | Filesystem flagged dirty by the unclean unmount | Run a read-only check before writing anything else |

## Establish what the phone actually holds

Before touching the destination, get a reliable count from the source. On the iPhone, open Photos, scroll to the bottom of the Library view, and read the item count. Note whether you are exporting everything or a selection, and whether the selection includes videos.

If you have a Mac, the most reliable inventory comes from the Image Capture utility or from a direct filesystem read. Connect the iPhone, unlock it, and tap Trust if prompted. Then in Terminal:

```bash
# List mounted volumes and confirm the iPhone and external drive are both present
diskutil list

# Mount point for a typical external drive on macOS
ls -la /Volumes/ExternalDrive

# Count file types in the destination folder (macOS or Linux)
find /Volumes/ExternalDrive/DCIM -type f -iname '*.heic' | wc -l
find /Volumes/ExternalDrive/DCIM -type f -iname '*.mov'  | wc -l
find /Volumes/ExternalDrive/DCIM -type f -size 0        | wc -l
```

On Windows, open PowerShell and run the equivalent against the drive letter:

```powershell
$root = "E:\DCIM"
(Get-ChildItem $root -Recurse -Filter *.HEIC).Count
(Get-ChildItem $root -Recurse -Filter *.MOV).Count
Get-ChildItem $root -Recurse -File | Where-Object { $_.Length -eq 0 }
```

A healthy Live Photo export produces a still and a motion file sharing the same base name, for example `IMG_4821.HEIC` and `IMG_4821.MOV`. If the still count is roughly double the motion count, the video pass never completed. If the counts are close but zero-byte files exist, the copy was interrupted mid-write.

## Reproduce the failure on a small batch

Do not re-run the full export to test a theory. Select 20 to 30 items that include at least five Live Photos, export them to a fresh folder on the same drive, and watch what happens. This isolates whether the problem is the drive, the cable, or a specific asset.

Watch for these signals during the test copy:

- The progress indicator stalls at the same percentage for more than two minutes.
- The drive disconnects and remounts, which resets the copy queue.
- The folder fills with `.MOV` files of a few kilobytes rather than the expected several megabytes.

If the small batch completes cleanly, the original interruption was environmental: a loose cable, a sleeping laptop, or a drive that dropped off the bus. If the small batch fails at the same item, that asset is the blocker. Note its filename and check whether it plays on the phone.

For a stall that reproduces on a healthy drive, the underlying behaviour is covered in [iPhone Photo Transfer Stuck? Diagnose the Stall Before Completion](/guides/iphone-photo-export-external-drive-iphone-photo-transfer-stuck-1794652600-1/). If the copy dies at the same point every time, work through [iPhone Photo Export Interrupted: Resume Safely When the Copy Stalls](/guides/iphone-photo-export-external-drive-iphone-photo-export-interrupted-1794652501-4/) before continuing here.

## Repair the folder without overwriting good files

Work on a copy of the destination folder, not the original, until the repair is verified. The goal is to add missing motion files and replace truncated ones, leaving intact files untouched.

1. **Back up the partial export.** Copy the destination folder to a second location on a different drive. If the folder is large, at minimum copy the `DCIM` tree and any `.AAE` sidecar files.
2. **Quarantine the damaged files.** Move every zero-byte file and every `.MOV` under about 100 KB into a folder named `_quarantine`. Do not delete them yet; they are your record of what failed.
3. **Check the filesystem.** On macOS run `diskutil verifyVolume /Volumes/ExternalDrive`. On Windows run `chkdsk E: /f` from an elevated prompt. A dirty filesystem will keep failing writes until it is cleared.
4. **Re-export only the missing items.** In Photos, select the assets whose motion files are absent, then use File > Export > Export Unmodified Original. Export to a staging folder on the internal disk first, not directly to the external drive.
5. **Move the staged files into place.** Copy the staged originals into the destination tree, allowing overwrite only for files you quarantined.
6. **Restore sidecars.** If you use edited versions, copy the matching `.AAE` files back alongside their stills so edits are not lost.

If the drive refuses writes entirely, the filesystem itself is the problem. See [iPhone Export to External Drive: Fixing the ExFAT 'Not Writable' Error](/guides/iphone-photo-export-external-drive-iphone-export-external-drive-exfat-1794661361-2/) for the repair sequence before attempting step 4.

## Verification pass condition

The repair is complete only when all of the following hold:

- The count of `.HEIC`/`.JPG` files matches the number of still images you intended to export.
- Every still that originated as a Live Photo has a matching `.MOV` with the same base name.
- No file in the destination tree is zero bytes.
- Each `.MOV` opens and plays for at least its expected duration.
- The total folder size is within a reasonable margin of the phone's reported library size for the selection.

Run the count commands again and compare against your baseline. If the numbers match and the quarantine folder holds only files you deliberately replaced, the export is reconciled. Keep the quarantine folder until you have opened a sample of the restored videos.

## Rollback if the repair goes wrong

If the repaired folder shows new gaps or the drive becomes unstable, stop writing. Restore the destination folder from the backup made in step 1, then re-verify the filesystem before any further attempt. Never run a repair pass on top of a folder that has already failed verification; each pass compounds the risk of overwriting a good file with a truncated one.

For environments with multiple drives, network shares, or managed devices, the [diagnostic kit](/diagnostic-kit/) covers logging and capture steps that go beyond a single-folder repair. If you would rather have the reconciliation walked through against your specific setup, you can [book a session](/#consult).

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

## FAQ

### Why do my Live Photos export as stills only?

Live Photos are two files: a still and a short `.MOV`. If the export was interrupted, filtered, or the drive ran out of space during the video pass, only the still is written. Check the destination for matching `.MOV` files by base name; if they are absent, re-export those items with Export Unmodified Original.

### Can I recover the missing motion files from the phone after the export?

The originals remain on the iPhone unless you deleted them. Re-export the affected items to a staging folder on the internal disk, then move them into the destination tree. Do not re-run the entire export over the existing folder, because that risks overwriting good files with truncated ones.

### How do I know if a `.MOV` file is truncated?

Sort the destination folder by size. A Live Photo motion file is typically several megabytes; anything under about 100 KB is almost certainly truncated. Open the file and confirm it plays to its expected duration before trusting it.

### Does the drive filesystem affect Live Photo exports?

Yes. ExFAT and FAT32 drives can drop writes or mount read-only after an unclean disconnect, which is a common cause of missing motion files. Verify the volume and clear any dirty flag before re-exporting.
