# EIGRP AS 10 Lab: Multiple Paths, Load Balancing and Redundancy

## Objective
Configure EIGRP AS 10 across a bank network with one BRANCH, three intermediate routers (R2, R3, R4), and one HQ — to achieve dynamic routing with multiple paths, load balancing using variance, and redundancy.

## Topology
See `topology.png`

- BRANCH connects to HQ through 3 parallel paths via R2, R3, R4
- All routers run EIGRP in AS 10
- HQ_SERVER simulated as Loopback0 (10.0.0.1/24) on HQ

## IP Addressing

| Link            | Network          |
|-----------------|------------------|
| BRANCH <-> R2   | 192.168.12.0/24  |
| BRANCH <-> R3   | 192.168.13.0/24  |
| BRANCH <-> R4   | 192.168.14.0/24  |
| R2 <-> HQ       | 192.168.25.0/24  |
| R3 <-> HQ       | 192.168.35.0/24  |
| R4 <-> HQ       | 192.168.45.0/24  |
| HQ Loopback     | 10.0.0.0/24      |

## Configurations
See `BRANCH.txt`, `R2.txt`, `R3.txt`, `R4.txt`, `HQ-SERVER.txt`

## EIGRP Neighbors
Verified using `show ip eigrp neighbors` on BRANCH and HQ.
- BRANCH has 3 neighbors (R2, R3, R4) — see `BRANCH_eigrpneighbor.png`
- HQ has 3 neighbors (R2, R3, R4) — see `hq_eigrp neighbors.png`

## Routing Table
See `BRANCH_eigrp route.png` — shows 3 paths to 10.0.0.0/24 (load balancing).

## FD and RD Explanation
- **FD (Feasible Distance):** total cost from this router to the destination.
- **RD (Reported Distance):** cost the next-hop neighbor reports to reach the destination.
- **Feasibility Condition:** RD < FD (ensures loop-free path).

For route 10.0.0.0/24 on BRANCH:
- Best FD = 131072
- Each neighbor reports RD = 130816
- Since 130816 < 131072 for all three paths, all qualify as feasible successors
- EIGRP installs all three in the routing table for load balancing

See `BRANCHtopology.png`

## Variance and Load Balancing
Applied on BRANCH and HQ:

    router eigrp 10
     variance 128
     maximum-paths 6

This allows EIGRP to install unequal-cost feasible-successor paths, enabling traffic to flow across all 3 paths simultaneously.

## Redundancy Test
Shut down one link on BRANCH. Ping to 10.0.0.1 continues to succeed through the remaining paths, confirming redundancy.

## Conclusion
EIGRP AS 10 successfully provides dynamic routing, multi-path load balancing through variance, and redundancy. When one path fails, traffic continues through the remaining feasible successors with no interruption — meeting the bank's high-availability requirement.