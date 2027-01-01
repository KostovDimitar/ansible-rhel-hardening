# Ansible basics: project, inventory and GitHub

The project lives on `ctrl` in `~/ansible-rhel-hardening` and is edited from Windows with VS Code. This page covers how Ansible finds the machines, the first commands, and how the code gets to GitHub.

## 1. Working on `ctrl` from VS Code

In a terminal on Windows:

```
ssh-keygen -t ed25519 -f $HOME\.ssh\id_ed25519
type $HOME\.ssh\id_ed25519.pub | ssh ansible@192.168.56.10 "cat >> ~/.ssh/authorized_keys"
ssh ansible@192.168.56.10 hostname
```

The last command must return `ctrl` without asking for a password.

Then in VS Code: `F1` → Remote-SSH: Connect to Host... → `ansible@192.168.56.10`, and File → Open Folder... → `/home/ansible/ansible-rhel-hardening`.

**Why:** the files are written in a normal editor but stay on `ctrl`, where Ansible runs. VS Code opens several SSH connections, and without a key it would ask for the password every time.

## 2. Project layout

```
ansible-rhel-hardening/
├── ansible.cfg          how Ansible behaves in this project
├── inventory/
│   └── hosts.ini        which machines it manages
├── docs/                this documentation
└── .gitignore           what never goes into git
```

## 3. Inventory and configuration

`inventory/hosts.ini`:

```ini
[web]
node1
node2
```

**Why a group:** playbooks target `web`, not individual machines. A new server only needs one more line here. `ctrl` is not listed because Ansible does not manage it.

`ansible.cfg`:

```ini
[defaults]
inventory = inventory/hosts.ini
remote_user = ansible
vault_password_file = .vault_pass

[ssh_connection]
ssh_args = -C -o ControlMaster=auto -o ControlPersist=60s -o ServerAliveInterval=5 -o ServerAliveCountMax=3
```

**Why `[defaults]`:** commands become `ansible web ...` instead of `ansible all -i node1,node2, ...`. Ansible picks up this file only when it is started from the project folder.

**Why `vault_password_file`:** the secrets in the project are encrypted, and this file opens them, see [Ansible Vault and HTTPS](07-vault-and-https.md).

**Why `ssh_args`:** Ansible keeps SSH connections open and reuses them, so when a server dies it would wait without an error. The last two options check the connection every 5 seconds and the server is reported as `UNREACHABLE` within half a minute. The options before them are the defaults of Ansible.

Check:

```
ansible-inventory --graph
ansible web -m ping
```

```
@all:
  |--@ungrouped:
  |--@web:
  |  |--node1
  |  |--node2
```

## 4. Ad-hoc commands

```
ansible web -a "uptime"
ansible web -m setup -a "filter=ansible_distribution*"
ansible web -b -m dnf -a "name=tree state=present"
ansible web -b -m dnf -a "name=tree state=present"
```

| Command | What it shows |
|---|---|
| `uptime` | One command on all machines at once |
| `setup` | The facts Ansible collects about a machine, such as OS and version. Playbooks make decisions based on them |
| `dnf`, first run | Installs `tree` and reports `CHANGED` |
| `dnf`, second run | Nothing to do, reports `"changed": false` |

**Idempotency:** the `dnf` module describes a state ("`tree` is installed"), not a step, so it is safe to run again. `uptime` goes through the `command` module, which always runs and always reports `CHANGED`.

**Ad-hoc or playbook:** ad-hoc commands are for quick checks. Everything that should last goes into a playbook in git.

## 5. Git

```
sudo dnf install -y git
git config --global user.name "<name>"
git config --global user.email "<GitHub noreply address>"
```

`.gitignore`:

```
# passwords and keys
.vault_pass
*.pem
*.key
id_*

# Ansible temporary files
*.retry
```

**Why before the first commit:** a secret that has been committed once stays in the history, even after it is deleted.

```
git init -b main
git add .
git status
git commit -m "Add inventory, ansible.cfg and lab documentation"
```

**Why `git status` first:** it shows exactly what goes into the commit.

## 6. GitHub

The repository was created empty and private. It stays private until the secrets are in Ansible Vault.

A separate key that opens only this repository:

```
ssh-keygen -t ed25519 -f ~/.ssh/github_deploy -N "" -C "ctrl deploy key"
cat ~/.ssh/github_deploy.pub
```

The public key is added in the repository under Settings → Deploy keys, with **Allow write access**.

`~/.ssh/config` on `ctrl`, with permissions `600`:

```
Host github.com
    IdentityFile ~/.ssh/github_deploy
    IdentitiesOnly yes
```

**Why a separate key:** the `ansible` key gives root on the nodes, the deploy key opens a single repository. If one leaks, the other is not affected.

Test and push:

```
ssh -T git@github.com
git remote add origin git@github.com:KostovDimitar/ansible-rhel-hardening.git
git push -u origin main
```

At the first connection the fingerprint must match the ED25519 one published by GitHub: `SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU`.

**Why Git for infrastructure:** PCI DSS 6.5.1 requires production changes to have a description, approval, testing and a way back. Git with pull requests covers the description, the approval and the way back.
