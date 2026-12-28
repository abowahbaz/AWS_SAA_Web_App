# VPC & Network Design

## Overview

The network foundation is a dedicated Amazon Virtual Private Cloud (VPC) with CIDR block `10.0.0.0/16` (65,536 IPv4 addresses) spanning **two Availability Zones (AZs)**—for example, `us-east-1a` and `us-east-1b`. Multi-AZ segmentation ensures that an isolated power, cooling, or networking failure in one data center does not take down the application.

## Subnet Architecture

The VPC is partitioned into four subnets—two public and two private—using `/24` blocks (251 usable host IPs each after AWS reserves five addresses per subnet):

| Subnet           | CIDR           | Availability Zone | Tier           | Purpose                        |
| :--------------- | :------------- | :---------------- | :------------- | :----------------------------- |
| Public Subnet 1  | `10.0.1.0/24`  | `us-east-1a`      | Edge / Ingress | ALB node, NAT Gateway 1        |
| Public Subnet 2  | `10.0.2.0/24`  | `us-east-1b`      | Edge / Ingress | ALB node, NAT Gateway 2        |
| Private Subnet 1 | `10.0.11.0/24` | `us-east-1a`      | Compute & Data | EC2 ASG instances, RDS Primary |
| Private Subnet 2 | `10.0.12.0/24` | `us-east-1b`      | Compute & Data | EC2 ASG instances, RDS Standby |

Separating public and private tiers enforces defense-in-depth: application servers and databases never receive public IPv4 addresses and are unreachable directly from the internet.

## Route Tables & Internet Connectivity

- **Public Route Table** (associated with Public Subnet 1 & 2): Routes `10.0.0.0/16` locally and `0.0.0.0/0` to the **Internet Gateway (IGW)**, allowing the Application Load Balancer (ALB) to accept inbound internet traffic and NAT Gateways to egress.
- **Private Route Table 1** (associated with Private Subnet 1): Routes `10.0.0.0/16` locally and `0.0.0.0/0` to **NAT Gateway 1** in `us-east-1a`.
- **Private Route Table 2** (associated with Private Subnet 2): Routes `10.0.0.0/16` locally and `0.0.0.0/0` to **NAT Gateway 2** in `us-east-1b`.

### NAT Gateway Redundancy Tradeoff

Deploying one NAT Gateway per AZ eliminates cross-AZ single points of failure and avoids cross-AZ data transfer charges for outbound traffic. A single shared NAT Gateway would save roughly \$32/month in fixed hourly fees, which can be a reasonable cost optimization in non-production environments, but if that single AZ fails, private instances in the surviving AZ lose outbound connectivity (OS updates, SSM endpoints, external APIs). For production high availability, one NAT Gateway per AZ is selected.

## Security Groups & Network ACLs

Traffic filtering operates at two complementary layers:

1. **Security Groups (Stateful, Instance/ENI-level)**:
   - **ALB SG**: Inbound `443/TCP` (HTTPS) from CloudFront managed prefix list (or `0.0.0.0/0` if direct); outbound to `EC2 SG` on the application port (`8080/TCP`).
   - **EC2 SG**: Inbound `8080/TCP` from `ALB SG` only (no SSH port `22` open); outbound `5432/TCP` to `RDS SG` and `443/TCP` for SSM and package updates.
   - **RDS SG**: Inbound `5432/TCP` from `EC2 SG` only.
2. **Network ACLs (Stateless, Subnet-level)**:
   - **Public NACL**: Allows inbound `443/TCP` and ephemeral return ports (`1024–65535/TCP`), denies unsolicited inbound database or SSH traffic.
   - **Private NACL**: Restricts inbound traffic to the VPC CIDR (`10.0.0.0/16`) plus ephemeral return ports for NAT responses, blocking direct external access even if a Security Group is misconfigured.
