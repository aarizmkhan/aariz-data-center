---
title: Glossary
permalink: /glossary/
---
Terms met during the project, in simple language. Entries are updated as understanding improves.

## Hardware and startup

**BIOS / UEFI** (first met 2026-12-20)
: The built-in program that runs when a computer powers on, before any operating system. UEFI is the modern version. On the ThinkCentres, F1 opens it.
: *In this project:* used to turn on virtualization and set After Power Loss.

**Boot menu** (2026-12-20)
: A list of devices the computer can start from. F12 on the ThinkCentres, F9 on the HP, F11 on the VAIO.

**GRUB** (2026-12-20)
: The program that starts Linux. If it loads but goes no further, the rest of the system couldn't be read.
: *In this project:* where the VAIO stopped (ISSUE-006).

**VT-x and VT-d** (2026-12-20)
: Intel processor features that let one computer run virtual machines and give them direct access to hardware.
: *In this project:* turned on now for later phases.

**SED (self-encrypting drive)** (2026-12-22)
: A drive that can encrypt its own data. It installs normally when that feature isn't locked.
: *In this project:* node2's KIOXIA drive.

## Installing Ubuntu

**ISO file** (2026-12-20)
: A single file containing a whole installation disc.

**Rufus: ISO mode and DD mode** (2026-12-20)
: A Windows tool that writes an ISO to a USB drive. ISO mode copies the files. DD mode copies the image exactly, byte for byte, which some old computers handle better.

**Checksum (SHA256)** (2026-12-20)
: A fingerprint of a file. If it matches the published one, the download is complete and unchanged.

**LVM (Logical Volume Manager)** (2026-12-20)
: A layer that lets disk space be split into flexible "logical volumes" that can be resized later.
: *In this project:* `ubuntu-lv` is the volume holding Ubuntu (ISSUE-003).

**Ubuntu Server LTS** (2026-12-20)
: A version of Linux for servers, with no desktop. LTS means long-term support with years of security updates.

## Networking

**IP address** (2026-12-20)
: A device's address on a network, such as `192.168.4.11`.

**DHCP** (2026-12-20)
: How a router hands out addresses automatically. The range it uses must not overlap fixed addresses (ISSUE-002).

**Static (fixed) IP address** (2026-12-20)
: An address set by hand that never changes. Servers use them so other machines can always find them.

**Subnet and /24** (2026-12-20)
: A group of addresses that can talk directly. `/24` means the first three numbers are shared, as in 192.168.4.x.

**Gateway** (2026-12-20)
: The router's address. Traffic for the internet goes through it.

**DNS / name server** (2026-12-20)
: A service that turns names like ubuntu.com into IP addresses.

**MAC address** (2026-12-20)
: A permanent hardware ID for each network port, such as `8c:16:45:dd:58:04`.

**Netplan** (2026-12-31)
: Ubuntu's network settings file, in `/etc/netplan/`. Applied with `sudo netplan apply`.

**YAML** (2026-12-31)
: A text format for settings where indentation (spaces) shows structure. Netplan files use it, so wrong spacing breaks them.

**Ping** (2026-12-20)
: A command that checks whether another device answers on the network.

**Switch** (2026-12-20)
: A box that connects several wired devices to one network. This lab uses a TP-Link TL-SG108E.

## Servers and remote access

**Node** (2026-12-20)
: One computer in a group of computers that work together.

**SSH and OpenSSH** (2026-12-20)
: SSH is a secure way to control a computer from another one by typing commands. OpenSSH is the program that provides it.

**Firewall (ufw)** (2026-12-26)
: Rules about which network connections a computer accepts. `ufw` is Ubuntu's simple firewall tool.

**Hostname** (2026-12-31)
: A computer's name on the network, such as `node3`. Shown by the `hostname` command and changed with `hostnamectl` (ISSUE-008).

**nano** (2026-12-31)
: A simple text editor in the terminal. Ctrl+O saves, Ctrl+X exits.

**Pair work (operator and reviewer)** (2026-12-31)
: One person makes a change while a second checks it before it takes effect (DEC-007).

**sudo** (2026-12-20)
: Runs one command with administrator rights.

## AI and data center (coming up)

**LLM (large language model)** (2026-12-21)
: A program trained on large amounts of text to answer questions and write.

**Ollama** (2026-12-21)
: A tool that downloads and runs language models on your own computer.

**API and port** (2027-01-01)
: An API is a way for programs to talk to another program. A port is a numbered door on a computer for one service. Ollama's API uses port 11434.

**127.0.0.1 (localhost)** (2027-01-01)
: An address that always means "this same computer". A service listening only there can't be reached from other devices.

**systemd service** (2027-01-01)
: A program that Ubuntu starts automatically at boot and restarts if it stops. Ollama installs itself as one.

**Pipe (`|`)** (2027-01-01)
: Sends the output of one command into another. `curl ... | sh` downloads a script and runs it (ISSUE-009).

**Tokens per second** (2026-12-21)
: How fast a model writes. A token is about three quarters of a word.

**GPU and VRAM** (2026-12-21)
: A graphics card, and its memory. Language models run much faster on a GPU, and VRAM decides which models fit.

**Kubernetes and k3s** (2026-12-21)
: Software that runs programs across several computers and moves them when one fails. k3s is a lightweight version.
