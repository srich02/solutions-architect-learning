# 04 — Build a Virtual Private Cloud

**Status:** Complete — validated by learner

## Goal

Create an isolated VPC foundation in `ap-south-1` that will support the upcoming VPC projects. This first stage creates only the network boundary and subnets; it intentionally creates **no NAT Gateway, EC2 instance, load balancer, VPC endpoint, or public IPv4 address**.

## Cost assessment

**Expected cost:** $0 for the VPC, subnets, route tables, and internet gateway by themselves.

**Avoid in this project:** choosing a VPC wizard option that creates a NAT Gateway, VPC endpoint, EC2 instance, or load balancer. Those resources can incur charges and are outside this project’s scope.

## Target architecture

```text
VPC: sa-learning-vpc (10.20.0.0/16)
├── Public subnet A  (10.20.1.0/24) — ap-south-1a
├── Public subnet B  (10.20.2.0/24) — ap-south-1b
├── Private subnet A (10.20.11.0/24) — ap-south-1a
└── Private subnet B (10.20.12.0/24) — ap-south-1b
```

The address plan provides 65,536 addresses in the VPC and 251 usable addresses in each `/24` subnet. Two Availability Zones provide a foundation for future high-availability designs, even though no workload is deployed today.

## Implementation steps

1. Open **VPC → Your VPCs → Create VPC**.
2. Select **VPC and more** so the console creates the initial subnet layout, then configure it exactly as follows:
   - Name tag auto-generation: `sa-learning`
   - IPv4 CIDR block: `10.20.0.0/16`
   - Availability Zones: `2`
   - Public subnets: `2`
   - Private subnets: `2`
   - NAT gateways: **None**
   - VPC endpoints: **None**
   - DNS options: leave enabled
3. Carefully review the preview. It must show **0 NAT gateways** and **0 VPC endpoints** before you create it.
4. Create the VPC.
5. In **Your VPCs**, verify the VPC CIDR is `10.20.0.0/16`.
6. In **Subnets**, verify the four expected subnet CIDRs. Availability Zone letters can differ by account; record the actual zone IDs privately if needed.

## Validation checklist

- [x] VPC CIDR is `10.20.0.0/16`.
- [x] Two public and two private subnets exist across `ap-south-1a` and `ap-south-1b`.
- [x] The subnets use the planned CIDR layout.
- [x] No NAT Gateway was selected or created.
- [x] No VPC endpoint was selected or created.
- [x] No EC2 instance, load balancer, or public IPv4 address was created for this project.
- [x] Identifiers were kept out of project documentation.

## Cleanup strategy

Keep this VPC for projects 5–12, which build progressively on the same network foundation. It has no direct hourly cost in this configuration. At the end of the VPC sequence, delete dependent resources first, then delete the VPC.

## Learning capture

Complete after validation:

### Practical experience gained

- Created a non-default VPC in `ap-south-1` with CIDR `10.20.0.0/16`, two public subnets, two private subnets, route tables, and an Internet Gateway.
- Verified the VPC resource map and retained no workload or chargeable network service.

### Solutions architect concepts

- **Regional boundary, AZ-local subnets:** a VPC spans one Region; each subnet is bound to exactly one Availability Zone. This lets a workload use multiple AZs without mixing their failure domains.
- **Multi-AZ foundation:** two subnet pairs make future high-availability placement possible for application and database tiers, even though this project has no instances.
- **Internet access is routed, not implied:** an Internet Gateway attached to a VPC does not grant a subnet internet access. A subnet also needs a route to the gateway, and an instance needs appropriate addressing and security controls.
- **Cost-aware networking:** NAT Gateways and VPC endpoints were intentionally excluded because they are not needed to learn the VPC boundary and can incur charges.

### Interview framing

> I began with a `/16` VPC and separate public and private `/24` subnets in two Availability Zones. That provides address-space headroom and an HA-ready network shape without prematurely deploying compute. I attached an Internet Gateway but deliberately excluded NAT Gateways and endpoints: connectivity should be added only when a workload requires it, especially in a credit-limited environment.
