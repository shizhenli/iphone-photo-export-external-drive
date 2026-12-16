---
title: "iPhone Live Photos Missing on External Drive: Fix the Paired Video Gap"
description: "Live Photos copy as stills only to your external drive? Follow these checks to diagnose why the paired video is missing and recover your Live Photos."
seo_title: "iPhone Live Photos Missing External Drive: Diagnose the Paired Video"
seo_description: "Live Photos copy as stills only to your external drive? Follow these checks to diagnose why the paired video is missing and recover your Live Photos."
keywords:
  - "iphone live photos missing external drive"
date: 2026-12-16T11:16:54+08:00
publishDate: 2026-12-16T11:16:54+08:00
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

You copied your iPhone photo library to an external drive, but the still images arrived while the paired Live Photo videos did not.

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

## Check the source before blaming the drive

On the iPhone, open Photos, select a photo you know is a Live Photo, and swipe up. If you see a Live badge and the video plays, the source is intact. If the badge is missing, the photo was never a Live Photo on the device, and no export method will create the video. Next, connect the drive and open the destination folder. Confirm whether files with the same base name but a .MOV extension exist alongside the .HEIC or .JPG files. If .MOV files are absent, the copy step dropped them; if they exist but are zero bytes, the transfer was interrupted.

## Check the drive format and free space

A drive formatted as exFAT or APFS handles Live Photo pairs; FAT32 can fail on large files. Check free space: each Live Photo needs room for both files. If the drive is nearly full, the still may copy while the video silently fails.

## Verification test

Copy a single Live Photo to a test folder on the drive. Then open that folder and confirm both the image file and its .MOV partner are present and non-zero. If only the image appears, the problem is in the export method, not the drive.

## Rollback and recovery

Do not delete the originals from the iPhone until the test passes. If a partial copy exists, remove the incomplete folder on the drive and re-export from the iPhone rather than resuming, which can leave mismatched pairs. For a controlled diagnosis of why **iphone live photos missing external drive** occurs in your setup, [Ask for help](/#consult).
