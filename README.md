# Government E-Services Portal
## Scalable, highly available web application on AWS

**Author:** Lujain Eltrouk  
**Program:** Manara — AWS Solutions Architect – Associate  
**Graduation Project:** Project 1 — Scalable Web Application with ALB and Auto Scaling  
**Region:** Europe (Frankfurt), `eu-central-1`  
**Status:** Proposed solution architecture and implementation plan; not deployed or load-tested.  
**Cost reference:** 24 December 2026 (USD, estimated, before taxes and paid support)

## 1. Executive summary

This project proposes a secure, three-tier architecture for a fictional government portal that enables citizens to access public services, submit applications, track their status and view personal records. Authorized government staff can review and process requests. The solution uses Amazon EC2, an Application Load Balancer (ALB), EC2 Auto Scaling, CloudFront and Amazon RDS for PostgreSQL in two Availability Zones. It emphasizes resilience, private compute and database placement, defense in depth, operational visibility and cost-aware scaling.

No actual government entity, citizen data, production domain, AWS account or deployed environment is represented. Frankfurt is the selected technical design region, not a determination of legal data residency suitability.

## 2. Requirements and scope

| Requirement | Design response |
| --- | --- |
| Public portal and secure citizen/staff access | HTTPS, application-level authentication and role-based authorization; WAF at the edge |
| Submit and track requests | Stateless application instances backed by PostgreSQL |
| High availability | One ALB and one ASG spanning two AZs; RDS Multi-AZ DB instance |
| Elastic capacity | Minimum 2, desired 2, maximum 10 EC2 instances; CPU target tracking and additional scale-out step policy |
| Data protection | Isolated DB subnets, TLS, KMS encryption, Secrets Manager, backups |
| Secure administration | IAM roles and MFA; Systems Manager Session Manager, no inbound SSH |
| Operations | CloudWatch, SNS, CloudTrail, access logs and VPC Flow Logs |
| Cost governance | On-Demand baseline, cost scenarios, AWS Budgets, tagging and future optimization |

Planning assumptions: 100,000 registered users, 10,000 daily active users, up to 1,000 concurrent users in normal operation and 5,000 during an exceptional spike; initial database storage 100 GB. The design aims for 99.95% monthly availability (about 21.9 minutes of unavailability in a 730-hour month), not a contractual SLA or a measured result. Actual capacity, application latency, recovery targets, retention obligations and geographic requirements require validation. Cross-region disaster recovery, identity-provider implementation, application source code and a live production implementation are outside the documented design scope.

## 3. Solution architecture diagram

![Government E-Services Portal — AWS Solution Architecture](assets/solution-architecture.png)

The image is the exported, editable Lucidchart design from the architecture phase. Question marks in the original snapshot denote provisional assumptions; this README and the detailed design files record the subsequent proposed configuration and validation requirements. The ALB is shown at the VPC level for readability; it actually spans both public subnets. The diagram is a logical design, not evidence of deployment.

## 4. Request and data flow

1. Citizens and authorized staff resolve the portal hostname through a Route 53 public hosted zone (A/AAAA aliases to the CloudFront distribution, as applicable).
2. Browsers connect to CloudFront over HTTPS. An associated AWS WAF Web ACL evaluates requests before they reach the application.
3. Only explicitly public static assets are cacheable. Authentication cookies, authorization headers and required query strings are forwarded to the origin on dynamic behaviors; caching is disabled for citizen-specific responses.
4. CloudFront forwards uncached requests to the internet-facing ALB through HTTPS. A secret origin header and the CloudFront origin-facing managed prefix list restrict direct access to the origin.
5. The ALB forwards traffic to healthy HTTPS targets in private application subnets across both AZs. The EC2 instances are members of a single ASG.
6. The application uses the RDS DNS endpoint over TLS/TCP 5432. RDS synchronously replicates to a standby in the second AZ and automatically fails over when required.
7. Private app instances reach authorized external services and AWS public service endpoints via their own AZ’s NAT gateway; the database subnets have no Internet default route.
8. CloudWatch gathers metrics and logs; SNS alerts operators. CloudTrail records management actions; log retention and access controls protect audit evidence.

