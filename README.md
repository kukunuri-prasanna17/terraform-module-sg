🔐 Security Group Terraform Module

This Terraform module creates an AWS Security Group within a specified VPC.
It is designed to be reusable across environments and follows a consistent tagging strategy.

The module allows all outbound (egress) traffic by default and supports custom naming, descriptions, and tags.

📌 What This Module Does

Creates an AWS Security Group in a given VPC

Allows all outbound traffic to the internet

Applies standardized and custom tags for better resource management

Generates a meaningful Security Group name using environment-based suffixes

🔧 Inputs
sg_name (Required)

Name of the Security Group.

sg_description (Required)

Description for the Security Group to explain its purpose.

vpc_id (Required)

VPC ID where the Security Group will be created.

sg_tags (Optional)

Map of custom tags to apply to the Security Group.

🔁 Behavior

Egress Rule
Allows all outbound traffic (0.0.0.0/0) using all protocols.

🚀 Use Case

This module is ideal for:

Microservices-based applications (like Roboshop)

Multi-environment setups (dev, stage, prod)

Consistent and secure infrastructure provisioning using Terraform
