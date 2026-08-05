# 11 — Access S3 from a VPC

**Status:** Complete — validated by learner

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

- [x] Endpoint service is the regional S3 service for `ap-south-1`.
- [x] Endpoint type is Gateway, not Interface.
- [x] Endpoint state is Available.
- [x] Both private-subnet route tables are associated.
- [x] Each selected route table contains an S3 prefix-list destination with the endpoint as target.
- [x] No NAT Gateway, EC2 instance, bucket, or traffic generator was created.

## Cleanup strategy

Keep this S3 Gateway Endpoint for the rest of the VPC sequence. It has no endpoint-hour cost and demonstrates a production-relevant private-access pattern. Delete it only during final VPC cleanup, after removing dependent route references.

## Learning capture

### Practical experience gained

- Created and validated an S3 Gateway VPC Endpoint in `ap-south-1`.
- Associated both private-subnet route tables and confirmed the AWS-managed S3 prefix-list route targets the endpoint.
- Recreated the endpoint when the expected route was not present, then validated the final routing state instead of relying only on an association indicator.

### Solutions architect concepts

- **Private S3 path:** an S3 Gateway Endpoint adds a route for the S3-managed prefix list, allowing selected VPC subnets to reach S3 without a NAT Gateway, public IPv4 address, or default internet route.
- **Gateway vs. Interface:** Gateway endpoints are available for S3 and DynamoDB and route at the VPC route-table layer. Interface endpoints use PrivateLink network interfaces, private DNS, security groups, endpoint-hour charges, and data-processing charges.
- **Policy layers:** an endpoint policy limits what may traverse the endpoint; a bucket policy controls access to a bucket; IAM identity policies control what a caller may request. Production access uses the combination appropriate to the workload.
- **Validation over assumption:** endpoint association should result in a `pl-... → vpce-...` route. If the route is missing, the intended private path is not established even if the console displays an association.

### Interview framing

> To let private application instances access S3 without public internet egress or NAT processing charges, I use an S3 Gateway VPC Endpoint and associate it with the private route tables. The endpoint installs an S3 prefix-list route. I then restrict access through IAM, endpoint, and bucket policies according to the application’s required buckets and actions.