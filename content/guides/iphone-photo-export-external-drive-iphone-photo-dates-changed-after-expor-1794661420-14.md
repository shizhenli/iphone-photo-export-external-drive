---
title: "iPhone Photo Dates Changed After Export: Stop the Timestamp Shift"
description: "Diagnose why iPhone photo dates shift after export, identify the metadata or filesystem cause, and repair timestamps with a verified rollback path."
seo_title: "iPhone Photo Dates Changed After Export: Fix Timestamp Shifts"
seo_description: "Diagnose why iPhone photo dates shift after export, identify the metadata or filesystem cause, and repair timestamps with a verified rollback path."
keywords:
  - "iphone photo dates changed after export"
date: "2026-11-17T12:13:54+08:00"
publishDate: "2026-11-17T12:13:54+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

Photos that show the correct date on the iPhone but land in the export folder with today's date, a 1970 date, or a time off by several hours usually lost their capture timestamp during the copy. The **iphone photo dates changed after export** symptom is almost always a metadata problem rather than a corrupted image: either the exporter wrote only the file's modification time, the destination filesystem dropped the timestamp, or the timezone offset was applied twice.

## Quick triage: match the symptom to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Every file shows the export date and time | Exporter copied file mtime, not EXIF DateTimeOriginal | Open one file's EXIF with `exiftool` and compare to Finder/Explorer date |
| Dates are correct but times are off by a fixed number of hours | Timezone offset applied twice, or UTC stored as local | Compare `OffsetTimeOriginal` against the displayed time |
| A block of files shows 1970-01-01 or 2000-01-01 | Filesystem or copy tool wrote a zero/epoch timestamp | Check destination filesystem type and copy tool version |
| Dates correct on Mac, wrong on Windows (or vice versa) | FAT32/exFAT timestamp granularity and local-time storage | Copy one file to each OS and compare |
| Only edited or shared photos are wrong | Edited copies carry `DateTimeDigitized` but not `DateTimeOriginal` | Inspect the specific file's full EXIF block |
| Live Photos split into two files with different dates | Paired .HEIC and .MOV written at different times | Check the .MOV creation date against its .HEIC partner |

## Confirm the cause before changing anything

Work on a small sample first. Copy five photos from different months, including one edited photo and one Live Photo, into a scratch folder on the destination drive.

On macOS or Linux, install ExifTool and read the three date tags that matter:

```bash
exiftool -time:all -G1 -a -s /Volumes/ExportDrive/IMG_1042.HEIC
```

You are looking for `EXIF:DateTimeOriginal`, `EXIF:CreateDate`, and `EXIF:ModifyDate`. If `DateTimeOriginal` is present and correct but the Finder date is wrong, the metadata survived and only the filesystem timestamp is off. If `DateTimeOriginal` is missing entirely, the exporter stripped it and you must restore from the source library, not from the copy.

On Windows, the same check works from PowerShell with ExifTool installed:

```powershell
exiftool -time:all -G1 -a -s E:\ExportDrive\IMG_1042.HEIC
```

Then compare the filesystem timestamp directly:

```bash
stat -f "%Sm %N" /Volumes/ExportDrive/IMG_1042.HEIC
```

If the filesystem time equals the moment of export and EXIF is intact, the fix is a timestamp rewrite pass. If EXIF is gone, stop and re-export from the iPhone or from the Photos library, because no timestamp tool can recover a capture date that was never written.

Also check the destination filesystem. exFAT and FAT32 store timestamps in local time with two-second granularity, so a file written in one timezone and read in another can appear shifted. If the drive is exFAT and you see a consistent offset, that is the cause. Related write failures on the same filesystem are covered in [iPhone Export to External Drive: Fixing the ExFAT 'Not Writable' Error](/guides/iphone-photo-export-external-drive-iphone-export-external-drive-exfat-1794661361-2/).

## Repair the timestamps safely

Before any bulk change, copy the export folder to a second location. Timestamp tools are not reversible by default, and a wrong `-AllDates` run will overwrite good data.

If EXIF is intact and only filesystem times are wrong, rewrite the filesystem timestamp from EXIF:

```bash
exiftool -r -P -overwrite_original -FileModifyDate<DateTimeOriginal -FileCreateDate<DateTimeOriginal /Volumes/ExportDrive/Photos
```

On macOS, `-FileCreateDate` requires the `SetFile`-style write path that ExifTool handles natively; on Windows, `-FileCreateDate` maps to creation time. Run it on the sample folder first and verify with `stat` before touching the full set.

If the timezone is doubled, correct the offset explicitly rather than shifting every file blindly:

```bash
exiftool -r -P -overwrite_original -DateTimeOriginal-=8:00 -CreateDate-=8:00 /Volumes/ExportDrive/Photos
```

Only apply a fixed offset if you have confirmed the same offset on at least three files from different dates. A mixed library needs per-file inspection.

If the export was interrupted and some files never received metadata, re-run the export rather than patching. The recovery steps in [iPhone Photo Export Interrupted: Resume Safely When the Copy Stalls](/guides/iphone-photo-export-external-drive-iphone-photo-export-interrupted-1794652501-4/) cover resuming without duplicating files. For Live Photo pairs that split during an interrupted copy, see [Reconciling an Interrupted iPhone Photo Export When Live Photos Are Missing](/guides/iphone-photo-export-external-drive-iphone-export-interrupted-or-live-phot-1794652490-2/).

## Verification pass condition

A repair is complete only when all of the following hold on a random sample of at least ten files spanning different months:

- `EXIF:DateTimeOriginal` matches the date shown in the iPhone Photos app.
- The filesystem modification date matches `DateTimeOriginal` to the second, or to the filesystem's granularity on exFAT.
- No file shows 1970, 2000, or the export date unless that is genuinely the capture date.
- Live Photo .HEIC and .MOV pairs share the same capture date.
- Sorting the folder by date in Finder or Explorer produces the same order as the Photos app timeline.

If any sample fails, restore from your backup copy and re-check the cause before running another bulk pass.

## Backup and rollback

Keep the pre-repair copy until verification passes. If you used `-overwrite_original`, the original files are gone, so the backup is your only rollback. For a safer run, drop `-overwrite_original` and let ExifTool write `_original` sidecar files, then delete them only after verification. If you need to roll back, replace the working folder with the backup copy and confirm file counts match before deleting anything.

For complex setups with multiple drives, mixed filesystems, or a shared library across two machines, the checks in the [diagnostic kit](/diagnostic-kit/) help isolate which layer is rewriting timestamps. If you would rather have the export and verification handled directly, you can [book a consultation](/#consult).

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

## FAQ

### Why do my iPhone photos show today's date after exporting to a drive?

The exporter wrote the file's modification time, which is the moment of the copy, instead of the EXIF capture date. Confirm with ExifTool that `DateTimeOriginal` is present, then rewrite the filesystem timestamp from that tag.

### Are my photo dates lost forever if EXIF is missing?

Not always. If the original still exists in the iPhone Photos library or an iCloud backup, re-export from there. If the only copy is the stripped file, the capture date cannot be reconstructed reliably; file creation order is a weak substitute at best.

### Why are the dates right but the times off by several hours?

A timezone offset was applied twice, or the destination filesystem stored UTC as local time. Check `OffsetTimeOriginal` against the displayed time on three files from different dates before applying a fixed correction.

### Does exFAT cause date changes on external drives?

exFAT stores timestamps in local time with two-second granularity, so moving a drive between timezones can shift displayed times. It does not erase EXIF, so if capture dates are gone, the cause is the export tool, not the filesystem.
