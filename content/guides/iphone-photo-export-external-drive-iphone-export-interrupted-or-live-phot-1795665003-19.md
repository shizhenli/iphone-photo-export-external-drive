---
title: "Export Stalls Before Completion? Reconcile iPhone Photos and Live Photos on an External Drive"
description: "Fix an iPhone photo export that stalls before completion and leaves Live Photos missing on an external drive. Step-by-step checks, verification, and safe recovery."
seo_title: "iPhone Export Interrupted or Live Photos Missing: How to Reconcile"
seo_description: "Fix an iPhone photo export that stalls before completion and leaves Live Photos missing on an external drive. Step-by-step checks, verification, and safe recovery."
keywords:
  - "iPhone Export Interrupted or Live Photos Missing: How to Reconcile"
date: 2026-12-05T11:16:47+08:00
publishDate: 2026-12-05T11:16:47+08:00
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

You copied your iPhone photo library to an external drive, but the export starts and then stalls or stops before the whole library is copied, leaving Live Photos missing. Here is how to reconcile that interrupted export.

## Check the last successful file and drive space
Open the external drive and sort by date modified. Note the newest file that copied completely. If the drive has less than 10% free space, the export may have stopped silently. Free space or switch to a larger drive, then retry only the remaining items.

## Inspect Live Photo pairs
For a Live Photo, the still image and its short video must both exist. Look for a .HEIC or .JPG file and a matching .MOV with the same name. If the .MOV is absent, the export was interrupted mid-pair. Do not delete the still image; it is your recovery anchor.

## Run a verification test
Create a small test album with five stills and five Live Photos. Export that album to a new folder on the drive. If all ten items appear with matching .MOV files, the drive and cable are fine and the original stall was likely space or a single corrupt item. If the test stalls, try a different cable or port.

## Recover without duplicating
Reconnect the iPhone and export only the items after the last successful file. If the Photos app offers to resume, accept it. If not, select the remaining items manually. Keep the original drive folder untouched until the new export finishes, so you can roll back by deleting only the incomplete new folder.

If the stall repeats at the same item, that photo may be damaged. Skip it, finish the export, then handle it separately. For a controlled diagnosis of your specific library, [ask for help](/#consult).

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

This approach resolves the **iPhone Export Interrupted or Live Photos Missing: How to Reconcile** scenario without restarting the entire copy.
