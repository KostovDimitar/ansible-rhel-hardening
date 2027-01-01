# Patching: updates without stopping the site

`patching.yml` installs the updates on one server at a time, reboots it only when that is needed, and stops at the first server that is not healthy.

## 1. Files

```
patching.yml                  one server at a time
roles/patching/
├── defaults/main.yml         what to check, and all updates or only security updates
└── tasks/
    ├── main.yml              the update
    └── health.yml            the health check, used before and after the update
```

## 2. How it works

| Step | Why |
|---|---|
| `serial: 1` | The other server keeps serving the site |
| Health check before | A server that is already broken is not touched |
| The update runs in the background (`async`) | It runs on the server itself, so a lost connection to `ctrl` cannot stop it halfway |
| `needs-restarting -r` | Reboots only after updates that need it, such as a new kernel or glibc |
| Health check after | The services must run and the page must answer over HTTPS before the next server starts. An expired or wrong certificate also counts as a failure |

**Why the run stops at the first failure:** with `serial: 1` a failed server ends the playbook, so a bad update reaches one server and not all of them.

**Why every service is checked separately:** `systemctl is-active` with several names succeeds when any one of them is running.

## 3. Running it

```
ansible-playbook patching.yml --check
ansible-playbook patching.yml
ansible-playbook baseline.yml
```

**Why `baseline.yml` after every update:** a package can bring back its own settings or permissions, and the role puts the baseline back.

An urgent fix, only security updates:

```
ansible-playbook patching.yml -e patching_security_only=true
```

**Why two modes:** PCI DSS 6.3.3 asks for critical patches within one month. A monthly run installs everything, and the second mode is for a fix that cannot wait.

Watching the site from a second terminal:

```
while true; do echo "$(date +%T)  node1: $(curl -s --cacert files/lab.crt -o /dev/null -m 1 -w '%{http_code}' https://node1)  node2: $(curl -s --cacert files/lab.crt -o /dev/null -m 1 -w '%{http_code}' https://node2)"; sleep 2; done
```

A server shows `000` while it reboots and then returns to `200`.

## 4. Result

| | Before | After |
|---|---|---|
| Security updates waiting on each server | 36, of them 2 critical | 0 |
| Kernel | 5.14.0-741.22.1 | 5.14.0-741.38.1 |

The run took about 30 minutes for both servers. `baseline.yml` changed nothing afterwards.

## 5. Proving that it stops

```
ansible node1 -b -a "systemctl stop nginx"
ansible-playbook patching.yml
ansible-playbook web.yml
```

The second command fails on `node1` and never starts `node2`. The third one starts nginx again.

## 6. When something goes wrong

| Case | What to do |
|---|---|
| The playbook stops at a server | The servers after it are untouched. Repair that server and run the playbook again |
| The internet connection is lost | Run it again. dnf installs nothing before all packages are downloaded, and finished servers report `changed=0` |
| An update breaks a service | `sudo dnf history undo last` brings back the previous packages, if they are still in the repository. A company keeps its own mirror for this reason |
| The new kernel does not start | Choose the previous kernel in the boot menu. The system keeps the last three |
