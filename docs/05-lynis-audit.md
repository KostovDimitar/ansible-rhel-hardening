# Lynis audit: before and after

`audit.yml` measures the servers with Lynis, an open source security scanner. The role `baseline` raised the score from **67 to 84** on both servers.

## 1. Result

| Server | Before | After |
|---|---|---|
| node1 | 67 | 84 |
| node2 | 67 | 84 |

The score is a way to compare one server with itself over time. It does not prove that a server is secure or that it meets PCI DSS.

## 2. Running it

```
ansible-playbook audit.yml                         # before the role
ansible-playbook audit.yml -e audit_label=after    # after it
grep hardening_index reports/*.dat
```

The audit takes a minute or two without any output.

## 3. How it works

| Step | Why |
|---|---|
| Downloads a fixed version and compares its SHA-256 | Lynis runs as root, so it must be exactly the expected file |
| Downloads it once on `ctrl` and copies it to the servers | The servers do not have to reach GitHub |
| Fetches the reports to `reports/` | The results of all servers are in one place |
| Removes Lynis from the servers | A security scanner left on a server also helps an attacker |

**Why `reports/` is in `.gitignore`:** a report lists the weak points of a server and does not belong in a repository.

## 4. What is left and why

| Recommendation | Decision |
|---|---|
| HTTPS for nginx (HTTP-6710), password hashing rounds (AUTH-9229) | Next, together with Ansible Vault, because both need a secret |
| File and compiler permissions (FILE-7524, HRDN-7222) | Next, in the same change |
| Separate partitions for `/home`, `/tmp` and `/var` (FILE-6310) | Decided when a server is installed. In production this belongs in the installation template |
| External log server (LOGG-2154) | Needs one more machine. Production needs it: PCI DSS 10.3.3 asks for a copy of the audit logs on a central server, and 10.5.1 for 12 months of history |
| Malware scanner (HRDN-7230) | PCI DSS 5.2.1 asks for one unless the system is evaluated as not at risk. A company uses one central solution for all servers |
| SSH port (SSH-7408) | Port 22 stays. SSH is open only to `ctrl`, so another port adds no protection |
| `kernel.modules_disabled` (KRNL-6000) | It blocks every new kernel module until a reboot, including the ones firewalld loads |
| Expiry dates for accounts (AUTH-9282) | `ansible` is a service account that logs in with a key. If it expires, automation stops |
| Process accounting and sysstat (ACCT-9622, ACCT-9626) | auditd already records every command run as root. Performance history belongs to the monitoring system |
| Domain name and `/etc/hosts` (NAME-4028, NAME-4404) | The lab has no DNS domain |
| Sandboxing of services (BOOT-5264) | Useful, but every service has to be tested separately |
| Automation tools (TOOL-5002) | Lynis looks for Ansible on the server itself. Here it runs from `ctrl` |
