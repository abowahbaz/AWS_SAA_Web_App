# Compute & Auto Scaling Design

## Overview

The application compute tier runs on **Amazon EC2** instances managed by an **EC2 Auto Scaling Group (ASG)** deployed across both private subnets (`10.0.11.0/24` and `10.0.12.0/24`). Placing compute instances in private subnets ensures they have no direct public exposure while remaining horizontally scalable and resilient to Availability Zone failures.

## Launch Template Configuration

All instances are provisioned from a versioned **EC2 Launch Template**, which standardizes configuration and enables immutable updates:

- **AMI & Instance Type**: Hardened Amazon Linux 2023 AMI with `t3.medium` (or `c6i.large` for CPU-bound workloads) providing burstable or dedicated compute.
- **IAM Instance Profile**: Grants least-privilege permissions for **AWS Systems Manager (SSM)** (`AmazonSSMManagedInstanceCore`), **CloudWatch Agent** (`CloudWatchAgentServerPolicy`), and read-only access to application secrets in AWS Secrets Manager / Parameter Store.
- **Security Group**: Attached exclusively to `EC2 SG`, which permits inbound traffic only from `ALB SG` on the application port (`8080/TCP`) and has zero inbound SSH rules.
- **User Data**: Bootstraps the application runtime, starts the CloudWatch Agent, and registers the service before signaling readiness.
- **IMDSv2 Enforced**: Instance Metadata Service Version 2 (`HttpTokens = required`) is enforced to mitigate Server-Side Request Forgery (SSRF) credential theft.

## Auto Scaling Group Topology

- **Capacity Bounds**: `Min = 2`, `Desired = 2`, `Max = 10` instances. A minimum of two instances guarantees at least one healthy node per Availability Zone during normal operation.
- **Zone Balancing**: The ASG automatically rebalances instances evenly across `us-east-1a` and `us-east-1b`.
- **Health Check Type**: Configured to use **ELB health checks** (`HealthCheckGracePeriod = 300s`) rather than EC2 status checks alone. If the application process hangs while the underlying VM remains up, the ALB marks the target unhealthy and the ASG replaces it automatically.

## Scaling Policies

A dual-policy approach balances smooth steady-state elasticity with rapid burst protection:

1. **Target Tracking Scaling Policy (Primary)**:
   - Metric: `ASGAverageCPUUtilization` targeting **60%** (or `ALBRequestCountPerTarget` at 1,000 requests/minute per target).
   - Behavior: Automatically computes scale-out and scale-in adjustments to keep utilization near the target, with a default 300-second cooldown on scale-in to prevent thrashing.
2. **Step Scaling Policy (Burst Protection)**:
   - Triggered by CloudWatch Alarms when average CPU exceeds **80%** or ALB `TargetResponseTime` exceeds **1.5s** for 2 consecutive 1-minute periods.
   - Behavior: Adds `+2` instances immediately when CPU hits 80–90% and `+4` instances above 90%, bypassing gradual target-tracking increments during sudden traffic spikes.

## Zero-Downtime Updates

Using **Instance Refresh** on the ASG with `MinHealthyPercentage = 90%` (or `50%` at `Min = 2`), new Launch Template versions roll out gradually: replacement instances pass ALB health checks before older instances are drained and terminated.
