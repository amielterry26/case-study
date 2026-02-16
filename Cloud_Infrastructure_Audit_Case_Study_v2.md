
# Cloud Infrastructure Audit & Cost Rationalization — Case Study  
**Author:** Architect & Consultant  

---

## Executive Overview

Cloud environments rarely drift into disorder overnight.  
They accumulate complexity gradually — through experimentation, AI-assisted provisioning, proof-of-concept deployments, parallel development environments, and incomplete decommissioning.

This audit was initiated after noticing rising infrastructure cost and architectural sprawl.  
The objective was not merely cost reduction. The objective was to restore architectural intentionality.

---

## Problem Statement

The AWS environment contained:

- Multiple VPCs across regions
- EC2 instances supporting development and API workloads
- RDS PostgreSQL databases (dev & staging)
- Numerous S3 buckets (static hosting, media, residual testing, backups)
- App Runner services
- CloudFront distributions
- Broad security group exposure

There was no unified strategy governing:

- Compute selection
- Database alignment
- Storage classification
- Security posture
- Decommissioning criteria

The environment functioned.  
It was not governed.

---

## Audit Methodology

The audit followed a layered review model:

1. Cost Surface Analysis (Cost Explorer)
2. Region & VPC Topology Review
3. Compute Evaluation
4. Database Strategy Alignment
5. Storage Classification
6. Security Surface Reduction
7. Decommissioning & Governance Reset

Each layer was evaluated against:

- Intended use case
- Cost-to-benefit alignment
- Architectural consistency
- Technical debt exposure

---

# 1. Compute Layer Evaluation

### What Compute Is Typically Used For

- **EC2**: Persistent server workloads, custom networking control, OS-level configuration.
- **Container Runtimes (App Runner / ECS / Fargate)**: Stateless application services.
- **Local Development**: Rapid iteration without infrastructure overhead.

### What Was Observed

The environment utilized:

- EC2 instances for development & API backend workloads
- AWS App Runner for containerized services

The key architectural question became:

> Is EC2 the appropriate compute abstraction for development and staging, or is it introducing unnecessary cost and lifecycle complexity?

### Evaluation Thinking

EC2 provides flexibility but introduces:

- Persistent cost even during inactivity
- Manual lifecycle management
- Higher blast radius for configuration drift

For development environments, the cost of idle compute combined with informal provisioning raised technical debt concerns.

### Remediation Direction

- Decommission unused EC2 instances
- Define clear criteria for when EC2 is justified
- Favor container-based services when OS-level control is unnecessary
- Establish local-first or ephemeral cloud development strategy

---

# 2. Database Strategy Alignment

### Typical Use

- **RDS (Postgres/MySQL)**: Relational integrity, joins, transactional workloads
- **Serverless/NoSQL (e.g., DynamoDB)**: User-isolated state, high scalability, simplified ops

### What Was Observed

Two RDS PostgreSQL databases existed (development and staging).

The audit question became:

> Does the relational model align with the dominant workload pattern, or is it inherited architectural habit?

If most users interact primarily with their own data, and cross-user joins are minimal, relational overhead may exceed necessity.

### Architectural Insight

Relational databases introduce:

- Connection management overhead
- Multi-AZ cost considerations
- Maintenance lifecycle
- Scaling complexity

When relational integrity is not essential, serverless or document-oriented systems reduce operational burden.

### Remediation Direction

- Snapshot before deletion
- Decommission idle RDS
- Formalize database selection decision model
- Define migration criteria before future deployment

---

# 3. Storage Classification (S3)

### Typical Use

S3 is best suited for:

- Static website hosting
- Media storage
- Application assets
- Backup archives

### What Was Observed

S3 buckets were being used for:

- Static web hosting
- Application storage
- Residual experimental artifacts
- Mixed security postures
- Inconsistent versioning policies

The audit required classification.

### Audit Action

Buckets were categorized into:

1. Production static hosting
2. Application storage
3. Residual / orphaned buckets
4. Backup archives

This classification exposed inconsistent governance practices.

### Remediation Direction

- Enforce naming conventions
- Standardize versioning policy
- Remove orphaned buckets
- Separate static hosting from storage intent

---

# 4. Security Surface Reduction

### Typical Risk Areas

- Overly permissive security groups
- Broad CIDR ranges (0.0.0.0/0)
- Accumulated unused security groups
- Internet-facing services without purpose

### What Was Observed

- Excess security groups
- Broad ingress permissions
- Unclear segmentation intent

### Architectural Question

> Is exposure intentional or incidental?

### Remediation Direction

- Consolidate security groups by role:
  - Application
  - Staging
  - Production
  - Internal services
- Remove unused groups
- Reduce inbound rules to least privilege
- Document exposure intent

---

# 5. VPC & Network Topology Review

Multiple VPCs existed across regions.

### Evaluation Questions

- Are these regionally justified?
- Is traffic segmentation intentional?
- Are Internet Gateways necessary for all VPCs?
- Are subnets serving distinct roles?

### Observations

Some VPCs existed without clear workload association.

### Remediation Direction

- Identify orphan VPCs
- Document subnet purpose
- Validate route tables against workload intent
- Avoid multi-region complexity without defined requirement

---

# 6. Decommissioning Actions

The audit resulted in:

- Removal of unused EC2 instances
- Snapshot & removal of RDS
- Elimination of unnecessary CloudFront distributions
- Removal of excess WAF configurations
- Consolidation of security groups
- Elastic IP cleanup

Decommissioning was treated as a formal architectural act, not casual deletion.

Each removal required answering:

- Is this recoverable?
- Is this documented?
- Is this dependency-mapped?

---

# 7. Governance Reset

The most important output was not cost reduction.

It was governance restoration.

New principles established:

- Simplicity first
- Escalate complexity only when friction appears
- Snapshot before deletion
- Every service must justify existence
- Default to serverless where operational overhead is unjustified
- Explicit naming conventions across all resources

---

# Results & Impact

Measured Outcomes:

- Reduced active compute footprint
- Eliminated idle relational infrastructure
- Reduced public exposure surface
- Clarified service-to-purpose mapping
- Established formalized audit methodology

More importantly:

Architectural confidence was restored.

---

# Strategic Takeaways

1. AI-assisted provisioning accelerates deployment but amplifies sprawl without governance.
2. Development environments require cost discipline.
3. Relational databases should be chosen intentionally, not habitually.
4. Security exposure often grows passively.
5. Regular infrastructure audits are mandatory in evolving environments.

---

# Closing Reflection

This audit was not about reducing cost alone.

It was about reasserting architectural authority over a growing cloud environment.

Infrastructure should feel intentional.

When it does not, it is time to audit.
