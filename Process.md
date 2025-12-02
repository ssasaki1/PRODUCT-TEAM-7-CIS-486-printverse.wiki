# Printverse – Process

## Branching
- **main** → production  
- **dev** → active development  
- Feature branches → Pull Request → dev → Pull Request → main  
- No direct commits to main

---

## Development Workflow
1. Open an Issue  
2. Create a feature branch  
3. Implement changes  
4. Open PR and request review  
5. Merge into dev → merge into main when stable  

Tasks and progress are tracked through GitHub Issues and the Project Board.

---

## Deployment Workflow (GCP)
Printverse is deployed on a Google Cloud VM using Nginx and the domain **www.print-verse.com**.

### Steps:
1. Push changes to **main**  
2. GitHub Actions connects to the VM via SSH  
3. Changes are pulled into `/var/www/printverse`  
4. Server restarts using `pm2`  
5. Nginx serves updated production build  

The VM runs:
- Node.js backend  
- Nginx reverse proxy  
- PM2 process manager  

---

## CI/CD (GitHub Actions)
Automated deployment runs on every push to **main**.

Pipeline actions:
- Checkout repo  
- SSH into GCP VM  
- Pull latest code  
- Install dependencies  
- Restart app with PM2  

Secrets used:
- `GCP_HOST`  
- `GCP_USER`  
- `GCP_SSH_KEY`

This ensures zero-downtime deployments.

---

## Meetings
Short weekly syncs to review Issues, assign tasks, and update documentation.
