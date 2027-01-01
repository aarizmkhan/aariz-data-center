---
title: Build guide
permalink: /build-guide/
---
These are the steps used for each node, so the build can be repeated.

> **Installing erases the computer.** Copy off anything worth keeping first.

## 1. Make the installer USB

1. Download the Ubuntu Server ISO and check its SHA256 checksum.
2. In Rufus, pick the USB drive, select the ISO, and click START.
3. Wait for the green READY bar, then eject the drive.

## 2. Set up the BIOS

On the ThinkCentres, press F1 at power-on:

- Turn on Intel Virtualization Technology (VT-x) and VT-d under Advanced, CPU Setup.
- Set After Power Loss to Power On, so the server restarts after an outage.

## 3. Install Ubuntu Server

1. Press F12 at power-on (Esc, then F9 on the HP) and choose the USB drive.
2. Set a manual IPv4 address:

| Field | Value |
|---|---|
| Subnet | 192.168.4.0/24 |
| Address | the node's address from [The lab]({{ '/lab/' | relative_url }}) |
| Gateway | 192.168.4.1 |
| Name servers | 192.168.4.1, 1.1.1.1 |

{:start="3"}
3. Use the entire disk with LVM, then edit `ubuntu-lv` to the maximum size.
4. Name the server after its node, and turn on **Install OpenSSH server**.

## 4. After the first login

```
sudo apt update && sudo apt upgrade -y
```

On laptops, stop the lid from putting the server to sleep:

```
sudo mkdir -p /etc/systemd/logind.conf.d
printf '[Login]\nHandleLidSwitch=ignore\nHandleLidSwitchExternalPower=ignore\n' | sudo tee /etc/systemd/logind.conf.d/lid.conf
sudo reboot
```

## Changing a node's address later

Edit `/etc/netplan/50-cloud-init.yaml`, set the new address, gateway and name servers, then run `sudo netplan apply`.

## Checklist for each node

- [ ] Shows its own name at the login screen
- [ ] Accepts an SSH login from another computer
- [ ] Reaches the other nodes with `ping`
- [ ] Turned off cleanly with `sudo poweroff`
