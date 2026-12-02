# Ansible Automation for Chitthi

**Infrastructure Automation | Configuration Management | Container Deployment | CI/CD**

Ansible-based infrastructure automation project that provisions an Ubuntu server and deploys [Chitthi](https://github.com/mbhupe/Chithi), a web-based personal letter-writing application.

This project demonstrates how to automate Linux server configuration, install container tools, manage application configuration, and deploy a multi-container application using Ansible and Podman.

## Project Overview

The deployment automates the following tasks:

- Configure an Ubuntu Linux server.
- Install and configure common system utilities.
- Install and manage Nginx as a separate Ansible learning exercise.
- Install Podman and Podman Compose.
- Create application deployment directories.
- Deploy container configuration using Jinja2 templates.
- Pull application images from GitHub Container Registry (GHCR).
- Deploy and manage frontend, backend, and reverse proxy containers.
- Configure persistent application data storage.

## Architecture

```text
                  Developer
                      |
                      |
               GitHub Repository
                      |
               GitHub Actions CI/CD
                      |
             Build and Publish Images
                      |
                GHCR Registry
                      |
                      |
       Mac (Ansible Control Node)
                      |
                   Ansible
                      |
                SSH Connection
                      |
                      v
             Ubuntu 24.04 Server
                      |
                 Podman
                      |
               Podman Compose
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Frontend    Backend      Caddy
       Next.js     FastAPI      Reverse Proxy
          |           |           |
          +-----------+-----------+
                      |
                  SQLite DB
                 Persistent
                  Storage
```

### Application components

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js | User interface |
| Backend | Python, FastAPI | Authentication and letter management |
| Database | SQLite | Persistent application data |
| Reverse Proxy | Caddy | Routes browser requests |
| Container Runtime | Podman | Runs application containers |
| Orchestration | Podman Compose | Manages multi-container deployment |
| Automation | Ansible | Server provisioning and deployment |
| CI/CD | GitHub Actions | Testing and publishing container images |

## Repository Structure

```text
ansible-lab/
├── ansible.cfg
├── .gitignore
├── README.md
│
├── inventory/
│   ├── hosts.ini.example
│   └── group_vars/
│       └── webservers.yml
│
├── playbooks/
│   ├── site.yml
│   ├── install_nginx.yml
│   └── deploy_webpage.yml
│
└── roles/
    ├── common/
    │   └── tasks/
    ├── nginx/
    │   ├── tasks/
    │   ├── handlers/
    │   └── templates/
    ├── podman/
    │   └── tasks/
    └── chitthi/
        ├── tasks/
        └── templates/
```

## Ansible Roles

| Role | Description |
|---|---|
| `common` | Updates package cache and installs common utilities |
| `nginx` | Installs and configures Nginx; deploys a templated webpage |
| `podman` | Installs Podman and Podman Compose |
| `chitthi` | Creates deployment directories, configures the application, pulls images, and starts containers |

The project uses reusable Ansible roles, variables, Jinja2 templates, handlers, tags, and privilege escalation.

## Prerequisites

- macOS or Linux control machine
- Ansible installed on the control machine
- Ubuntu 24.04 managed server
- SSH access to the managed server
- Python 3 installed on the managed server
- Git

The development environment used for this project:

- macOS control node
- Multipass Ubuntu 24.04 virtual machine
- 2 CPUs, 2 GB RAM, 12 GB disk
- Ansible installed in a Python virtual environment

## Setup and Deployment

### 1. Install Ansible

Create and activate a Python virtual environment:

```bash
python3 -m venv ~/.venvs/ansible
source ~/.venvs/ansible/bin/activate
pip install ansible
```

### 2. Clone the repository

```bash
git clone https://github.com/mbhupe/ansible-chitthi-deployment.git
cd ansible-chitthi-deployment
```

### 3. Configure the inventory

Copy the example inventory:

```bash
cp inventory/hosts.ini.example inventory/hosts.ini
```

Update the inventory with your Ubuntu server IP address and SSH configuration.

### 4. Verify connectivity

```bash
ansible webservers -m ping
```

### 5. Run the complete playbook

```bash
ansible-playbook playbooks/site.yml
```

Run individual roles using tags:

```bash
ansible-playbook playbooks/site.yml --tags common
ansible-playbook playbooks/site.yml --tags nginx
ansible-playbook playbooks/site.yml --tags podman
ansible-playbook playbooks/site.yml --tags chitthi
```

### 6. Deploy Chitthi

```bash
ansible-playbook playbooks/site.yml --tags chitthi
```

The playbook creates the deployment directory, renders the Compose configuration, configures Caddy, pulls the application images, and starts the containers.

### 7. Access the application

Open the following URL in a browser:

```text
http://<SERVER_IP>:8080
```

## Ansible Features Demonstrated

### Variables and Jinja2 Templates

Application configuration is separated from deployment logic using Ansible variables and Jinja2 templates.

Example:

```yaml
chitthi_deploy_dir: /opt/chitthi
chitthi_frontend_image: ghcr.io/mbhupe/chitthi-frontend:latest
chitthi_backend_image: ghcr.io/mbhupe/chitthi-backend:latest
```

### Handlers

The Nginx role uses handlers to restart services when configuration changes.

### Tags

Tags allow individual components to be deployed independently without executing the entire playbook.

### Ansible Vault

Ansible Vault was used to encrypt sensitive variables.

Example:

```bash
ansible-vault create inventory/group_vars/webservers_vault.yml
```

Run a playbook requiring Vault variables:

```bash
ansible-playbook playbooks/site.yml --ask-vault-pass
```

Vault files and local inventory files are excluded from version control.

### Check Mode and Diff

Configuration changes can be previewed before deployment:

```bash
ansible-playbook playbooks/site.yml --check --diff
```

## Container Images

Application images are published to GitHub Container Registry:

- [Chitthi Frontend](https://github.com/mbhupe/Chithi/pkgs/container/chitthi-frontend)
- [Chitthi Backend](https://github.com/mbhupe/Chithi/pkgs/container/chitthi-backend)

The images support both AMD64 and ARM64 architectures, allowing deployment across different hardware platforms.

## Verification

The deployment was tested on an Ubuntu 24.04 virtual machine.

Verify running containers:

```bash
sudo podman ps
```

Inspect application logs:

```bash
sudo podman logs chithi-backend
sudo podman logs chithi-frontend
sudo podman logs chithi-caddy
```

Verify the application through the browser and test account registration, authentication, and letter management.

## Skills Demonstrated

- Linux server administration
- Ansible automation and configuration management
- YAML and Jinja2 templating
- SSH and remote administration
- Ansible Vault and secrets management
- Podman and container orchestration
- Git and GitHub
- GitHub Actions CI/CD
- GitHub Container Registry
- Multi-architecture container deployment
- Reverse proxy configuration
- Application troubleshooting

## Future Improvements

- Improve deployment idempotency.
- Add application health checks and deployment verification.
- Implement automated SQLite database backups.
- Add rollback support for previous container image versions.
- Introduce HTTPS and production TLS configuration.
- Integrate automated deployment with GitHub Actions.

## Related Project

**Chitthi – Personal Letter Writing Application**

[https://github.com/mbhupe/Chithi](https://github.com/mbhupe/Chithi)

## Author

**Bhupendra Mishra, Ph.D.**

Computational Astrophysics | Python | Linux | Software Development | Infrastructure Automation

GitHub: [@mbhupe](https://github.com/mbhupe)
