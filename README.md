# Solutions Architect Learning

## Roadmap tracker

Source: [NextWork Solutions Architect Roadmap](https://nextwork.ai/explore/learnlists/solutions-architect-roadmap) (retrieved 2026-08-04).

This is a personal, local progress tracker. Project instructions remain on NextWork; we will build and document our own implementation here.

**Status key:** `[ ]` not started · `[-]` in progress · `[x]` complete


### Account Management

- [x] **1. Set Up An AWS Account**  
  ID: `aws-account-setup`

### Cloud Beginner Challenge

- [x] **2. Host a Website on Amazon S3**  
  ID: `aws-host-a-website-on-s3`
- [x] **3. Cloud Security with AWS IAM**  
  ID: `aws-security-iam`

### Amazon VPC

- [x] **4. Build a Virtual Private Cloud** — Part 1  
  ID: `aws-networks-vpc`
- [x] **5. VPC Traffic Flow and Security** — Part 2  
  ID: `aws-networks-security`
- [x] **6. Creating a Private Subnet** — Part 3  
  ID: `aws-networks-private`
- [x] **7. Launching VPC Resources** — Part 4  
  ID: `aws-networks-ec2`
- [x] **8. Testing VPC Connectivity** — Part 5  
  ID: `aws-networks-connectivity`
- [x] **9. VPC Peering** — Part 6  
  ID: `aws-networks-peering`
- [x] **10. VPC Monitoring with Flow Logs** — Part 7  
  ID: `aws-networks-monitoring`
- [x] **11. Access S3 from a VPC** — Part 8  
  ID: `aws-networks-s3`
- [-] **12. VPC Endpoints** — Part 9  
  ID: `aws-networks-endpoints`

### Databases

- [ ] **13. Aurora Database with EC2** — Part 1  
  ID: `aws-databases-aurora`
- [ ] **14. Connect a Web App with Aurora** — Part 2  
  ID: `aws-databases-webapp`
- [ ] **15. Load Data into DynamoDB** — Part 3  
  ID: `aws-databases-dynamodb`
- [ ] **16. Query Data with DynamoDB** — Part 4  
  ID: `aws-databases-query`

### Security

- [ ] **17. Encrypt Data with AWS KMS**  
  ID: `aws-security-kms`
- [ ] **18. Threat Detection with GuardDuty**  
  ID: `aws-security-guardduty`
- [ ] **19. Secure Secrets with Secrets Manager**  
  ID: `aws-security-secretsmanager`
- [ ] **20. Build a Security Monitoring System**  
  ID: `aws-security-monitoring`

### Three-Tier

- [ ] **21. Website Delivery with CloudFront** — Part 1  
  ID: `aws-networks-cloudfront`
- [ ] **22. APIs with Lambda + API Gateway** — Part 2  
  ID: `aws-compute-api`
- [ ] **23. Fetch Data with AWS Lambda** — Part 3  
  ID: `aws-compute-lambda`
- [ ] **24. Build a Three-Tier Web App** — Part 4  
  ID: `aws-compute-threetier`

### Kubernetes

- [ ] **25. Launch a Kubernetes Cluster** — Part 1  
  ID: `aws-compute-eks1`
- [ ] **26. Set Up Kubernetes Deployment** — Part 2  
  ID: `aws-compute-eks2`
- [ ] **27. Create Kubernetes Manifests** — Part 3  
  ID: `aws-compute-eks3`
- [ ] **28. Deploy Backend with Kubernetes** — Part 4  
  ID: `aws-compute-eks4`

### 6 Day DevOps Challenge

- [ ] **29. Set Up a Web App in the Cloud** — Part 1  
  ID: `aws-devops-vscode`
- [ ] **30. Connect a GitHub Repo with AWS** — Part 2  
  ID: `aws-devops-github`
- [ ] **31. Secure Packages with CodeArtifact** — Part 3  
  ID: `aws-devops-codeartifact-updated`
- [ ] **32. Continuous Integration with CodeBuild** — Part 4  
  ID: `aws-devops-codebuild-updated`
- [ ] **33. Deploy a Web App with CodeDeploy** — Part 5  
  ID: `aws-devops-codedeploy-updated`
- [ ] **34. Build a CI/CD Pipeline with AWS** — Part 6  
  ID: `aws-devops-codepipeline-updated`

### Terraform

- [ ] **35. Create S3 Buckets with Terraform**  
  ID: `aws-devops-terraform1`

## Cost guardrails

This roadmap is being completed in a **student AWS account with limited credits**. We will follow [COST-GUARDRAILS.md](COST-GUARDRAILS.md): no deployment without a cost estimate and cleanup plan, no personal-payment workaround, and no always-on or high-cost resource without explicit approval. For real production trade-offs beyond the lab budget, see [PRODUCTION-COST-SCENARIOS.md](PRODUCTION-COST-SCENARIOS.md).

## Working agreement

We will complete these sequentially. For each project, I will:

1. define the architecture and success criteria;
2. give safe, cost-aware implementation steps;
3. help you execute and troubleshoot;
4. document the goal, architecture, cost estimate, production trade-offs, implementation decisions, validation evidence, cleanup actions, and end-of-project learning capture in this repository;
5. update the GitHub Pages learning journal when a project is completed; and
6. update this tracker only after you confirm completion.

> AWS work can incur charges. We will use least privilege, budgets/alerts where available, and remove resources after each exercise.
