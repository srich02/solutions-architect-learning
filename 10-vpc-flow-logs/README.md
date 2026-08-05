# 10 — VPC Monitoring with Flow Logs

**Status:** Complete — validated and cleaned up

## Goal

Configure, inspect, and remove a short-lived VPC Flow Log to understand network telemetry without creating compute or sustained log-ingestion costs.

## Cost assessment

**Expected cost:** near-zero, but not guaranteed zero. CloudWatch Logs can charge for log ingestion and storage. This lab uses a one-day retention period, a short observation window, no traffic-generating workload, and immediate cleanup. Target cost: under $0.05.

**Do not** create EC2, NAT Gateways, endpoints, or a traffic generator for this project. We are learning Flow Log configuration and interpretation, not producing billable traffic.

## Production cost scenario

The original production-style Flow Logs exercise can incur costs depending on log volume, destination, retention, and analysis. Flow Logs are valuable for incident investigation and connectivity troubleshooting, but uncontrolled `ALL` logging in high-traffic VPCs can produce significant log-ingestion and storage volume.

A practical production design often uses two tiers:

- **CloudWatch Logs:** a short, searchable hot-retention window for operations and alarms.
- **Amazon S3:** a centralized, longer-term archive with lifecycle rules for security/compliance evidence.

The correct filter is a requirements decision: `REJECT` reduces volume and highlights failed connections; `ALL` supports stronger forensics but records more data. See [PRODUCTION-COST-SCENARIOS.md](../PRODUCTION-COST-SCENARIOS.md#scenario-1--vpc-flow-logs-in-production) for detailed production trade-offs, plus scenarios for NAT Gateways, static delivery, compute, and observability.

## What Flow Logs record

VPC Flow Logs are network-flow metadata, not packet payloads. Typical fields include source/destination IP, source/destination port, protocol, packet/byte counts, action (`ACCEPT` or `REJECT`), and log status. They are useful for troubleshooting reachability and investigating unexpected traffic.

They do not show the application payload, URL, SQL query, or every possible network event. A `REJECT` record can indicate a security group or network ACL denial, but interpretation requires context.

## Architecture

```text
VPC / ENI / subnet
      │ flow metadata
      ▼
VPC Flow Logs service
      │ assumes delivery role
      ▼
CloudWatch Log Group (1-day retention)
```

## Implementation steps

### 1. Create a short-retention CloudWatch log group

In **CloudWatch → Logs → Log groups → Create log group**:

- Name: `sa-learning-vpc-flow-logs`
- Retention: **1 day**

### 2. Create the delivery role

In **IAM → Roles → Create role**:

- Trusted entity: **AWS service**
- Use case/service: **VPC Flow Logs**
- Role name: `sa-learning-vpc-flowlogs-role`

Attach the AWS-managed policy **`AWSVPCFlowLogs`** if the console offers it. If it does not, stop and ask before creating a custom policy; do not attach broad AdministratorAccess.

### 3. Create a VPC-level Flow Log

In **VPC → Your VPCs → `sa-learning-vpc` → Flow logs → Create flow log**:

| Setting | Value |
| --- | --- |
| Filter | `Reject` |
| Maximum aggregation interval | 1 minute |
| Destination | Send to CloudWatch Logs |
| Destination log group | `sa-learning-vpc-flow-logs` |
| IAM role | `sa-learning-vpc-flowlogs-role` |
| Log record format | AWS default format |

Use the `Reject` filter to minimize potential log volume. Do not create a traffic generator merely to force records.

### 4. Inspect configuration

Confirm the Flow Log status becomes **Active**. In CloudWatch, inspect the empty or newly created log group and its retention setting. An empty log group is expected in this quiet learning VPC.

## Validation checklist

- [x] Log group existed with one-day retention.
- [x] Delivery role was created through the Flow Logs wizard rather than granted broad admin access.
- [x] VPC Flow Log used the `Reject` filter, one-minute aggregation, CloudWatch destination, and reached Active status.
- [x] No traffic-generating or chargeable workload was created.
- [x] Log group was inspected without recording sensitive VPC/account identifiers.
- [x] Flow Log, log group, and temporary delivery role were deleted after validation.

## Cleanup

After validation, delete in this order:

1. VPC Flow Log.
2. CloudWatch log group `sa-learning-vpc-flow-logs`.
3. IAM role `sa-learning-vpc-flowlogs-role`.

Confirm all three are deleted. This prevents future delivery, log storage, and stale permissions.

## Learning capture

### Practical experience gained

- Created a VPC-level Flow Log through the VPC wizard, using a CloudWatch destination, `Reject` filter, one-minute aggregation interval, and one-day log retention.
- Validated the Active state and short-retention destination without creating traffic merely to generate records.
- Deleted the Flow Log, log group, and wizard-created delivery role after validation.

### Solutions architect concepts

- **Metadata, not payload:** Flow Logs capture network-flow metadata such as source/destination address, ports, protocol, byte counts, and an `ACCEPT` or `REJECT` action. They do not capture packet payloads, URLs, SQL statements, or application content.
- **Interpretation needs context:** a `REJECT` record is a valuable signal, but does not alone prove which layer blocked a request. Correlate it with route tables, security groups, NACLs, host logs, and application telemetry.
- **Observability is a cost and security design:** traffic filter, scope, log destination, retention period, encryption, access policy, and query strategy determine both the usefulness and the continuing cost of telemetry.
- **Production pattern:** use a short searchable CloudWatch window for operations and, where requirements justify it, a centralized S3 archive with lifecycle controls for long-term security evidence.

### Interview framing

> During a connectivity or security investigation, I use VPC Flow Logs to establish whether relevant network flows were accepted or rejected and to identify the source, destination, and port involved. I then correlate that evidence with route tables, security groups, NACLs, host logs, and application logs. I scope and retain logs according to risk: development environments might use short-lived `REJECT` logs, while regulated production workloads may archive broader flow records centrally with lifecycle policies.