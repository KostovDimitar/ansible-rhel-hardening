# Ansible Vault and HTTPS

The passwords and the private key of the site are in the repository, but encrypted. Only `ctrl` can open them.

## 1. What is where

| File | Content | In git |
|---|---|---|
| `.vault_pass` | The password that opens everything else | No, only on `ctrl` and in a password manager |
| `inventory/group_vars/web/vault.yml` | Passwords of `ansible` and `root` on the servers | Yes, encrypted with AES-256 |
| `inventory/group_vars/web/secrets.yml` | The names of the secrets and who uses them, without the values | Yes |
| `files/lab.key.vault` | The private key of the site | Yes, encrypted with AES-256 |
| `files/lab.crt` | The certificate, which is public | Yes |

**Why `secrets.yml` is separate:** in an encrypted file nobody can search for a variable or review a change. Here the names are readable and only the values are hidden.

**Why this matters for PCI DSS:** requirement 8.6.2 does not allow passwords of system accounts to be written in scripts and configuration files.

## 2. Creating the secrets

The password of the vault:

```
openssl rand -base64 32 > .vault_pass
chmod 600 .vault_pass
git check-ignore .vault_pass
```

The last command must print `.vault_pass`, which means that git ignores it.

Random passwords for the servers:

```
printf -- '---\nvault_ansible_password: "%s"\nvault_root_password: "%s"\nvault_password_salt: "%s"\n' $(openssl rand -hex 12) $(openssl rand -hex 12) $(openssl rand -hex 8) | ansible-vault encrypt --output inventory/group_vars/web/vault.yml
```

The key and the certificate:

```
openssl req -x509 -newkey rsa:3072 -noenc -days 365 -subj "/CN=lab" -addext "subjectAltName=DNS:node1,DNS:node2,IP:192.168.56.11,IP:192.168.56.12" -keyout /dev/stdout -out files/lab.crt | ansible-vault encrypt --output files/lab.key.vault
```

**Why through a pipe:** the secrets go straight into the vault and are never on the disk in plain text.

## 3. sudo with a password

| Choice | Why |
|---|---|
| sudo asks for a password, and Ansible reads it from the vault | A stolen SSH key alone is not enough to become root |
| `no_log: true` | The passwords do not appear on the screen, not even with `-vvv` |
| The same salt every time | The same password gives the same hash, so the second run reports `changed=0` |
| `rounds=65536` | Guessing a password from a stolen hash takes much longer |
| `NOPASSWD` is removed only if the vault has a password | Otherwise nobody could become root any more |

## 4. HTTPS

| Choice | Why |
|---|---|
| HTTP returns `301` to HTTPS | Nobody stays on the unencrypted address by accident |
| Only TLS 1.2 and 1.3 | The older versions are no longer considered secure |
| `ssl_ciphers PROFILE=SYSTEM` | The ciphers come from the system-wide policy of RHEL and change in one place |
| `Strict-Transport-Security` | The browser remembers that the site is only on HTTPS |
| `no_log` and `diff: false` on the key | The key does not appear on the screen |

The certificate is signed by the lab itself, so browsers show a warning. In production it comes from a certificate authority. PCI DSS 4.2.1 asks for trusted certificates that have not expired.

## 5. Checking the result

| Command | Expected |
|---|---|
| `ansible web -b -a whoami` | `root`, with the password from the vault |
| `ssh node1 sudo -n whoami` | `sudo: a password is required` |
| `curl -I http://node1` | `301` |
| `curl --cacert files/lab.crt https://node1` | the page |
| `curl https://node1` | an error, because nobody vouches for the certificate |
| `git show HEAD:files/lab.key.vault \| head -1` | `$ANSIBLE_VAULT;1.1;AES256` |

## 6. Everyday work

Reading and editing the secrets:

```
ansible-vault view inventory/group_vars/web/vault.yml
ansible-vault edit inventory/group_vars/web/vault.yml
```

Changing the password of the vault, for example when someone leaves the team:

```
openssl rand -base64 32 > new.key
ansible-vault rekey --new-vault-password-file new.key inventory/group_vars/web/vault.yml files/lab.key.vault
mv new.key .vault_pass
```

Renewing the certificate: create the key and the certificate again, then run `ansible-playbook web.yml`.

Changing the passwords of the servers: put the new ones in the vault and give the old one once.

```
ansible-playbook baseline.yml --tags sudo -e ansible_become_password='<old password>'
ansible-playbook baseline.yml --tags sudo
```

The first run stops right after the change, because the old password is no longer valid. The second run finishes the work.

**In production** the password of the vault is not a file on a server. It comes from a central secret store or from the CI system, which also records who used it.
