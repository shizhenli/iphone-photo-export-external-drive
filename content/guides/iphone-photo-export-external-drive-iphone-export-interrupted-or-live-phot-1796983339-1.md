---
title: "Live Photos Missing After a Copy Interruption: Reconciling the Pair"
description: "Live Photos missing after an interrupted iPhone export? Check the .MOV pair, compare counts, and restore the missing video without re-copying everything."
seo_title: "Live Photos Missing After Interrupted Copy: Reconcile the Pair"
seo_description: "Live Photos missing after an interrupted iPhone export? Check the .MOV pair, compare counts, and restore the missing video without re-copying everything."
keywords:
  - "iPhone Export Interrupted or Live Photos Missing: How to Reconcile"
date: 2026-12-12T11:25:39+08:00
publishDate: 2026-12-12T11:25:39+08:00
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

You copied your iPhone photo library to an external drive, the transfer stopped partway, and now still images appear but the paired Live Photo video is missing.

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

## Confirm the interruption point
Open the destination folder and sort by date or name. A complete Live Photo appears as two files sharing the same base name, for example IMG_1234.HEIC and IMG_1234.MOV. If you see only the image file, the video half never landed. Note the last complete pair; that timestamp marks where the copy stopped.

## Check the source before blaming the drive
On the iPhone, open Photos, select a suspect photo, and swipe up. If it says Live, the video exists on the phone. If it says Still, there is no video to recover and the export was correct. This distinction prevents chasing files that never existed.

## Compare counts, not folders
Count Live Photo pairs on the phone and .MOV files on the drive. A shortfall equal to the files copied after the interruption confirms a partial transfer rather than a format problem. If the drive uses exFAT or APFS, paired files are supported; a FAT32 drive can also truncate large videos, so check the format if shortfalls appear randomly.

## Verification test
Copy one known Live Photo pair manually to a test folder on the drive. Eject safely, reconnect, and confirm both files open. If the pair survives, the drive and cable are sound and only the interrupted batch needs repeating.

## Rollback and recovery
Do not delete the partial export. Move it to a folder named partial-export so you can compare later. Re-copy from the interruption timestamp forward, or use a fresh folder for the full set. Keep the phone library untouched until the drive copy is verified. For a controlled diagnosis of your specific case, [Ask for help](/#consult).

This approach resolves the common case of **iPhone Export Interrupted or Live Photos Missing: How to Reconcile** by separating a stopped copy from a true Live Photo export fault.
