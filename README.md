# Terraform Docker Nginx Project

## Overview

This project demonstrates how to use Terraform to
provision and manage Docker infrastructure.

Terraform uses the Docker provider to manage an Nginx
Docker image and create a running Nginx container.

## Technologies Used

- Terraform
- Docker
- Docker Provider
- Nginx
- Ubuntu Linux (WSL)

## Architecture

Terraform
   |
Docker Provider
   |
Docker Engine
   |
Nginx Docker Image
   |
Nginx Container

## Configuration

- Container Name: terraform-nginx
- Docker Image: nginx:latest
- Container Port: 80
- Host Port: 8081

## Terraform Commands

Initialize:
terraform init

Validate:
terraform validate

Preview changes:
terraform plan

Create infrastructure:
# Terraform Docker Nginx Project

## Overview

This project demonstrates how to use Terraform to
provision and manage Docker infrastructure.

Terraform uses the Docker provider to manage an Nginx
Docker image and create a running Nginx container.

## Technologies Used

- Terraform
- Docker
- Docker Provider
- Nginx
- Ubuntu Linux (WSL)

## Architecture

Terraform
   |
Docker Provider
   |
Docker Engine
   |
Nginx Docker Image
   |
Nginx Container

## Configuration

- Container Name: terraform-nginx
- Docker Image: nginx:latest
- Container Port: 80
- Host Port: 8081

## Terraform Commands

Initialize:
terraform init

Validate:
terraform validate

Preview changes:
terraform plan

Create infrastructure:
terraform apply

View managed resources:
terraform state list

Destroy infrastructure:
terraform destroy

## Access Application

http://localhost:8081

## Learning Outcomes

- Configure Terraform Docker provider
- Manage Docker images using Terraform
- Create Docker containers using Terraform
- Configure Docker port mapping
- Understand Terraform state management
- Perform infrastructure updates and replacement
- Provision and destroy infrastructure using Terraform
