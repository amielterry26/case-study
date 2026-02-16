# Cloud Infrastructure Audit & Cost Rationalization --- Case Study

**Role:** Architect & Consultant

------------------------------------------------------------------------

## Introduction

Cloud environments rarely drift into disorder overnight. They accumulate
complexity gradually --- through experimentation, rapid iteration,
AI‑assisted provisioning, proof‑of‑concept deployments, and partially
decommissioned services.

This audit began after noticing cost irregularities in an AWS account
that no longer reflected intentional architecture. What started as a
cost review evolved into a structural reassessment of the entire cloud
environment.

The goal was not simply to reduce monthly spend.\
The objective was to restore architectural clarity, enforce intentional
design, and establish governance patterns that scale.

------------------------------------------------------------------------

## Initial Conditions

At the time of review, the AWS environment contained:

-   Multiple active regions\
-   Default VPCs in use\
-   Mixed compute services (EC2, AppRunner)\
-   RDS instances (development and staging)\
-   Numerous S3 buckets across different purposes\
-   CloudFront distributions\
-   Elastic IPs and security groups with permissive rules\
-   Residual networking constructs (subnets, route tables, gateways)

Cost Explorer indicated concentration in compute and database services,
but the deeper issue was architectural fragmentation.

> *Place Image Here --- Cost Explorer Breakdown (Before Audit)*

The environment reflected experimentation rather than governance.

------------------------------------------------------------------------

## Audit Methodology

The audit followed a layered review approach rather than a
service-by-service checklist.

1.  **Cost Surface Analysis**\
2.  **Region & VPC Topology Review**\
3.  **Compute Evaluation**\
4.  **Database Strategy Review**\
5.  **Storage Classification**\
6.  **Security Surface Reduction**\
7.  **Decommissioning & Validation**

Each layer informed the next. Decisions were made contextually, not in
isolation.

------------------------------------------------------------------------

## Cost Surface Analysis

Cost Explorer was used as the starting vector.

Rather than focusing on absolute dollar amounts, the audit focused on
service concentration and anomaly patterns:

-   Which services contributed most to spend?
-   Were costs proportional to workload maturity?
-   Did recurring charges align with live traffic?

This quickly revealed that development-stage resources were consuming
production-grade allocations.

The pattern was clear: infrastructure had been provisioned ahead of
architectural clarity.

------------------------------------------------------------------------

## Region & VPC Topology Review

Multiple default VPCs existed across regions. While technically
functional, default networking structures signal reactive provisioning
rather than intentional design.

The review examined:

-   Active network interfaces\
-   Subnet associations\
-   Route table mappings\
-   Internet Gateway attachments\
-   Security group exposure

No immediate networking vulnerabilities were discovered, but the
topology lacked documented intent.

The decision was made not to collapse networking during this phase, but
to freeze expansion and defer redesign until architectural
consolidation.

> *Place Diagram Here --- Regional & VPC Layout Snapshot*

Principle extracted:\
**Networking should reflect workload strategy, not service sprawl.**

------------------------------------------------------------------------

## Compute Layer Evaluation

Compute services included:

-   EC2 (development staging workloads)
-   AWS AppRunner (containerized backend)

The EC2 instance had originally been provisioned to support an API
backend. However:

-   It was no longer serving live traffic\
-   It had no autoscaling configuration\
-   It required manual management\
-   Associated resources (EBS volumes, Elastic IPs, security groups)
    remained attached

The EC2 workload was decommissioned.

This eliminated persistent compute cost and reduced exposed surface
area.

AppRunner remained active for live service needs. AppRunner was retained
because:

-   It runs containerized workloads directly\
-   It abstracts load balancing and scaling\
-   It reduces operational overhead compared to raw EC2

Reference:\
[AWS AppRunner Documentation](https://docs.aws.amazon.com/apprunner/)

Principle extracted:\
**If compute does not need direct OS control, managed container hosting
is preferable to instance management.**

------------------------------------------------------------------------

## Database Strategy Review

Two RDS PostgreSQL instances were active:

-   Development (Apex)\
-   Staging (Budget Peace)

Both were `db.t3.micro`, single-AZ, 20GB allocated.

Although not production systems, they incurred recurring cost and
required patching responsibility.

The audit questioned alignment:

-   Were relational joins essential?
-   Was cross-user transactional integrity required?
-   Was scale projection validated?

In both cases, the applications were user-state dominant rather than
relationally complex.

This prompted the strategic shift:

**Default to DynamoDB for user-scoped workloads unless relational
constraints justify RDS.**

RDS instances were deleted after snapshot validation.

Reference:\
[Amazon RDS Documentation](https://docs.aws.amazon.com/rds/)\
[Amazon DynamoDB Documentation](https://docs.aws.amazon.com/dynamodb/)

Principle extracted:\
**Choose relational databases intentionally --- not by default.**

------------------------------------------------------------------------

## Storage Classification (S3 Review)

S3 buckets existed for:

-   Static web hosting\
-   Media storage\
-   Application backend storage\
-   Residual experimental buckets

The review identified inconsistencies:

-   Versioning enabled on some buckets, disabled on others\
-   Mixed naming conventions\
-   Cross-region bucket distribution\
-   CloudFront origins not uniformly structured

Buckets were reclassified into three categories:

1.  Static frontend hosting\
2.  Media and object storage\
3.  Application support buckets

Security and lifecycle rules were standardized.

Reference:\
[Amazon S3 Documentation](https://docs.aws.amazon.com/s3/)

Principle extracted:\
**Storage should be categorized by purpose and governed uniformly.**

------------------------------------------------------------------------

## Security Surface Reduction

Security group review revealed permissive CIDR rules in development
environments.

While not actively exploited, they violated least-privilege principles.

Actions taken:

-   Removed unused security groups\
-   Restricted open CIDR ranges\
-   Deleted unattached Elastic IPs\
-   Reduced exposed endpoints

Principle extracted:\
**Development environments deserve the same exposure discipline as
production.**

------------------------------------------------------------------------

## Decommissioning Actions

The following resources were removed:

-   EC2 instance\
-   Associated EBS volumes\
-   Elastic IPs\
-   Unused RDS instances\
-   Redundant CloudFront distributions\
-   Orphaned S3 buckets

This reduced compute and database cost concentration by over 60%
relative to pre-audit allocation.

> *Place Image Here --- Cost Explorer After Decommissioning*

------------------------------------------------------------------------

## Governance Reset

The audit resulted in structural principles that now govern deployments:

-   DynamoDB as default for user-state apps\
-   S3 versioning enabled by policy\
-   AppRunner preferred over unmanaged EC2 for container workloads\
-   Default VPCs not used for intentional architecture\
-   Cost review performed before service expansion

The audit was not a cleanup exercise. It was a governance reset.

------------------------------------------------------------------------

## Results & Impact

The audit produced:

-   Significant cost reduction\
-   Reduced security exposure\
-   Clear compute strategy\
-   Clear database strategy\
-   Standardized storage classification\
-   Reduced cognitive load within the environment

More importantly, it restored architectural intentionality.

------------------------------------------------------------------------

## Strategic Takeaways

Cloud drift happens quietly.

AI‑generated infrastructure can accelerate delivery but also accelerate
sprawl when governance patterns are undefined.

The solution is not stricter control --- it is clearer architectural
defaults.

This audit reinforced a core belief:

**Architecture should be simple first. Escalate only when friction
demands it.**

------------------------------------------------------------------------

# End of Document
