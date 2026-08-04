# 09 — VPC Peering

**Status:** In progress

## Goal

Create a same-Region VPC peering connection to learn private routing between isolated VPCs. No compute is required; route-table inspection validates the design.

## Cost assessment

**Expected cost:** $0 for VPCs, VPC peering setup, and route-table configuration. Do not deploy EC2, NAT Gateways, endpoints, load balancers, or VPN services. VPC-peering data-transfer charges are not relevant because this lab sends no application traffic.

## Architecture

```text
sa-learning-vpc                     sa-peering-lab-vpc
10.20.0.0/16                        10.30.0.0/16
      │                                      │
      └──────── VPC peering connection ──────┘

Routes required in both directions:
10.20.0.0/16 → peering connection   (in peer VPC)
10.30.0.0/16 → peering connection   (in learning VPC)
```

VPC peering is not transitive: if VPC A peers with VPC B and VPC B peers with VPC C, A cannot automatically reach C through B.

## Implementation steps

### 1. Create a small peer VPC

In **VPC → Your VPCs → Create VPC**, choose **VPC only**:

- Name tag: `sa-peering-lab-vpc`
- IPv4 CIDR: `10.30.0.0/16`
- IPv6: none
- Tenancy: default

Do not create subnets or any other resources in the peer VPC.

### 2. Create and accept the peering connection

In **VPC → Peering connections → Create peering connection**:

- Name: `sa-learning-to-peering-lab`
- Requester VPC: `sa-learning-vpc` (`10.20.0.0/16`)
- Accepter VPC: `sa-peering-lab-vpc` (`10.30.0.0/16`)
- Region: same Region (`ap-south-1`)
- Account: my account

Create it, then select it and choose **Actions → Accept request**. Confirm its state is **Active**.

### 3. Add bidirectional routes

- In a route table used by `sa-learning-vpc`, add:

  ```text
  Destination: 10.30.0.0/16
  Target: peering connection (pcx-...)
  ```

- In the main route table of `sa-peering-lab-vpc`, add:

  ```text
  Destination: 10.20.0.0/16
  Target: the same peering connection (pcx-...)
  ```

Do not change the existing local route or internet routes.

## Validation checklist

- [ ] Peer VPC CIDR `10.30.0.0/16` does not overlap with `10.20.0.0/16`.
- [ ] Peering connection is Active.
- [ ] Learning VPC route table has `10.30.0.0/16 → pcx-...`.
- [ ] Peer VPC route table has `10.20.0.0/16 → pcx-...`.
- [ ] No compute or chargeable network resources were created.

## Cleanup

After validation, delete the peering connection first, remove the two peering routes, then delete `sa-peering-lab-vpc`. Keep `sa-learning-vpc` for later VPC projects.

## Learning capture

### Practical experience gained

- [ ] Explain the non-overlapping CIDR design and the two required route-table entries.

### Solutions architect concepts

- [ ] Explain why VPC peering requires non-overlapping CIDRs and explicit routes in both VPCs.
- [ ] Explain VPC peering non-transitivity and why it does not replace a hub-and-spoke network design at scale.
- [ ] Explain that routing enables a path but security groups and NACLs still control traffic.

### Interview framing

- [ ] Explain when you would use VPC peering and when you would consider Transit Gateway instead.