---
title: "Live Photos Stall the Export: Isolate the Paired Video Before Copying"
description: "Troubleshoot a stalled iPhone photo export to an external drive by isolating Live Photo paired videos, with exact checks, a verification test, and recovery steps."
seo_title: "Live Photos Not Exporting: Isolate Paired Video to Fix Stalled Copy"
seo_description: "Troubleshoot a stalled iPhone photo export to an external drive by isolating Live Photo paired videos, with exact checks, a verification test, and recovery steps."
keywords:
  - "live photos not exporting"
date: 2026-12-15T11:16:53+08:00
publishDate: 2026-12-15T11:16:53+08:00
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

## Troubleshooting

You start copying your iPhone photo library to an external drive, but the export stalls partway through and never finishes. This points to a specific culprit: Live Photos, which are stored as a still image plus a short paired video. If that video is missing, corrupt, or unreadable by the drive, the copy can hang instead of skipping it. Here is how to isolate the problem. First, confirm the drive is writable and has enough free space: open Finder or File Explorer, check the drive's format (exFAT or APFS is safest), and verify free space exceeds the library size. If the drive is read-only or nearly full, the export will stop; reformat or free space before retrying. Next, narrow down whether Live Photos are the trigger. In the Photos app, create a temporary album containing only non-Live photos (tap Albums, then Media Types, then Stills), and export that album to a test folder on the drive. If the stills-only export completes, the stall is tied to Live Photos. Then test a small batch of Live Photos: select five, export them, and watch whether the progress bar freezes on a specific item. If it does, note that item and remove it from the selection. This is the practical fix for **live photos not exporting** when the copy stops before completion. Verification test: export the full library again after excluding the problematic Live Photos; the progress bar should reach 100 percent and the drive should contain both the still and its paired .MOV file for each Live Photo. If the export still stalls, stop and do not delete anything from the iPhone. Rollback note: keep the original library intact until the drive copy is verified; if the export fails, eject the drive safely and retry with a smaller batch. For guided diagnosis, [Ask for help](/#consult).

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")
