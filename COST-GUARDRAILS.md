# Cost Guardrails — Student AWS Account

## Budget envelope

- Student credits available: **$180**
- Maximum permitted spend for this entire roadmap: **$18** (10%)
- Internal working cap: **$15** — leaves a $3 buffer for delayed billing, taxes where applicable, or estimation error.
- Current tracked spend: **No charge observed yet** — Project 2 bucket was deleted after validation; check the learner portal when its usage data refreshes.

A project that could take total tracked spend above $15 requires an explicit decision to proceed. We will not intentionally deploy anything that could take the total above $18.

## Non-negotiable rules

1. **No deployment without an estimated cost and a cleanup plan.**
2. **Use the student account's remaining-credit/budget display as the source of truth.** Check it before and after every lab session.
3. **Prefer Free Tier or AWS Academy/Learner Lab eligible services.** Do not enable optional paid features merely for convenience.
4. **No always-on resources** unless a project explicitly requires them and you approve the estimated cost first.
5. **Delete ephemeral resources in the same session** after capturing evidence. Verify deletion rather than assuming it.
6. **Stop and ask** if the console displays a price, a subscription prompt, an unfamiliar marketplace offer, or a service restriction.
7. **Do not use personal payment methods** to bypass student-account restrictions.

## High-cost-risk services and patterns

These are not prohibited forever, but need an explicit cost estimate, a short runtime, and verified cleanup:

- NAT Gateways and their data processing
- EKS control planes, worker nodes, and load balancers
- Aurora/RDS instances and backups
- public IPv4 addresses, elastic IPs, and idle load balancers
- VPC endpoints/PrivateLink
- CloudFront data transfer beyond free allocations
- large data transfers, logging at high volume, and long log retention

## Working approach for this roadmap

For every project, we will document:

- expected cost: free / near-zero / approval required;
- what creates a charge;
- the lowest-cost implementation that still teaches the architecture concept;
- exact cleanup actions; and
- a post-lab check to confirm resources are gone; and
- cumulative tracked spend against the $15 working cap and $18 absolute cap.

If a roadmap project is unavailable in the student environment or poses disproportionate cost risk, we will use a local simulation, an architecture design exercise, or an approved short-lived substitute while preserving the learning objective.
