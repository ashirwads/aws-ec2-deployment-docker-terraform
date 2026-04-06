# Project Notes: Terraform EC2 Provisioning

## 📌 Overview
This phase focuses on provisioning AWS infrastructure using Terraform.  
The goal was to automate the creation of an EC2 instance and security group, and understand the Terraform workflow including initialization, planning, applying, and destroying infrastructure.

---

## 🧱 Steps Performed

1. Install Terraform
- Installed Terraform on local system.
- Verified installation:
  ```bash
  terraform version

Key Learning:
	-   Terraform is an Infrastructure as Code (IaC) tool used to provision and manage cloud resources.


2. Create Terraform Configuration (main.tf)
	-	Defined:
	-	AWS provider
	-	Security group (SSH + HTTP)
	-	EC2 instance

Key Learning:
	-	Terraform uses declarative configuration to define infrastructure.


3. Initialize Terraform 
   terraform init

Key Learning:
	-	Downloads required providers (AWS)
	-	Prepares working directory for execution

4. Terraform Plan (Initial Error)
   terraform plan

	-	Encountered error due to missing AWS credentials.

Key Learning:
	-	Terraform requires authentication to interact with AWS.


5. Configure AWS Credentials
	-	Created an Access Key in AWS IAM.
	-	Configured credentials using:

        aws configure


Key Learning:
	-	AWS CLI stores credentials locally.
	-	Terraform uses these credentials to authenticate with AWS.


6. Terraform Plan (Successful)
   terraform plan

	-	Successfully generated execution plan.

Key Learning:
	-	Plan shows resources that will be created before actual deployment.


7. AMI Error and Fix
	-	Encountered error due to invalid AMI ID.
	-	Navigated to AWS EC2 Console.
	-	Selected correct Ubuntu AMI.
	-	Updated AMI ID in main.tf.

Key Learning:
	-	AMI IDs are region-specific.
	-	Correct AMI selection is required for EC2 creation.

8. Apply Terraform Configuration
   terraform apply

-	Confirmed with:
    yes

Key Learning:
	-	Terraform creates resources defined in configuration.
	-	Executes infrastructure provisioning.


9. Verify EC2 Instance
	-	Checked AWS EC2 Console.
	-	Confirmed instance is running.

Key Learning:
	-	Always verify resources after deployment.


10. Destroy Infrastructure
    terraform destroy

-	Confirmed with:
    yes

Key Learning:
	-	Removes all created resources.
	-	Prevents unnecessary cloud costs.

⸻

11. Verify Resource Cleanup
	-	Confirmed EC2 instance is terminated in AWS Console.

Key Learning:
	-	Ensures proper cleanup and cost control.

⸻

🌐 Final Outcome
	-	Successfully provisioned AWS EC2 infrastructure using Terraform.
	-	Implemented full lifecycle:
	-	Initialize → Plan → Apply → Verify → Destroy

⸻

⚙️ Tech Stack
	-	Terraform
	-	AWS EC2
	-	AWS IAM
	-	AWS CLI
	-	Linux / Terminal

⸻

🧠 Key Concepts Learned
	-	Infrastructure as Code (Terraform)
	-	AWS authentication using access keys
	-	Security group configuration
	-	EC2 provisioning
	-	Debugging (credentials + AMI issues)
	-	Infrastructure lifecycle management


    
