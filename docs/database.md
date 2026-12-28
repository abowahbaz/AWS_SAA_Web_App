# Database Design (Amazon RDS Multi-AZ)

## Overview

The persistence layer uses **Amazon RDS for PostgreSQL** (or MySQL) deployed in a **Multi-AZ** configuration across Private Subnet 1 (`us-east-1a`) and Private Subnet 2 (`us-east-1b`). This provides automated synchronous replication, high availability, and zero-touch failover without exposing the database to the public internet.

## Network & Security Isolation

- **DB Subnet Group**: Includes `10.0.11.0/24` (Private Subnet 1) and `10.0.12.0/24` (Private Subnet 2). `PubliclyAccessible` is explicitly set to `false`.
- **Security Group (`RDS SG`)**: Permits inbound `5432/TCP` (PostgreSQL) **exclusively from `EC2 SG`**—no CIDR blocks, no ALB access, and no administrative access from the public internet.
- **Encryption**:
  - **At Rest**: Storage, automated backups, snapshots, and logs are encrypted using **AWS KMS** (customer-managed key or `aws/rds`).
  - **In Transit**: `rds.force_ssl = 1` enforces TLS connections between EC2 application servers and RDS.
- **Credential Management**: Database credentials are stored in **AWS Secrets Manager** with automatic 30-day rotation enabled; EC2 instances retrieve them at runtime via their IAM instance profile rather than hardcoding secrets in Launch Template user data.

## Multi-AZ Synchronous Replication & Failover

In a Multi-AZ deployment, AWS provisions a **Primary** instance in `us-east-1a` and a **Standby** instance in `us-east-1b`:

- **Synchronous Replication**: Every write to the primary is synchronously replicated to the standby before the commit is acknowledged to the EC2 client, ensuring **RPO = 0** (zero committed data loss) on hardware or AZ failure.
- **Automated Failover**: RDS continuously monitors instance and AZ health. If the primary becomes unresponsive or an AZ outage occurs, RDS automatically promotes the standby and updates the single **RDS CNAME endpoint** (`mydb.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com`) to point to the new primary.
- **Recovery Time**: Failover typically completes in **60–120 seconds** (`RTO ≤ 2 minutes`) without manual intervention or application reconfiguration, provided the application respects DNS TTLs and retries transient connection errors.

## Backups & Read Scaling Notes

- **Automated Backups**: Daily automated snapshots with a 7-to-35-day retention window and transaction log uploads to S3 enable **Point-in-Time Recovery (PITR)** to any second within the retention period.
- **Read Scaling Path**: Note that a Multi-AZ standby cannot serve read queries. If read traffic becomes a bottleneck, an asynchronous **RDS Read Replica** can be added in either AZ (or cross-region) without modifying the Multi-AZ failover pair.
