# 10 — VPC Monitoring with Flow Logs

**Status:** In progress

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

- [ ] Log group exists with one-day retention.
- [ ] Delivery role trusts the VPC Flow Logs service and uses no broad admin policy.
- [ ] VPC Flow Log has `Reject` filter, one-minute aggregation, CloudWatch destination, and Active status.
- [ ] No traffic-generating or chargeable workload was created.
- [ ] Log group was inspected without recording sensitive VPC/account identifiers.

## Cleanup

After validation, delete in this order:

1. VPC Flow Log.
2. CloudWatch log group `sa-learning-vpc-flow-logs`.
3. IAM role `sa-learning-vpc-flowlogs-role`.

Confirm all three are deleted. This prevents future delivery, log storage, and stale permissions.

## Learning capture

### Practical experience gained

- [ ] Describe the Flow Log scope, destination, filter, retention, and cleanup.

### Solutions architect concepts

- [ ] Explain the difference between network metadata and packet payload.
- [ ] Explain `ACCEPT` and `REJECT` records and why they do not independently identify the exact denying control.
- [ ] Explain why retention, filter selection, and destination are cost and security decisions.

### Interview framing

- [ ] Explain how you would use VPC Flow Logs in an incident or connectivity investigation.