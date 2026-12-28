# DNS & Traffic Routing (Amazon Route 53)

## Overview

**Amazon Route 53** serves as the authoritative DNS provider for the application's public hosted zone (`example.com`), translating user domain queries into the CloudFront distribution endpoint and monitoring overall service availability through active health checks.

## Alias Record Configuration

- **Record Name**: `app.example.com` (and/or apex `example.com`)
- **Record Type**: `A` (IPv4) and `AAAA` (IPv6) **Alias** records pointing directly to the **Amazon CloudFront** distribution domain (`d1234567890.cloudfront.net`).
- **Why Alias Instead of CNAME**:
  - **Apex Support**: Standard DNS forbids `CNAME` records at the zone apex (`example.com`), whereas Route 53 Alias records work seamlessly at both apex and subdomain levels.
  - **Zero Query Cost**: Route 53 does not charge for DNS queries to Alias records pointing to CloudFront distributions or ALBs.
  - **Automatic IP Tracking**: When CloudFront scales or rotates edge IP addresses, Route 53 automatically resolves the updated targets without manual DNS edits.

## Health Checks & Failover Strategy

Route 53 is configured with an active **HTTPS Health Check** targeting the application's health endpoint:

- **Target**: `https://app.example.com/health` (or regional ALB endpoint when using multi-region failover)
- **Check Interval**: `30s` (or `10s` fast interval) from multiple global Route 53 health-checker locations
- **Failure Threshold**: `3` consecutive failed checks (~90s detection)
- **Alarm Integration**: Health check status publishes the `HealthCheckStatus` metric to **Amazon CloudWatch**, triggering an **SNS notification** if the endpoint becomes unreachable globally.

### Multi-Region Evolution

In this single-region, Multi-AZ architecture, high availability within the region is handled by CloudFront, the ALB, the EC2 ASG, and RDS Multi-AZ. By having Route 53 health checks already in place, the architecture can be extended cleanly to **Route 53 Failover** or **Latency-Based Routing** if a secondary disaster-recovery region is added later.

## DNS Security (DNSSEC & TLS Validation)

- **DNSSEC Signing**: Enabled on the Route 53 public hosted zone to protect clients against DNS cache poisoning and spoofing.
- **ACM Domain Validation**: Route 53 manages the CNAME validation records for **AWS Certificate Manager (ACM)**, enabling fully automated, zero-downtime TLS certificate renewals for both CloudFront (`us-east-1`) and the regional ALB.
