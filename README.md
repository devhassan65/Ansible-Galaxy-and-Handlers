# Ansible Galaxy Roles & Handlers

A practical Ansible automation project demonstrating **Ansible Roles, Handlers, Inventory Management, and Multi-Distribution Linux Configuration**.

This project automates NGINX installation and configuration across Ubuntu and Amazon Linux servers using reusable Ansible role structure and event-driven handlers.

## Project Overview

Managing multiple Linux servers manually can be time-consuming. Ansible simplifies this process by allowing administrators to automate package management and service operations through YAML playbooks.

This project demonstrates:

- Organizing automation tasks using Ansible Roles.
- Managing multiple Linux distributions.
- Installing NGINX on Ubuntu and Amazon Linux.
- Using Ansible Handlers to restart services when notified.
- Managing remote servers through Ansible Inventory.
- Configuring Ansible through `ansible.cfg`.

## Architecture

```mermaid
flowchart TD
    A[Ansible Control Node] --> B[Ansible Playbook]
    B --> C[Inventory]
    C --> D[Ubuntu Server]
    C --> E[Amazon Linux Server]

    D --> F[NGINX Role]
    E --> F

    F --> G[Package Update]
    G --> H[Install NGINX]

    H --> I{Task Changed?}
    I -->|Yes| J[Notify Handler]
    I -->|No| K[No Restart Required]

    J --> L[Restart NGINX Service]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Ansible | Configuration management |
| Ansible Galaxy | Role creation and management |
| Ansible Roles | Reusable automation structure |
| Ansible Handlers | Event-driven service restart |
| Ubuntu | Managed Linux server |
| Amazon Linux | Managed Linux server |
| NGINX | Web server |
| YAML | Playbook and task definitions |
| SSH | Remote server connectivity |
| AWS EC2 | Server infrastructure |

## Repository Structure

```text
Ansible-Galaxy-and-Handlers/
│
├── inventory/
│   └── hosts
│
├── roles/
│   └── nginx/
│       ├── tasks/
│       │   └── main.yml
│       │
│       └── handlers/
│           └── main.yml
│
├── ansible.cfg
├── nginx_setup.yml
└── README.md
```

## Key Features

### 1. Ansible Inventory Management

The inventory file organizes managed servers into two groups:

- `ubuntu_servers`
- `amazon_servers`

This allows Ansible to manage different Linux distributions from one control node.

### 2. Ansible Galaxy Role Structure

The project uses an organized NGINX role to separate tasks and handlers.

The role contains:

- `tasks/main.yml` — Defines package updates and NGINX installation.
- `handlers/main.yml` — Defines the NGINX service restart handler.

This structure improves maintainability and reusability.

### 3. Multi-Distribution Package Management

The NGINX role detects the managed server's operating system using Ansible facts.

**Ubuntu servers:**

- Updates package cache.
- Upgrades installed packages.
- Installs NGINX using APT.

**Amazon Linux servers:**

- Updates packages using YUM.
- Installs NGINX using YUM.

Conditional execution ensures that the appropriate package manager is used on each operating system.

### 4. Ansible Handlers

Handlers are special tasks that execute only when notified by another task.

In this project, the NGINX installation task notifies:

```yaml
notify: restart nginx
```

The handler is defined as:

```yaml
- name: restart nginx
  service:
    name: nginx
    state: restarted
```

**How it works:**

1. Ansible executes the NGINX installation task.
2. If the task reports a change, it notifies the handler.
3. Ansible executes the handler at the appropriate point in the play.
4. The NGINX service is restarted.

Handlers avoid unnecessary service restarts when no changes occur.

### 5. Ansible Configuration

The `ansible.cfg` file defines:

- Default inventory location.
- Custom roles directory.
- SSH private key location.
- Remote Python interpreter.
- Host key checking behavior.

This allows Ansible commands to use project-specific configuration.

## Prerequisites

Before running this project, prepare:

- Linux-based Ansible control node.
- Ansible installed on the control node.
- Ubuntu managed server.
- Amazon Linux managed server.
- SSH connectivity to both servers.
- Appropriate SSH private key.
- Sudo privileges on managed servers.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/devhassan65/Ansible-Galaxy-and-Handlers.git

cd Ansible-Galaxy-and-Handlers
```

### 2. Install Ansible

On an Ubuntu control node:

```bash
sudo apt update

sudo apt install ansible -y
```

Verify installation:

```bash
ansible --version
```

### 3. Verify Ansible Configuration

```bash
ansible --version
```

The output should show the project configuration file:

```text
config file = /path/to/Ansible-Galaxy-and-Handlers/ansible.cfg
```

### 4. Configure Inventory

Open the inventory file:

```bash
nano inventory/hosts
```

Configure your own server IP addresses:

```ini
[ubuntu_servers]
server1 ansible_host=UBUNTU_PRIVATE_IP ansible_user=ubuntu

[amazon_servers]
server2 ansible_host=AMAZON_LINUX_PRIVATE_IP ansible_user=ec2-user
```

Replace the placeholders with your actual server IP addresses.

### 5. Configure SSH Access

Ensure the control node can connect to both managed servers using SSH.

Test connectivity:

```bash
ansible all -m ping
```

### 6. Run the Ansible Playbook

Execute the main playbook:

```bash
ansible-playbook nginx_setup.yml
```

Ansible will:

1. Connect to all inventory hosts.
2. Gather system information.
3. Execute the NGINX role.
4. Detect the operating system.
5. Update packages.
6. Install NGINX.
7. Restart NGINX through the handler when notified.

### 7. Verify NGINX Installation

On managed servers:

```bash
sudo systemctl status nginx
```

Check whether NGINX is listening:

```bash
sudo ss -tulnp | grep :80
```

Test the web server locally:

```bash
curl http://localhost
```

## Useful Ansible Commands

Check inventory:

```bash
ansible-inventory --list
```

Test connectivity:

```bash
ansible all -m ping
```

Check playbook syntax:

```bash
ansible-playbook nginx_setup.yml --syntax-check
```

Run playbook in check mode:

```bash
ansible-playbook nginx_setup.yml --check
```

Run playbook with verbose output:

```bash
ansible-playbook nginx_setup.yml -v
```

List available tasks:

```bash
ansible-playbook nginx_setup.yml --list-tasks
```

## Security Best Practices

- Use private IP addresses for internal server communication.
- Restrict SSH access to trusted IP addresses.
- Never commit private SSH keys to GitHub.
- Use Ansible Vault for sensitive information.
- Keep inventory information environment-specific.
- Avoid disabling SSH host key checking in production.
- Use least-privilege access for managed servers.
- Review package updates before applying them to production systems.

## Learning Outcomes

Through this project, I practiced:

- Ansible Galaxy role structure.
- Creating reusable Ansible automation.
- Managing Ubuntu and Amazon Linux servers.
- Using conditional tasks based on operating system facts.
- Installing and managing NGINX.
- Understanding Ansible Handlers and Notifications.
- Configuring Ansible Inventory.
- Managing remote Linux servers through SSH.
- Automating configuration management across multiple servers.


- GitHub: https://github.com/devhassan65
- LinkedIn: https://linkedin.com/in/hassan-zia-29b5b93b
