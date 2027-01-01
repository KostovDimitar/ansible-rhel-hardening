# Lab: Rocky Linux 9 and Ansible

Three virtual machines on a single computer. Ansible on `ctrl` manages `node1` and `node2`, which are used to practice hardening and patching for a RHEL environment.

## 1. Layout

```
          Windows (VS Code, SSH)  192.168.56.1
                          |
  ===== Host-only network 192.168.56.0/24 (enp0s8) =====
        |                 |                 |
    ctrl .10          node1 .11         node2 .12
        |                 |                 |
       NAT               NAT               NAT       (enp0s3)
        |                 |                 |
  ====================== internet ======================
```

| Machine | IP on `enp0s8` | Role | RAM / CPU / disk |
|---|---|---|---|
| `ctrl` | 192.168.56.10 | Ansible control node | 2 GB / 2 / 20 GB |
| `node1` | 192.168.56.11 | managed node | 2 GB / 1 / 20 GB |
| `node2` | 192.168.56.12 | managed node | 2 GB / 1 / 20 GB |

**Why two network adapters:** NAT gives internet access for packages, but it is separate for each machine, so the machines cannot see each other through it. Host-only is a shared network with static addresses that carries SSH and Ansible traffic. A dedicated management network in production follows the same logic.

**Why Rocky Linux:** it is compatible with RHEL 9, with the same commands and packages and no subscription.

## 2. Preparing Windows

1. VirtualBox 7.2, switched to Expert (File → Preferences). Basic mode hides the second network adapter.
2. Host-only network: File → Tools → Network → Host-only Networks, adapter `VirtualBox Host-Only Ethernet Adapter` with address `192.168.56.1/24`.
3. `Rocky-9.9-x86_64-minimal.iso`, verified against the published checksum:

```
certutil -hashfile Rocky-9.9-x86_64-minimal.iso SHA256
curl.exe -sL https://download.rockylinux.org/pub/rocky/9/isos/x86_64/Rocky-9.9-x86_64-minimal.iso.CHECKSUM
```

```
56772c6c07464ea8e55b64cb5ec2448d16e1b4673b8041678dacfd540131401c
```

**Why verify the checksum:** it shows that the file was downloaded without damage and matches the one published by Rocky.

**Why minimal:** fewer packages mean less to patch and less to attack. PCI DSS 2.2.4 asks for the same thing: only necessary services enabled.

## 3. The `ctrl` machine

### VirtualBox settings

| Field | Value |
|---|---|
| OS / Distribution / Version | Linux / Red Hat / Red Hat 9.x (64-bit) |
| Proceed with Unattended Installation | off |
| Base Memory / Number of CPUs | 2048 MB / 2 |
| Disk | 20 GB, dynamically allocated |
| Adapter 1 | NAT |
| Adapter 2 | Host-only Adapter |

### Installation

| Screen | Choice |
|---|---|
| Language / time zone | English (United States) / Europe/Sofia |
| Installation Destination | Automatic |
| KDUMP | disabled to save RAM |
| Security Profile | none, hardening is done with Ansible |
| Root Password | set, no root password login over SSH |
| User Creation | `ansible`, administrator, with a password |
| `enp0s3` | ON, address from NAT |
| `enp0s8` | ON, Manual, `192.168.56.10/24`, no gateway |
| Host Name | `ctrl` |

**Why root has a password:** to log in from the VirtualBox console if hardening locks SSH.

### After the installation

```
ssh ansible@192.168.56.10
```

```
cat /etc/redhat-release
ip -br addr
sudo dnf install -y tar
```

**Why `tar`:** the minimal installation does not include it, and the VS Code Remote - SSH extension needs it.

## 4. Cloning to `node1` and `node2`

With `ctrl` powered off: right-click → Clone..., Full Clone, Generate new MAC addresses for all network adapters. Each clone gets 1 CPU: Settings → System → Processor → Number of CPUs.

A clone boots with the name and address of `ctrl`. For this reason `ctrl` stays off, the clones are started one at a time, and each one is configured over `ssh ansible@192.168.56.10`.

