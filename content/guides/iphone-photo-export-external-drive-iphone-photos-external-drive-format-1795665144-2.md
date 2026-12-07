---
title: "Why Your External Drive Says 'Not Writable' for iPhone Photos (and How to Fix It)"
description: "Troubleshoot the 'external drive format is not writable' error when exporting iPhone photos. Learn to check format compatibility, permissions, and run a verification test."
seo_title: "Why Your External Drive Says 'Not Writable' for iPhone Photos (and How to Fix It)"
seo_description: "Troubleshoot the 'external drive format is not writable' error when exporting iPhone photos. Learn to check format compatibility, permissions, and run a verification test."
keywords:
  - "iphone photos external drive format"
date: 2026-12-07T11:16:50+08:00
publishDate: 2026-12-07T11:16:50+08:00
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

You've copied your iPhone photo library to an external drive, but now the drive mounts and yet your iPhone or PC refuses to write the export, leaving you stuck at the format is not writable step.

## Check the Drive's Format

First, identify the drive's file system. On a PC, open File Explorer, right-click the drive, and choose Properties. On a Mac, use Disk Utility. Look for the format: exFAT, FAT32, NTFS, or APFS. If it's NTFS, Windows can write to it, but macOS and iOS often cannot without third-party software. If it's APFS, Windows cannot write to it. The expected writable formats for cross-platform use are exFAT or FAT32 (though FAT32 has a 4GB file size limit).

## Check Permissions and Read-Only Status

On Windows, right-click the drive, select Properties, and go to the Security tab. Ensure your user account has 'Full control' or at least 'Write' permissions. On a Mac, select the drive and press Command+I; at the bottom, verify 'Ignore ownership on this volume' is checked if needed, or adjust sharing & permissions to read & write. Also, check if the drive is physically write-protected (some SD cards have a lock switch).

## Run a Verification Test

Create a small test folder on the drive from your computer. If that succeeds, try copying a single photo from your iPhone to the drive. If the test folder fails, the issue is with the drive's format or permissions, not the iPhone. This isolates the problem.

## Rollback and Recovery

If you changed the format or permissions and something goes wrong, you can often revert by reformatting the drive back to its original file system, but that erases data. Always back up important files first. For critical exports, consider using a different drive known to be writable.

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

If these steps don't resolve your **iphone photos external drive format** issue, [ask for help](/#consult) for a guided diagnosis.
