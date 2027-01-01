# Web servers: nginx over HTTPS

`web.yml` turns `node1` and `node2` into identical nginx servers. It describes the state the servers should be in, not the steps, so it can be run any number of times.

## 1. Files

```
ansible-rhel-hardening/
├── requirements.yml                       collections the project needs
├── web.yml                                the playbook
├── inventory/group_vars/web/vars.yml      variables for the group web
├── files/
│   ├── lab.crt                            the certificate
│   └── lab.key.vault                      its private key, encrypted
└── templates/
    ├── index.html.j2                      the page
    └── lab.conf.j2                        the nginx configuration
```

**Why variables are in a separate file:** a value is changed in one place and applies to every server in the group. Ansible loads the folder `group_vars/web` by itself because its name matches the group.

## 2. Dependencies

```
ansible-galaxy collection install -r requirements.yml
```

**Why:** `ansible-core` has no firewalld module, it is in the `ansible.posix` collection. The version is pinned to 1.6.1 because Rocky 9 ships `ansible-core` 2.14 and newer releases of the collection require 2.15 or later.

## 3. What the playbook does

| Task | Choice | Why |
|---|---|---|
| Install nginx | `state: present`, not `latest` | Packages must not be updated by surprise. Updates belong to the `patching` role |
| Create the web root | `/var/www/lab` | SELinux labels this path as web content. From another location nginx would return 403 even with correct permissions |
| Deploy the page and the configuration | templates, owner `root`, mode `0644` | One file serves every server. nginx can only read the files, so a compromised nginx cannot change them |
| Deploy the certificate and the key | the key comes from the vault, mode `0600` | Whoever has the key can pretend to be the server, see [Ansible Vault and HTTPS](07-vault-and-https.md) |
| Test the configuration | `nginx -t` | A mistake stops the playbook while nginx keeps working with the old configuration |
| Start nginx now and at boot | `state: started`, `enabled: true` | The site comes back after a reboot |
| Allow HTTP and HTTPS through firewalld | `permanent` and `immediate` | The first keeps the rule after a reboot, the second applies it now |
| Reload nginx (handler) | `reloaded`, not `restarted` | Runs only when something has changed, once, at the end, and does not drop connections |

## 4. Running it

```
ansible-playbook web.yml --syntax-check
ansible-playbook web.yml --check --diff
ansible-playbook web.yml
```

**Why `--check --diff` first:** it shows what would change without touching the servers.

Check the result:

```
curl -I http://node1
curl -I --cacert files/lab.crt https://node1
ansible web -a "ls -Z /var/www/lab"
```

The first command must return `301` with an `https` address. The second must return `200` and say `server: nginx` without a version. The files must carry the label `httpd_sys_content_t`.

## 5. Proving that it is idempotent

The second run in a row must not change anything:

```
PLAY RECAP
node1 : ok=10  changed=0  unreachable=0  failed=0
node2 : ok=10  changed=0  unreachable=0  failed=0
```

Repairing a manual change:

```
ansible node1 -b -m service -a "name=nginx state=stopped"
ansible-playbook web.yml
```

Only `node1` reports `changed=1`. Ansible fixes just the difference, so it also catches manual changes that nobody recorded.

## 6. The handler

| Change in `group_vars/web/vars.yml` | Result |
|---|---|
| `nginx_max_body_size` | `changed=2`: the configuration and the handler that reloads nginx |
| `web_message` | `changed=1`: only the page, nginx is not reloaded |

## 7. Reading failures

`UNREACHABLE` means that the SSH connection failed. `FAILED` means that a task failed. Once the cause is fixed, the playbook is simply run again: finished tasks report `ok` and the rest continues.