Route 53 is intentionally aliased to CloudFront rather than directly to the ALB so normal viewer traffic is inspected and protected at the edge. No second regional endpoint or DNS failover routing is assumed.

## 5. Network design

VPC: `gov-portal-vpc`, `10.0.0.0/16`, with DNS resolution and DNS hostnames enabled.

| Tier | AZ A | AZ B | Default route |
| --- | --- | --- | --- |
| Public | 10.0.1.0/24 | 10.0.2.0/24 | IGW |
| Private application | 10.0.11.0/24 | 10.0.12.0/24 | Same-AZ NAT gateway |
| Isolated database | 10.0.21.0/24 | 10.0.22.0/24 | None (VPC local route only) |

One Internet Gateway is attached to the VPC. Each public subnet contains a zonal NAT gateway with an Elastic IP and participates in the ALB deployment. No public IP addresses are assigned to the application or database instances. The DB subnet group includes both isolated DB subnets. The account's physical AZ mappings must be selected during implementation.

Detailed routes and NACL considerations: [Network design](docs/01-network.md).

## 6. Security design

| Control | Selected design |
| --- | --- |
| Edge protection | AWS WAF managed common threats, reputation, SQL injection and rate limiting; Shield Standard |
| Origin protection | HTTPS only, CloudFront origin-facing prefix list in SG-ALB, secret header matched by the ALB listener; default deny |
| Application isolation | SG-APP permits HTTPS/443 from SG-ALB only; no SSH or public IP |
| Database isolation | SG-DB permits TCP/5432 from SG-APP only; DB is not publicly accessible |
| Identity | Least-privilege EC2 instance profile; operator roles/MFA; app-level citizen/staff RBAC |
| Credential management | Secrets Manager, separate master/app DB identities, controlled rotation |
| Encryption | ACM certificates for CloudFront (us-east-1) and ALB (Frankfurt); TLS to EC2 and RDS; KMS encryption for supported stores |
| Audit and access | Systems Manager Session Manager, CloudTrail management events, protected log storage, monitored application logs |
| Data protection | 14-day automated RDS backup retention; restoration tests; no caching of private records |

Never publish secrets, origin-header values, private keys, account IDs, deployment credentials or personal data in this repository. Detailed security matrix and policy boundaries: [Security design](docs/02-security.md).

## 7. High availability and Auto Scaling

| Component | Configuration |
| --- | --- |
| EC2 launch template | Amazon Linux 2023, m7i.large (2 vCPU / 8 GiB RAM), encrypted gp3 30 GB, IMDSv2, no public IP, instance profile and reproducible bootstrap |
| ALB | Internet-facing, two public subnets, HTTPS listener, HTTPS target group, /health check |
| Auto Scaling Group | Private app subnets A/B; min 2, desired 2, max 10; ELB health checks; default instance warmup proposed 180 s, grace period 300 s |
| Target tracking | ASGAverageCPUUtilization target 60%; detailed EC2 monitoring |
| Step scaling | Supplemental high-CPU scale-out: proposed +1 at 75–85%, +2 at 85% or above, after 3 consecutive 1-minute samples; tune against load test |
| RDS | PostgreSQL db.m6i.large, 100 GB gp3, Multi-AZ primary/standby, automatic failover and 14-day automated backups |

Scaling settings are starting values: no claim is made that a particular instance count supports a specific concurrency level. Stateless operation requires session and transaction state outside ephemeral EC2 storage. Target tracking owns scale-in; avoid conflicting scale-in policies, and test the interaction of scale-out policies. RDS standby is not a read replica. Database failover is expected to interrupt existing connections; clients must reconnect to the unchanged endpoint using bounded retry and safe transaction semantics.

Failure scenarios, launch configuration and validation targets: [Reliability design](docs/03-reliability.md).

## 8. Monitoring and alerting

Create a CloudWatch operational dashboard to visualize user traffic, error rates, target health, latency, EC2 capacity/utilization, database health, NAT connectivity and security activity. Monitor CloudFront and CloudFront-associated WAF metrics in us-east-1; regional infrastructure in eu-central-1. Use separate regional SNS topics as required for alarms and event notifications, with confirmed email or on-call subscriptions.

