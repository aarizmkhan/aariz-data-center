---
title: A new router breaks the network
---
> *Drafted by Claude from the session, then reviewed. Retrospective entry.*

**Phase:** 1, Build the nodes

## What was done

- After the home router was replaced, no node answered a ping (ISSUE-007).
- Found the new network from the Mac: address `192.168.4.36`, gateway `192.168.4.1`.
- Worked out the cause: the nodes still use the old router's numbers (192.168.254.x).
- Planned the fix: new fixed addresses, 192.168.4.11 to .14.
- Connected Claude to the GitHub repository and started a formal structure for the record: problem IDs, decisions, glossary and roadmap.

## Evening session: moving the nodes to the new network

- Edited the netplan file on node1 at its console. The installer's version was kept and two lines were corrected: the node address, and a name server entry that had been typed with `/24`, which is invalid for a name server.
- Found that the ThinkCentre at address .13 had been given the hostname `node4` during installation, the same name as the HP laptop (ISSUE-008). Renaming it to `node3` was planned.
- Opened node4's netplan file to apply the same change.
- Enlarged the console font to make the screens easier to read.

The configuration used for each node (node1 shown; only the interface and address change per node):

```yaml
network:
  version: 2
  ethernets:
    eno2:                      # eno1 on node4
      addresses:
        - 192.168.4.11/24      # .12, .13, .14 on the other nodes
      routes:
        - to: default
          via: 192.168.4.1     # new router (gateway)
      nameservers:
        addresses:
          - 192.168.4.1        # a single address, no /24
          - 1.1.1.1
```

Applied and tested with:

```
sudo netplan apply
ping -c 3 192.168.4.1
```

## Not finished

- Ping and SSH from the laptop to each node haven't been confirmed (ISSUE-007 stays open).
- The hostname correction on node3 hasn't been confirmed (ISSUE-008).
- node2 and node3 still need the same netplan change.

## Next

- Finish the netplan change on every node, then ping and SSH to 192.168.4.11 to .14 from the laptop.
- Update `/etc/hosts` on every node with the new addresses.
- Run the first model test on node1 (EXP-001).

## What I learned

> *Notes from the team, written up formally.*

- **Teamwork matters in infrastructure work.** Setting up several machines involves long sequences of precise steps, and mistakes are easy to miss when working alone.
- **Working in pairs reduces errors.** One person types the commands and configuration, while the second reads the screen and checks each line and its output before moving on. This is similar to pair programming and the "four-eyes" review used in professional operations teams. It caught mistakes such as a wrong address and a misplaced `/24` before they were applied (DEC-007).
- **Small syntax details matter.** Configuration files like netplan depend on exact spacing and formats. One extra `/24` is enough to make a file invalid.
- **Check identity as well as connectivity.** A machine can have the right address but the wrong name. Checking `hostname` after installation would have caught ISSUE-008 earlier.
