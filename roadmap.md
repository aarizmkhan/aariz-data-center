---
title: Roadmap
permalink: /roadmap/
---
Status is based only on what has actually been done and checked.

## Phase 1: Build the nodes

| Task | Status |
|---|---|
| Install Ubuntu on node1 | Done 2026-12-20 |
| Install Ubuntu on node4 | Done 2026-12-20 |
| Install Ubuntu on node2 | Done 2026-12-22, SSH not yet tested (ISSUE-005) |
| Install Ubuntu on node3 | Done 2026-12-25, logged in; named node4 by mistake (ISSUE-008) |
| node5 | Left out (DEC-004) |
| Move nodes to the new router's addresses | Done 2026-12-31 (ISSUE-007) |
| Fix node3's hostname | Done 2027-01-01 (ISSUE-008) |
| Reach every node from the laptop | Done 2026-12-31 |
| Names in `/etc/hosts` on every node | In progress |
| Firewall on every node | In progress: node1 done |
| node4 stays awake with the lid closed | Not confirmed |
| Record each node's memory | Not started |

## Phase 2: The AI assistant

| Task | Status |
|---|---|
| Install Ollama on node1 | Done 2027-01-01 |
| Run a small model on node1 | Next |
| First speed test (EXP-001) | Not started |
| Family chat page (Open WebUI) | Not started |
| Answer from our own documents | Not started |

## Phase 3: Run it like a data center

| Task | Status |
|---|---|
| Monitoring dashboards on node3 | Not started |
| Nightly backups to node4, with a test restore | Not started |
| Database on node2 | Not started |
| Power measurements | Not started |
| Failure test: switch off a node and time recovery | Not started |

## Phase 4: Cluster

| Task | Status |
|---|---|
| k3s on node1 to node4 | Not started |
| Move services into the cluster | Not started |

## Phase 5: Research project

| Task | Status |
|---|---|
| Define the research question (wildfire risk idea) | Not started |
| Literature review | Not started |
| Methodology and data sources | Not started |
| Experiments, results and limitations | Not started |

## Risks

- **Router or network changes** break fixed addresses (ISSUE-007).
- **Old hardware:** node4 has a slow spinning hard drive.
- **Small models on a processor** may be too slow. DEC-005 says measure before buying a GPU.
