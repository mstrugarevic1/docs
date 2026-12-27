# AWS and Hybrid Disaster Recovery

How to choose a disaster recovery (DR) strategy on AWS, recover on-premises servers to AWS, and prove that the plan works. Checked against the AWS documentation in December 2026.

## Table of Contents

- [Backup, high availability, and DR](#backup-high-availability-and-dr)
- [RPO and RTO](#rpo-and-rto)
- [Choose a strategy](#choose-a-strategy)
- [What must exist before a disaster](#what-must-exist-before-a-disaster)
- [On-premises to AWS](#on-premises-to-aws)
- [Failover](#failover)
- [Failback](#failback)
- [Testing](#testing)
- [Common mistakes](#common-mistakes)
- [Useful commands](#useful-commands)
- [References](#references)

## Backup, high availability, and DR

| Term | Protects against |
| --- | --- |
| High availability | Failure of an instance, a disk, or one Availability Zone |
| Backup | Deleted or damaged data |
| Disaster recovery | Loss of the whole primary environment, such as a Region or a data center |

- **Multi-AZ is not DR for a Region.** It protects only inside one Region.
- **A backup is not a DR plan.** You also need infrastructure, access, network routes, and people who know the steps.
- **Replication is not a backup.** It copies deleted and encrypted data too. Keep backups from several points in time with every strategy.

## RPO and RTO

<p align="center">
  <img src="../images/disaster-recovery.png" alt="Timeline with the last good copy at 10:00, the disaster at 10:15, and the service restored at 11:00" width="800">
</p>

- **RPO** is the maximum data loss that the business accepts, measured in time.
- **RTO** is the maximum time that the service can be down.

The diagram shows what happened in one incident. The recovery is good enough only if these times are within the agreed RPO and RTO.

Set them for each workload, together with its business owner. Example values:

| Workload | RTO | RPO |
| --- | --- | --- |
| Payments, customer-facing services | 15–60 minutes | Near zero to 15 minutes |
| Important internal services | 2–4 hours | 1–2 hours |
| Reporting, development | 8–24 hours | 4–24 hours |

## Choose a strategy

<p align="center">
  <img src="../images/dr-strategies.png" alt="Backup and restore, pilot light, warm standby, and active/active compared by what runs in the second Region" width="800">
</p>

Choose the cheapest strategy that meets the RPO and RTO. The times below are typical AWS values, not a guarantee.

| Strategy | RPO | RTO | Cost | Watch out for |
| --- | --- | --- | --- | --- |
| Backup and restore | Hours | 24 hours or less | Lowest | Restore time grows with the amount of data |
| Pilot light | Minutes | Tens of minutes | Low | Quotas and free capacity in the recovery Region |
| Warm standby | Seconds | Minutes | Medium | Scaling up to full capacity must be tested |
| Active/active | Near zero | Near zero | Highest | Conflicting writes in two Regions |

- **Pilot light or warm standby?** Warm standby can serve some traffic immediately. Pilot light cannot serve any until you start the servers.
- Active/active does not guarantee zero data loss, because replication between Regions is usually asynchronous.

## What must exist before a disaster

| Area | Check in the recovery Region |
| --- | --- |
| Infrastructure | Created from the same Terraform code. Quotas are high enough for full capacity |
| Images | Container images and AMIs are copied there |
| Data | Replication is monitored. Related systems can be restored to the same point in time |
| Backups | A copy is in another account, locked with AWS Backup Vault Lock or in a logically air-gapped vault |
| Keys and secrets | KMS keys, secrets, and TLS certificates exist there, not only in the primary Region |
| Access | Engineers can sign in when the primary Region or the identity provider is down |
| Monitoring | Alarms for replication lag and failed backups. Dashboards work without the primary Region |

## On-premises to AWS

AWS Elastic Disaster Recovery (DRS) copies whole servers to AWS and starts them only when you need them. It is a form of pilot light.

<p align="center">
  <img src="../images/hybrid-dr.png" alt="On-premises servers replicate to a staging subnet in AWS and are launched as recovery instances after a disaster" width="800">
</p>

1. An agent on each server sends every disk change to a replication server in the staging subnet.
2. EBS volumes keep a current copy, and snapshots keep earlier points in time.
3. During a drill or a disaster, DRS starts recovery instances from the point that you select.
4. DRS does not move users. You switch traffic yourself, for example in Route 53.

AWS gives a typical RPO of seconds and RTO of 5–20 minutes. Your result depends on bandwidth and on how long the operating system and application take to start.

- Open TCP 1500 from the servers to the staging subnet, and TCP 443 to the AWS endpoints from both.
- The connection must be faster than the peak rate of disk writes. Otherwise, replication falls behind and the RPO grows.
- Do not depend on one connection. Use a VPN as a backup for Direct Connect. See [AWS Connectivity Options](aws-connectivity-options.md).
- The load balancer and the network are not part of DRS. Create them in advance.

Not everything needs DRS:

| Data | Option |
| --- | --- |
| Databases | Native replication, when you need a transaction-consistent copy and a tested promotion |
| Files | AWS DataSync or Storage Gateway |
| Applications already in containers | Deploy from Git to a cluster in AWS and replicate only the data |

## Failover

1. **Declare the disaster.** Agree in advance who can do this.
2. **Stop writes in the primary environment**, or isolate it. Two active copies of a database are harder to repair than an outage.
3. **Select the recovery point.** After ransomware or data corruption, this is a clean backup, not the newest copy.
4. **Start or scale** the recovery environment.
5. **Promote or restore** the database.
6. **Check the service** with a real business transaction, not only a health check.
7. **Switch traffic**, then monitor and tell the users.

Prepare the traffic switch in advance:

- Use Route 53 health checks or Amazon Application Recovery Controller (ARC). Do not plan to edit DNS records during an outage, because this depends on the Route 53 control plane.
- Clients can keep an old DNS answer longer than the TTL.
- For several services or Regions, ARC Region switch can run the steps in order. It runs from the Region that you activate.

## Failback

Failback is a planned migration, not the end of the incident. Data now changes in the recovery environment.

1. Repair or rebuild the primary environment.
2. Replicate the data back, and wait until it is in sync.
3. Agree on a time window and stop writes.
4. Check the data, switch traffic, and monitor.
5. Start replication to the recovery environment again. Until then, you have no DR.

## Testing

A plan that was never tested is only an assumption. Start with the smallest test:

| Test | What it proves |
| --- | --- |
| Restore a backup | The backup is usable. AWS Backup can do this on a schedule |
| Drill in an isolated network | Servers start, and the application works without the primary environment |
| Full failover | Traffic, access, capacity, and people are ready |
| Failback | You can return without losing new data |

Measure the real values in each test:

- **RTO:** from the start of the outage until the service is confirmed usable.
- **RPO:** from the last recovered transaction until the primary stopped accepting writes.

Write a runbook with an owner, a command, an expected result, and a time for each step. Keep it where you can open it during the outage.

## Common mistakes

- One RPO and RTO for all systems.
- Backups are in the same account as production, so one stolen role can delete everything.
- The recovery Region uses a secret, a KMS key, or an image from the failed Region.
- Quotas are too low for full capacity.
- An external service allows only the IP addresses of the primary environment.
- Failback was never tested.

## Useful commands

```bash
# Replication state and lag of each server in DRS
aws drs describe-source-servers --filters '{}' \
  --query 'items[].[sourceProperties.identificationHints.hostname,dataReplicationInfo.dataReplicationState,dataReplicationInfo.lagDuration]' --output table

# Backup jobs that failed since a date
aws backup list-backup-jobs --by-state FAILED --by-created-after 2026-12-01 \
  --query 'BackupJobs[].[ResourceArn,CreationDate,StatusMessage]' --output table

# Quota for running On-Demand Standard instances in the recovery Region, in vCPUs
aws service-quotas get-service-quota --service-code ec2 --quota-code L-1216C47A \
  --region eu-west-1 --query 'Quota.Value'
```

## References

- [Disaster recovery of workloads on AWS](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)
- [Well-Architected: use defined recovery strategies](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_planning_for_recovery_disaster_recovery.html)
- [AWS Elastic Disaster Recovery concepts](https://docs.aws.amazon.com/drs/latest/userguide/CloudEndure-Concepts.html)
- [AWS Elastic Disaster Recovery network requirements](https://docs.aws.amazon.com/drs/latest/userguide/Network-Requirements.html)
- [Recovery and failback with AWS Elastic Disaster Recovery](https://docs.aws.amazon.com/drs/latest/userguide/failback.html)
- [Logically air-gapped vault](https://docs.aws.amazon.com/aws-backup/latest/devguide/logicallyairgappedvault.html)
- [Region switch in Amazon Application Recovery Controller](https://docs.aws.amazon.com/r53recovery/latest/dg/region-switch.html)
- [Creating disaster recovery mechanisms using Amazon Route 53](https://aws.amazon.com/blogs/networking-and-content-delivery/creating-disaster-recovery-mechanisms-using-amazon-route-53/)
