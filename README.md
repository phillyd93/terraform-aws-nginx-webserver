# Terraform AWS Infrastructure Project

This project provisions a basic AWS infrastructure environment using Terraform.

## Architecture

- Custom VPC
- Public subnet
- Internet Gateway
- Public route table
- Route table association
- Security group allowing SSH and HTTP
- EC2 instance deployed into the public subnet
- Nginx web server installed on EC2
- SSH access configured using AWS key pairs

## Tools Used

- Terraform
- AWS
- AWS CLI
- Nginx
- SSH

## Terraform Workflow

```bash
terraform init
terraform plan
terraform apply
terraform destroy
```

## Screenshots

### Nginx Web Server

![Nginx Homepage](screenshots/nginx-homepage.png)