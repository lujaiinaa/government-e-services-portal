# Security design and controls

[Back to README](../README.md)

## Control matrix

| Threat / risk | Control | Service / implementation | Verification |
| --- | --- | --- | --- |
| OWASP injection and malformed requests | Managed rules and scope-appropriate rate limits | CloudFront WAF Web ACL; start in Count, tune exclusions, switch to Block | Authorized safe test requests; verify WAF logs |
| WAF bypass through public origin | Prefix list and secret origin header | SG-ALB + ALB HTTPS listener; default fixed 403 | Direct-origin request denied; CloudFront request accepted |
| Data interception | TLS across viewer, origin, application and DB | ACM edge/origin; HTTPS target group; PostgreSQL CA verification | Validate certificates, TLS and DB sslmode=verify-full |
| Private records exposed by cache | Strict public-only cache policies | CloudFront cache-disabled dynamic behavior; forward authentication context | Distinct test users cannot see each other's data |
| Unnecessary network exposure | Tier-specific security groups | Private application and isolated DB subnets | Verify no public IP on EC2, no public RDS, no inbound SSH |
| Excessive admin privileges | Role-based least privilege, MFA, emergency access procedure | IAM roles and scoped policies; Session Manager | Attempt unauthorized access in test account, inspect logs |
| Leaked credentials | No embedded credentials; separate DB roles | Secrets Manager; limited GetSecretValue and kms:Decrypt | Secret retrieval with allowed identity; denied by others |
| Compromised workload credentials | IMDSv2 required; instance role | EC2 launch template | Inspect IMDS settings and IAM policy |
| Data at rest exposure | Customer-managed KMS keys with scoped policy | RDS, EBS, supported log storage | Check encryption and key policies |
| Unauthorized configuration changes | Management event logging and audit trail | CloudTrail, encrypted S3, integrity validation | Verify management events and authorized log access |
| Loss of data | Automated backups, controlled snapshot retention and restore drills | RDS PITR, snapshots, delete protection in Production | Restore to a separate test DB and validate data |
| Sensitive data in logs | Redaction, restricted access, retention | Log filters, WAF redacted fields, app logging policy | Inspect representative logs using synthetic data |
| Application authorization weaknesses | RBAC, input validation, secure sessions, CSRF protection, audit | Application controls, not IAM alone | Citizen/staff isolation and negative test cases |

## Security group rules

| Group | Direction | Protocol/port | Peer | Purpose |
| --- | --- | --- | --- | --- |
| SG-ALB | In | TCP 443 | CloudFront origin-facing managed prefix list | Accept HTTPS origin traffic |
| SG-ALB | Out | TCP 443 | SG-APP | Forward and health-check HTTPS targets |
| SG-APP | In | TCP 443 | SG-ALB | Application traffic only |
| SG-APP | Out | TCP 5432 | SG-DB | Database connections |
| SG-APP | Out | TCP 443 | Approved AWS endpoints/external services, initially via NAT | SSM, secrets, packages, logging as needed |
| SG-DB | In | TCP 5432 | SG-APP | Application DB access only |
| SG-DB | Out | No general-purpose egress required by application | — | Return traffic allowed by stateful SG behavior |

TLS on ALB targets encrypts transport, but ALB does not validate target certificates. Use managed organization-approved target certificates and lifecycle practices appropriate to that trust boundary; separate requirements may warrant a mutually authenticated design. Review approved app egress rather than treating access to arbitrary HTTPS destinations as a complete egress allowlist. Security groups cannot enforce domain-name allowlists directly.

CloudFront uses ACM certificate in us-east-1; the ALB uses certificate in eu-central-1. Configure origin HTTPS with a trusted matching origin hostname. The custom header name/value is generated securely, never disclosed in source or logs, and rotated with overlapping accepted values where necessary. Verify prefix-list quota impact. See [AWS origin protection guidance](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html).

## Candidate WAF rules (non-premium)

1. AWSManagedRulesAmazonIpReputationList
2. AWSManagedRulesCommonRuleSet
3. AWSManagedRulesKnownBadInputsRuleSet
4. AWSManagedRulesSQLiRuleSet
5. Global rate-based rule
6. Login-path rate-based rule

Set rates and exclusions in a staging test, especially where many citizens are behind shared IP addresses. Validate the configured web ACL capacity and any additional charges; use non-premium managed rules for the cost estimate. WAF is not a substitute for application authentication, authorization or input validation.

## Operational security

- No bastion host or SSH inbound. Install/enable SSM Agent, attach an instance profile with only required Systems Manager permissions and ensure outbound HTTPS reachability.
- Scope secret access to the application secret and encryption key; never grant the application access to the master DB credential. Rotate secrets safely; test connection refresh and failure paths.
- Enable encrypted EBS volumes, encrypted RDS, encrypted audit storage, restricted key policies and monitored key changes.
- Log identity and configuration changes with CloudTrail and redact authorization tokens, passwords, origin headers and citizen identifiers. Create alerts on specific sensitive events only after validating event filters.
- Use application user accounts distinct from AWS administrative IAM identities.
- Confirm jurisdiction, government data residency, records retention, national cybersecurity requirements and approved identity integrations before any real government deployment.
