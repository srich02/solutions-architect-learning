# 12 — VPC Endpoints: Interface Endpoint Design

**Status:** In progress — design review required before deployment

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

- [ ] Learner approved the maximum $0.25 short-lived Interface Endpoint lab.
- [ ] Current student-credit balance checked before deployment.
- [ ] Service, AZ count, security group, private DNS choice, and cleanup time recorded before creation.

## Learning capture

### Solutions architect concepts

- [ ] Explain PrivateLink, endpoint ENIs, private DNS, and security-group enforcement.
- [ ] Explain why a production endpoint is normally deployed in each required Availability Zone.
- [ ] Explain the cost/availability trade-off between a one-AZ lab and multi-AZ production deployment.

### Interview framing

- [ ] Explain when an Interface Endpoint is preferred over a Gateway Endpoint or NAT Gateway.