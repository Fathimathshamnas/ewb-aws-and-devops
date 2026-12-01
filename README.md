# AWS VPC Peering – Cross-VPC Connectivity Lab

## Project Overview
This project demonstrates the implementation of AWS VPC Peering to establish private network connectivity between two Virtual Private Clouds (VPCs). The lab includes route configuration, security group rules, Bastion Host access, connectivity validation, troubleshooting, and controlled failure and recovery testing.

## Architecture
- **VPC-A:** Hosting the Bastion Host and App-A instance.
- **VPC-B:** Hosting App-B in a private network.
- **VPC Peering:** Enables private communication between VPC-A and VPC-B.
- **Bastion Host:** Used as a secure SSH access point to reach private EC2 instances.

## AWS Services & Technologies
- Amazon VPC
- VPC Peering
- Amazon EC2
- Route Tables
- Security Groups
- Linux
- SSH & ProxyJump
- ICMP (Ping)

## Implementation

### 1. VPC Configuration
- Created two separate VPCs with different CIDR ranges.
- Configured subnets and launched EC2 instances.
- Deployed a Bastion Host for secure access.

### 2. VPC Peering
- Created a VPC Peering connection between VPC-A and VPC-B.
- Accepted and activated the peering connection.
- Configured routes in both VPC route tables to enable communication between the VPC networks.

### 3. Security Configuration
- Configured security groups to control SSH and ICMP traffic.
- Restricted SSH access to App-B through the Bastion Host's private IP.
- Applied security rules for controlled cross-VPC communication.

### 4. Bastion Host Access
- Used SSH to connect to the Bastion Host.
- Configured ProxyJump to access private EC2 instances.
- Tested access to App-A and App-B through the Bastion Host.

### 5. Connectivity Testing
- Tested private connectivity between instances using ICMP (Ping).
- Verified routing and security group configurations.
- Observed connectivity behavior during testing.

### 6. Failure Simulation & Recovery
- Simulated a controlled connectivity failure by modifying network configurations.
- Investigated the connectivity issue.
- Restored the required configurations and verified successful communication.

## Key Concepts Learned
- VPC Peering and private communication.
- CIDR ranges and subnet networking.
- Route tables and return routing.
- Security group rules and traffic filtering.
- Bastion Host and SSH ProxyJump.
- Network troubleshooting using Linux commands.
- Connectivity failure analysis and recovery.

