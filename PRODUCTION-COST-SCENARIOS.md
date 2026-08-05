# Production Cost Scenarios for a Solutions Architect

This document separates **learning-lab cost control** from the real production decisions a Solutions Architect must make. Prices vary by Region, commitment, usage volume, and date; use the AWS Pricing pages and AWS Pricing Calculator for a current estimate before approving a design.

## A cost-architecture workflow

For each workload, an SA should identify:

1. **Cost drivers:** which dimensions increase spend—hours, requests, GB stored, GB processed, data transferred, users, or throughput?
2. **Usage forecast:** normal, peak, failure, and growth scenarios.
3. **Required service level:** availability, latency, recovery target, security/compliance, and operational effort.
4. **Design alternatives:** compare total cost, not a single service price.
5. **Guardrails:** tags, budgets, alerts, quotas, retention policies, lifecycle rules, and ownership.
6. **Continuous optimization:** use Cost Explorer, Cost and Usage Reports, Compute Optimizer, Trusted Advisor, and workload telemetry after deployment.

Cost optimization is not “choose the cheapest service.” It is deliver required business outcomes for the lowest sustainable total cost while managing risk.

## Scenario 1 — VPC Flow Logs in production

### The business need

A security team needs network evidence for incident investigation, while platform teams need faster diagnosis of unexpected connection failures.

### Cost drivers

VPC Flow Logs produce network-flow metadata. The VPC Flow Logs feature has no separate infrastructure to run, but the selected destination can cost money:

- **CloudWatch Logs:** log ingestion, storage, optional Logs Insights queries, and any export/retrieval activity.
- **Amazon S3:** object storage, lifecycle/retrieval charges, requests, and analytics/query services such as Athena if used.
- **Kinesis Data Firehose:** delivery and any downstream destination costs.

Traffic volume drives log volume. Choosing `ALL` records for every busy VPC can produce far more data than a targeted `REJECT` filter on selected network interfaces.

### Production design choices

| Requirement | Typical design | Cost/security trade-off |
| --- | --- | --- |
| Fast operational troubleshooting | CloudWatch Logs, short hot retention | Fast search and alarms; ingestion/storage should be monitored. |
| Long-term audit/security evidence | S3 with partitioning and lifecycle tiers | Lower long-term storage cost; queries are less immediate and can cost per data scanned. |
| Detect denied traffic only | `REJECT` flow logs | Lower volume; misses successful suspicious connections. |
| Full network analysis | `ALL` flow logs, structured format, centralized account | Better forensic context; highest volume and governance requirement. |
| Compliance retention | Central log archive, encryption, immutable controls where required | Retention protects evidence but has recurring storage/retrieval cost. |

### Example decision statement

> For production internet-facing workloads, retain `ALL` flow logs in a centralized S3 security account for the required compliance period, with a short CloudWatch hot window for rapid investigations. Partition logs by account, Region, VPC, and date, apply lifecycle transitions, and restrict log access. For lower-risk development VPCs, use `REJECT` logs with short retention to reduce cost.

## Scenario 2 — Private workloads and NAT Gateway cost

### The business need

Private application instances need outbound access to package repositories, external APIs, or AWS public endpoints without accepting inbound internet traffic.

### Cost drivers

A NAT Gateway has hourly and per-GB processing charges. Data can also incur data-transfer charges. A highly available design often deploys one NAT Gateway per Availability Zone, which improves resilience and avoids cross-AZ data charges but increases fixed hourly cost.

### Design alternatives

- **NAT Gateway per AZ:** strongest availability and avoids cross-AZ NAT path; higher fixed cost.
- **Single NAT Gateway:** lower cost for non-production or low-criticality workloads; AZ failure and cross-AZ considerations.
- **Gateway VPC endpoints for S3/DynamoDB:** often remove NAT processing for those services; assess routing/security requirements.
- **Interface VPC endpoints / PrivateLink:** private service access but have endpoint-hour and data-processing charges.
- **No internet egress:** best for isolated database tiers when not required.

### Example decision statement

> The production application tier uses one NAT Gateway per AZ because outbound dependency availability is part of the service objective. S3 traffic uses a gateway endpoint so backups and artifacts do not traverse the NAT path. The development environment uses a scheduled or shared lower-cost egress pattern because it has a different availability requirement.

## Scenario 3 — Static web delivery

### The business need

Deliver a public documentation or portfolio site globally with HTTPS and low operations overhead.

### Cost drivers

S3 storage, object requests, transfer, CloudFront requests/data transfer, invalidations where applicable, and DNS hosting/query volume.

### Design alternatives

- **S3 website endpoint:** simplest lab path, but HTTP-only and requires public objects.
- **CloudFront + private S3 origin:** HTTPS, caching, edge delivery, origin protection, and stronger production posture.
- **Server-rendered application:** needed only if the site truly needs dynamic requests; creates compute/database/operations cost.

### Example decision statement

> Use CloudFront with a private S3 origin for a global static site. Cache long-lived hashed assets aggressively, version deployments, and keep HTML TTL short. This avoids always-on servers and improves latency while retaining HTTPS and controlled origin access.

## Scenario 4 — Compute right-sizing and commitment

### The business need

Run an API tier reliably while keeping spend predictable.

### Cost drivers

Instance family/size, runtime hours, CPU/memory utilization, EBS volumes and IOPS, data transfer, load balancers, operating-system licensing, and idle capacity.

### Optimization sequence

1. Measure utilization and performance headroom, not just average CPU.
2. Right-size or move to a more efficient family such as Graviton where compatible.
3. Use Auto Scaling to match predictable load changes.
4. Apply Savings Plans or Reserved Instances only after usage is stable enough to justify a commitment.
5. Use Spot capacity for interruption-tolerant workers, CI, batch, or stateless fleets—not a single critical database node.
6. Schedule non-production environments off outside working hours.

### Example decision statement

> Start an uncertain workload on on-demand, right-sized instances behind Auto Scaling. After observing stable baseline usage, cover the predictable portion with a Savings Plan and keep variable demand on on-demand or Spot capacity. Review utilization monthly and treat idle EBS and load balancers as part of the application cost.

## Scenario 5 — Logging, metrics, and retention

Observability data is valuable until its retention and cardinality are uncontrolled. Production controls include:

- define log retention by environment and data classification;
- avoid logging secrets or sensitive personal data;
- sample high-volume debug events and turn off verbose logging after investigation;
- create metric filters and alarms for meaningful signals rather than querying every raw log repeatedly;
- move older required audit data to lower-cost storage; and
- tag log groups and dashboards to a workload owner and cost center.

## How to communicate cost as an SA

A strong recommendation makes the trade-off explicit:

> This design uses a multi-AZ NAT pattern and centralized flow-log retention because the application has an availability and audit requirement. The incremental network and logging cost is intentional. We reduce avoidable spend through S3 gateway endpoints, environment-specific retention, traffic filtering, tagging, and monthly cost review. If the requirement changes to a non-production workload, we can use a single egress path and shorter retention with an explicitly accepted availability trade-off.
