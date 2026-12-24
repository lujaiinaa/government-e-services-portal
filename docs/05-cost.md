# Cost estimation and optimization

[Back to README](../README.md)

## Basis

USD, Europe (Frankfurt), On-Demand, 730 hours/month. Reference date: 24 December 2026. No AWS deployment occurred; pricing is an estimate using regional list-price references and planning allowances, not a live AWS Pricing Calculator quote. Use [AWS Pricing Calculator](https://calculator.aws/) to confirm the estimate before deployment.

| Workload assumption | Normal month | Peak month |
| --- | ---: | ---: |
| EC2 instance-hours | 1,460 | 2,180 |
| Additional EC2 capacity | None | 6 × 120 hours |
| HTTP(S) requests | 5 million | 15 million |
| CloudFront viewer transfer | 500 GB | 2,048 GB |
| CloudFront origin-bound transfer | 5 GB | 20 GB |
| Average ALB LCU | 1 | 3 |
| NAT processed traffic | 50 GB | 150 GB |
| Estimated billable inter-AZ EC2 data | 100 GB | 300 GB |
| CloudWatch Logs Standard ingestion | 20 GB | 60 GB |
| Estimated billed custom/detailed metrics | 21 | 30 |
| Standard alarm-metric allowance | 24 | 24 |
| RDS storage | 100 GB | 100 GB |

5,000 concurrent sessions do not directly imply a specific requests-per-second or data transfer volume. These estimates must be replaced by load-test and usage records.

## Monthly line items

| Resource | Pricing basis | Normal | Peak |
| --- | --- | ---: | ---: |
| EC2 m7i.large | $0.12075 per instance-hour | $176.30 | $263.24 |
| EBS gp3 | $0.0952/GB-month; 30 GB/instance prorated | $5.71 | $8.53 |
| RDS db.m6i.large Multi-AZ | $0.424/h | $309.52 | $309.52 |
| RDS Multi-AZ gp3 | $0.274/GB-month | $27.40 | $27.40 |
| ALB | $0.027/h | $19.71 | $19.71 |
| ALB LCU | $0.008/LCU-hour | $5.84 | $17.52 |
| Two zonal NATs | 2 × $0.052/h | $75.92 | $75.92 |
| NAT processing | $0.052/GB | $2.60 | $7.80 |
| Public IPv4 | Four × $0.005/h | $14.60 | $14.60 |
| Cross-AZ transfer | $0.01/GB estimate for billable EC2-side volume | $1.00 | $3.00 |
| CloudFront | Viewer transfer and requests above allowance; origin-bound data | $0.30 | $119.84 |
| WAF (through Jan 2027) | $5 ACL + 6 × $1 + $0.60/million requests | $14.00 | $20.00 |
| Route 53 | One standard public zone | $0.50 | $0.50 |
| KMS | Three customer-managed keys × $1/month | $3.00 | $3.00 |
| Secrets Manager | Two secrets × $0.40/month | $0.80 | $0.80 |
| CloudWatch dashboard | $3 planning rate | $3.00 | $3.00 |
| CW alarms including scaling allowance | 24 × $0.10 | $2.40 | $2.40 |
| CW metrics | $0.30/metric-month planning rate | $6.30 | $9.00 |
| CW logs | $0.63/GB | $12.60 | $37.80 |
| CW retention/queries | Allowance | $1.00 | $3.00 |
| S3, SNS, snapshot/API/ancillary logs | Allowance | $5.00 | $12.00 |
| **Total (using unrounded values)** | | **$687.50** | **$958.57** |

See [CSV line items](cost-estimate.csv) for editable input quantities and calculated monthly totals before rounding. Totals may differ by a cent when rounded rows are summed.

CloudFront uses a conservative $0.110/GB viewer transfer tier and $0.012 per 10,000 HTTPS requests, representative of relevant Middle East/selected Africa edge locations; the actual serving edge determines pricing. $0.06/GB is modeled for origin-bound transfer. Assume the first 1,024 GB of viewer transfer and first 10 million HTTP(S) requests per month remain available to this account/organization for Pay-as-you-go. If the allowance is already consumed by other distributions, normal and peak estimates increase by about $61 and $124.64 respectively. CloudFront origin fetches from AWS origins are not billed as ordinary origin data transfer out; ALB LCU consumption and separately billable cross-AZ data are included. Rates and allowance accounting should be verified in the billing calculator.

RDS Multi-AZ price includes primary and standby compute and storage rate; database backup storage is assumed within the included allowance. Extra storage, additional IOPS/throughput, upgrades, backup overages, key API calls and rotation-related costs can change the estimate. Public IPv4 charge assumes two NAT EIPs and two ALB addresses minimum; ALB can consume more at higher scale. The monitoring rows use planning rates/allowances; actual billing depends on dimensions, evaluated metrics, query scans and usage. Optional CloudWatch Synthetics at 1-minute cadence: approximately $70.08 for 43,800 runs at $0.0016 per run, plus associated Lambda, artifact and logs charges; excluded from the baseline.

## Annual planning

Current rate annualized: 12 normal months ~$8,250; 12 peak months ~$11,503; 10 normal + 2 peak months ~$8,792. AWS announced simplified WAF pricing from 1 February 2027: $0.01 per protected resource-hour (~$7.30/month) plus $0.60 per million standard requests. Assuming one protected CloudFront resource, no premium rule requests, and otherwise unchanged rates, the WAF cost becomes $10.30/$16.30 (normal/peak). This reduces a 2027 scenario by $40.70 for 11 months.

| Scenario | 2027 estimated total |
| --- | ---: |
| All normal | $8,209.26 |
| All peak | $11,462.19 |
| 10 normal + 2 peak | $8,751.42 |
| Mixed + 15% contingency | $10,064.13 |

These figures use the pricing announcement and approximate monthly hours; actual invoicing depends on calendar hours, usage and future pricing.

## Cost optimization priorities

1. Measure the CPU, memory and p95 latency baseline; rightsize EC2 after testing. Keep two AZs and autoscale extra capacity only when required.
2. Evaluate a flexible Compute Savings Plan for a stable baseline and reserved/database savings options for RDS only after demand is proven. Commitments are inappropriate for a short graduation lab.
3. Keep the RDS Multi-AZ standby for availability and evaluate performance and storage growth. Consider newer compatible instance classes after benchmarking; avoid using a single-AZ DB merely to save money in the production design.
4. Keep the NAT gateways separated by AZ. Reduce unnecessary egress by using appropriate gateway endpoints, caching public static assets, and controlling software updates. Interface endpoints have separate hourly/data cost; compare with NAT savings.
5. Disable caching private content regardless of potential savings. Explore CloudFront pricing plans only after comparing traffic and WAF requirements.
6. Apply retention/lifecycle policies to logs after records-policy review, and tag resources by Project, Environment, Owner, CostCenter and ManagedBy.

Proposed AWS Budgets: $800 normal month, $1,100 approved peak month. Alert at 50% actual, 80% actual, 100% forecasted and 100% actual; Budgets does not cap spend and notifications can be delayed. Review Cost Explorer by tag and usage type monthly. Escalate budget exceptions; never automatically terminate production availability resources merely because the threshold is exceeded.

Exclusions: taxes, domain registration, paid Support, staff costs, production identity-provider integration, cross-region DR, premium security products, private CA where required, optional health checks/canaries, substantial data-residency/compliance work and costs beyond modeled assumptions.

## Pricing references

AWS pricing rules and official calculators:
- [Amazon EC2 On-Demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/)
- [Amazon EBS pricing](https://aws.amazon.com/ebs/pricing/)
- [Amazon RDS for PostgreSQL pricing](https://aws.amazon.com/rds/postgresql/pricing/)
- [Elastic Load Balancing pricing](https://aws.amazon.com/elasticloadbalancing/pricing/)
- [Amazon VPC pricing and public IPv4](https://aws.amazon.com/vpc/pricing/)
- [Amazon CloudFront pay-as-you-go pricing](https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/)
- [CloudFront FAQ and free tier](https://aws.amazon.com/cloudfront/faqs/)
- [AWS WAF pricing and scheduled 2027 change](https://aws.amazon.com/waf/pricing/)
- [Amazon Route 53 pricing](https://aws.amazon.com/route53/pricing/)
- [KMS pricing](https://aws.amazon.com/kms/pricing/)
- [Secrets Manager pricing](https://aws.amazon.com/secrets-manager/pricing/)
- [Amazon CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [AWS Pricing Calculator](https://calculator.aws/)

Frankfurt unit-price reference indexes (third-party sources reproducing AWS price list data; not official quotes):
- [EC2 m7i.large EU prices](https://costfluent.com/tools/instances/aws/m7i.large)
- [RDS db.m6i.large EU prices](https://costfluent.com/tools/databases/aws/db.m6i.large)
- [RDS storage and backup pricing](https://costfluent.com/handbook/aws/rds-and-aurora-pricing)
- [Frankfurt EBS indexed prices](https://aws-pricing.com/eu-central-1.html)
- [Frankfurt NAT Gateway rates](https://cloud-credits.org/prices/nat-gateway/eu-central-1)
- [Frankfurt ALB rates](https://cloud-credits.org/prices/alb/eu-central-1)
- [CloudWatch log ingestion regional rates](https://clowdey.ai/aws-bill/cloudwatch/cloudwatch-dataprocessing-bytes/)
- [CloudWatch Synthetics regional rates](https://clowdey.ai/aws-bill/cloudwatch/cw-canary-runs/)
