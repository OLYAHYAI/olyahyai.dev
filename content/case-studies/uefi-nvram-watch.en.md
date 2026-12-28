---
title: "UEFI NVRAM failure: reliable dumps, root-cause analysis and a watchdog"
slug: "uefi-nvram-failure-watchdog"
date: 2026-11-13
weight: 7
summary: "Reading a BIOS chip until two dumps match, showing that the UEFI NVRAM is saturated by the firmware's own writes, then adding a monitoring script with measured alert thresholds."
tags: ["UEFI", "Forensics", "Monitoring"]
stack: ["flashrom", "Python", "systemd", "Proxmox Backup Server"]
---

## Context

A PC running Proxmox Backup Server in the homelab kept failing: the motherboard would no longer boot properly. The lead: the UEFI NVRAM, the area of the BIOS chip that stores firmware variables, might be full. To check, the chip was read directly with flashrom, without a clip, then analysed.

## Making the read reliable first

- The first two reads of the chip were not identical: almost all the errors were "1 read as 0", a sign of a weak signal or a disturbed bus. They were discarded as **unreliable**.
- After removing the CMOS battery and unplugging the laptop charger (on top of the power supply's mains cable), two successive reads became identical.
- Compared with the official BIOS image, the chip differs only in the ME region (written during operation, normal), the NVRAM and 9 isolated bytes. The **BIOS code is intact**.

## What the NVRAM shows

| Measure | Fresh 2209 image | 10/11 failure | 13/11 failure |
|---|---|---|---|
| Fill of the two stores | 11,2 % / 0 % | 99 % / 84 % | 93 % / 94 % |
| Crash logs (dump-type) | 0 | 162 | 0 |
| Setup rewritten | 0 times | not measured | 21 times |

On 13/11 the NVRAM holds 386 entries. The most rewritten are the Setup variables (19 times), the OCMR settings (3 times) and the memory training data (3 times).

## What it tells us

- The 10/11 failure was linked to kernel crash logs (efi_pstore). **The 13/11 one is not**: the saturation comes from the firmware's own writes.
- The working hypothesis, still to be checked: forced power-offs during writes leave both stores full, and the firmware can no longer recover.
- The 12/11 crash left no trace: more likely a hardware freeze (memory, power supply or NVMe) than a kernel panic.

## Monitoring, so it is not discovered too late

A small script, `nvram-watch`, rereads the BIOS area with flashrom, analyses the NVRAM and writes "OK" or "ALERT" to the system journal. It runs 10 minutes after each boot, then once a day, through a systemd timer. Alert thresholds:

- a store more than 50 % full;
- Setup rewritten more than 4 times;
- at least one failed boot recorded;
- at least one crash log;
- a corrupted variable header.

The values from the two failures serve as reference: the 13/11 state would trigger several alerts, the fresh image none.

## Limits

The root cause is not proven: the forced power-off hypothesis remains to be verified, and the script detects the saturation without fixing it. Conclusions from the first set of reads are deliberately left out, since those reads were unreliable.

## Takeaway

Before analysing a chip, make sure the read is repeatable: two identical dumps are worth more than one "probable". And a failure you cannot yet explain can already be monitored with measured thresholds.
