# Cost Considerations

## Overview

Although no live AWS resources are provisioned for this reference architecture, understanding the primary cost drivers is essential for production budgeting and environment sizing. Costs fall into two categories: **fixed hourly infrastructure** (running 24/7 regardless of traffic) and **usage-based / data transfer charges**.

## Primary Cost Drivers

1. **NAT Gateways (2x Multi-AZ)**:
   - Each NAT Gateway incurs a fixed hourly charge (~$\$0.045$/hr, or ~$\$32.40$/month per AZ) plus per-GB data processing fees ($\$0.045$/GB).
   - _Optimization_: For dev/staging environments, a single shared NAT Gateway saves ~$\$32$/month. Adding **VPC Gateway Endpoints** for S3 and DynamoDB (free) and **Interface Endpoints** for SSM/CloudWatch can reduce NAT data processing charges if private instances transfer large volumes to AWS services.
2. **Amazon RDS Multi-AZ**:
   - Multi-AZ doubles the hourly instance and storage cost compared to a Single-AZ deployment because a full standby instance runs in the second AZ.
   - _Optimization_: Use Reserved Instances (1-year or 3-year) for steady-state production databases to save 30–60%.
3. **EC2 Auto Scaling Group**:
   - Baseline cost is determined by `Min = 2` instances (e.g., `2 × t3.medium`).
   - _Optimization_: Combine On-Demand baseline capacity with **EC2 Spot Instances** or **Savings Plans** for scale-out capacity if the workload is stateless and interruption-tolerant.
4. **Application Load Balancer & AWS WAF**:
   - ALB charges an hourly base fee plus Load Balancer Capacity Units (LCUs) based on new connections, active connections, and bandwidth.
   - AWS WAF charges per Web ACL, per rule group, and per million inspected requests.
5. **CloudFront & Data Transfer**:
   - CloudFront data transfer out to the internet is often **cheaper** than direct EC2/ALB data transfer out, and caching static assets at the edge eliminates origin bandwidth and compute costs for 70–85% of requests.
   - Route 53 Alias queries to CloudFront and ALB are **free**.
