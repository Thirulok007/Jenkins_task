📄 README.md (Copy & Paste)
# 🚀 Jenkins Setup with Role-Based Access Control (RBAC)

## 📌 Project Overview
This project demonstrates how to install Jenkins on AWS EC2 Ubuntu instance, configure users, and implement Role-Based Access Control (RBAC) using the Role Strategy plugin.

---

# ☁️ 1. AWS EC2 Instance Setup

## Steps:
- Launch EC2 Instance
- AMI: Ubuntu Server 22.04 LTS
- Instance Type: t3.medium
- Key Pair: jenkins.pem

## Security Group Rules:

| Type | Port | Source |
|------|------|--------|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |
| Custom TCP | 8080 | 0.0.0.0/0 |


---

# 🔐 2. Connect to EC2 via SSH

```bash
ssh -i jenkins.pem ubuntu@<EC2-PUBLIC-IP>

📸 Screenshot 2: SSH Login Success

☕ 3. Install Java
sudo apt update
sudo apt install openjdk-21-jdk -y
java -version


⚙️ 4. Install Jenkins
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install jenkins -y

📸 Screenshot 4: Jenkins Installation

▶️ 5. Start Jenkins Service
sudo systemctl start jenkins
sudo systemctl enable jenkins
sudo systemctl status jenkins



🌐 6. Access Jenkins UI

Open in browser:

http://<EC2-PUBLIC-IP>:8080

Unlock Jenkins:

sudo cat /var/lib/jenkins/secrets/initialAdminPassword



👤 7. Create Admin User

Fill details:

Username: admin
Password: admin123
Full Name: Admin User
Email: admin@gmail.com


🔌 8. Install Suggested Plugins

Click:

Install Suggested Plugins



🧑‍💻 9. Create First Job

Job Details:

Name: my-first-job
Type: Freestyle Project

Build Step:

echo "Hello from Jenkins"
date



▶️ 10. Build Job

Click:

Build Now

Console Output:

Hello from Jenkins
Build SUCCESS



🔐 11. Role-Based Access Control (RBAC)
Install Plugin

Go to:

Manage Jenkins → Plugin Manager → Available

Search:

Role-based Authorization Strategy

Install plugin.


Enable Role Strategy

Go to:

Manage Jenkins → Security

Select:

Role-Based Strategy

Click Save.

📸 Screenshot 12: Security Configuration

Create Item Role

Go to:

Manage Jenkins → Manage and Assign Roles → Manage Roles
Add Role:
Developer Role:
Role Name: developer
Pattern: .*
Permissions:
- Job Build
- Job Read
- Workspace Read
Viewer Role:
Role Name: viewer
Pattern: .*
Permissions:
- Read Only

Click:

Save


👤 12. Assign Roles

Go to:

Manage and Assign Roles → Assign Roles

Map users:

User	Role
admin	admin
devuser	developer
viewer	viewer

Click Save.

📸 Screenshot 14: Role Assignment Page

✅ Final Status

✔ EC2 Setup Completed
✔ Jenkins Installed
✔ Job Created
✔ Role-Based Access Configured

📌 End of Project

---
✅ Final Result

✔ AWS EC2 Setup Done
✔ Jenkins Installed
✔ Jenkins UI Access Working
✔ First Job Executed Successfully
✔ Role-Based Access Control Configured

🚀 Project Completed Successfully

---

