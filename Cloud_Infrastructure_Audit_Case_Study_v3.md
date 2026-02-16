
# Cloud Infrastructure Audit & Cost Rationalization — Case Study
**Role:** Architect & Consultant  

---

## Introduction

Cloud environments rarely collapse overnight. They drift.

They drift through experimentation, AI-assisted provisioning, proof-of-concept deployments, partial decommissions, and “temporary” infrastructure that becomes permanent. Over time, complexity compounds quietly until cost, risk, and opacity begin to rise in parallel.

This audit was initiated after noticing unstructured cost growth and architectural sprawl within an AWS environment. The objective was not merely to reduce spend, but to restore architectural intentionality — to reestablish visibility, control, and strategic alignment across the entire account.

---

## Problem Statement

The AWS environment had evolved without a formal governance framework.  

Multiple services had been provisioned across regions and VPCs.  
Compute workloads were running without clear lifecycle boundaries.  
RDS databases existed without a consolidated strategy.  
Security groups were permissive.  
S3 usage patterns were inconsistent.

The core questions driving the audit were:

- What is running?
- Why is it running?
- Should it still be running?
- Is the architecture aligned with its purpose?
- Are we paying for capability or confusion?

---

## Audit Methodology

The audit followed a layered evaluation model:

1. Cost Surface Analysis (Cost Explorer first)
2. Region & VPC Topology Review
3. Network & Security Boundary Mapping
4. Compute Evaluation
5. Database Strategy Review
6. Storage & CDN Review
7. IAM & Identity Governance Review
8. Decommissioning & Rationalization

Each layer was treated as a decision boundary rather than a checklist.

---

## Compute Layer Evaluation

### What was observed

Compute services included EC2 instances and AWS App Runner deployments.

EC2 had been used primarily for development and staging environments. App Runner was used to host containerized backend services.

### Architectural Question

Is EC2 the right default for development and staging?

EC2 provides full control, flexibility, and predictable behavior. However, that flexibility comes with operational overhead, instance lifecycle management, and higher baseline cost.

In development contexts, this often creates hidden technical debt:
- Idle compute still incurs cost.
- Environment drift between instances is common.
- Manual provisioning increases inconsistency.

### Tradeoff Logic

Relational thinking often defaults to EC2 because it feels concrete and controllable.

However:

- If workloads are containerized, managed services like App Runner or ECS Fargate may reduce operational burden.
- If development cycles are short, ephemeral compute may be more appropriate.
- If the environment does not require OS-level control, EC2 may be over-provisioned.

The audit concluded that EC2 should not be the default staging baseline.  
Container-first managed compute is preferable unless low-level control is explicitly required.

But note this:  
Managed services reduce operational surface area — but also abstract visibility. Logging and monitoring discipline must increase as control decreases.

---

## Database Strategy Review

Two RDS PostgreSQL databases were active (development and staging).

### Architectural Question

Is relational persistence required here?

Relational databases are frequently chosen by default because:

- They support flexible querying.
- They allow evolving schema exploration.
- They support joins and complex relationships.

However:

- They incur steady baseline cost.
- They require lifecycle planning.
- They introduce schema rigidity if misused.
- They are often oversized for user-isolated data models.

### Tradeoff Logic

In many product architectures, user data is largely self-contained per user profile.  
When cross-user joins are minimal, NoSQL systems such as DynamoDB can reduce cost and operational overhead.

The audit recommendation was not to eliminate relational databases categorically, but to require justification for their presence.

But note this:  
Relational databases are ideal when:
- Multi-entity joins are first-class requirements.
- Transactions across entities are critical.
- Reporting flexibility is required long-term.

Architecture should follow query reality — not habit.

---

## Storage Layer (S3) Review

Multiple S3 buckets were present across the account.

They fell into three categories:

1. Static web hosting
2. Media storage
3. Residual experiment buckets

### Architectural Question

Is S3 usage structured and policy-driven?

S3 is frequently used because it is simple and durable. However, without lifecycle rules, versioning standards, and naming conventions, buckets become architectural noise.

The audit revealed:
- Inconsistent versioning
- Unstructured bucket naming
- Residual buckets no longer in use

### Remediation Direction

Buckets were classified and consolidated.  
Versioning and lifecycle rules were standardized.  
Orphaned buckets were removed.

S3 is inexpensive individually.  
It becomes expensive when unmanaged collectively.

---

## Security Surface Review

Security groups were reviewed across VPCs.

Several were permissive (0.0.0.0/0 ingress rules).  
Security groups had grown organically rather than intentionally.

### Architectural Question

Is access boundary minimal and explicit?

Security groups should reflect workload roles, not historical artifacts.

The audit resulted in:
- Consolidation of redundant security groups
- Restriction of overly broad ingress rules
- Clear separation between staging and production boundaries

Security sprawl increases cognitive load more than it increases cost.  
Simplifying boundaries improves both safety and reasoning clarity.

---

## IAM & Identity Governance

IAM roles, policies, and identity usage were evaluated.

Key concerns included:
- Role sprawl
- Over-permissive policies
- Lack of naming discipline

Cognito was used for application-level authentication. However, identity at the infrastructure level (IAM) lacked a formal boundary model.

### Architectural Question

Is least privilege enforced systematically?

IAM should reflect:

- Service roles (compute, database, deployment)
- Human access roles (admin, developer, read-only)
- Scoped policies aligned to function

The audit introduced:

- Role naming standardization
- Policy boundary clarification
- Principle of explicit privilege scoping

Authentication (Cognito) governs users.  
IAM governs infrastructure trust.  

Confusing the two creates structural risk.

---

## Network & Topology Review

Multiple default VPCs existed across regions.

Default VPC usage is common in early experimentation phases.  
However, they lack intentional segmentation and controlled CIDR planning.

### Architectural Question

Is network layout intentional or incidental?

Although no NAT gateways or load balancers were active at audit completion, subnet sprawl indicated historical experimentation.

Recommendation:

- Avoid multi-region VPC sprawl without reason.
- Use region minimization as a cost and clarity strategy.
- Consolidate where possible.

---

## Decommissioning Actions

The audit resulted in:

- Removal of idle EC2 instances
- Removal of unused RDS databases
- Removal of unused Elastic IPs
- Removal of unused CloudFront distributions
- Consolidation of S3 buckets
- Reduction of security group sprawl

The focus was not aggressive deletion.  
It was removal of architectural ambiguity.

---

## Results & Impact

The environment shifted from reactive experimentation to structured intentionality.

Cost reduction occurred as a byproduct.  
Primary impact was clarity.

The AWS account became:

- Easier to reason about
- Easier to explain
- Easier to secure
- Easier to evolve

---

## Strategic Takeaways

1. Default services are not architectural strategy.
2. Relational databases should be justified, not assumed.
3. Managed compute reduces burden but requires logging discipline.
4. IAM clarity is foundational.
5. Cost optimization is architectural optimization.

Infrastructure does not degrade due to scale alone.  
It degrades due to unexamined assumptions.

This audit restored examination discipline.

---

_End of Case Study_
