---
title: "Live Photos Not Exporting: Fix a Stalled Photo Export to External Drive"
description: "Troubleshoot a stalled iPhone photo export to an external drive when live photos not exporting. Check space, format, and resume safely."
seo_title: "Live Photos Not Exporting: Fix a Stalled Photo Export to External Drive"
seo_description: "Troubleshoot a stalled iPhone photo export to an external drive when live photos not exporting. Check space, format, and resume safely."
keywords:
  - "live photos not exporting"
date: 2026-12-19T11:16:59+08:00
publishDate: 2026-12-19T11:16:59+08:00
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

You're copying your iPhone photo library to an external drive, but the export starts and then stalls before completion, leaving you unsure whether **live photos not exporting** is the cause.

## Check drive space and format first

Connect the drive and open Finder or File Explorer. Confirm the drive has at least twice the free space of your photo library size. If free space is less than the library size, the export will stall near the end. Also check the format: exFAT or APFS works for large libraries; FAT32 caps files at 4 GB and can cause silent stalls. If the format is wrong, stop and reformat the drive after backing up existing data.

## Isolate the live photo pair

Live Photos are two files: a HEIC image and a MOV video. If the MOV is missing or corrupt, the export can hang on that item. In Photos, open a few recent Live Photos and play them. If playback fails or shows a static image only, that item may be the blocker. Note the date range and try exporting a smaller batch from that range to see if the stall repeats.

## Verification test

Create a test folder on the drive. Export 20 photos that include at least five Live Photos. If the test completes, the drive and cable are likely fine, and the stall is library-size or item-specific. If it stalls again, try a different cable or port, then repeat the test.

## Rollback and recovery

If the export stopped partway, do not delete anything from the iPhone. On the drive, compare the copied folder count against the iPhone album count. Resume by exporting only the missing date range into a new folder, then merge later. Keep the original library intact until you verify every file opens.

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

If the stall persists after these checks, [Ask for help](/#consult) with your drive format, free space, and the date range where it stops.
