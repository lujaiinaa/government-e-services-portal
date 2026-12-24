# High availability, scaling and recovery

[Back to README](../README.md)

## Launch template baseline

| Property | Value |
| --- | --- |
| Instance | m7i.large (Linux, x86_64, 2 vCPU, 8 GiB) |
| AMI | Versioned, approved Amazon Linux 2023 image; resolve actual regional AMI when implementing |
| Root volume | 30 GiB gp3, encrypted with KMS, DeleteOnTermination |
| Network | SG-APP, no public IPv4; ASG selects private subnets |
| IAM | Scoped EC2 instance profile for SSM, logs and application secret |
| Metadata | IMDSv2 required |
| Monitoring | Detailed EC2 monitoring and selected CloudWatch Agent metrics |
| User data | Idempotent bootstrap, install/start application and agent; use versioned artifact, never inline secret |
| Health | HTTPS /health; check local application readiness, keep response free of secrets |
| Deployment | Pin validated launch template version; test instance refresh/rollback |

## Scaling model

ASG spans private app subnets A/B; minimum 2, desired 2, maximum 10. Enable ELB health checks, AZ balancing and proposed 300-second health-check grace period. Start with default instance warmup 180 seconds; measure actual boot-to-ready duration. The ALB targets instances on HTTPS 443 and checks /health. Proposed health interval 30s, timeout 5s, healthy threshold 2, unhealthy threshold 3, success code 200. Use a deregistration delay matched to the longest safe in-flight request (initial proposal 120s).

| Policy | Metric | Starting configuration |
| --- | --- | --- |
| Target tracking | ASGAverageCPUUtilization | 60%; scale out/in within limits |
| Step scale-out | Average ASG CPU | Alarm >=75% for 3 consecutive 1-minute periods; +1 when alarm breach is 0–10 percentage points, +2 when >=10 percentage points |
| Scale-in | Target tracking | No independent step scale-in; avoid conflicting policies |
| Scaling ceiling | GroupMaxSize / GroupInServiceInstances | Notify operators at cap and re-evaluate bottlenecks |

Target tracking creates and manages its own alarms; do not edit them manually. Step scaling can complement target tracking as a high-pressure safeguard; verify interaction, avoid redundant scale actions and check warmup. These thresholds are a proposed tuning baseline. Capacity is not proven by architecture alone: load-test RPS, concurrency, response latency, JVM/runtime behavior (if applicable), CPU/memory, DB connections and storage/IOPS.

## Database high availability

Provision RDS PostgreSQL Multi-AZ DB instance (not the three-instance Multi-AZ DB cluster): primary writer and synchronous standby in the other AZ, db.m6i.large, 100 GB gp3, automated backups 14 days. The standby is not a read replica. Enable encrypted storage and deletion protection for production. Applications connect via RDS DNS endpoint rather than an instance IP; during failover, discard broken connections, re-resolve DNS and use bounded exponential backoff with jitter. Make retried writes idempotent or use transaction-aware recovery so requests are not duplicated.

AWS documents typical Multi-AZ DB instance failover of 60–120 seconds, dependent on workload and conditions; this is not an observed project result or guaranteed RTO. See [RDS failover](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html).

## Fault scenarios

| Failure | Expected behavior | Residual risk / validation |
| --- | --- | --- |
| One EC2 target becomes unhealthy | ALB removes unhealthy target and routes to remaining healthy targets; ASG replaces failed instance | Single surviving target may be overloaded; test health and replacement time |
| One AZ unavailable | ALB and ASG use surviving AZ; RDS promotes standby if primary is affected | Application capacity may be temporarily reduced; verify spare capacity and quotas |
| Individual NAT gateway fails | App subnet in the other AZ retains its own egress | Affected subnet may lose external access; allow controlled failover/replace gateway; inspect dependencies |
| RDS writer failure | Automated promotion and DNS endpoint update | Brief outage, client reconnection and transaction safety required; record measured failover time |
| Sustained demand > baseline | Scaling policies launch healthy targets as requested | Database or external services may bottleneck; validate at max and alarm |
| Bad deployment | Health checks remove bad targets when possible; revert to last known template/artifact | Shared defective version can affect all targets; use staged rollout and rollback |
| Logical corruption / accidental deletion | Restore RDS to separate instance from backup/PITR | Restoration takes time; Multi-AZ replication does not undo logical corruption |
| Regional outage | No automatic regional failover in scope | Document as residual risk; region-level DR is a separate architectural decision |

99.95% availability is a planning target. A single surviving instance is not guaranteed to sustain full load. Consider min/desired 4 (extra two $176.30/month in EC2 plus EBS and other costs) if validation requires N+1 capacity during loss of an AZ; it is not included in the baseline estimate.
