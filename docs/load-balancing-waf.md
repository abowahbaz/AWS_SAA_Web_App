# Load Balancing & Edge Security (ALB + WAF)

## Overview

Inbound dynamic traffic enters the VPC through an **Application Load Balancer (ALB)** protected by **AWS WAF (Web Application Firewall)**. Operating at Layer 7 (HTTP/HTTPS), this pair terminates TLS, inspects requests for application-layer exploits, and distributes clean traffic across healthy EC2 targets in two Availability Zones.

## Application Load Balancer Configuration

- **Placement & Scheme**: Internet-facing ALB deployed across **Public Subnet 1** (`us-east-1a`) and **Public Subnet 2** (`us-east-1b`), with one managed ENI node per AZ. Cross-zone load balancing is enabled by default so traffic distributes evenly across all healthy EC2 targets regardless of AZ.
- **Listeners**:
  - **Port 80 (HTTP)**: Configured with a single default action returning a `301 Moved Permanently` redirect to `https://#{host}:443/#{path}?#{query}`.
  - **Port 443 (HTTPS)**: Terminates TLS using an **AWS Certificate Manager (ACM)** certificate and the `ELBSecurityPolicy-TLS13-1-2-2021-06` policy (enforcing TLS 1.2+ with modern cipher suites).
- **Layer 7 Listener Rules**:
  - Host-header and path-based routing rules forward `/api/*` and application routes to the primary **EC2 Target Group** (`HTTP:8080`), while optionally routing `/health` or `/admin/*` with stricter conditions or custom fixed responses.
- **Target Group Health Checks**:
  - Protocol/Port: `HTTP` on port `8080`
  - Path: `/health` (returns `200 OK` only when the app and DB connection pool are healthy)
  - Interval: `15s` | Timeout: `5s` | Healthy threshold: `2` | Unhealthy threshold: `3`
  - Deregistration delay: `30s` (allows in-flight requests to complete during ASG scale-in)

## AWS WAF Integration

AWS WAF is associated with CloudFront (at the edge) and/or directly on the ALB (regional) using a **Web ACL** with a default-allow action and ordered inspection rules:

| Rule Group                              | OWASP Top 10 Mapping                                           | Protection                                                     |
| :-------------------------------------- | :------------------------------------------------------------- | :------------------------------------------------------------- |
| `AWSManagedRulesCommonRuleSet`          | A01 Broken Access Control, A03 Injection, A05 Misconfiguration | Cross-site scripting (XSS), path traversal, oversized payloads |
| `AWSManagedRulesSQLiRuleSet`            | A03 Injection                                                  | SQL injection patterns in URI, query string, headers, and body |
| `AWSManagedRulesKnownBadInputsRuleSet`  | A06 Vulnerable Components                                      | Known exploit payloads (e.g., Log4j, localhost SSRF probes)    |
| `AWSManagedRulesAmazonIpReputationList` | Automated Bots & Threat Intel                                  | Blocks known malicious IPs and botnets                         |
| Custom Rate-Based Rule                  | A04 Insecure Design / DoS                                      | Blocks IPs exceeding 2,000 requests per 5-minute window        |

## Security & Origin Protection

To prevent attackers from bypassing CloudFront and WAF to hit the ALB directly, the ALB Security Group (`ALB SG`) restricts inbound port `443` to the **AWS-managed CloudFront origin-facing prefix list** (`com.amazonaws.global.cloudfront.origin-facing`), and the ALB validates a custom secret header (`X-Origin-Verify`) injected by CloudFront.
