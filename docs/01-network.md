# Network design and IP planning

[Back to README](../README.md)

## IP plan

Use IPv4 VPC 10.0.0.0/16 in Frankfurt, two distinct AZs, six nonoverlapping /24 subnets (256 addresses each; 251 usable after AWS reservations). The remaining range permits future subnet allocation. Verify CIDR overlap before any future hybrid connection.

| Subnet | CIDR | Purpose | Auto-assign public IPv4 |
| --- | --- | --- | --- |
| public-a | 10.0.1.0/24 | ALB attachment, NAT-A | Disabled; public services provision addresses explicitly |
| public-b | 10.0.2.0/24 | ALB attachment, NAT-B | Disabled |
| app-a | 10.0.11.0/24 | EC2 ASG | Disabled |
| app-b | 10.0.12.0/24 | EC2 ASG | Disabled |
| db-a | 10.0.21.0/24 | RDS DB subnet group | Disabled |
| db-b | 10.0.22.0/24 | RDS DB subnet group | Disabled |

## Route table plan

| Route table | Associations | Destination | Target |
| --- | --- | --- | --- |
| rt-public | public-a, public-b | 10.0.0.0/16 | local |
| rt-public | public-a, public-b | 0.0.0.0/0 | igw-gov |
| rt-app-a | app-a | 10.0.0.0/16 | local |
| rt-app-a | app-a | 0.0.0.0/0 | nat-a |
| rt-app-b | app-b | 10.0.0.0/16 | local |
| rt-app-b | app-b | 0.0.0.0/0 | nat-b |
| rt-db | db-a, db-b | 10.0.0.0/16 | local |
| rt-main | No application subnet explicitly associated | 10.0.0.0/16 | local |

- A shared internet gateway does not imply a single AZ dependency; distinct zonal NAT gateways prevent an app subnet from depending on the other AZ's NAT.
- Routing between private application and database subnets is local and does not pass through NAT.
- Select two AZs available to the target account; do not assume AZ letter equivalence across accounts.
- Enable VPC DNS support and hostnames to support AWS endpoints. A public DNS alias targets CloudFront. Use a separate origin hostname resolving to the ALB, with an ACM certificate matching the origin hostname.

## Security groups versus NACLs

Network ACLs are stateless, and return traffic must be considered in both directions. Security groups are stateful and provide the principal workload-level enforcement. The initial implementation may use permissive NACLs with strict security groups; a hardened NACL rollout requires a verified build/test matrix, so the proposed policy below is not represented as deployed.

| Tier | Inbound data flow | Outbound data flow |
| --- | --- | --- |
| Public | CloudFront HTTPS, NAT return traffic, ALB health-related responses | HTTPS to app; approved NAT egress; return traffic |
| Application | HTTPS from ALB subnet ranges; ephemeral returns from external services and DB | TCP 5432 to DB subnet ranges; approved HTTPS egress; return traffic to ALB |
| Database | TCP 5432 from app subnet ranges | Ephemeral return traffic to app subnets |

NACLs cannot reference security groups or a managed prefix list. If tighter ACLs are deployed, allow appropriate ephemeral port ranges in both directions, AWS health/service traffic as necessary, and test NAT, RDS, SSL and Session Manager traffic. Do not use an incomplete ACL rule list as a production configuration. Test for unintended denial before applying.

S3 Gateway Endpoint is an optional optimization for applicable S3 traffic; evaluate private interface endpoints only when required or cost-effective. Database subnets do not receive a NAT or IGW default route.
