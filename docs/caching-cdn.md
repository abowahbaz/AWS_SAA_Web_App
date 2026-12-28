# Caching & Content Delivery Network (Amazon CloudFront)

## Overview

**Amazon CloudFront** sits in front of the Application Load Balancer as the global edge layer. By terminating user connections at edge locations closest to end users and caching static assets, CloudFront reduces latency, offloads origin compute capacity, and provides built-in DDoS resilience via **AWS Shield Standard**.

## Distribution Architecture

- **Origin**: The Application Load Balancer DNS name (`alb.example.internal` / `*.elb.amazonaws.com`), communicating over **HTTPS only** (`OriginProtocolPolicy = https-only`, TLS 1.2+).
- **Viewer Protocol Policy**: `redirect-to-https` ensures all HTTP requests from clients are upgraded to HTTPS at the edge before traversing AWS backbone networks.
- **TLS Certificate**: Custom domain (`app.example.com`) bound to an **ACM certificate** provisioned in `us-east-1` (required for CloudFront distributions).

## Cache Behaviors

CloudFront uses path-based cache behaviors to separate static assets from dynamic API responses:

1. **Static Assets Behavior (`/static/*`, `/assets/*`, `*.css`, `*.js`, `*.png`, `*.woff2`)**:
   - **Cache Policy**: `CachingOptimized` (respects `Cache-Control` headers, default TTL 24 hours, max TTL 365 days).
   - **Compression**: Automatic Gzip and Brotli compression enabled (`Compress = true`), shrinking text/bundle payloads by 60–80%.
   - **Result**: Static requests are served directly from edge caches with sub-20ms latency and never reach the ALB or EC2 Auto Scaling Group.
2. **Dynamic / Default Behavior (`*` / `/api/*`)**:
   - **Cache Policy**: `CachingDisabled` (TTL = 0).
   - **Origin Request Policy**: `AllViewerExceptHostHeader` (forwards query strings, cookies, and `Authorization` headers to the ALB while preserving clean origin routing).
   - **Allowed Methods**: `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`.

## Origin Shield & Failover Considerations

- **Connection Reuse**: CloudFront maintains persistent HTTP/2 connections to the ALB, reducing TLS handshake overhead on dynamic requests.
- **Custom Header Verification**: CloudFront injects a secret `X-Origin-Verify` header (rotated via Secrets Manager/Lambda) on every origin request. The ALB drops any request missing this header with a `403 Forbidden` response, guaranteeing all public traffic passes through CloudFront and AWS WAF.
- **Static Asset Offload**: In a typical web application, 70–85% of HTTP requests are static assets. Offloading these at the edge directly reduces required EC2 instance count, NAT/ALB data processing, and Auto Scaling churn during traffic spikes.
