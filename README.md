# Node.js CI/CD Deployment

Simple Node.js application with automated deployment using GitHub Actions and Ansible.

## Project URL

https://roadmap.sh/projects/nodejs-service-deployment

## Prerequisites

- GitHub repository created
- Ansible installed (for local testing)

## Project Structure

```
.
├── .github/
│   └── workflows/
│       └── deploy.yml       # GitHub Actions workflow
├── roles/
│   └── app/
│       └── tasks/
│           └── main.yml     # Ansible tasks for deployment
├── inventory.ini            # Ansible inventory file
├── node_service.yml         # Ansible playbook
├── package.json             # Node.js dependencies
├── server.js                # Express application
└── README.md                # This file
```

## Setup Instructions

### 1. Manual Deployment (Test)

For local testing, run:

```bash
ansible-playbook -i inventory.ini node_service.yml --tags app
```

The application should be accessible at `http://localhost:8080`

**Note:** Make sure Node.js and npm are installed on your system before running the playbook.

### 2. GitHub Actions Setup

The workflow is configured for local deployment on GitHub Actions runner. No secrets are required.

#### Step 2.1: Push to GitHub

```bash
git add .
git commit -m "Add GitHub Actions workflow for deployment"
git push origin main
```

### 3. Automated Deployment

After pushing to GitHub, the workflow will automatically:
1. Checkout your code
2. Install Ansible
3. Update inventory for local deployment
4. Run the Ansible playbook to deploy the app

Check the workflow status in: GitHub → Actions tab

## How It Works

### Application
- Simple Express.js server
- Returns "Hello, world!" on root route
- Runs on port 8080

### Ansible Playbook (`node_service.yml`)
- Creates app directory (`/tmp/nodejs-app`)
- Copies application files
- Installs npm dependencies
- Uses PM2 to manage the process
- Runs on port 8080

### GitHub Actions Workflow
- Triggers on push to `main` branch
- Runs on GitHub Actions runner (ubuntu-latest)
- Installs Ansible
- Uses local connection for deployment
- Runs Ansible playbook with `--tags app`

## Verification

After deployment, verify:

```bash
curl http://localhost:8080
```

Expected output:
```
Hello, world!
```

## Troubleshooting

### Ansible Playbook Fails
- Manually test with: `ansible-playbook -i inventory.ini node_service.yml --tags app`
- Check if Node.js is already installed
- Verify PM2 installation succeeded

### Port 80 Permission Error
- The playbook uses PM2 which should handle port 80
- If issues persist, ensure no other service is using port 80
- You may need to run with `sudo` for port 80 access

## For DigitalOcean Deployment

If you want to deploy to DigitalOcean instead of local:

1. Use the [terraform-iac-lab](../terraform-iac-lab) project to create a droplet
2. Update `inventory.ini` with droplet IP
3. Update `.github/workflows/deploy.yml` to use SSH connection
4. Add GitHub Secrets for `SSH_PRIVATE_KEY` and `DROPLET_IP`
5. Update the workflow to connect to the droplet instead of local

Example workflow changes for DigitalOcean:
```yaml
- name: Setup SSH
  uses: webfactory/ssh-agent@v0.8.0
  with:
    ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}

- name: Update inventory.ini with droplet IP
  run: |
    echo "[web]" > inventory.ini
    echo "${{ secrets.DROPLET_IP }} ansible_user=root" >> inventory.ini
```
