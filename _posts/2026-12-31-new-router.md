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

## Next

- Change each node's netplan file and test ping and SSH.
- Run the first model test on node1 (EXP-001).

## What I learned

> *Aariz, write this part.*
