---
title: Problems and resolutions
permalink: /problems/
---
Each problem gets an ID so journal entries and decisions can refer to it. An issue is marked **Resolved** only when the fix was checked and seen to work. The troubleshooting path is kept, including attempts that failed.

| ID | Problem | Node | Status |
|---|---|---|---|
| ISSUE-001 | USB drive missing from the boot menu | node1 | Resolved |
| ISSUE-002 | Server addresses inside the router's automatic range | router | Superseded by ISSUE-007 |
| ISSUE-003 | Ubuntu used only 100 GB of the disk | node1, node4 | Resolved |
| ISSUE-004 | Diagnostics screen opened instead of the BIOS | node2 | Fix not yet confirmed |
| ISSUE-005 | OpenSSH option unclear during install | node3, node2 | Resolved on node3, open on node2 |
| ISSUE-006 | VAIO freezes at "GRUB" | node5 | Open, node left out |
| ISSUE-007 | New router, and no node answers | node1 to node4 | Resolved |
| ISSUE-008 | Two machines named node4 | node3 | Resolved |
| ISSUE-009 | Two commands typed on one line | node1 | Resolved |

## ISSUE-001: USB drive missing from the boot menu

- **Date identified:** 2026-12-20
- **Category:** Installation
- **Expected:** the F12 startup menu lists the Ubuntu USB.
- **Actual:** it listed only Windows Boot Manager and two network boot options.
- **Investigation:** checked the cables and ports, then the state of the USB drive.
- **Root cause:** the Ubuntu file had not been written to the USB as a bootable drive yet.
- **Resolution:** wrote the ISO with Rufus in ISO Image mode.
- **Validation:** the F12 menu then showed "UEFI: SMI USB DISK 1100", and the installer started.
- **Lesson:** copying an ISO file onto a USB drive doesn't make it bootable. It has to be written with a tool like Rufus.

## ISSUE-002: Server addresses inside the router's automatic range

- **Date identified:** 2026-12-20
- **Category:** Network
- **Expected:** addresses .11 to .15 are free for the servers.
- **Actual:** the router was handing out addresses from .10 to .210, which included them.
- **Root cause:** the router's default DHCP range covered almost the whole network.
- **Resolution:** changed the DHCP start address to .64.
- **Validation:** not recorded.
- **Outcome:** superseded. The router was replaced (ISSUE-007).
- **Lesson:** fixed addresses must sit outside the range the router hands out, or two devices can end up with the same address.

## ISSUE-003: Ubuntu used only 100 GB of the disk

- **Date identified:** 2026-12-20
- **Category:** Installation
- **Expected:** Ubuntu uses the whole disk.
- **Actual:** the installer planned a 100 GB system volume and left the rest unused: 135 GB on node1 and 828 GB on node4.
- **Root cause:** the installer's default LVM layout leaves free space on purpose, so it can be added later.
- **Resolution:** edited `ubuntu-lv` to the maximum size before confirming the install.
- **Validation:** the storage summary showed `/` at 235.421G on node1 and 928.457G on node4.
- **Lesson:** read the storage summary before confirming. Defaults aren't always what you want.

## ISSUE-004: Diagnostics screen opened instead of the BIOS

- **Date identified:** 2026-12-22
- **Category:** Hardware setup
- **Expected:** the BIOS setup screen, to set After Power Loss.
- **Actual:** Lenovo Diagnostics UEFI opened.
- **Root cause (likely):** the wrong function key was pressed at startup. On these ThinkCentres, F1 opens the BIOS, F10 opens diagnostics and F12 opens the boot menu.
- **Resolution:** press Esc, restart, and tap F1.
- **Validation:** not yet confirmed that the setting was saved on node2.

## ISSUE-005: OpenSSH option unclear during install

- **Date identified:** 2026-12-25
- **Category:** Installation
- **Expected:** OpenSSH server selected, so the node can be reached from another computer.
- **Actual:** on node3 the box showed `[_]`, where the underscore was the cursor, not a check mark.
- **Resolution:** pressed Space until it showed `[X] Install OpenSSH server`.
- **Validation:** node3's screen showed `[X]` before continuing.
- **Still open:** node2's screen looked similar and hasn't been checked. Test with `ssh USERNAME@ADDRESS`. If it's refused, run `sudo apt install -y openssh-server` on node2.

## ISSUE-006: VAIO freezes at "GRUB"

