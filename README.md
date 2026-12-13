# EC2 Monitoring and Alerting with CloudWatch and SNS

A CloudFormation stack that launches an EC2 instance, installs the CloudWatch Agent,
creates CPU, memory, disk and status-check alarms with email alerts, and builds a dashboard.

## Deploy
1. CloudFormation > Create stack > upload `template.yaml`
2. Enter your alert email and acknowledge IAM resource creation
3. Confirm the SNS subscription email

## Test (Systems Manager > Run Command > AWS-RunShellScript)
| Test | Command |
|---|---|
| CPU | `stress-ng --cpu 2 --timeout 900s` |
| Memory | `stress-ng --vm 1 --vm-bytes 80% --timeout 600s` |
| Disk | `fallocate -l 5G /var/tmp/bigfile` |
| Disk cleanup | `rm /var/tmp/bigfile` |

No SSH and no inbound ports are needed.

## Clean up
Delete the CloudFormation stack.
