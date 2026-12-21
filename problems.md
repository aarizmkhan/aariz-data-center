---
title: Problems solved
permalink: /problems/
---
Each entry records what happened, why, and what fixed it.

## The USB drive was missing from the boot menu

- **Seen on:** node1
- **Symptom:** the startup menu listed only Windows and network boot.
- **Cause:** the USB had not been written as a bootable drive yet.
- **Fix:** write the Ubuntu ISO with Rufus. The drive then appeared in the menu.

## The server addresses overlapped with the router's range

- **Seen on:** the home router
- **Symptom:** the router was handing out addresses from .10 to .210, which included the ones planned for the servers.
- **Cause:** two devices could have ended up with the same address.
- **Fix:** start the router's automatic range at .64.

## Ubuntu used only 100 GB of the disk

- **Seen on:** node1 and node4
- **Symptom:** the installer planned a 100 GB system volume and left 135 GB unused on node1 and 828 GB on node4.
- **Cause:** the installer's default LVM layout leaves free space.
- **Fix:** edit `ubuntu-lv` to the maximum size before confirming.

## The VAIO freezes at "GRUB" (still open)

- **Seen on:** node5
- **Symptom:** the USB starts, prints GRUB, and stops.
- **Checked so far:** the Core 2 T5600 is a 64-bit processor and the laptop has 2.49 GB of memory, so Ubuntu Server should be able to run.
- **Best guess:** the old BIOS has trouble reading this USB drive.
- **Next test:** rewrite the USB in Rufus using DD Image mode, then try a smaller drive.

## Template for the next problem

```
## What went wrong, in one line

- **Seen on:**
- **Symptom:**
- **Cause:**
- **Fix:**
- **How I found it:**
```