- **Critical:** no healthy targets, significant 5xx rate, RDS failure, persistent severe resource saturation.
- **Warning:** elevated latency, capacity pressure, database storage utilization, abnormal blocked requests or NAT failures.
- **Informational:** recovery (OK), capacity changes, RDS maintenance and budget alerts.

Dashboards, the 18-alarm proposal and runbook responses: [Observability design](docs/04-monitoring.md). Thresholds are initial values and must be calibrated using measured behavior. No dashboard or alarm is represented as deployed.

## 9. Cost estimation and optimization

On-Demand estimates using 730 hours/month and Frankfurt regional pricing; CloudFront viewer prices depend on the serving edge geography. Peak month assumes a baseline of two instances plus six additional instances for 120 hours, rather than eight instances continuously.

| Architecture layer | Normal month | Peak month |
| --- | ---: | ---: |
| Compute and EBS | $182.01 | $271.77 |
| Database | $336.92 | $336.92 |
| Networking | $119.67 | $138.55 |
| Edge, DNS and security | $18.60 | $144.14 |
| Monitoring and logging | $30.30 | $67.20 |
| **Estimated total** | **$687.50** | **$958.57** |

Figures are rounded at the line-item level; totals use underlying unrounded values.

| 2027 operating scenario | Annual estimate |
| --- | ---: |
| 12 normal months | $8,209.26 |
| 10 normal + 2 peak months | $8,751.42 |
| 12 peak months | $11,462.19 |
| Mixed scenario + 15% contingency | $10,064.13 |

Annual estimates account for the announced WAF pricing change from 1 February 2027 and assume other rates and usage remain unchanged. Estimates are not invoices or guaranteed prices; CloudFront free-tier capacity is assumed available. Proposed normal/peak budgets: $800/$1,100 per month; budget notifications are not hard spending caps. Optimize the measured steady EC2 baseline with Savings Plans, evaluate database reserved pricing, avoid unnecessary NAT data processing, set logging retention and maintain Multi-AZ security/resilience. Do not purchase commitments for a short graduation lab.

[Cost method, references and assumptions](docs/05-cost.md) · [Editable line-item CSV](docs/cost-estimate.csv).

## 10. Implementation and validation plan

The implementation sequence is VPC → security/IAM → RDS → launch template/ASG → ALB → CloudFront/WAF/DNS → monitoring → validation. The [implementation and test plan](docs/06-validation.md) provides prerequisites, acceptance tests, evidence to capture and resource teardown steps. Budget approval, an AWS account, a real domain, an application artifact and non-sensitive test data are prerequisites for live deployment.

The project currently includes architectural documentation and the exported diagram. Application deployment, screenshots, load tests, failover drills, production compliance validation and a live demo are not included in this repository. They should be completed only in an authorized environment.

## 11. Well-Architected alignment

| Pillar | Design consideration |
| --- | --- |
| Operational excellence | CloudWatch, alarms, SNS, standard launch template, runbooks |
| Security | Network layers, TLS, least privilege, WAF, encryption, secrets and audit |
| Reliability | Cross-AZ application/DB, health checks, automated recovery and backups |
| Performance efficiency | CloudFront caching, horizontal scaling, database performance monitoring |
| Cost optimization | Usage-based compute, budget control, rightsizing and cost estimation |
| Sustainability | Scale down idle capacity, use efficient resources and reduce unnecessary storage/transfer |

This is a design aligned to relevant principles, not a completed Well-Architected Review or a compliance certification.

## 12. Repository structure

```text
government-e-services-portal/
├── README.md
├── assets/
│   └── solution-architecture.png
├── docs/
│   ├── 01-network.md
│   ├── 02-security.md
│   ├── 03-reliability.md
│   ├── 04-monitoring.md
│   ├── 05-cost.md
│   ├── 06-validation.md
│   └── cost-estimate.csv
└── .gitignore
```

## References

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Amazon VPC documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Restrict ALB access to CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)
- [Amazon EC2 Auto Scaling user guide](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [RDS Multi-AZ failover](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html)
- [CloudFront monitoring](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/monitoring-using-cloudwatch.html)
- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS WAF pricing](https://aws.amazon.com/waf/pricing/)

*Academic architecture project by Lujain Eltrouk. No affiliation with a real government portal is implied.*
