---
title: "Live Photos Not Exporting: Fix a Stalled External Drive Copy"
description: "Troubleshoot a stalled iPhone photo export to an external drive when live photos not exporting. Check drive format, space, and file pairing, then verify and recover safely."
seo_title: "Live Photos Not Exporting: Fix Stalled External Drive Copy"
seo_description: "Troubleshoot a stalled iPhone photo export to an external drive when live photos not exporting. Check drive format, space, and file pairing, then verify and recover safely."
keywords:
  - "live photos not exporting"
date: 2026-12-11T11:15:59+08:00
publishDate: 2026-12-11T11:15:59+08:00
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

You started copying your iPhone photo library to an external drive, but the export stalls or stops before completion, and you suspect **live photos not exporting** is the cause.

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

## Check the drive and connection first

Confirm the external drive has enough free space for the entire library plus the live photo paired videos, which can double the size of still images. On a Mac, open Finder and select the drive; on Windows, check Properties. If free space is less than the library size, the copy will stall near the end. Also verify the drive format is writable (exFAT or APFS for Mac; exFAT for cross-platform). A read-only or NTFS drive on Mac will stop the export.

## Inspect the live photo pairing

Live Photos consist of a still image and a short video file. If the video component is missing or corrupted, the export can hang. In Photos on iPhone, open a suspect photo and check for the LIVE badge. If the badge is missing, the file is a still only. For a controlled test, export a small batch of 10–20 known live photos to a folder on the drive. If that batch completes, the issue is likely drive space or format; if it stalls, the pairing is the problem.

## Verification test

After adjusting space or format, export a single live photo. Then check the destination folder for both the .HEIC and .MOV files with matching names. If both appear, the export path is working. Repeat with a larger batch.

## Rollback and recovery

If the export stalls again, stop the copy, eject the drive safely, and delete any partial files from the destination folder before retrying. Do not overwrite existing files. For persistent stalls, [ask for help](/#consult) to diagnose the specific library state.

## Final check

Reconnect the drive, confirm free space, and run the small-batch test once more. A completed batch with paired files indicates the export can proceed.
