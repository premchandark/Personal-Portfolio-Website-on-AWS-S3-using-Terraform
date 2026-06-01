# Personal Portfolio Website on AWS S3 using Terraform

## Overview

This project demonstrates the deployment of a static personal portfolio website using **Terraform** and **Amazon S3**. The website showcases my professional profile, skills, education, work experience, certifications, and projects through a responsive web interface built with HTML and CSS.

The infrastructure is provisioned automatically using Infrastructure as Code (IaC) principles with Terraform, eliminating the need for manual resource creation in AWS.

---

## Features

* Static portfolio website hosted on Amazon S3
* Infrastructure provisioning using Terraform
* Responsive web design
* CSS-based animations and hover effects
* Professional portfolio layout
* Automated cloud resource creation
* Infrastructure as Code (IaC) implementation

---

## Technologies Used

### Cloud

* Amazon Web Services (AWS)
* Amazon S3

### Infrastructure as Code

* Terraform

### Frontend

* HTML5
* CSS3

### Tools

* AWS CLI
* Git
* GitHub

---

## Project Architecture

```text
User
  |
  v
Portfolio Website
  |
  v
Amazon S3 Bucket
  |
  v
Provisioned using Terraform
```

---

## Project Structure

```text
portfolio-website/
│
├── main.tf
├── provider.tf
├── variables.tf
├── terraform.tfstate
├── index.html
├── error.html
├── README.md
```

---

## Terraform Resources Used

### AWS Provider

Configured AWS provider to authenticate and interact with AWS resources.

### S3 Bucket

Created an Amazon S3 bucket to host the static portfolio website.

```hcl
resource "aws_s3_bucket" "mybucket" {
  bucket = var.bucketname
}
```

---

## Deployment Steps

### 1. Clone Repository

```bash
git clone <repository-url>
cd portfolio-website
```

### 2. Initialize Terraform

```bash
terraform init
```

### 3. Review Infrastructure Plan

```bash
terraform plan
```

### 4. Deploy Infrastructure

```bash
terraform apply
```

### 5. Upload Website Files

Upload:

* index.html
* error.html

to the created S3 bucket.

### 6. Enable Static Website Hosting

Configure:

```text
Index Document : index.html
Error Document : error.html
```

### 7. Access Website

Use the generated S3 Website Endpoint URL to access the portfolio.

---

## Skills Demonstrated

* Infrastructure as Code (Terraform)
* AWS S3 Static Website Hosting
* Cloud Resource Provisioning
* HTML & CSS Development
* Responsive Web Design
* AWS CLI Configuration
* Version Control with Git

---

## Learning Outcomes

Through this project, I gained hands-on experience in:

* Deploying cloud infrastructure using Terraform
* Managing AWS resources programmatically
* Hosting static websites on Amazon S3
* Building responsive web interfaces
* Understanding Infrastructure as Code best practices
* Cloud deployment workflows

---

## Future Enhancements

* Custom Domain Integration
* AWS CloudFront CDN
* HTTPS with AWS Certificate Manager
* CI/CD Pipeline using GitHub Actions
* Visitor Analytics
* Contact Form Integration
* Terraform Modules for reusable infrastructure
