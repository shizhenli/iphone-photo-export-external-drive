---
title: "iPhone Photo Export Stuck at Preparing: A Step-by-Step Check"
description: "Troubleshoot an iPhone photo export that hangs at the preparing step before copying to an external drive. Check power, drive format, and file system errors with clear steps."
seo_title: "iPhone Photo Export Stuck at Preparing: A Step-by-Step Check"
seo_description: "Troubleshoot an iPhone photo export that hangs at the preparing step before copying to an external drive. Check power, drive format, and file system errors with clear steps."
keywords:
  - "iphone photo export hangs at preparing"
date: 2026-12-11T09:18:17+08:00
publishDate: 2026-12-11T09:18:17+08:00
draft: false
categories:
  - "Photo Transfer"
category_slug: "photo-transfer"
---

You start exporting a large photo library to an external drive, but the progress bar stays on preparing and never begins copying. Here is a controlled way to diagnose the stall.

## Check power and connection stability

First, confirm the iPhone is charging and the drive has steady power. A bus-powered drive may spin up but fail to mount fully. Disconnect and reconnect the drive directly to the iPhone, avoiding hubs. Then open Files and confirm the drive appears and is writable. If it does not appear, the preparing hang is a connection or power issue, not a Photos bug.

## Verify the drive format

On a Mac or PC, check the drive format. ExFAT or APFS is ideal. If it is NTFS, the iPhone can read but not write, which can cause the export to hang at preparing. Reformat only after backing up existing data.

## Run a small test export

Select ten photos and export them to a new folder on the drive. If this succeeds, the original selection likely includes a corrupted or unsupported item. If it also hangs, the problem is the drive or connection. This is the verification test: a small batch should complete within seconds. If it does not, stop and address the drive first.

## Address a persistent **iphone photo export hangs at preparing** state

If the small test also stalls, restart the iPhone and the drive, then try again. If the hang returns, the drive may have file system errors. Run First Aid or chkdsk on a computer, then retry. As a rollback, delete any partial export folder before starting over to avoid duplicate or incomplete files.

![A laptop showing an iPhone photo export folder and file count](/images/service-detail-960.webp "iPhone photo export verification on a laptop")

If these checks do not resolve it, [ask for help](/#consult) with your drive format and test result.
