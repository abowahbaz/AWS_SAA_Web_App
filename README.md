# Scalable Web Application with ALB and Auto Scaling (EC2-Based)

This repository documents a production-ready **AWS Reference Architecture** for a highly available, horizontally scalable, and defense-in-depth web application built on Amazon EC2, Application Load Balancer (ALB), Auto Scaling Groups (ASG), and Amazon RDS Multi-AZ. Designed across two Availability Zones with edge caching (CloudFront), Layer 7 protection (AWS WAF), bastion-free administration (Systems Manager Session Manager), and full-stack observability (CloudWatch + SNS), this project serves as a blueprint for resilient cloud workloads without requiring live AWS resource provisioning.

---

## Architecture Diagram

![AWS Scalable Web Application Architecture](architecture/architecture.png)

---

## Key AWS Services

| Service                       | Purpose                                                            | Configuration Notes                                                                                                                                                               |
| :---------------------------- | :----------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Amazon VPC**                | Isolated virtual network across 2 Availability Zones               | `10.0.0.0/16` CIDR; 2 public subnets (`10.0.1.0/24`, `10.0.2.0/24`) for ALB/NAT; 2 private subnets (`10.0.11.0/24`, `10.0.12.0/24`) for EC2/RDS; per-AZ NAT Gateways and NACLs.   |
| **Amazon EC2 + Auto Scaling** | Elastic compute tier running the web application                   | Deployed in private subnets from a versioned Launch Template (AL2023, IMDSv2 required, SSM IAM profile); `Min=2, Max=10`, ELB health checks, target tracking + step scaling.      |
| **ALB + AWS WAF**             | Layer 7 load balancing, TLS termination, and web exploit filtering | Internet-facing ALB in public subnets; HTTP→HTTPS redirect; `/health` target group checks; WAF Web ACL with OWASP Top 10 managed rule sets and rate-based blocking.               |
| **Amazon CloudFront**         | Global CDN caching static assets and reducing origin load          | HTTPS-only viewer & origin policies; `CachingOptimized` for `/static/*` and `*.js/*.css`; `CachingDisabled` for `/api/*`; injects `X-Origin-Verify` header.                       |
| **Amazon RDS (Multi-AZ)**     | Managed relational database with automated failover                | PostgreSQL/MySQL in private DB subnet group (`PubliclyAccessible=false`); synchronous replication from Primary (AZ1) to Standby (AZ2); KMS encryption + Secrets Manager rotation. |
| **Amazon Route 53**           | Authoritative DNS and global endpoint health monitoring            | `A`/`AAAA` Alias records pointing to CloudFront (apex-compatible, zero query cost); HTTPS `/health` checks feeding CloudWatch alarms; DNSSEC enabled.                             |
| **AWS Systems Manager (SSM)** | Bastion-free, auditable administrative access to EC2               | Session Manager replaces bastion hosts and inbound SSH (`22/TCP`); outbound `443/TCP` agent connection via NAT Gateway; IAM-scoped access with CloudWatch/S3 session logging.     |
| **Amazon CloudWatch + SNS**   | Full-stack metrics, logs, dashboards, and alerting                 | Collects ALB, ASG, EC2 (via CloudWatch Agent), and RDS telemetry; threshold alarms publish to an SNS topic (`ops-alerts-topic`) for email/PagerDuty alerts.                       |

---

## Design Details

Detailed technical design notes are located in the [`docs/`](docs/) directory:

### 1. VPC, Subnets, Route Tables & NAT Gateways

The VPC (`10.0.0.0/16`) spans two Availability Zones (`us-east-1a`, `us-east-1b`). Public subnets host only the ALB nodes and one NAT Gateway per AZ, routing `0.0.0.0/0` to the Internet Gateway. Private subnets host EC2 instances and RDS, routing outbound `0.0.0.0/0` through their local AZ's NAT Gateway to avoid cross-AZ single points of failure. See [`docs/vpc-design.md`](docs/vpc-design.md).

### 2. ALB Listener Rules & Target Group Health Checks

The ALB listens on port `80` (301 redirect to HTTPS) and port `443` (TLS 1.2+/1.3 termination via ACM). Layer 7 path/host rules forward validated requests to the EC2 Target Group on port `8080`. Health checks poll `GET /health` every `15s` (2 healthy / 3 unhealthy thresholds) with a `30s` deregistration delay for graceful connection draining. See [`docs/load-balancing-waf.md`](docs/load-balancing-waf.md).

### 3. Auto Scaling Policies & Launch Template

The Launch Template standardizes the hardened AMI, `EC2 SG`, IMDSv2 enforcement, CloudWatch Agent bootstrap, and SSM IAM instance profile. The ASG combines a **Target Tracking** policy (`ASGAverageCPUUtilization = 60%`) for steady elasticity with a **Step Scaling** policy (`+2` instances at >80% CPU, `+4` at >90%) for sudden traffic bursts. See [`docs/compute-autoscaling.md`](docs/compute-autoscaling.md).

### 4. WAF Rule Groups Mapped to OWASP Top 10

AWS WAF attaches a Web ACL using AWS Managed Rules: `AWSManagedRulesCommonRuleSet` (XSS, path traversal, A01/A03/A05), `AWSManagedRulesSQLiRuleSet` (SQL injection, A03), `AWSManagedRulesKnownBadInputsRuleSet` (known CVEs/Log4j, A06), `AWSManagedRulesAmazonIpReputationList`, and a custom rate-based rule (2,000 req/5 min per IP). See [`docs/load-balancing-waf.md`](docs/load-balancing-waf.md).

