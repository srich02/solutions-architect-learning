# 13 — Aurora Database with EC2

**Status:** In progress — architecture and cost review required before deployment

## Goal

Learn how a private application tier connects to an Amazon Aurora database tier, how database subnet/security design works, and how an SA makes a cost-aware managed-database decision.

## Cost gate

**Expected cost:** non-zero and potentially material for a student-credit budget. Aurora incurs database-capacity and storage-related charges while provisioned; backups, I/O, data transfer, and additional instances can also contribute. The exact model and price depend on Aurora configuration, Region, and current AWS pricing.

**No Aurora cluster or EC2 instance will be deployed until a separate explicit approval** after reviewing the current AWS Pricing Calculator estimate and the student-account service availability. A production architecture design and local simulation can meet this project's learning goals without creating a managed database charge.

## Production architecture

```text
Internet
  │
Public web tier / load balancer
  │
Private application subnet (EC2 / containers / Lambda)
  │ security group: application → database TCP 3306 or 5432
  ▼
Aurora cluster in DB subnet group across multiple AZs
  ├── writer instance
  ├── reader instance(s) when read scale / HA requires them
  └── backups, encryption, monitoring, Secrets Manager integration
```

The database should not be publicly accessible. Its security group should allow the database port only from the application-tier security group—not from public CIDRs or a broad VPC CIDR unless a specific requirement demands it.

## Cost architecture scenarios

| Requirement | Typical decision | Cost trade-off |
| --- | --- | --- |
| Development/learning | Local PostgreSQL/MySQL or brief approved managed lab | Lowest cost; does not fully validate managed-service operations. |
| Unpredictable intermittent demand | Aurora Serverless v2 if workload economics fit | Scales capacity, but minimum capacity and active time still have cost. |
| Stable workload | Provisioned Aurora capacity / committed pricing evaluation | Predictable capacity and potential commitment savings; less elasticity. |
| Read-heavy workload | Aurora reader replicas, cache, read/write split | Better read scale and resilience; additional compute cost. |
| Strict availability | Multi-AZ writer/reader strategy, tested failover | Higher steady-state cost for lower recovery risk. |
| Cost-sensitive relational workload | RDS single-AZ or self-managed/local alternative after requirements review | Lower cost but different availability/operations characteristics. |

## Design exercise: required decisions

Before deployment, document answers to these questions:

1. Which engine and why: Aurora MySQL-compatible or Aurora PostgreSQL-compatible?
2. What are the RPO/RTO and availability requirements?
3. Which application components need database access, on which port?
4. What data classification requires encryption, secret rotation, backup retention, and audit controls?
5. Is the workload stable, bursty, read-heavy, or development-only?
6. What is the monthly cost estimate under normal and peak usage?
7. What is the stop/delete/snapshot plan for a temporary lab?

## Learning capture

### Solutions architect concepts

- [ ] Explain DB subnet groups, private accessibility, security-group-to-security-group access, and database-port scope.
- [ ] Explain writer/reader endpoints, replication, failover, and why database HA costs more.
- [ ] Explain Aurora capacity, storage, backup, I/O, monitoring, and data-transfer cost drivers.
- [ ] Explain when an architecture should choose a lower-cost relational alternative.

### Interview framing

- [ ] Explain how you would design a secure, available, and cost-aware relational data tier.