- **Date identified:** 2026-12-20
- **Category:** Hardware compatibility
- **Node:** node5 (Sony VAIO, Intel Core 2 T5600, 2.49 GB RAM)
- **Expected:** the Ubuntu installer starts.
- **Actual:** F11 starts the USB, the screen shows only "GRUB", and nothing happens for several minutes.
- **Ruled out:**
  - The processor: the Core 2 T5600 is 64-bit.
  - Memory: 2.49 GB is enough for Ubuntu Server without a desktop.
  - The USB itself: it installed node1 to node4 without problems.
- **Tried:**
  - USB written in ISO Image mode: froze at GRUB.
  - USB rewritten in DD Image mode: froze at GRUB.
  - Windows Safe Mode: no effect, because the USB boots before Windows loads.
- **Best guess:** the 2006 BIOS can't fully read a modern 64 GB USB drive.
- **Untried:** a smaller 8 or 16 GB USB drive, and the Debian 13 netinst installer.
- **Outcome:** open. node5 is left out of the lab (DEC-004).
- **Lesson:** old hardware can fail in ways that are hard to diagnose. Knowing when to stop is part of the work.

## ISSUE-007: New router, and no node answers

- **Date identified:** 2026-12-31
- **Category:** Network
- **Expected:** `ping` reaches node1 to node4 from the laptop.
- **Actual:** no node answered.
- **Investigation:** on the Mac, `ipconfig getifaddr en0` showed `192.168.4.36`, and `route -n get default` showed the gateway `192.168.4.1`.
- **Root cause:** the nodes keep fixed addresses from the old router (192.168.254.x, gateway .254). The new router uses 192.168.4.x, so they are on different networks.
- **Alternatives considered:** change the new router to the old numbers, or change each node to the new numbers.
- **Resolution:** edited each node's netplan file to 192.168.4.11 to .14 with gateway 192.168.4.1, then run `sudo netplan apply`.
- **Found during the fix (2026-12-31):** on node1 the name server had been entered as `192.168.4.1/24`. A name server is a single address, so the `/24` was removed. The installer writes the list one item per line, which is equivalent to the `[a, b]` form.
- **Validation:** on 2026-12-31, all four nodes (192.168.4.11 to .14) were reachable from the laptop.
- **Outcome:** resolved.
- **Lesson:** fixed addresses depend on the router. When everything stops answering at once, check the network first.

## ISSUE-008: Two machines named node4

- **Date identified:** 2026-12-31
- **Category:** Configuration
- **Expected:** the ThinkCentre at address .13 is named `node3`.
- **Actual:** its login screen showed `node4 login:`, the same name as the HP laptop.
- **Investigation:** the welcome screen showed interface `eno2`, a 238 GB disk and the address 192.168.254.13, all of which match the ThinkCentre installed as node3, not the HP laptop (`eno1`, 1 TB disk).
- **Root cause:** the wrong server name was typed on the installer's profile screen.
- **Resolution:** `sudo hostnamectl set-hostname node3`, then replaced `node4` with `node3` in `/etc/hosts`.
- **Validation:** on 2027-01-01 the prompt showed `khanaariz@node3`.
- **Outcome:** resolved.
- **Lesson:** check the hostname as well as the address after every install.

## ISSUE-009: Two commands typed on one line

- **Date identified:** 2027-01-01
- **Category:** Command usage
- **Expected:** the Ollama installer runs.
- **Actual:** `sh: 0: cannot open ollama: No such file`, and on the second try also `curl: (23) Failure writing output to destination`.
- **Investigation:** the screen showed the install command and the model command typed as one line: `curl -fsSL https://ollama.com/install.sh | sh ollama run granite4.1:3b --verbose`. The first attempt also had a lowercase `l` in `-fsSL` and spaces inside `granite4.1:3b`.
- **Root cause:** everything after `sh` was treated as input for `sh`, so it tried to open a file named `ollama` and stopped reading the download.
- **Resolution:** ran the two commands separately, pressing Enter after each. The install line ends at `| sh`.
- **Validation:** the installer finished with "Install complete".
- **Lesson:** when instructions show commands in separate blocks, run them one at a time, and wait for each to finish. Letter case and spaces matter.

## Template

```
## ISSUE-000: What went wrong, in one line

- **Date identified:**
- **Category:**
- **Expected:**
- **Actual:**
- **Investigation:**
- **Root cause:**
- **Alternatives considered:**
- **Resolution:**
- **Validation:**
- **Lesson:**
```
