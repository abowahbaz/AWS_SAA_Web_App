# Access Management (AWS Systems Manager Session Manager)

## Overview

Traditional EC2 architectures rely on public **bastion hosts (jump boxes)** and inbound SSH (`22/TCP`) rules, which widen the attack surface, require managing static SSH key pairs, and leave gaps in command-level auditing. This architecture eliminates bastions and inbound SSH entirely by using **AWS Systems Manager (SSM) Session Manager** for all administrative access.

## How Session Manager Works

1. **Private Outbound Connection**: Each EC2 instance runs the pre-installed **SSM Agent** (included by default on Amazon Linux 2023) and opens an outbound HTTPS (`443/TCP`) connection to the AWS Systems Manager service endpoints via the AZ's **NAT Gateway** (or optional VPC Interface Endpoints for `ssm`, `ssmmessages`, and `ec2messages`).
2. **Zero Inbound Ports**: Because the SSM Agent initiates the connection outbound, the `EC2 SG` requires **zero inbound administrative ports**—neither SSH (`22/TCP`) nor RDP (`3389/TCP`).
3. **IAM-Controlled Access**: Administrators authenticate with their AWS IAM identity (or IAM Identity Center / SSO) and start an interactive shell via the AWS Console or AWS CLI (`aws ssm start-session --target i-0123456789abcdef0`).

## Least-Privilege IAM Configuration

- **EC2 Instance Profile**: Attached to the ASG Launch Template with the AWS-managed `AmazonSSMManagedInstanceCore` policy (plus scoped read permissions for Secrets Manager and CloudWatch). No wildcard `*` administrative permissions are granted to instances.
- **Operator IAM Policy**: Operations engineers are granted `ssm:StartSession` scoped by resource tags (e.g., `aws:ResourceTag/Environment = production`) and `ssm:TerminateSession` only for their own sessions (`${aws:userid}`).

## Auditing & Compliance Benefits

- **No Shared Keys**: Eliminates long-lived `.pem` private keys that are difficult to rotate when team members leave.
- **Full Session Logging**: Session Manager streams all terminal input/output and session metadata to **Amazon CloudWatch Logs** and/or an encrypted **Amazon S3** bucket, providing an immutable audit trail linked to the exact IAM user identity.
- **Port Forwarding**: Engineers can securely tunnel to internal ports (if needed for diagnostics) over SSM without exposing any ports on the VPC or ALB.
