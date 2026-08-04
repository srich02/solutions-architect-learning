# 07 — Launching VPC Resources

**Status:** Complete — validated by learner

## Implementation record

- Launched one Amazon Linux 2023 EC2 instance in a public subnet of `sa-learning-vpc`.
- Selected `t2.nano` to minimize compute cost.
- Used the existing `sa-learning-web-sg` security group.
- Instance reached the `Running` state and passed both EC2 status checks (2/2).
- No Elastic IP, NAT Gateway, load balancer, or additional instance was created.

## Cost assessment

**Expected cost:** small, usage-based EC2, EBS, and public-IPv4 charges while the instance exists. Keep the instance only for the immediate connectivity lab, then terminate it and delete its EBS volume. Target total cost for Projects 7–8: under $0.25.

## Learning capture

### Practical experience gained

- Launched a minimal EC2 workload into a chosen VPC/subnet and verified platform and instance health checks.
- Applied a pre-designed workload security group rather than using a permissive default configuration.

### Solutions architect concepts

- **Placement matters:** an EC2 instance inherits network behavior from its subnet, route table, addressing configuration, and attached security groups.
- **Health layers:** EC2 status checks distinguish AWS infrastructure health from guest-instance health; both must pass before troubleshooting application connectivity.
- **Cost lifecycle:** an instance accrues cost while running; attached EBS storage can continue accruing cost after an instance is stopped. Termination and volume cleanup are part of architecture operations.

### Interview framing

> I placed a minimal Amazon Linux instance in a public subnet with a narrowly scoped web security group and validated both EC2 status checks. I chose the smallest suitable instance and planned immediate termination after connectivity testing, because instance selection and lifecycle management are cost-architecture decisions.