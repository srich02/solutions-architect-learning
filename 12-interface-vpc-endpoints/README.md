# 12 — VPC Endpoints: Interface Endpoint Design

**Status:** Complete — validated and cleaned up

## Goal

Understand the difference between the existing no-hourly-cost S3 Gateway Endpoint and an **Interface VPC Endpoint** (AWS PrivateLink). Decide whether a short-lived Interface Endpoint lab is justified within the student-credit budget.

## Cost gate

**Expected cost:** non-zero. Interface endpoints usually charge per endpoint-hour and per GB processed. The price varies by Region and can continue accruing while the endpoint exists, even when no application traffic is sent.

**Lab budget proposal:** maximum $0.25, one endpoint in one Availability Zone, no traffic generator, and deletion immediately after configuration validation. Do not create it until the learner explicitly approves this paid, short-lived lab.

## Production scenario

A private application needs to call an AWS service without public internet egress, NAT Gateway dependency, or an Internet Gateway route. An Interface Endpoint creates one or more private network interfaces in selected subnets and can use private DNS so the normal service hostname resolves to private endpoint addresses.

For production, choose the number of AZs based on availability requirements. One endpoint in one AZ is a low-cost learning pattern but is not an HA production pattern. Multiple endpoints improve resilience but increase hourly cost.

## Gateway versus Interface endpoint

| Property | S3 Gateway Endpoint | Interface Endpoint |
| --- | --- | --- |
| Typical services | S3, DynamoDB | Many AWS and partner services |
| Network mechanism | Route-table prefix-list route | PrivateLink elastic network interface |
| Security group | Not attached | Attached and controls inbound service traffic |
| DNS | No private endpoint ENI DNS required | Private DNS commonly maps service hostnames to endpoint ENIs |
| Endpoint-hour charge | No | Usually yes |
| Data processing | Normal service usage | Typically endpoint data-processing charges |

## Proposed hands-on design

If approved, create one Interface Endpoint for the regional EC2 API service:

```text
Service: com.amazonaws.ap-south-1.ec2
Subnets: one private subnet only
Private DNS: enabled
Security group: allow inbound HTTPS (TCP 443) from 10.20.0.0/16 only
```

No EC2 instance or traffic generator will be created. Validation will cover endpoint state, endpoint network interface placement, private DNS setting, and least-privilege security-group rule. The endpoint will then be deleted.

## Decision record

- [x] Learner approved the maximum $0.25 short-lived Interface Endpoint lab.
- [x] Current student-credit balance was checked before deployment.
- [x] Service, AZ count, security group, private DNS choice, and cleanup plan were reviewed before creation.
- [x] One endpoint for `com.amazonaws.ap-south-1.ec2` was created in one private subnet.
- [x] Private DNS was enabled and the endpoint reached Available state.
- [x] Dedicated security group limited endpoint ingress to TCP 443 from `10.20.0.0/16`.
- [x] Endpoint and dedicated security group were deleted after validation.

## Learning capture

### Practical experience gained

- Created one short-lived EC2 Interface Endpoint in a private subnet, enabled private DNS, inspected its private endpoint network interface, and applied a dedicated endpoint security group.
- Verified availability, then deleted the endpoint and security group immediately to limit endpoint-hour charges.

### Solutions architect concepts

- **PrivateLink model:** an Interface Endpoint creates private endpoint network interfaces in selected subnets. Clients can reach a supported AWS service privately through those interfaces rather than a public internet/NAT path.
- **Private DNS:** when enabled, the standard regional service hostname can resolve to the endpoint's private IP addresses inside the VPC. This minimizes application configuration changes.
- **Security group enforcement:** unlike a Gateway Endpoint, an Interface Endpoint has ENIs and a security group. That security group should permit only the required service port and trusted source networks.
- **Availability and cost:** the one-AZ lab minimized cost but is not an HA production design. A production workload that requires endpoint availability in multiple AZs normally creates an endpoint ENI per required AZ, increasing endpoint-hour cost.
- **Endpoint selection:** use Gateway Endpoints for supported S3/DynamoDB paths. Use Interface Endpoints when the service requires PrivateLink/private DNS, and compare the ongoing endpoint cost against NAT processing, security, and availability requirements.

### Interview framing

> I use an Interface VPC Endpoint when a private workload needs supported AWS-service access without public internet egress and private DNS or security-group-controlled endpoint interfaces are valuable. I deploy endpoint ENIs in each workload AZ required for availability, restrict ingress to the service port and trusted subnets, and account for endpoint-hour and data-processing costs. For S3 or DynamoDB, I prefer the no-hourly-cost Gateway Endpoint when it meets the requirement.