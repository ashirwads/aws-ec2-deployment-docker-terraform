# AWS Docker & Terraform Deployment Project

## 📌 Overview
This project demonstrates end-to-end deployment of a static web application on AWS, starting from manual deployment using Docker to fully automated infrastructure and application deployment using Terraform.

The project is divided into three phases to showcase progression from manual processes to complete automation.


## 🧱 Project Phases

### 🔹 Phase 1: Manual Deployment using Docker on EC2
- Built a static website using HTML and CSS
- Created a Docker image using Nginx
- Ran container locally and verified application
- Launched EC2 instance on AWS
- Connected via SSH
- Transferred files using SCP
- Installed Docker on EC2
- Deployed container manually
- Verified website via public IP


### 🔹 Phase 2: Infrastructure Provisioning using Terraform
- Installed Terraform and AWS CLI
- Created Terraform configuration (`main.tf`)
- Defined:
  - AWS provider
  - Security group (SSH + HTTP)
  - EC2 instance
- Configured AWS credentials using access keys
- Executed:
  - `terraform init`
  - `terraform plan`
  - `terraform apply`
- Resolved errors:
  - Missing credentials
  - Invalid AMI ID
- Verified EC2 instance creation in AWS console
- Cleaned up resources using `terraform destroy`


### 🔹 Phase 3: Automated Deployment using Terraform (user_data)
- Extended Terraform configuration using `user_data`
- Automated:
  - Nginx installation
  - Service startup
  - Website deployment
- Eliminated need for:
  - SSH access
  - Manual Docker setup
- Verified application directly via EC2 public IP
- Performed cleanup using `terraform destroy`


## ⚙️ Tech Stack
- AWS EC2
- Terraform
- Docker
- Nginx
- Linux (Ubuntu)
- HTML, CSS
- SSH / SCP


## 🧠 Key Learnings
- Containerization using Docker
- Cloud infrastructure provisioning (EC2)
- Infrastructure as Code (Terraform)
- Automation using `user_data`
- Secure access using SSH and SCP
- Debugging real-world issues (credentials, AMI)
- Full lifecycle management (create → verify → destroy)

---

## 🚀 Final Outcome
- Successfully deployed a web application on AWS using both manual and automated approaches
- Transitioned from manual deployment to fully automated infrastructure and application provisioning
- Demonstrated real-world cloud and DevOps workflow


## 📂 Project Structure
      phase-1-manual-docker-ec2/
      phase-2-terraform-ec2/
      phase-3-terraform-nginx-auto-deploy/


## 🔥 Highlights
- End-to-end deployment workflow
- Real-world debugging experience
- Clean project structure with screenshots and notes
- Demonstrates progression from manual to automated systems