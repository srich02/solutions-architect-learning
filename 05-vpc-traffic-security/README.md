# 05 — VPC Traffic Flow and Security

**Status:** Complete — validated by learner

## Goal

Understand how routes, security groups, and network ACLs combine to control traffic in the VPC created in Project 4. Create a security group that permits only the web traffic a future public web server would need—without launching any compute.

## Cost assessment

**Expected cost:** $0. Route tables, security groups, and network ACL configuration have no direct hourly cost. Do not launch EC2 instances, NAT Gateways, load balancers, or VPC endpoints in this project.

## Traffic model

```text
Internet client
  │ TCP 80 / TCP 443 (future web traffic)
  ▼
Internet Gateway
  ▼
Public subnet route table: 0.0.0.0/0 → Internet Gateway
  ▼
Future web server security group: allow inbound TCP 80 and 443
  ▼
Future web server
```

Security groups are **stateful**: return traffic for an allowed inbound connection is automatically allowed. Network ACLs are **stateless**: inbound and outbound rules must both allow a flow. We will leave the default network ACL unchanged and use a security group for workload-level control.

## Implementation steps

### 1. Inspect route tables

In **VPC → Route tables**, find the route table associated with the public subnets. Confirm it contains:

```text
Destination: 0.0.0.0/0
Target: Internet Gateway (igw-...)
```

Find a private-subnet route table. Confirm it has **no** `0.0.0.0/0` route to an Internet Gateway or NAT Gateway.

### 2. Create the future web-server security group

In **VPC → Security groups → Create security group**:

- Name: `sa-learning-web-sg`
- Description: `Future public web server: HTTP and HTTPS only`
- VPC: select `sa-learning-vpc`

Inbound rules:

| Type | Protocol | Port | Source | Why |
| --- | --- | --- | --- | --- |
| HTTP | TCP | 80 | `0.0.0.0/0` | Public HTTP test traffic only. |
| HTTPS | TCP | 443 | `0.0.0.0/0` | Public HTTPS traffic for a future production delivery path. |

Keep the default outbound rule for now: all outbound traffic. We will refine egress once an actual workload and its dependencies exist.

**Do not add SSH (22), RDP (3389), database ports, or all-traffic inbound rules.** No instance exists yet, so none are needed.

## Validation checklist

- [x] Public subnet route table has `0.0.0.0/0 → Internet Gateway`.
- [x] Private subnet route table has no default route to an Internet Gateway or NAT Gateway.
- [x] `sa-learning-web-sg` exists in `sa-learning-vpc`.
- [x] Inbound access is limited to TCP 80 and TCP 443 from `0.0.0.0/0`.
- [x] No SSH, RDP, database, or unrestricted inbound rule exists.
- [x] No compute or paid network resource was created.

## Cleanup strategy

Keep this security group through the VPC series because a later EC2 exercise can use it. It has no direct cost. Before deleting the VPC at the end of the sequence, delete this security group after any attached network interfaces are removed.

## Learning capture

### Practical experience gained

- Inspected public and private route-table behavior in the learning VPC.
- Created a workload-level security group for a future web tier with only HTTP and HTTPS ingress.
- Verified that no compute or chargeable network component was needed to validate the network-control design.

### Solutions architect concepts

- **Route selection and reachability:** a route table determines where packets can go; an Internet Gateway is a VPC edge target. A security group cannot create a route, so opening a port alone never makes a resource internet reachable.
- **Stateful vs. stateless filtering:** security groups automatically allow return traffic for established flows. Network ACLs evaluate inbound and outbound traffic independently, so both directions require rules.
- **Layered security:** a public web tier can expose only TCP 80/443 while management access remains closed. In production, management would use a controlled path such as Systems Manager rather than broadly exposing SSH.

### Interview framing

> I separate routing from filtering. The public subnet has a default route to the Internet Gateway, but the web-tier security group independently allows only HTTP and HTTPS. This gives the workload the minimum public exposure it needs; I keep management and database ports closed and place sensitive tiers in private subnets.