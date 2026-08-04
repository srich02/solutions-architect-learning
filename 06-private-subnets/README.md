# 06 — Creating a Private Subnet

**Status:** Complete — validated by learner

## Goal

Validate that the two private subnets created with the VPC are genuinely private by confirming their addressing behavior and route-table association. A private subnet is a design outcome—not merely a subnet with the word “private” in its name.

## Cost assessment

**Expected cost:** $0. This project is configuration verification only. Do not add a NAT Gateway, EC2 instance, VPC endpoint, or public IPv4 address.

## What makes a subnet private?

A subnet is treated as private when workloads in it cannot receive a public IPv4 address automatically and its route table has no direct default route (`0.0.0.0/0`) to an Internet Gateway. It can later use a NAT Gateway for outbound-only internet access, but we intentionally do not add one in this budget-constrained roadmap.

```text
Private subnet
  ├── Auto-assign public IPv4: disabled
  ├── No route: 0.0.0.0/0 → Internet Gateway
  └── No route: 0.0.0.0/0 → NAT Gateway (for this exercise)
```

## Implementation / validation

For both `sa-learning-subnet-private1-...` and `sa-learning-subnet-private2-...`:

1. Open **VPC → Subnets** and select the subnet.
2. In **Actions → Edit subnet settings**, confirm **Enable auto-assign public IPv4 address** is disabled. If it is enabled, disable it and save.
3. Open the subnet’s **Route table** tab or the associated route table. Confirm:
   - no `0.0.0.0/0 → Internet Gateway` route;
   - no `0.0.0.0/0 → NAT Gateway` route for this low-cost exercise; and
   - the local VPC route remains present.
4. Confirm the subnet belongs to the intended Availability Zone and has the planned CIDR.

## Validation checklist

- [x] Both private subnets have auto-assign public IPv4 disabled.
- [x] Both private subnets use private route tables.
- [x] Neither private route table has a default route to an Internet Gateway.
- [x] Neither private route table has a NAT Gateway route in this exercise.
- [x] Local route for `10.20.0.0/16` remains present.
- [x] No chargeable resource was created.

## Cleanup strategy

Keep the private subnets and their route tables for projects 7–12. They have no direct hourly cost in this state.

## Learning capture

### Practical experience gained

- Validated that both private subnets disable automatic public IPv4 assignment and use route tables without default routes to an Internet Gateway or NAT Gateway.
- Confirmed the VPC-local route remains available for private, internal traffic.

### Solutions architect concepts

- **Private IP vs. private subnet:** a private IP is an address range; a private subnet is an operational design defined by route tables and public-address assignment behavior.
- **VPC-wide attachment is not subnet reachability:** an Internet Gateway attaches to the VPC, but only subnets with a route pointing to it can use it.
- **NAT trade-off:** a NAT Gateway preserves inbound isolation while enabling outbound internet access for private workloads. It is optional for a private subnet and was excluded here to avoid unnecessary cost.

### Interview framing

> I would place application and database tiers in private subnets, disable automatic public addressing, and avoid direct Internet Gateway routes. The application tier could receive narrowly controlled outbound access through a NAT Gateway when required; the database tier would normally have no internet route at all.