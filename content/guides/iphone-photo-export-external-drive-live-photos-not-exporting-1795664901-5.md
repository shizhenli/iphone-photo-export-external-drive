---
title: "Live Photos Not Exporting? Fix the Missing Paired Video"
description: "Still images copy but the Live Photo video is missing? Follow these checks to diagnose and fix live photos not exporting from iPhone to an external drive."
seo_title: "Live Photos Not Exporting: Restore the Paired Video on External Drive"
seo_description: "Still images copy but the Live Photo video is missing? Follow these checks to diagnose and fix live photos not exporting from iPhone to an external drive."
keywords:
  - "live photos not exporting"
date: 2026-11-30T09:16:29+08:00
publishDate: 2026-11-30T09:16:29+08:00
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

You copied your iPhone photo library to an external drive, but while still images appear, the paired Live Photo videos are missing.

## Check the export method
First, confirm how you exported. If you used Finder or iTunes to copy the library, Live Photos may not transfer as paired files. Instead, export directly from the Photos app: select the photos, tap Share, then Save to Files and choose your external drive. After exporting, open the drive and look for files with .HEIC and .MOV extensions sharing the same name. If only .HEIC files exist, the videos were not included.

## Verify the source files
Connect your iPhone to the drive and open the Photos app. Find a Live Photo and swipe up to confirm it has a video component. If the video is missing on the iPhone itself, the issue is not the export. Check iCloud Photos settings: if Optimize iPhone Storage is on, the full video may not be downloaded. Tap the photo and wait for the download to complete before exporting again.

## Test with a single Live Photo
Export just one Live Photo using the Files method above. Then connect the drive to a computer and check for both .HEIC and .MOV files. If both appear, the export method works; repeat for the rest. If only .HEIC appears, the drive may be formatted incorrectly. Use Disk Utility to verify the format is exFAT or APFS, which support Live Photos.

## Rollback and recovery
If you already deleted the originals from your iPhone after export, do not erase the drive. Reconnect the iPhone and re-export the missing Live Photos to a new folder on the drive. If the originals are gone, restore from iCloud or a backup before attempting another export.

If **live photos not exporting** persists after these steps,

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

[Ask for help](/#consult) for a controlled diagnosis.
