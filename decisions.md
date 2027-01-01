---
title: Decisions
permalink: /decisions/
---
Each significant choice is recorded with the options considered and the reason. Decisions that are later reversed stay here, marked as replaced.

## DEC-001: Ubuntu Server without a desktop

- **Date:** 2026-12-20
- **Context:** every node needs an operating system.
- **Options:** Ubuntu Server, Ubuntu Desktop, Proxmox.
- **Decision:** Ubuntu Server LTS.
- **Rationale:** no desktop leaves more memory for the actual work, it is widely documented, and it is the usual choice for servers.
- **Consequence:** everything is done by typing commands, with no mouse or windows.

## DEC-002: Fixed addresses and wired Ethernet

- **Date:** 2026-12-20
- **Context:** the nodes need to find each other reliably.
- **Options:** automatic (DHCP) addresses or fixed addresses; Wi-Fi or Ethernet.
- **Decision:** a fixed address for each node, and wired Ethernet through the TL-SG108E switch.
- **Rationale:** a server must stay at the same address, and cables are steadier than Wi-Fi.
- **Consequence:** the addresses must be changed if the router's network changes (ISSUE-007).

## DEC-003: Use the whole disk, with LVM

- **Date:** 2026-12-20
- **Decision:** let the installer use the entire disk with LVM, no encryption, and enlarge `ubuntu-lv` to the maximum.
- **Rationale:** these machines do one job each. Without encryption, a node can restart by itself without someone typing a passphrase.
- **Consequence:** installing erased Windows and everything else on each disk.

## DEC-004: Leave node5 out

- **Date:** 2026-12-26
- **Context:** the VAIO couldn't start the installer (ISSUE-006).
- **Options:** keep troubleshooting, try another operating system, or leave it out.
- **Decision:** leave it out for now.
- **Rationale:** the four other nodes cover every part of the plan, and the VAIO would be the slowest node by far.
- **Consequence:** the lab has four nodes. The untried ideas stay in ISSUE-006.

## DEC-005: Start the language model on node1's processor

- **Date:** 2026-12-21
- **Context:** the goal is a small model that answers family questions.
- **Options:** run it on node1's processor now, or buy a graphics card (GPU) first.
- **Decision:** start on node1's processor with a small model, and measure the speed.
- **Rationale:** it costs nothing, and measurements will show whether a GPU is worth buying.
- **Status:** planned.

## DEC-006: Document the project publicly on GitHub Pages

- **Date:** 2026-12-21
- **Decision:** keep the record on a public GitHub Pages site.
- **Rationale:** it is free, keeps every change in history, and can be shared with reviewers.
- **Consequence:** nothing private goes on the site: passwords, keys, the home's public IP address, serial numbers, full name or school.

## DEC-007: Work in pairs: one operator, one reviewer

- **Date:** 2026-12-31
- **Context:** configuration mistakes (ISSUE-007, ISSUE-008) were easy to make and hard to spot alone.
- **Options:** one person works alone, or two people work together with separate roles.
- **Decision:** for configuration changes, one person types (the operator) and the other reads the screen and checks each line and its output (the reviewer) before it is applied.
- **Rationale:** a second reader catches errors before they take effect. Professional teams use the same idea in pair programming and change reviews.
- **Consequence:** sessions are slightly slower, with fewer mistakes to undo.

## Template

```
## DEC-000: Short title

- **Date:**
- **Context:**
- **Options:**
- **Decision:**
- **Rationale:**
- **Consequence:**
```
