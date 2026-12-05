---
title: "Live Photos Not Exporting: Resolve a Stalled External Drive Copy"
description: "Troubleshoot a stalled iPhone photo export to an external drive when live photos not exporting, with checks, result interpretation, a verification test, and recovery steps."
seo_title: "Live Photos Not Exporting? Fix a Stalled iPhone Export to External Drive"
seo_description: "Troubleshoot a stalled iPhone photo export to an external drive when live photos not exporting, with checks, result interpretation, a verification test, and recovery steps."
keywords:
  - "live photos not exporting"
date: 2026-12-05T09:17:11+08:00
publishDate: 2026-12-05T09:17:11+08:00
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

You start copying your iPhone photo library to an external drive, but the export stalls or stops before the whole library is copied. This article isolates that specific stall and helps you restore a complete export.

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

## Confirm the stall point

Open the export progress window and note the exact file or count where it stops. If it always halts at the same item, that item is the blocker. If it stops at a random point, suspect the drive connection or free space. Check the drive's available capacity against the library size; if free space is less than the library size plus 10%, the export cannot finish. Also confirm the drive format is writable (exFAT or APFS for mixed use) and that the cable is connected directly, not through a hub.

## Isolate live photo pairs

A common cause of a stalled copy is **live photos not exporting** cleanly because the still image and its paired video are handled as separate files. In the Photos app, filter by Live Photos and export a small batch of five to a test folder. If those five complete, the issue is likely a single corrupt pair or insufficient space. If they stall, the drive or connection is the problem.

## Verification test

Create a folder named test-export on the drive. Export 20 mixed photos, including at least five Live Photos. Watch until the progress bar closes. Success means all 20 files appear and the folder size matches the source selection. Failure means the stall reproduces and you should note the last file name.

## Rollback and recovery

If the export stopped partway, do not delete the partial folder. Rename it to export-partial and keep it. Then free space or replace the cable, and rerun the export to a new folder. Compare the new folder against the partial one to confirm nothing was lost. If the same item stalls again, exclude that single item and export the rest, then handle the excluded item separately. For guided diagnosis, [ask for help](/#consult).
