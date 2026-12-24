# Implementation, validation and demonstration plan

[Back to README](../README.md)

## Scope and prerequisites

This is an implementation plan, not a deployment script or record of an executed test. Use a dedicated authorized learning account, budget alerts, synthetic citizen records, an actual test domain and valid certificates, and a simple stateless application artifact implementing a health endpoint and CRUD workflow with PostgreSQL. Application source code is not included. Production data-residency approvals and application security testing are separate requirements. Check AWS service quotas and availability in Frankfurt before provisioning.

## Build sequence

1. Create resource tags, budgets, IAM roles, KMS policies and log buckets; confirm notification subscriptions and encryption. Set cost alerts before paid resource creation.
2. Build VPC, six subnets, route tables, IGW, two zonal NAT gateways and SGs. Validate routes, no public app IPs, and DB isolation.
3. Create RDS subnet group and encrypted Multi-AZ PostgreSQL DB. Enable backups/retention, configure application DB user and store credentials in Secrets Manager. Choose a supported engine version.
4. Prepare a versioned app build, approved AMI, secured launch template (IMDSv2, app TLS, SSM Agent and CloudWatch Agent), and health endpoint.
5. Create ALB, HTTPS listener, HTTPS target group and ASG spanning private app subnets. Check healthy instances in both AZs and correct SG boundaries. Configure target tracking and step scaling after validating metric dimensions.
6. Create public ACM certificates (CloudFront in us-east-1; ALB in Frankfurt). Set up origin hostname/DNS, CloudFront HTTPS custom origin, cache behaviors, WAF and secret-header restriction. Validate origin access before applying the final restrictive SG/listener; never leave a production bypass open.
7. Create the Route 53 alias to CloudFront, dashboard, alarms and SNS flows. Configure WAF logs, VPC Flow Logs and CloudTrail, with data-redaction and retention rules.
8. Perform authorized tests with synthetic data, capture redacted evidence, review costs and adjust settings. Do not claim a production SLA based on a small lab.

## Acceptance and evidence matrix

All tests are **Not run** as of the design date. Replace with actual timestamp, result, evidence link, observed values and remedial actions only after executing.

| ID | Test | Expected result | Evidence to capture | Status |
| --- | --- | --- | --- | --- |
| T01 | Portal HTTPS and DNS | Valid hostname resolves via CloudFront; HTTPS succeeds | DNS output, sanitized browser screenshot | Not run |
| T02 | Direct ALB bypass | Direct public request is denied/times out; authorized CloudFront path succeeds | Redacted HTTP result and SG/listener config | Not run |
| T03 | App/DB public isolation | EC2 has no public IP, RDS not public; no inbound SSH | Subnet route tables, SGs, instance/DB settings | Not run |
| T04 | Session Manager | Authorized operator connects without SSH; unauthorized role denied | Redacted session evidence, CloudTrail/audit | Not run |
| T05 | Public static caching | Repeat public asset request cache hit; changed version fetched correctly | CloudFront header and cache metrics | Not run |
| T06 | Private dynamic caching | User A cannot retrieve user B's records; private responses not cached | Synthetic distinct sessions and redacted results | Not run |
| T07 | WAF evaluation | Authorized harmless staging rule-match tests produce expected block/log | WAF sampled request and logs; no secret values | Not run |
| T08 | Scale-out/scale-in | Controlled load raises CPU and ASG adds healthy targets; scales in safely | CPU, desired/in-service capacity, scaling activity | Not run |
| T09 | EC2 replacement | ALB stops routing to unhealthy target; replacement joins ASG | Target health history, replacement timestamps | Not run |
| T10 | AZ-level resilience simulation | Surviving healthy AZ serves traffic when test AZ targets are removed; sufficient capacity checked | Target counts, p95 latency and 5xx | Not run |
| T11 | RDS failover | Authorized test reboot with failover; client reconnects; transactions validated | RDS events, elapsed recovery, synthetic record checks | Not run |
| T12 | Restore from backup | Restore isolated DB; verify synthetic records and access | Restore task and data checks, measured recovery time | Not run |
| T13 | SNS delivery and recovery | Test alarms notify confirmed recipients and recover | Redacted alarm transitions and messages | Not run |
| T14 | Budget notification/config | Thresholds, tags and verified subscriptions are in place | Budget config and anonymized cost view | Not run |

For performance validation, run gradually increasing synthetic workload in an environment you own. Test 1,000 concurrent users, then larger controlled steps up to the planning peak only if the lab budget and quotas permit. Record request-rate, response-time percentiles, failed requests, CPU, memory, ASG capacity, DB connections, DB latency and cost. Determine whether 2/8/10 instances are adequate; stop when health, budget or quota guardrails are reached. Set acceptance latency/error objectives with the application owner before the test. Failover experiments must be limited to the authorized test environment.

## Optional video demonstration (if deployed)

1. Introduce the fictional use case and diagram.
2. Show the six subnets, route tables and security groups.
3. Show live test HTTPS, CloudFront/WAF and rejected direct origin.
4. Demonstrate ALB target status and a controlled scaling or replacement activity.
5. Explain Multi-AZ RDS and show a safe test failover or explain it honestly if not executed.
6. Show CloudWatch dashboard/alert and cost budget.

A recorded demo is optional per the graduation brief; do not present diagrams as proof of a real deployed solution. Blur account IDs, resource addresses if sensitive, credentials, private records and subscriber addresses.

## Teardown and cost control

After an approved test/demo, preserve only sanitized evidence and required backups. In the dedicated lab, disable CloudFront before deleting distribution; remove DNS aliases/zone if no longer needed; detach/delete WAF associations/ACLs; delete listeners/ALB after deleting ASG and app instances; delete RDS after verifying backup retention requirements and authorization (remove deletion protection only for approved teardown); remove VPC endpoints, NAT gateways, release EIPs, detach IGW, delete routes/subnets/VPC; review log groups, S3 objects, snapshots, secrets, keys, SNS topics and alarms for authorized retention or cleanup. Service dependency order may differ. Never apply teardown to a production account.

Inspect Cost Explorer after billing data arrives; stopped EC2 can leave EBS charges, and unused NAT gateways, EIPs, RDS snapshots and log storage can continue billing. Do not delete audit evidence or customer-managed keys without confirming dependencies and retention.
