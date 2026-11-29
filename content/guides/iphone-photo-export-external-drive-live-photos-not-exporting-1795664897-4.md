---
title: "Live Photos Not Exporting? Fix the Stall Before Your iPhone Photo Export Completes"
description: "Troubleshoot why your iPhone photo export to an external drive stalls before completion when live photos are not exporting. Step-by-step checks and a verification test."
seo_title: "Live Photos Not Exporting: Fix Export Stall to External Drive"
seo_description: "Troubleshoot why your iPhone photo export to an external drive stalls before completion when live photos are not exporting. Step-by-step checks and a verification test."
keywords:
  - "live photos not exporting"
date: 2026-11-29T11:14:15+08:00
publishDate: 2026-11-29T11:14:15+08:00
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

You're copying your iPhone photo library to an external drive, but the export starts and then stalls or stops before the whole library is copied.

## Check the drive's free space and file system

Open Finder on your Mac and select the external drive. Press Command+I to open Get Info. Confirm the available space is at least 1.5 times the size of your photo library. If it's close, the export may stall when it runs out of room. Also check the format: if it's exFAT or FAT32, large exports can fail. For Mac use, APFS or Mac OS Extended is safer. If the format is wrong, back up the drive and reformat it before retrying.

## Inspect for a single problematic live photo

A corrupt live photo can halt the entire export. In Photos, create a smart album for live photos (File > New Smart Album, set Media Type is Live Photo). Export a small batch of 10–20 to a folder on your desktop. If that succeeds, the issue is likely drive-related. If it fails, isolate the bad file by exporting halves until you find it. Remove that photo from the export selection and try again. This is a common reason for **live photos not exporting**.

## Verify with a controlled test

Create a new folder on the external drive named test-export. Export 50 photos, including at least 10 live photos, to that folder. Watch for completion. If it finishes without stalling, the original stall was likely due to space or a bad file. If it still stalls, the drive may be disconnecting intermittently—try a different cable or port.

## Rollback and recovery

If the export fails partway, don't delete anything from the iPhone. Delete the partial export folder on the drive to avoid confusion, then retry after fixing the cause. If the drive shows errors, run First Aid in Disk Utility before another attempt.

If these steps don't resolve the stall,

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

[Ask for help](/#consult).
