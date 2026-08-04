# 08 — Testing VPC Connectivity

**Status:** Complete — validated and cleaned up

## Validation performed

- Attached a minimal EC2 Systems Manager role with `AmazonSSMManagedInstanceCore`.
- Identified that the web security group had no egress rule, then added outbound TCP 443 to permit Systems Manager registration without opening inbound SSH.
- Connected through Systems Manager Session Manager.
- Installed and started Apache HTTP Server, then verified `HTTP/1.1 200 OK` locally with `curl`.
- Verified the test page in a private browser session through the instance public IPv4 address.
- Terminated the EC2 instance, verified its EBS volume deletion, and removed the temporary SSM IAM role.

## Cost outcome

The temporary compute workload was deleted immediately after validation. Check the learner portal when billing data refreshes; only short-duration EC2, EBS, public-IPv4, and minimal package-download usage should have occurred.

## Learning capture

### Practical experience gained

- Diagnosed an SSM connectivity failure as missing security-group egress, then applied the minimum outbound HTTPS rule needed for the service.
- Used Session Manager rather than opening SSH, deployed a minimal web service, and tested both local service health and public end-to-end connectivity.
- Performed verified termination and storage/role cleanup after testing.

### Solutions architect concepts

- **End-to-end reachability is layered:** instance health, application process, security-group rules, subnet routing, public addressing, and Internet Gateway connectivity must all work together.
- **Secure administration:** Systems Manager offers a controlled management channel without exposing SSH to the internet. It requires an instance role and outbound connectivity to AWS service endpoints.
- **Egress is a security decision:** outbound rules are not merely defaults; restricting them deliberately can prevent required service communication. The appropriate rule depends on workload dependencies.
- **Operational cleanup:** termination does not automatically prove all billable resources are gone. EBS volumes, public addresses, IAM roles, and dependent network objects need explicit verification.

### Interview framing

> I validated a public web-tier path end to end: Apache responded locally, then a private browser reached it through the Internet Gateway and a security group restricted to HTTP/HTTPS. When Systems Manager did not register, I traced the dependency to missing outbound HTTPS rather than opening SSH. After validation, I terminated the instance, verified the volume was removed, and deleted the temporary role to control cost and reduce attack surface.