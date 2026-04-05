# Project Context

## Project name
AWS Networking Lab with Terraform

## Goal
Build a simple AWS environment in one region and one VPC to learn core networking concepts:
- VPC and subnet design
- route tables
- security groups
- private communication between EC2 instances
- administrative access through AWS Systems Manager Session Manager
- basic traffic troubleshooting

## Scope v1
- 1 AWS region
- 1 VPC
- 2 private subnets in 2 AZs
- 2 optional public subnets
- 1 Linux EC2 in a private subnet
- 1 Windows EC2 in a private subnet
- no public IPs on EC2
- access through SSM
- private IP communication between instances
- Terraform only

## Non-goals
- multi-region
- VPC peering
- Transit Gateway
- hybrid networking
- Kubernetes
- production HA architecture

## Key learning questions
1. What is the difference between VPC, subnet, and route table?
2. How does traffic move inside a VPC?
3. Why can two EC2 instances fail to communicate even when they are in the same VPC?
4. How do security groups differ from NACLs?
5. How can I manage EC2 without opening SSH or RDP to the internet?
6. When is NAT needed and when is it not needed?
7. How do I debug blocked traffic?

## Architecture assumptions
- private communication uses private IPs
- security is least privilege
- administrative access is done with SSM
- public exposure is avoided unless explicitly needed
- networking understanding is more important than speed of delivery

## Definition of done for v1
- Terraform creates VPC, subnets, route tables, security groups, IAM role, and EC2 instances
- Linux and Windows instances are reachable through SSM
- instances communicate over selected private ports
- no inbound 0.0.0.0/0 for SSH or RDP
- basic VPC Flow Logs are enabled for troubleshooting
