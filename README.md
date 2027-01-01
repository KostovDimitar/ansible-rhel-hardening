# Ansible hardening for RHEL 9

This project takes a clean Rocky Linux 9 server to a hardened web server over HTTPS with one command, keeps it patched without stopping the site, and shows which PCI DSS 4.0.1 requirement each setting supports.

It is a home lab with no card data. It shows how single settings support the standard, and it does not make a system compliant by itself.

## Results

| What | Result |
|---|---|
| From a clean server to a finished one | 1 minute 27 seconds, one command |
| Lynis security score | from 67 to 86 |
| Patching | 36 security updates on each server, one server at a time, while the other one served the site |
| Kernel crash | the server is back by itself in about 35 seconds |

## Layout

```mermaid
flowchart LR
    B[Browser] -- HTTPS --> N1[node1]
    B -- HTTPS --> N2[node2]
    C[ctrl with Ansible] -- SSH with a key --> N1
    C -- SSH with a key --> N2
    C -- git push --> G[GitHub]
```

| Playbook | What it does |
|---|---|
| `site.yml` | Everything below in the right order: first the baseline, then the site |
| `baseline.yml` | Security baseline: SSH, passwords, kernel, SELinux, firewall, logs and audit |
| `web.yml` | nginx over HTTPS |
| `patching.yml` | Updates one server at a time, with a health check before and after |
| `audit.yml` | Lynis audit, with the reports collected on `ctrl` |

## Running it

The control node needs `ansible-core` 2.14 or later. The servers need a user with an SSH key and sudo, as described in [Lab setup](docs/01-lab-setup.md).

```
ansible-galaxy collection install -r requirements.yml
ansible-playbook site.yml --check --diff
ansible-playbook site.yml
```

The secrets in this repository are encrypted with Ansible Vault and their password is not here. To run the project elsewhere, create your own secrets with the commands in [Ansible Vault and HTTPS](docs/07-vault-and-https.md).

## Rules and PCI DSS 4.0.1

| Requirement | What it asks for | What the project does | Where |
|---|---|---|---|
| 1.3.1 | Only necessary inbound traffic | firewalld allows HTTP and HTTPS, and SSH only from `ctrl` | `system.yml`, `web.yml` |
| 2.2.1 | One hardening standard for every new system | The same role for all servers, applied before the site is installed | `site.yml` |
| 2.2.4 | Only necessary services and functions | telnet, ftp and tftp are removed, unused kernel modules are disabled | `system.yml` |
| 2.2.6 | Secure system parameters | 30 kernel parameters, SELinux in enforcing | `system.yml` |
| 2.2.7 | Encrypted administrative access | SSH only, with keys and without root login | `ssh.yml` |
| 4.2.1 | Strong encryption and valid certificates | TLS 1.2 and 1.3. An expired certificate stops the patching | `web.yml`, `health.yml` |
| 6.3.3 | Critical patches within one month | Rolling updates, and a mode for security updates only | `patching.yml` |
| 6.5.1 | Controlled changes | Every change is in git, tested with `--check`, applied to one server first, and can be reverted | all playbooks |
| 8.2.8 | New login after 15 minutes without activity | The shell closes after 15 minutes | `accounts.yml` |
| 8.3.2 | Passwords unreadable when stored and sent | Hashes with 65536 rounds, secrets in Ansible Vault, logins only over SSH | `sudo.yml` |
| 8.3.4 | Lockout after at most 10 attempts, for 30 minutes | Lockout after 5 attempts, for 30 minutes | `accounts.yml` |
| 8.3.6 | At least 12 characters | At least 14 characters of 4 kinds | `accounts.yml` |
| 8.3.7 | Different from the last 4 passwords | Different from the last 24 | `accounts.yml` |
| 8.3.9 | New password every 90 days | 90 days for new users | `accounts.yml` |
| 8.6.2 | No passwords of system accounts in code | Passwords only in Ansible Vault | `vault.yml`, `secrets.yml` |
| 10.2.1 | Audit logs of administrators, failed logins and account changes | 20 audit rules. The name of the person stays in the record after `sudo` | `logging.yml`, `audit.rules` |
| 10.6.1 | Synchronized clocks | chrony on every server | `logging.yml` |

## What the lab does not cover

| Requirement | What is missing | How it is usually solved |
|---|---|---|
| 5.2.1 | Malware protection | One central solution for all servers |
| 8.4 | A second factor for administrators | A VPN or a bastion host with MFA |
| 10.3.3, 10.4.1, 10.5.1 | A central copy of the logs, daily review, 12 months of history | A central log platform or SIEM |
| 11.3.1 | Vulnerability scans every three months | A vulnerability scanner. Lynis checks the configuration and does not replace it |
| 11.5.2 | Alerts when important files change | File integrity monitoring, such as AIDE |

## Documentation

| Page | About |
|---|---|
| [Project map](docs/00-project-map.md) | Which file uses which |
| [1. Lab setup](docs/01-lab-setup.md) | The virtual machines, the network, SSH keys |
| [2. Ansible basics](docs/02-ansible-basics.md) | Inventory, configuration, first commands, GitHub |
| [3. Web servers](docs/03-first-playbook.md) | nginx over HTTPS, idempotency, handlers |
| [4. Baseline role](docs/04-baseline-role.md) | Every security setting and the reason for it |
| [5. Lynis audit](docs/05-lynis-audit.md) | The score before and after, and why it is not 100 |
| [6. Patching](docs/06-patching.md) | Updates without stopping the site, and the way back |
| [7. Ansible Vault and HTTPS](docs/07-vault-and-https.md) | Secrets, sudo with a password, certificates |
