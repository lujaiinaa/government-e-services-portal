# Monitoring, alerting and incident response

[Back to README](../README.md)

## Dashboard design

Dashboard name: GovPortal-Operations. Regional infrastructure widgets use eu-central-1. Global CloudFront and CloudFront-associated WAF widgets/alarms use us-east-1. The dashboard can reference regional widgets; alarm actions must target supported same-region SNS topics.

| Row | Widgets | Operational question |
| --- | --- | --- |
| Customer experience | CloudFront Requests, 5xxErrorRate; ALB RequestCount, TargetResponseTime p95, HTTPCode_ELB_5XX_Count, HTTPCode_Target_5XX_Count | Is the portal available and responsive? |
| Application availability | HealthyHostCount, UnHealthyHostCount, GroupInServiceInstances, GroupDesiredCapacity | Are enough healthy targets available? |
| Capacity and compute | ASG average CPU, CW Agent memory/disk %, ASG pending instances, scaling activities | Is capacity meeting workload? |
| Database | CPUUtilization, FreeStorageSpace, DatabaseConnections, FreeableMemory, Read/WriteLatency | Is PostgreSQL becoming a bottleneck? |
| Edge and network | WAF AllowedRequests, BlockedRequests; NAT ErrorPortAllocation, PacketsDropCount | Are protections or network capacities affecting requests? |
| Operations | Alarm status, log queries, RDS events and budget status | What requires operator action? |

CloudWatch Logs Insights example (adapt log field names to the application's structured log schema; no PII):
```sql
fields @timestamp, level, requestId, status, latencyMs
| filter level = "ERROR" or status >= 500
| sort @timestamp desc
| limit 50
```

## Proposed alarm matrix (18 alarms)

Use initial thresholds below as a starting point, not a production SLO. Confirm dimensions (specific ALB,target group, ASG, DB instance, NAT gateway, CloudFront distribution and WAF ACL), aggregation, low-traffic handling and evaluated periods. Where two NAT gateways or per-AZ dimensions are required, create separate alarms or tested metric math; actual billable alarm metrics can be greater than the number of rows. Managed target-tracking alarms are additional.

| # | Service / metric | Initial threshold | Evaluation | Severity | Response |
| ---: | --- | --- | --- | --- | --- |
| 1 | CloudFront 5xxErrorRate | > 2%, adequate traffic | 3 × 1 min | Critical | Inspect origin and ALB health |
| 2 | ALB HealthyHostCount | < 1 overall (use appropriate target group/AZ evaluation) | 2 × 1 min | Critical | Check all targets, ASG events |
| 3 | ALB UnHealthyHostCount | >= 1 | 3 × 1 min | Warning | Check target logs; replace if needed |
| 4 | ALB target 5xx rate (metric math) | > 2%, adequate request count | 3 × 1 min | Critical | Inspect app errors and DB connectivity |
| 5 | ALB TargetResponseTime p95 | > 1 second | 3 × 1 min | Warning | Investigate app, DB, load |
| 6 | ALB HTTPCode_ELB_5XX_Count | >= 5 | 3 × 1 min | Critical | Check listener, target connectivity, AWS health |
| 7 | ASG average CPU | >= 75% | 3 × 1 min | Warning / scale-out | High-CPU step scaling; check DB bottleneck |
| 8 | ASG in-service count | < 2 | 3 × 1 min | Critical | Inspect scaling/instance status |
| 9 | ASG at configured maximum | >= 10 | 5 × 1 min | Warning | Review demand, quotas and scaling ceiling |
| 10 | EC2 CW Agent mem_used_percent | > 85% fleet worst case | 3 × 5 min | Warning | Find memory pressure and rightsize |
| 11 | EC2 CW Agent disk_used_percent | > 80% fleet worst case | 3 × 5 min | Warning | Inspect logs and disk growth |
| 12 | RDS CPUUtilization | >= 80% | 3 × 5 min | Warning | Investigate queries and connection usage |
| 13 | RDS FreeStorageSpace | < 20 GiB at 100 GiB baseline | 3 × 5 min | Warning | Review growth and autoscaling/storage |
| 14 | RDS DatabaseConnections | > 80% of verified limit | 3 × 5 min | Warning | Review pool size and DB limits |
| 15 | RDS FreeableMemory | < 1 GiB | 3 × 5 min | Warning | Examine workload, memory, class |
| 16 | NAT ErrorPortAllocation | > 0 (either NAT) | 3 × 1 min | Warning | Examine connection exhaustion |
| 17 | NAT PacketsDropCount | Sustained abnormal value (initial >10/min) | 3 × 1 min | Warning | Check routes, connections and metrics |
| 18 | WAF BlockedRequests | > baseline/tuned threshold (initial 500/5 min) | 2 × 5 min | Warning | Distinguish attack vs legitimate surge |

RDS failover notifications are event subscriptions (not a CloudWatch metric alarm). Use appropriate RDS events and SNS/EventBridge, separately from the matrix. Maintain metric-specific missing-data treatment: don't interpret a sparse error metric as a failure by default; treat missing expected heartbeat/metric data as a visibility problem, and test all alarm states. For per-instance memory/disk metrics, use a suitable fleet aggregation and validate detection of any saturated target. Retain dashboards in configuration documentation.

## SNS notification strategy

| Topic | Scope | Action |
| --- | --- | --- |
| gov-portal-critical | Frankfurt | Immediate on-call notification via confirmed subscriptions |
| gov-portal-warning | Frankfurt | Notify cloud operations for investigation |
| gov-portal-edge-critical | us-east-1 | Edge availability and security escalation |
| gov-portal-edge-warning | us-east-1 | Edge and WAF investigation |
| gov-portal-info | Frankfurt / relevant region | Recovery, deployment and maintenance events |

Configure recovery notifications and verify subscriptions. Alarms, RDS event subscriptions and scaling policies should be wired to their appropriate actions. No personal contact details are stored in the repository.

## Logs and retention

| Log source | Destination / starting policy |
| --- | --- |
| Application, EC2 system, SSM session logs | CloudWatch Logs; proposed 30-day access-controlled retention |
| ALB access logs, CloudFront access logs | Encrypted/restricted object storage; proposed 90-day operational retention |
| WAF logs | Supported destination with redaction and access controls |
| VPC Flow Logs | Filter scope and use appropriate retention; initial operational 30 days |
| CloudTrail management events | Encrypted S3 with integrity validation; retention set by audit/records policy |
| RDS logs | Enable only relevant engine logs; mask sensitive query content |

Longer regulated retention may be required. Do not delete audit records before approved retention periods. Log budgets and storage allowances are in the cost model; verify actual volume first. Optional CloudWatch Synthetics can monitor a public non-sensitive health journey, with cadence and extra charges evaluated separately.
