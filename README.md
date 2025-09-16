# Templates for n8n workflows in AWS

## Introduction
These templates are designed to be used with n8n, an open-source workflow automation tool.
It uses ECS Fargate to run n8n in a serverless environment on AWS.
It allows further containers to be added to the same task definition to run alongside n8n.
There is a EFS file system to store n8n data, and an Application Load Balancer to route traffic to the n8n service.

## AWS
- Security Groups
- Ability to use a pre-existing VPC
- ECS Cluster
- EFS File System
- Locked down to a single IP address for security

The stack was designed to be able to delete ECS resources without deleting the EFS file system, so that data is not lost.
Steps to do this are included in the instructions below
1. Delete the ECS service
2. Delete the ECS task definition
3. Delete the ECS cluster

