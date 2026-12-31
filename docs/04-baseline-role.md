# Baseline role: hardening Rocky Linux 9

The role `baseline` brings every server to the same security settings. The topics come from the CIS Benchmark for Rocky Linux 9 and from the first Lynis audit. It is not a full CIS implementation.

## 1. Files

```
baseline.yml                   applies the role to the group web
roles/baseline/
├── defaults/main.yml          every value that can be changed
├── tasks/
│   ├── main.yml               includes the four parts, each with its own tag
│   ├── ssh.yml
│   ├── accounts.yml
│   ├── system.yml
│   └── logging.yml
├── handlers/main.yml          reload or load a setting only when it has changed
├── templates/sshd.conf.j2     the SSH configuration
└── files/audit.rules          the audit rules
```

**Why the values are in `defaults/main.yml`:** every limit is visible in one place, and a server that needs a different value overrides it without touching the tasks.

**Why tags:** `--tags ssh` runs only one part, which is enough when only that part has changed.

## 2. SSH

| Setting | Why |
|---|---|
| Only the user `ansible`, only with a key. No root, no passwords | A guessed or leaked password cannot be used to log in |
| 3 attempts and 60 seconds to log in | Slows down guessing |
| No TCP, agent or X11 forwarding | The server cannot be used as a stepping stone to other machines |
| `LogLevel VERBOSE` | The log shows which key was used |
| Warning banner before login | States that the system is private and monitored |

**Why the file is called `00-baseline.conf`:** sshd keeps the first value it finds, so this file must be read before `50-redhat.conf`.

**Why `validate: sshd -t`:** Ansible tests the new file before it replaces the old one. A mistake stops the playbook instead of locking everyone out.

## 3. Accounts and passwords

| Setting | Value | PCI DSS 4.0.1 |
|---|---|---|
| Password length | 14 characters of 4 kinds | 8.3.6 asks for 12 |
| Old passwords | the last 24 cannot be used again | 8.3.7 asks for 4 |
| Lockout | after 5 wrong attempts, for 30 minutes | 8.3.4 allows up to 10 |
| Password age | 90 days for new users | 8.3.9 |
| Idle shell | closed after 15 minutes | 8.2.8 |

**Why `authselect`:** it owns the files in `/etc/pam.d` and overwrites manual changes, so the role chooses a profile instead of editing them.

## 4. Kernel, SELinux and firewall

| Setting | Why |
|---|---|
| telnet, ftp and tftp are removed | They send passwords in clear text. PCI DSS 2.2.4 allows only what is needed |
| Unused kernel modules are disabled (USB storage, FireWire, rare protocols) | Code that cannot be loaded cannot be attacked |
| Kernel parameters: no routing, no ICMP redirects, hidden kernel addresses | The server accepts and shows only what it needs to |
| `kernel.panic = 10` | After a kernel crash the server reboots by itself in 10 seconds instead of hanging |
| SELinux stays in enforcing | A compromised service is limited to its own files |
| firewalld: HTTP for everyone, SSH only from `ctrl` | Everything else is rejected |
| No core dumps | They can contain passwords or card data from memory |

**Why the sysctl file is called `90-baseline.conf`:** here the last value wins, the opposite of sshd, so it must be read after the others.

## 5. Logs and audit

| Setting | Why |
|---|---|
| Audit rule for every command that a person runs as root | PCI DSS 10.2.1.2. The record keeps the name of the person even after `sudo` |
| Audit rules for users, sudo, SSH, the clock, kernel modules and the audit itself | An attacker changes these to stay on a server or to hide |
| `Storage=persistent` for journald | The journal survives a reboot. By default it is only in memory |
| Only root can read the scheduled jobs | They run as root |

## 6. Running it

```
ansible-playbook baseline.yml --check --diff --limit node2
ansible-playbook baseline.yml --limit node2
ansible-playbook baseline.yml
```

**Why one server first:** a mistake in SSH or the firewall locks out one machine, not all of them.

## 7. Checking the result

| Command | Expected |
|---|---|
| `ansible web -a getenforce` | `Enforcing` |
| `ansible web -b -a "firewall-cmd --list-all"` | only `http` and the SSH rule for 192.168.56.10 |
| `ansible web -b -a "sysctl kernel.panic kernel.kptr_restrict"` | `10` and `2` |
| `ansible web -b -m shell -a "auditctl -l \| wc -l"` | `20` |
| `ssh root@node1` | `Permission denied` |

Who changed the list of users:

```
ssh node1 sudo ausearch --input-logs -k identity --format text | tail -3
```

**Why `changed=0` is not enough:** it proves that the files are in place, not that the services have loaded them. Handlers run last. If a run stops halfway, the new file is on disk but not active, and the next run does not call the handler again.

## 8. Rebuilding a server

A new or broken server gets the same state with one command:

```
ansible-playbook web.yml baseline.yml --limit node1
```

From a clean Rocky Linux 9 it took 1 minute and 4 seconds.
