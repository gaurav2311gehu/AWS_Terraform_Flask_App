# AWS Terraform Flask App

This repository contains Terraform code to deploy a Flask application on AWS using EC2, VPC, Subnet, Security Group, and Route Table. The Flask app runs inside a Python virtual environment (`venv`) to ensure proper dependency management.

## Features

- AWS VPC, Subnet, and Internet Gateway setup
- Security Group with HTTP (5000) and SSH (22) open
- EC2 instance deployment with Ubuntu
- Flask app installed and run inside a Python virtual environment
- Automatic provisioning using Terraform `remote-exec`

## Requirements

- Terraform >= 1.5.0
- AWS CLI configured
- SSH key (PEM) for EC2 access
- Python 3 installed on local machine (for local testing)

## Usage

1. Clone the repository:

git clone https://github.com/<your-username>/aws-terraform-flask-app.git
cd aws-terraform-flask-app

2. Modify variables if needed (main.tf)

3. Initialize Terraform:
terraform init
terraform apply

Access the Flask app via browser:
http://<EC2_PUBLIC_IP>:5000/

Cleanup

To destroy all resources:
terraform destroy