# Project map

Which YAML file needs which. Read it from left to right, starting from the playbooks that are run by hand.

```mermaid
flowchart LR
    site["site.yml"] -- 2 --> web["web.yml"]
    site -- 1 --> baseline["baseline.yml"]
    baseline --> bmain
    web -.-> vars
    sudo -.-> secrets

    subgraph RB["roles/baseline"]
        bmain["tasks/main.yml"] -- 5 --> sudo["tasks/sudo.yml"]
        bmain -- 2 --> accounts["tasks/accounts.yml"]
        bmain -- 1 --> ssh["tasks/ssh.yml"]
        bmain -- 3 --> system["tasks/system.yml"]
        bmain -- 4 --> logging["tasks/logging.yml"]
        bmain -- 6 --> permissions["tasks/permissions.yml"]
        accounts -.-> bdef["defaults/main.yml"]
        ssh -.-> bdef
        system -.-> bdef
        ssh -.-> handlers["handlers/main.yml"]
        system -.-> handlers
        logging -.-> handlers
    end

    subgraph GV["inventory/group_vars/web"]
        vars["vars.yml"]
        secrets["secrets.yml"] -.-> vault["vault.yml"]
    end

    patching["patching.yml"] --> pmain
    audit["audit.yml"] ~~~ pmain

    subgraph RP["roles/patching"]
        pmain["tasks/main.yml"] -- before and after --> health["tasks/health.yml"]
        pmain -.-> pdef["defaults/main.yml"]
        health -.-> pdef
    end

    classDef run fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef task fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef value fill:#FAEEDA,stroke:#854F0B,color:#412402
    class site,baseline,web,patching,audit run
    class bmain,ssh,accounts,system,logging,permissions,sudo,handlers,pmain,health task
    class bdef,pdef,vars,secrets,vault value
    style RB fill:transparent,stroke:#8b949e
    style RP fill:transparent,stroke:#8b949e
    style GV fill:transparent,stroke:#8b949e
```

| Sign | Meaning |
|---|---|
| Solid arrow | Runs the other file. The numbers show the order |
| Dotted arrow | Takes values from it, or triggers a handler in it |
| Purple | Playbooks |
| Green | Tasks and handlers of the roles |
| Orange | Values |

**Why the values are in separate files:** the tasks stay the same for every server and only the values change. The same role can be used in another environment without touching its code.

## What every playbook reads

| File | What it gives |
|---|---|
| `ansible.cfg` | Where the inventory and the vault password are, and the SSH settings |
| `inventory/hosts.ini` | The servers in the group `web` |
| `inventory/group_vars/web/` | The values for this group, including the sudo password from `vault.yml` |

`requirements.yml` lists the collection `ansible.posix`. It is installed once with `ansible-galaxy`, before the first run.

## Templates and other files

| YAML file | Uses |
|---|---|
| `web.yml` | `templates/index.html.j2`, `templates/lab.conf.j2`, `files/lab.crt`, `files/lab.key.vault` |
| `roles/baseline/tasks/ssh.yml` | `roles/baseline/templates/sshd.conf.j2` |
| `roles/baseline/tasks/logging.yml` | `roles/baseline/files/audit.rules` |
| `roles/patching/tasks/health.yml` | `files/lab.crt`, to check the certificate of the site |
| `audit.yml` | No other file of the project. It downloads Lynis and saves the results in `reports/`, which is not in git |
