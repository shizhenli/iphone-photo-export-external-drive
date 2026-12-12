---
title: "Live Photos Not Exporting: Why the Paired Video Is Missing After Copying to an External Drive"
description: "Still images copy but the Live Photo video is missing from your external drive. Follow these checks to diagnose and restore the paired video."
seo_title: "Live Photos Not Exporting: Fix Missing Paired Video on External Drive"
seo_description: "Still images copy but the Live Photo video is missing from your external drive. Follow these checks to diagnose and restore the paired video."
keywords:
  - "live photos not exporting"
date: 2026-12-12T09:26:26+08:00
publishDate: 2026-12-12T09:26:26+08:00
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

You copied your iPhone photo library to an external drive, but the still images are there while the paired Live Photo videos are missing. This usually means the export treated the Live Photo as a single still image rather than a still-plus-video pair. Let's diagnose it step by step.

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

## Check the source on the iPhone first
Open Photos on the iPhone, select a Live Photo you expect to be missing, and tap the Live badge. If the badge is absent or grayed out, the photo was never a Live Photo in the library. If the badge plays a short video, the source is intact and the issue is in the export or the destination.

## Inspect the destination files
Connect the external drive and open the export folder. Look for files with a .HEIC or .JPG extension and a matching .MOV file with the same base name. If you see only the still image, the paired video was not written. If you see both but the .MOV is zero bytes, the copy was interrupted. If the drive is formatted exFAT or FAT32, confirm it is writable and has free space; a full or read-only drive will silently drop the video component.

## Run a verification test
Export a single Live Photo to a new folder on the drive. Then check that folder for two files: the still and the .MOV. If both appear, the export method works and the earlier batch likely stalled. If only the still appears, the export tool is stripping the video.

## Rollback and recovery
Do not delete the original iPhone library. Re-export the affected Live Photos to a fresh folder after freeing space or reformatting the drive. Keep the previous export until the new one verifies. If the problem persists, the **live photos not exporting** behavior points to a tool or format limitation;

[Ask for help](/#consult) with your drive format and export method for a targeted fix.