For `node1`:

```
sudo hostnamectl set-hostname node1 && \
sudo nmcli con mod enp0s8 ipv4.addresses 192.168.56.11/24 && \
sudo truncate -s 0 /etc/machine-id && \
sudo rm -f /etc/ssh/ssh_host_* && \
sudo reboot
```

For `node2`:

```
sudo hostnamectl set-hostname node2 && \
sudo nmcli con mod enp0s8 ipv4.addresses 192.168.56.12/24 && \
sudo truncate -s 0 /etc/machine-id && \
sudo rm -f /etc/ssh/ssh_host_* && \
sudo reboot
```

| Command | Why |
|---|---|
| `hostnamectl set-hostname` | The name tells the machines apart in the prompt and in the logs |
| `nmcli con mod` | Two identical addresses on one network conflict |
| `truncate ... machine-id` | When the file is empty, systemd creates a new ID at the next boot |
| `rm ... ssh_host_*` | A server proves its identity with its host key. New keys are generated at boot, otherwise all three machines would share the same one |

Check that they are different:

```
ssh ansible@192.168.56.10 "hostname; cat /etc/machine-id"
ssh ansible@192.168.56.11 "hostname; cat /etc/machine-id"
ssh ansible@192.168.56.12 "hostname; cat /etc/machine-id"
```

In production the same is done with `virt-sysprep` or `cloud-init`.

## 5. SSH keys and sudo

On `ctrl`, the machine names:

```
printf '192.168.56.10 ctrl\n192.168.56.11 node1\n192.168.56.12 node2\n' | sudo tee -a /etc/hosts
getent hosts node1 node2
```

**Why:** the lab has no DNS, and this allows using `node1` instead of an IP address.

On `ctrl`, the key of the `ansible` user:

```
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N "" -C ansible@ctrl
ssh-copy-id node1
ssh-copy-id node2
```

**Why:** Ansible connects over plain SSH. The private key stays on `ctrl`, the public key goes into `~/.ssh/authorized_keys` on the nodes, and the password is no longer needed. Password login can later be disabled completely.

On `node1` and on `node2`, passwordless sudo:

```
echo 'ansible ALL=(ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/ansible
sudo chmod 0440 /etc/sudoers.d/ansible
sudo visudo -cf /etc/sudoers.d/ansible
```

**Why:** Ansible logs in as `ansible`, but it needs root for packages and configuration. `visudo -cf` checks the file for syntax errors.

## 6. Ansible

Only on `ctrl`:

```
sudo dnf install -y ansible-core
ansible --version
```

**Why only there:** Ansible is agentless. The nodes only need SSH and Python.

Check:

```
ansible all -i node1,node2, -m ping
ansible all -i node1,node2, -b -a "whoami"
```

| Command | Expected result | What it proves |
|---|---|---|
| `-m ping` | `"ping": "pong"` | Ansible logs in with the SSH key and Python works. This is not an ICMP ping |
| `-b -a "whoami"` | `root` | Ansible becomes root through sudo |

`-i node1,node2,` is a temporary inventory. The trailing comma means that these are host names, not a file.

## 7. The `clean` snapshot

Power off from `ctrl`:

```
ssh node1 sudo poweroff
ssh node2 sudo poweroff
sudo poweroff
```

Then for each machine: Snapshots tab → Take... → name `clean`.

**Why:** if hardening locks a machine, restoring it takes seconds. Every demo can start from a clean system.

**Restoring:** power off the machine → Snapshots → select `clean` → Restore...

> **Warning:** restore only `node1` and `node2`. The project lives on `ctrl`, and restoring it to `clean` deletes everything that has not been pushed to GitHub.

## 8. Deliberately left for later

| What | Why |
|---|---|
| `dnf update` has not been run on the nodes | So that the `patching` role has something to update |
| sudo uses `NOPASSWD` | Needed only until the first run. The `baseline` role then sets a new password and sudo starts to ask for it, see [Ansible Vault and HTTPS](07-vault-and-https.md) |
| SSH, firewall and password settings are the defaults | So that Lynis can show the difference before and after hardening |
