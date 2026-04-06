# Project Notes: Terraform EC2 with Automated Nginx Deployment

## 📌 Overview
This phase focuses on automating both infrastructure provisioning and application deployment using Terraform.  
The goal was to eliminate manual steps and configure the EC2 instance automatically during creation.


## 🧱 Steps Performed

1. Extend Terraform Configuration
- Updated `main.tf` to include a `user_data` script.
- Reused:
  - AWS provider
  - Security group
  - EC2 configuration

Key Learning:
    - Terraform can automate server configuration using `user_data`.


2. Add user_data Script

   ```bash
   #!/bin/bash
   sudo apt update -y
   sudo apt install nginx -y
   sudo systemctl start nginx
   sudo systemctl enable nginx

   echo "<h1>Deployed using Terraform</h1>" > /var/www/html/index.html


Key Learning:
	•	user_data runs automatically when EC2 starts.
	•	Used to install and configure software without SSH.
	•	Eliminates manual setup steps.

3. Initialize Terraform
   terraform init

Key Learning:
	•	Prepares Terraform environment and downloads required providers.

4. Plan Infrastructure
   terraform plan

Key Learning:
	•	Shows what resources will be created.
	•	Validates configuration before deployment.

5. Apply Configuration
   terraform apply
   
Confirm: 
    yes

Key Learning:
	•	Terraform provisions EC2 and executes user_data script.
	•	Server is configured automatically during creation.


6. Verify Deployment
	•	Accessed EC2 public IP in browser.
	•	Verified message:
	•	“Deployed using Terraform”

Key Learning:
	•	Confirms Nginx installation and application deployment.
	•	No manual SSH or Docker required.


7. Destroy Infrastructure
   terraform destroy

Confirm: 
    yes

Key Learning:
	•	Removes all resources created by Terraform.
	•	Prevents unnecessary cloud costs.


8. Verify Resource Cleanup
	•	Confirmed EC2 instance is terminated in AWS Console.

Key Learning:
	•	Ensures complete cleanup and cost control.



🌐 Final Outcome
	•	Fully automated deployment of a web server on AWS using Terraform.
	•	EC2 instance, Nginx installation, and application deployment handled without manual intervention.


⚙️ Tech Stack
	•	Terraform
	•	AWS EC2
	•	AWS CLI
	•	Linux (Ubuntu)
	•	Nginx

🧠 Key Concepts Learned
	•	Infrastructure as Code (Terraform)
	•	Automation using user_data
	•	Server initialization scripts
	•	Eliminating manual deployment steps
	•	Full infrastructure lifecycle (create → destroy)

