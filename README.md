# Jenkins CI/CD Pipeline – GitHub Webhook Trigger & Static Website Deployment

## 📌 Project Overview

This project demonstrates the implementation of a CI/CD pipeline using **Jenkins, GitHub Webhooks, and Nginx**.

Whenever a developer pushes changes to the GitHub repository, a webhook automatically triggers a Jenkins Freestyle job. Jenkins fetches the latest source code and deploys the static website to the Nginx web server.

The main objective is to automate the website deployment process and reduce manual effort.

## 🛠️ Technologies Used

- **AWS EC2** – Cloud server hosting
- **Ubuntu 24.04 LTS** – Operating system
- **Jenkins** – CI/CD automation
- **Git & GitHub** – Source code management
- **GitHub Webhooks** – Automatic build triggering
- **Nginx** – Web server
- **Shell Scripting** – Deployment automation

## 🏗️ Project Architecture

```text
Developer
    |
    | Push Code
    v
GitHub Repository
    |
    | Webhook Trigger
    v
Jenkins Freestyle Job
    |
    | Fetch Latest Code
    | Execute Shell Script
    v
/var/www/html
    |
    v
Nginx Web Server
    |
    v
Live Static Website
```

## ⚙️ Implementation Steps

### 1. AWS EC2 Instance Setup
- Launched an Ubuntu 24.04 LTS EC2 instance.
- Configured the required security group rules.
- Connected to the instance using EC2 Instance Connect.

### 2. Jenkins Installation
- Installed Java 21.
- Added the Jenkins repository.
- Installed and started Jenkins.
- Completed the initial Jenkins configuration.

### 3. Nginx Installation
Installed Nginx to host the static website.

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable --now nginx
```

### 4. GitHub Repository Setup
- Created a GitHub repository named `jenkins-static-site`.
- Added the static website files.
- Used the `main` branch for source code management.

### 5. Jenkins Freestyle Project Configuration
- Created a Freestyle project named `Static-Website-CI`.
- Configured Git as the source code management tool.
- Connected the GitHub repository.
- Selected the `main` branch.
- Enabled **GitHub hook trigger for GITScm polling**.

### 6. Deployment Script

Configured the following shell script in the Jenkins build section:

```bash
#!/bin/bash
set -e

echo "Starting website deployment"

ls -la

cp -r ./* /var/www/html/

echo "Website deployed successfully"
```

### 7. GitHub Webhook Configuration
- Opened repository Settings → Webhooks.
- Added the Jenkins webhook URL.
- Selected `application/json` as the content type.
- Enabled the push event.
- Verified successful webhook deliveries with HTTP 200 responses.

### 8. Automatic Deployment Testing
- Made changes to the website files in GitHub.
- Pushed the updated code.
- GitHub webhook automatically triggered Jenkins.
- Jenkins fetched the latest code and executed the deployment script.
- Verified the updated website through the Nginx web server.

## 📸 Project Screenshots

Screenshots of the Jenkins dashboard, successful build, GitHub webhook deliveries, and deployed website will be added here.

### Jenkins Dashboard
![Jenkins Dashboard](screenshots/jenkins-dashboard.png)

### Successful Build
![Successful Build](screenshots/build-success.png)

### GitHub Webhook
![GitHub Webhook](screenshots/github-webhook.png)

### Live Website
![Live Website](screenshots/live-website.png)

## ✅ Final Outcome

Successfully implemented an automated CI/CD pipeline in which every GitHub push triggers a Jenkins Freestyle build and deploys the latest static website content to an Nginx web server hosted on AWS EC2.

## 🎯 Key Learnings

- Setting up and managing Jenkins.
- Understanding CI/CD pipeline workflows.
- Integrating GitHub with Jenkins using webhooks.
- Configuring Freestyle projects.
- Writing shell scripts for deployment automation.
- Hosting static websites using Nginx.
- Working with AWS EC2 and Ubuntu Linux.

## 👩‍💻 Author

**Shagun Gangwar**

GitHub: [ShagunGangwar21](https://github.com/ShagunGangwar21)