### 5. CloudFront Edge Caching

CloudFront caches static assets (`/static/*`, `/assets/*`) with Gzip/Brotli compression at edge locations while forwarding dynamic `/api/*` requests with `CachingDisabled` and `AllViewerExceptHostHeader`. See [`docs/caching-cdn.md`](docs/caching-cdn.md).

### 6. RDS Multi-AZ Failover Behavior

RDS synchronously replicates every write from the Primary in AZ1 to the Standby in AZ2 (`RPO = 0`). Upon primary or AZ failure, RDS automatically promotes the standby and updates the DNS CNAME endpoint within **60–120 seconds** (`RTO ≤ 2 min`). See [`docs/database.md`](docs/database.md).

### 7. Route 53 Alias Record & Health Checks

Route 53 uses `A`/`AAAA` Alias records pointing to CloudFront (supporting zone apex routing at zero query cost) paired with HTTPS health checks against `/health` that emit `HealthCheckStatus` metrics to CloudWatch. See [`docs/dns-routing.md`](docs/dns-routing.md).

### 8. Systems Manager Session Manager (Bastion-Free Access)

EC2 instances have zero inbound SSH ports open. Operators authenticate via IAM and connect through Session Manager over an outbound `443/TCP` channel initiated by the SSM Agent, with full terminal I/O logged to CloudWatch Logs. See [`docs/access-management.md`](docs/access-management.md).

### 9. CloudWatch Dashboards, Alarms & SNS Notification Flow

CloudWatch aggregates ALB 5xx/latency metrics, ASG/EC2 CPU, memory, and disk usage (via CloudWatch Agent), and RDS connection/storage metrics. Alarms trigger notifications to an SNS topic (`ops-alerts-topic`) for operations response. See [`docs/monitoring.md`](docs/monitoring.md).

---

## High Availability & Scalability Notes

- **AZ Failure Tolerance**: Every tier is distributed across two Availability Zones. If `us-east-1a` fails, Route 53/CloudFront continue routing to the surviving ALB node in `us-east-1b`, the ASG launches replacement EC2 capacity in Private Subnet 2, NAT Gateway 2 preserves private outbound connectivity, and RDS Multi-AZ automatically promotes the Standby in `us-east-1b`.
- **Horizontal Scalability**: CloudFront absorbs 70–85% of static traffic at the edge. Dynamic load spikes trigger Target Tracking and Step Scaling on the EC2 ASG (up to `Max = 10` instances), while the ALB's cross-zone load balancing distributes requests evenly across newly healthy targets.

---

## Security Considerations

- **Network Isolation**: EC2 and RDS reside in private subnets with no public IP addresses.
- **Layered Firewalls**: Stateful Security Groups enforce strict tier-to-tier chaining (`CloudFront Prefix List → ALB SG → EC2 SG → RDS SG`), reinforced by stateless subnet NACLs.
- **Origin Protection**: `ALB SG` restricts ingress to CloudFront's managed prefix list and validates a custom `X-Origin-Verify` header so attackers cannot bypass AWS WAF.
- **Least-Privilege IAM & No SSH**: Bastion hosts and port `22/TCP` are eliminated in favor of IAM-authenticated SSM Session Manager; EC2 instances use IMDSv2 and retrieve rotated DB credentials from Secrets Manager.

---

## Learning Outcomes Addressed

1. **Multi-AZ Network Segmentation & Isolation**: Demonstrated in [`docs/vpc-design.md`](docs/vpc-design.md) and [`architecture/architecture.mmd`](architecture/architecture.mmd) via public/private subnets, per-AZ NAT Gateways, route tables, SGs, and NACLs.
2. **Elastic Compute & Load Balancing**: Demonstrated in [`docs/compute-autoscaling.md`](docs/compute-autoscaling.md) and [`docs/load-balancing-waf.md`](docs/load-balancing-waf.md) through Launch Templates, ASG Target Tracking + Step Scaling, and ALB Layer 7 health checks.
3. **Edge Caching & Application-Layer Security**: Demonstrated in [`docs/caching-cdn.md`](docs/caching-cdn.md) and [`docs/load-balancing-waf.md`](docs/load-balancing-waf.md) via CloudFront cache behaviors, origin verification, and AWS WAF OWASP Top 10 rules.
4. **Managed Database High Availability**: Demonstrated in [`docs/database.md`](docs/database.md) with RDS Multi-AZ synchronous replication, automated failover, and Secrets Manager integration.
5. **Zero-Trust / Bastion-Free Operations**: Demonstrated in [`docs/access-management.md`](docs/access-management.md) using AWS Systems Manager Session Manager with IAM policies and session audit logging.
6. **Full-Stack Observability & Alerting**: Demonstrated in [`docs/monitoring.md`](docs/monitoring.md) and [`docs/dns-routing.md`](docs/dns-routing.md) using CloudWatch metrics/logs/alarms, Route 53 health checks, and SNS notifications.

_(See also [`docs/cost-considerations.md`](docs/cost-considerations.md) for production cost drivers and optimization strategies.)_

## License

This project is licensed under the MIT License — see [`LICENSE`](LICENSE) for details.
