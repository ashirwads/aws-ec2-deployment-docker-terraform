# Project Notes: Docker + EC2 + Nginx Deployment

## 📌 Overview
This project demonstrates deploying a static website using Docker on an AWS EC2 instance.  
The goal was to understand the end-to-end workflow of containerization, server provisioning, and deployment.

---

## 🧱 Project Phases

### Phase 1: Docker (Local Setup)

1. Docker Installation (Local Machine)
- Installed Docker Desktop on local system.
- Verified installation:
  ```bash
  docker --version

Key Learning:
	-	Docker Desktop provides container runtime and CLI tools.
	-	Required before building and running containers locally.


2. Create Static Website
	-	Built a simple static website using:
	-	index.html
	-	style.css
	-	HTML used for structure and content.
	-	CSS used for styling and layout.

Key Learning:
	-	Static websites consist of HTML (structure) + CSS (design).
	-	These files are served directly by a web server (Nginx).



3. Build Docker Image
	-	Used Nginx as the base image.
	-	Dockerfile copies website files into:

        /usr/share/nginx/html

	-	Built image:
	    docker build -t my-website .


Key Learning:
	-	Docker images package application + dependencies.
	-	Nginx serves static files from /usr/share/nginx/html.


4. Run Container Locally
   docker run -d -p 8080:80 my-website
   docker ps 


Key Learning:
	-	Containers run isolated environments.
	-	Port mapping (8080:80) exposes container to local machine.


#### Phase 2: AWS EC2 Setup (Manual Deployment)

5. Launch EC2 Instance
	-	Created Ubuntu EC2 instance.
	-	Configured security group:
	-	SSH (22)
	-	HTTP (80)

Key Learning:
	-	EC2 is a virtual server in the cloud.
	-	Security groups act as firewalls.


6. Connect to EC2 (SSH)
   ssh -i my-key.pem ubuntu@<public-ip>

Key Learning:
	-	SSH provides secure remote access to servers.


7. Transfer Files to EC2
   scp -i my-key.pem -r . ubuntu@<public-ip>:/home/ubuntu/

Key Learning:
	-	SCP securely transfers files from local machine to server.

8. Install Docker on EC2
   sudo apt update -y
   sudo apt install docker.io -y
   sudo systemctl start docker
   sudo systemctl enable docker

Verify:
   docker --version

Key Learning:
	-	Docker must be installed on EC2 to run containers.

9. Run Container on EC2
   sudo docker build -t my-website .
   sudo docker run -d -p 80:80 my-website
   sudo docker ps

Key Learning:
	-	Port 80 exposes application publicly.
	-	Containerized app becomes accessible via EC2 public IP.

⸻

10. Nginx Verification
	-	Accessed EC2 public IP in browser.
	-	Verified:
	-	Default Nginx page
	-	Custom deployed website

Key Learning:
	-	Nginx serves static content from:
	    /usr/share/nginx/html

	-	Docker image replaces default Nginx content with custom website.

⸻

🌐 Final Outcome
	-	Successfully deployed a containerized static website on AWS EC2.
	-	Application accessible via public IP in browser.

⸻

⚙️ Tech Stack
	-	AWS EC2
	-	Docker
	-	Nginx
	-	Linux (Ubuntu)
	-	HTML, CSS
	-	SSH / SCP

⸻

🧠 Key Concepts Learned
	-	Containerization (Docker)
	-	Cloud compute (EC2)
	-	Remote server access (SSH)
	-	File transfer (SCP)
	-	Web server fundamentals (Nginx)
	-	Static website hosting (HTML + CSS)
	-	Port mapping and networking
