# Monitoring, Logging & Alerting (CloudWatch + SNS)

## Overview

Full-stack observability is provided by **Amazon CloudWatch** for metrics, logs, and dashboards, paired with **Amazon SNS (Simple Notification Service)** for real-time alerting. Collecting telemetry from every tier—CloudFront/WAF, ALB, EC2 Auto Scaling Group, and RDS—ensures performance regressions and infrastructure faults are detected before they impact users.

## Telemetry Collection

- **Application Load Balancer**:
  - Metrics: `RequestCount`, `TargetResponseTime`, `HTTPCode_ELB_5XX_Count`, `HTTPCode_Target_5XX_Count`, `HealthyHostCount`, `UnHealthyHostCount`.
  - Logs: ALB Access Logs delivered to an encrypted S3 bucket for forensic and latency analysis.
- **EC2 & Auto Scaling Group**:
  - Native ASG/EC2 metrics: `CPUUtilization`, `NetworkIn/Out`, `GroupInServiceInstances`.
  - **CloudWatch Agent** on each EC2 instance collects OS-level metrics not visible to the hypervisor—specifically **memory utilization (`mem_used_percent`)** and **disk utilization (`disk_used_percent`)**—and streams structured application logs (`/var/log/app/app.log`) and SSM session logs to CloudWatch Logs.
- **RDS Multi-AZ**:
  - Metrics: `CPUUtilization`, `FreeableMemory`, `FreeStorageSpace`, `DatabaseConnections`, `ReadLatency`, `WriteLatency`, and `ReplicaLag`.
  - Logs: PostgreSQL error and slow-query logs exported to CloudWatch Logs.

## CloudWatch Alarms & SNS Notification Flow

Critical thresholds trigger **CloudWatch Alarms**, which publish state-change events (`ALARM` / `OK`) to an **SNS Topic** (`ops-alerts-topic`):

| Tier    | Alarm Condition                                             | Severity | Action / Notification          |
| :------ | :---------------------------------------------------------- | :------- | :----------------------------- |
| ALB     | `UnHealthyHostCount >= 1` for 2 mins                        | High     | SNS -> Ops Email / PagerDuty   |
| ALB     | `HTTPCode_Target_5XX_Count > 10` in 1 min                   | Critical | SNS -> Immediate Pager Alert   |
| ALB     | `TargetResponseTime (p95) > 2.0s` for 3 mins                | Warning  | SNS + Triggers Step Scaling    |
| ASG/EC2 | `CPUUtilization > 80%` for 2 mins                           | Warning  | Triggers ASG Step Scaling (+2) |
| EC2     | `mem_used_percent > 85%` or `disk_used_percent > 85%`       | High     | SNS -> Ops Email               |
| RDS     | `FreeStorageSpace < 15%` or `DatabaseConnections > 80% max` | Critical | SNS -> Ops Email / PagerDuty   |

## Operational Dashboards

A unified **CloudWatch Dashboard** correlates edge request volume, ALB 5xx error rates, ASG instance count, EC2 CPU/memory, and RDS connections on a single timeline, enabling rapid root-cause isolation during incidents.
