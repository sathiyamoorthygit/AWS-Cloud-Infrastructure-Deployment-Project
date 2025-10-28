# 🌩️ AWS Cloud Infrastructure Deployment Project

## 📘 Overview
This project demonstrates the deployment of a **secure, scalable, and highly available 3-tier architecture** on **Amazon Web Services (AWS)**.  
It was built to showcase hands-on implementation of **cloud infrastructure design, automation, and DevOps principles** using real AWS services.

---

## 🏗️ Architecture Design
The project follows a **3-tier architecture**:
1. **Frontend Layer** – React application hosted on **EC2 (Nginx)** behind a **Public Application Load Balancer (ALB)**  
2. **Backend Layer** – Spring Boot (Java 17) application hosted on **Private EC2 instances** behind an **Internal ALB**  
3. **Database Layer** – **Amazon RDS (PostgreSQL)** in a private subnet for data management  

Additional components:
- **Amazon S3** for static asset storage  
- **IAM Roles and Policies** for secure access  
- **Auto Scaling Groups (ASG)** for high availability  
- **User Data Scripts** for automated setup  
- **VPC with public and private subnets** across multiple Availability Zones  

---

## ⚙️ Services Used
- **Amazon EC2** – Compute instances for frontend and backend  
- **Amazon RDS (PostgreSQL)** – Managed relational database  
- **Amazon S3** – Static file and asset storage  
- **Amazon VPC** – Networking and subnet management  
- **IAM** – Access and role-based security  
- **Elastic Load Balancer (ALB)** – Public and internal load balancing  
- **Auto Scaling Group (ASG)** – Automatic scaling of EC2 instances  
- **Nginx** – Reverse proxy and frontend web server  

---

## 🔐 Security Features
- Public and private subnet isolation  
- Strict **Security Group** rules  
- **IAM Role-based** permissions  
- **Key-based SSH authentication**  
- **Least privilege principle** applied  

---

## 🧠 Automation
Environment setup automated using **User Data scripts**:
- Installs Node.js, Java 17, Maven, and Nginx  
- Deploys application source code from GitHub  
- Configures reverse proxy and builds the React frontend  
- Runs Spring Boot backend as a **systemd service**
