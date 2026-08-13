# terraform-aws-vpc

A reusable enterprise AWS VPC module provisioning multi-AZ public and private subnets, Internet Gateway, optional NAT Gateway, and route tables.

## Architecture

- **Multi-AZ Subnet Distribution**: Subnets are cleanly assigned across available zones using `for_each`.
- **Public & Private Routing**: Public subnets route directly to the IGW; private subnets route egress traffic through NAT Gateway.
- **Conditional NAT Gateway**: Toggle `enable_nat_gateway` to false for dev/sandbox environments to reduce AWS costs.

## Usage Example

```hcl
module "vpc" {
  source = "git::https://github.com/Syed-Abdullah/terraform-aws-vpc.git?ref=v1.0.0"

  name                 = "main-vpc"
  cidr_block           = "10.0.0.0/16"
  public_subnet_cidrs  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnet_cidrs = ["10.0.10.0/24", "10.0.20.0/24"]
  azs                  = ["us-east-1a", "us-east-1b"]
  enable_nat_gateway   = true

  tags = {
    Environment = "dev"
  }
}
```

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| `name` | Name prefix for VPC resources | `string` | n/a | yes |
| `public_subnet_cidrs` | Public subnet CIDRs | `list(string)` | n/a | yes |
| `private_subnet_cidrs` | Private subnet CIDRs | `list(string)` | n/a | yes |
| `azs` | Availability Zones | `list(string)` | n/a | yes |
| `cidr_block` | VPC CIDR block | `string` | `"10.0.0.0/16"` | no |
| `enable_nat_gateway` | Enable NAT Gateway | `bool` | `true` | no |
| `tags` | Additional tags | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| `vpc_id` | ID of the created VPC |
| `public_subnet_ids` | List of public subnet IDs |
| `private_subnet_ids` | List of private subnet IDs |
