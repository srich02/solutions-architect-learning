# 11 — Access S3 from a VPC

**Status:** In progress

## Goal

Create an Amazon S3 **Gateway VPC Endpoint** and associate it with the private-subnet route tables. This creates a private AWS-network route for S3 service traffic without requiring a NAT Gateway, public IPv4 address, or internet route.

## Cost assessment

**Expected cost:** $0 for an S3 Gateway VPC Endpoint. Gateway endpoints for Amazon S3 and DynamoDB do not have hourly endpoint charges. Standard S3 storage/request charges still apply if objects are used, but this project will not create a bucket or generate traffic.

## Production cost scenario

A private workload that accesses S3 through a NAT Gateway can incur NAT hourly and per-GB processing costs. An S3 Gateway Endpoint can avoid that NAT path for S3 traffic while keeping traffic on the AWS network. This is a strong default for S3 access from private VPC subnets.

Do not generalize this to every AWS service: **Interface VPC Endpoints** use PrivateLink and usually have endpoint-hour and data-processing charges. Select the endpoint type based on service support, security requirements, availability design, and total cost.

## Architecture

```text
Private subnet
  │ route for S3 prefix list
  ▼
S3 Gateway VPC Endpoint
  ▼
Amazon S3

No NAT Gateway
No public IPv4
No Internet Gateway route required for S3 traffic
```

## Implementation steps

1. Open **VPC → Endpoints → Create endpoint**.
2. Name: `sa-learning-s3-gateway-endpoint`.
3. Service category: **AWS services**.
4. Search for and select the S3 service with endpoint type **Gateway**, typically shown as:

   ```text
   com.amazonaws.ap-south-1.s3
   ```

   Confirm the endpoint type is **Gateway**, not Interface.
5. Select VPC: `sa-learning-vpc`.
6. Under Route tables, select the route tables associated with both private subnets. You may also select the public route table if you want all VPC subnets to use the endpoint for S3; for this exercise, select the two private route tables only.
7. Policy: retain the default full-access endpoint policy for this architecture-only lab. In production, narrow the policy to approved buckets and actions when requirements are known.
8. Create the endpoint.

## Validation checklist

- [ ] Endpoint service is the regional S3 service for `ap-south-1`.
- [ ] Endpoint type is Gateway, not Interface.
- [ ] Endpoint state is Available.
- [ ] Both private-subnet route tables are associated.
- [ ] Each selected route table contains an S3 prefix-list destination with the endpoint as target.
- [ ] No NAT Gateway, EC2 instance, bucket, or traffic generator was created.

## Cleanup strategy

Keep this S3 Gateway Endpoint for the rest of the VPC sequence. It has no endpoint-hour cost and demonstrates a production-relevant private-access pattern. Delete it only during final VPC cleanup, after removing dependent route references.

## Learning capture

### Practical experience gained

- [ ] Explain endpoint type, route-table associations, and how the S3 prefix-list route changes traffic flow.

### Solutions architect concepts

- [ ] Explain why an S3 Gateway Endpoint can reduce NAT cost and exposure for private workloads.
- [ ] Explain Gateway versus Interface VPC Endpoints.
- [ ] Explain why endpoint policies and bucket policies provide different enforcement points.

### Interview framing

- [ ] Explain how you would allow private application instances to access an S3 bucket without public internet egress.