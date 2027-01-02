---
title: Installing Ollama on node1
---
**Phase:** 1 finishing, 2 starting

## What was done

- Confirmed node3's hostname: its prompt now shows `node3` (ISSUE-008 resolved).
- Added all four nodes to `/etc/hosts`, so they can reach each other by name.
- On node1: installed all pending updates and turned on the firewall, allowing SSH.
- Installed Ollama on node1, the first step of Phase 2.

### Ollama installation on node1

Command:

```
curl -fsSL https://ollama.com/install.sh | sh
```

Output (transcribed from the console):

```
>>> Installing ollama to /usr/local
>>> Downloading ollama-linux-amd64.tar.zst
######################################################## 100.0%
>>> Creating ollama user...
>>> Adding ollama user to render group...
>>> Adding ollama user to video group...
>>> Adding current user to ollama group...
>>> Creating ollama systemd service...
>>> Enabling and starting ollama service...
>>> The Ollama API is now available at 127.0.0.1:11434.
>>> Install complete. Run "ollama" from the command line.
WARNING: No NVIDIA/AMD GPU detected. Ollama will run in CPU-only mode.
```

**What the output shows:**

- Ollama runs as its own `ollama` user and as a system service, so it starts automatically after every restart.
- Its API listens on port 11434, only on node1 itself (127.0.0.1) for now. Other devices can't reach it yet.
- The GPU warning is expected. node1 has no graphics card, so models run on the processor, as planned in DEC-005.

## Problems

- The first two attempts failed because two commands were typed on one line (ISSUE-009).
- The chat page steps were first tried on node3 instead of node1. Nothing was changed there.

## Next

- Download and test the first model: `ollama run granite4.1:3b --verbose`, and record the speed as EXP-001.
- Allow the home network to reach Ollama, then build the simple chat page for phones.
- Updates, firewall and `/etc/hosts` on any node not yet done.

## What I learned

> *Aariz, write this part.*
