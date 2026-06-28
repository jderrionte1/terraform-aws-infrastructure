# Terraform AWS Infrastructure Automation

## Project Overview

This project demonstrates how to automate AWS infrastructure deployment using Terraform and Infrastructure as Code.

In my previous AWS project, I manually created cloud infrastructure using the AWS Console. In this project, I used Terraform to provision similar infrastructure through code, making the deployment repeatable, consistent, and easier to manage.

## Services and Tools Used

- AWS
- Terraform
- AWS CLI
- EC2
- VPC
- Subnets
- Internet Gateway
- Route Tables
- Security Groups
- GitHub

## Architecture

Terraform was used to create:

- Custom VPC
- Public Subnet
- Internet Gateway
- Public Route Table
- Route Table Association
- Security Group
- EC2 Instance
- Terraform Outputs

## Project Structure

![Project Structure](screenshots/01-project-structure.png)

## Provider Configuration

![Provider Configuration](screenshots/02-provider-config.png)

The AWS provider tells Terraform which cloud platform and region to use.

## Terraform Resources

![Main Terraform Resources](screenshots/03-main-tf-resources.png)

The `main.tf` file defines the AWS resources created in this project, including the VPC, subnet, route table, security group, and EC2 instance.

## Terraform Init

![Terraform Init](screenshots/04-terraform-init.png)

`terraform init` initializes the working directory and downloads the required AWS provider.

## Terraform Plan

![Terraform Plan](screenshots/05-terraform-plan.png)

`terraform plan` previews the infrastructure changes before deployment.

## Terraform Apply

![Terraform Apply](screenshots/06-terraform-apply.png)

`terraform apply` provisions the AWS infrastructure defined in code.

## AWS Resources Created

![AWS Resources Created](screenshots/07-aws-resources-created.png)

After applying the Terraform configuration, the AWS resources were created successfully.

## EC2 Instance Running

![EC2 Running](screenshots/08-ec2-running.png)

The EC2 instance was launched inside the Terraform-created public subnet.

## Terraform Destroy

![Terraform Destroy](screenshots/09-terraform-destroy.png)

`terraform destroy` was used to clean up the environment and avoid unnecessary AWS costs.

## Key Lessons Learned

- How Terraform automates AWS infrastructure deployment
- How Infrastructure as Code improves repeatability and consistency
- How Terraform state tracks deployed resources
- How to use `terraform init`, `plan`, `apply`, and `destroy`
- How to validate AWS resources after deployment
- Why cleanup is important for cost control

## Skills Demonstrated

- Infrastructure as Code
- AWS Networking
- Terraform Automation
- EC2 Deployment
- VPC Configuration
- Security Groups
- Cloud Resource Management
- Cost-Conscious Cloud Operations

## Video Walkthrough

Watch the full project walkthrough here:
[Loom Demo Video](https://www.loom.com/share/9915b1ad91c2420ea2596aa4ec731dd9)
