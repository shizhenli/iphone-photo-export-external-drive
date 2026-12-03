---
title: "iPhone Export to External Drive: Fix the 'Format Not Writable' Error with exFAT"
description: "Troubleshoot the 'format not writable' error when exporting iPhone photos to an external drive. Learn how to check exFAT compatibility and restore your export."
seo_title: "iPhone Export External Drive exFAT: Fix 'Format Not Writable' Error"
seo_description: "Troubleshoot the 'format not writable' error when exporting iPhone photos to an external drive. Learn how to check exFAT compatibility and restore your export."
keywords:
  - "iphone export external drive exfat"
date: 2026-11-28T22:07:32+08:00
lastmod: 2026-11-29T21:23:08+08:00
publishDate: 2026-11-28T22:07:32+08:00
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

You're trying to copy your iPhone photo library to an external drive, but the drive mounts and then the export fails with a 'format not writable' error, leaving you stuck before any diagnosis.

## Check the Drive's Format on a PC

Connect the drive to a Windows PC. Open File Explorer, right-click the drive, and choose Properties. Look at the File system line. If it says exFAT, the format is correct for cross-platform use. If it says NTFS, macOS can read but not write without third-party software, and iOS may also refuse writes. If it says FAT32, files over 4GB will fail, but small photo exports should work; however, iOS sometimes rejects FAT32 for large libraries. The exact result tells you whether the format itself is the blocker.

## Verify Write Permissions on the iPhone

On the iPhone, open Files, locate the external drive under Locations, and try to create a new folder. If you get a permissions error, the drive may be read-only due to a physical lock switch (on SD card adapters) or a corrupted partition table. Eject and reconnect the drive, then retry. If the folder creation succeeds, the format is writable and the issue lies elsewhere.

## Test with a Single Photo Export

Select one photo in Photos, tap Share, then Save to Files, and choose the external drive. If it saves, the problem is likely the volume of data or a specific file. If it fails with the same error, the drive's format or connection is at fault.

## Rollback and Recovery

Before reformatting, copy any existing data from the drive to your computer and confirm the copy opens. Do not treat exFAT plus MBR as a universal default: Apple's external-storage requirements call for a supported file system and a single data partition, and the correct partition map depends on the drive and how it will be used. Use Disk Utility or the vendor's tool to erase only after verifying the backup, choose a supported format and partition scheme, and keep the drive connected to stable power during the export. After reformatting, retry the single-photo test before copying a large library. If the error persists, suspect the cable, adapter, power, or drive hardware. For personalized diagnosis, include the iPhone model/iOS version, drive format and partition scheme, adapter/power setup, and the exact error text in your request.

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

[Ask for help](/#consult).
