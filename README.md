# Node.js CI/CD Deployment

Simple Node.js (Express) application with automated deployment using **GitHub Actions**, **Ansible**, and a **local Ubuntu 22.04 Docker container** inside WSL 2.

## Project URL

https://roadmap.sh/projects/nodejs-service-deployment

## Prerequisites

- GitHub repository created
- Docker installed and running (with WSL 2 Ubuntu)
- Ansible installed locally

## Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yml       # GitHub Actions CI/CD workflow
├── roles/
│   └── app/
│       └── tasks/
│           └── main.yml     # Ansible tasks for Node.js, PM2 & app deployment
├── inventory.ini            # Local Docker Ansible inventory
├── inventory.ini.example    # Example inventory for a remote VPS/Droplet
├── node_service.yml         # Ansible playbook
├── package.json             # Node.js dependencies
├── server.js                # Express application
├── .gitignore
└── README.md                # Project documentation
Local Free Simulation (No Paid Cloud / DigitalOcean)

Instead of provisioning a paid cloud VPS (e.g., DigitalOcean or AWS), this project simulates the remote server environment completely free using a local Ubuntu 22.04 Docker container inside WSL 2.

Server Substitute: Docker container nodejs-server (Ubuntu 22.04) mapped to localhost:8081:80.
Ansible Connection: Configured in inventory.ini using ansible_connection=docker, ansible_user=root, and ansible_become=false.
Process Manager: PM2 runs server.js on port 80 inside the container, returning Hello, world! at http://localhost:8081.
GitHub Actions CI/CD:
ci-check runs automatically on every push to main (installs dependencies and validates server.js syntax) — passing with a green check ✅.
deploy-ssh contains the production-ready appleboy/ssh-action deployment workflow using GitHub Secrets (SERVER_IP, SERVER_USER, SSH_PRIVATE_KEY), guarded by if: ${{ vars.ENABLE_REMOTE_DEPLOY == 'true' }} so it safely skips when no real cloud VPS is attached.
Setup & Deployment Instructions
1. Start the Local Ubuntu Server Container

If the container is not already created:

docker run -d --name nodejs-server -p 8081:80 ubuntu:22.04 sleep infinity
docker exec nodejs-server apt-get update
docker exec nodejs-server apt-get install -y python3

If it already exists, simply start it:

docker start nodejs-server
2. Task #1: Manual Ansible Deployment

Run the playbook against the local Docker container:

ansible-playbook -i inventory.ini node_service.yml --tags app

The application will be accessible at http://localhost:8081.

3. Task #2: Automated CI/CD with GitHub Actions

Push your changes to the main branch:

git add .
git commit -m "Docs: update README with local Docker simulation and CI/CD workflow details"
git push origin main

After pushing, go to GitHub → Actions tab:

ci-check runs on ubuntu-latest, installs dependencies, and checks server.js syntax.
deploy-ssh stays safely skipped until a real VPS is configured and ENABLE_REMOTE_DEPLOY is set to true.
How It Works
Application (server.js)
Simple Express.js server
Serves Hello, world! on the root (/) route
Listens on port 80 inside the container (exposed as localhost:8081)
Ansible Playbook (node_service.yml)
Installs prerequisites (ca-certificates, curl, gnupg, git), Node.js 20.x, and PM2
Creates /opt/nodejs-app and copies package.json and server.js
Installs npm dependencies
Starts and manages the application with PM2 on port 80
Waits until port 80 is actively responding
Verification

Run these commands to verify everything is working:

# Check PM2 process status inside the container
docker exec nodejs-server pm2 list

# Test the HTTP endpoint
curl -i http://localhost:8081

Expected response body:

Hello, world!
Troubleshooting
Ansible Playbook Fails
Ensure the nodejs-server container is running (docker ps -a --filter name=nodejs-server).
Verify python3 is installed inside the container.
Re-run with verbose output: ansible-playbook -i inventory.ini node_service.yml --tags app -v.
Port 8081 Not Responding
Check PM2 logs inside the container: docker exec nodejs-server pm2 logs nodejs-app --lines 30.
Ensure no other local service is blocking port 8081.
Optional: Deploying to a Real VPS (DigitalOcean / AWS)

When you are ready to deploy to a live cloud server:

Provision a server (e.g., DigitalOcean droplet) using Terraform.
Copy inventory.ini.example to inventory.ini and add your server IP and SSH user.
In GitHub → Settings → Secrets and variables → Actions:
Add Secrets: SERVER_IP, SERVER_USER, and SSH_PRIVATE_KEY.
Add Variable: ENABLE_REMOTE_DEPLOY = true.
Push to main to trigger the automated deploy-ssh job.
<!-- ===== COPY END ===== -->