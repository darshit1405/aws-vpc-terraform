# AWS VPC Infrastructure with Terraform

## Project Overview

This project uses Terraform to provision a complete Virtual Private Cloud (VPC) infrastructure on AWS. It creates a secure network environment with public and private subnets spread across multiple availability zones, complete with appropriate routing and network address translation.

## Architecture

The infrastructure includes the following components:

- **VPC**: A custom VPC with a CIDR block of 10.0.0.0/16
- **Subnets**: 
  - Public subnets in multiple availability zones
  - Private subnets in multiple availability zones
- **Gateways**:
  - Internet Gateway for public internet access
  - NAT Gateway for private subnet outbound connectivity
- **Routing**:
  - Public subnet route table with internet access
  - Private subnet route table with NAT gateway access
- **Network Security**:
  - Proper route table associations

## Prerequisites

- [Terraform](https://www.terraform.io/downloads.html) installed (version 0.12+)
- AWS CLI configured with appropriate credentials
- Basic understanding of AWS networking concepts

## Usage

### 1. Clone the Repository

```bash
git clone https://github.com/nevil-ramani/aws-vpc-terraform.git
cd aws-vpc-terraform
```

### 2. Configure Provider (Optional)

The default provider is configured for `us-east-1`. If you need to use a different region, modify the provider block in `main.tf`:

```hcl
provider "aws" {
  region = "your-preferred-region"
}
```

### 3. Configure Availability Zones (Optional)

By default, the VPC is configured to use `ap-south-1a` and `ap-south-1b`. You can modify this by changing the `vpc_availability_zones` variable:

```hcl
variable "vpc_availability_zones" {
  type        = list(string)
  description = "Availability Zones"
  default     = ["your-az-1", "your-az-2"]
}
```

### 4. Initialize Terraform

```bash
terraform init
```

### 5. Plan Deployment

```bash
terraform plan
```

### 6. Apply Configuration

```bash
terraform apply
```

### 7. Clean Up Resources

When you're done with the infrastructure:

```bash
terraform destroy
```

## Network Details

- **VPC CIDR**: 10.0.0.0/16
- **Public Subnets**: 
  - 10.0.1.0/24 (first availability zone)
  - 10.0.2.0/24 (second availability zone)
- **Private Subnets**:
  - 10.0.3.0/24 (first availability zone)
  - 10.0.4.0/24 (second availability zone)

## User Data Script

The project includes a user data script that configures a basic Apache web server. This script:
- Updates system packages
- Installs and enables Apache HTTP server
- Creates a simple web page that displays the private IP address of the instance

## Components in Detail

### VPC
Creates a VPC with DNS support and hostnames enabled.

### Subnets
Creates both public and private subnets across multiple availability zones for high availability.

### Internet Gateway
Enables communication between resources in the VPC and the internet.

### NAT Gateway
Allows instances in private subnets to initiate outbound traffic to the internet while preventing inbound traffic from the internet.

### Route Tables
Configures separate route tables for public and private subnets with appropriate routes.

## Security Considerations

This infrastructure follows AWS best practices by:
- Placing resources that need internet access in public subnets
- Placing resources that should not be directly accessible from the internet in private subnets
- Using a NAT Gateway for secure outbound connectivity from private subnets

