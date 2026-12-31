# Лаборатория: Rocky Linux 9 и Ansible

Три виртуални машини на един компютър. От `ctrl` Ansible управлява `node1` и `node2`, върху които се упражняват hardening и patching за RHEL среда.

## 1. Схема

```
          Windows (VS Code, SSH)  192.168.56.1
                          |
  ====== Host-only мрежа 192.168.56.0/24 (enp0s8) ======
        |                 |                 |
    ctrl .10          node1 .11         node2 .12
        |                 |                 |
       NAT               NAT               NAT       (enp0s3)
        |                 |                 |
  ====================== интернет ======================
```

| Машина | IP на `enp0s8` | Роля | RAM / CPU / диск |
|---|---|---|---|
| `ctrl` | 192.168.56.10 | Ansible control node | 2 GB / 2 / 20 GB |
| `node1` | 192.168.56.11 | управлявана | 2 GB / 2 / 20 GB |
| `node2` | 192.168.56.12 | управлявана | 2 GB / 2 / 20 GB |

**Защо два мрежови адаптера.** NAT дава изход към интернет за пакетите, но е отделен за всяка машина и през него те не се виждат една друга. Host-only е обща мрежа със статични адреси, по която минават SSH и Ansible. Същата логика има отделната management мрежа в production.

**Защо Rocky Linux.** Съвместим е с RHEL 9: същите команди и пакети, без лиценз.

## 2. Подготовка на Windows

1. VirtualBox 7.2, превключен на Expert (File → Preferences). В Basic вторият мрежов адаптер е скрит.
2. Host-only мрежа: File → Tools → Network → Host-only Networks, адаптер `VirtualBox Host-Only Ethernet Adapter` с адрес `192.168.56.1/24`.
3. `Rocky-9.9-x86_64-minimal.iso`, проверен срещу публикувания хеш:

```
certutil -hashfile Rocky-9.9-x86_64-minimal.iso SHA256
curl.exe -sL https://download.rockylinux.org/pub/rocky/9/isos/x86_64/Rocky-9.9-x86_64-minimal.iso.CHECKSUM
```

```
56772c6c07464ea8e55b64cb5ec2448d16e1b4673b8041678dacfd540131401c
```

**Защо проверка на хеша.** Показва, че файлът е свален без повреда и съвпада с публикувания от Rocky.

**Защо minimal.** По-малко пакети значи по-малко за обновяване и по-малко за атакуване. PCI DSS 2.2.4 иска същото: да работят само нужните услуги.

## 3. Машината `ctrl`

### Настройки във VirtualBox

| Поле | Стойност |
|---|---|
| OS / Distribution / Version | Linux / Red Hat / Red Hat 9.x (64-bit) |
| Proceed with Unattended Installation | изключено |
| Base Memory / Number of CPUs | 2048 MB / 2 |
| Диск | 20 GB, динамичен |
| Adapter 1 | NAT |
| Adapter 2 | Host-only Adapter |

### Инсталация

| Екран | Избор |
|---|---|
| Език / часова зона | English (United States) / Europe/Sofia |
| Installation Destination | Automatic |
| KDUMP | изключен, за да пести RAM |
| Security Profile | без профил, hardening-ът се прави с Ansible |
| Root Password | зададена, без root вход през SSH |
| User Creation | `ansible`, администратор, с парола |
| `enp0s3` | ON, адрес от NAT |
| `enp0s8` | ON, Manual, `192.168.56.10/24`, без gateway |
| Host Name | `ctrl` |

**Защо root има парола.** За вход от конзолата на VirtualBox, ако hardening-ът заключи SSH.

### След инсталацията

```
ssh ansible@192.168.56.10
```

```
cat /etc/redhat-release
ip -br addr
sudo dnf install -y tar
```

**Защо `tar`.** Липсва в minimal, а разширението Remote - SSH на VS Code има нужда от него.

## 4. Клониране на `node1` и `node2`

При изключен `ctrl`: десен бутон → Clone..., Full Clone, Generate new MAC addresses for all network adapters.

Клонингът тръгва с името и адреса на `ctrl`. Затова `ctrl` остава изключен, клонингите се пускат един по един и всеки се настройва през `ssh ansible@192.168.56.10`.

За `node1`:

```
sudo hostnamectl set-hostname node1 && \
sudo nmcli con mod enp0s8 ipv4.addresses 192.168.56.11/24 && \
sudo truncate -s 0 /etc/machine-id && \
sudo rm -f /etc/ssh/ssh_host_* && \
sudo reboot
```

За `node2`:

```
sudo hostnamectl set-hostname node2 && \
sudo nmcli con mod enp0s8 ipv4.addresses 192.168.56.12/24 && \
sudo truncate -s 0 /etc/machine-id && \
sudo rm -f /etc/ssh/ssh_host_* && \
sudo reboot
```

| Команда | Защо |
|---|---|
| `hostnamectl set-hostname` | По името машините се различават в промпта и в логовете |
| `nmcli con mod` | Два еднакви адреса в една мрежа си пречат |
| `truncate ... machine-id` | При празен файл systemd създава нов идентификатор при следващия boot |
| `rm ... ssh_host_*` | С host ключа сървърът доказва кой е. При boot се генерират нови, иначе трите машини щяха да имат един и същ |

Проверка, че са различни:

```
ssh ansible@192.168.56.10 "hostname; cat /etc/machine-id"
ssh ansible@192.168.56.11 "hostname; cat /etc/machine-id"
ssh ansible@192.168.56.12 "hostname; cat /etc/machine-id"
```

В production същото се прави с `virt-sysprep` или `cloud-init`.

## 5. SSH ключове и sudo

На `ctrl`, имената на машините:

```
printf '192.168.56.10 ctrl\n192.168.56.11 node1\n192.168.56.12 node2\n' | sudo tee -a /etc/hosts
getent hosts node1 node2
```

**Защо.** В лабораторията няма DNS, а така се пише `node1` вместо IP.

На `ctrl`, ключът на потребителя `ansible`:

```
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N "" -C ansible@ctrl
ssh-copy-id node1
ssh-copy-id node2
```

**Защо.** Ansible влиза през обикновен SSH. Частният ключ остава на `ctrl`, публичният отива в `~/.ssh/authorized_keys` на node-овете и паролата вече не е нужна. Така по-късно входът с парола може да се забрани изцяло.

На `node1` и на `node2`, sudo без парола:

```
echo 'ansible ALL=(ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/ansible
sudo chmod 0440 /etc/sudoers.d/ansible
sudo visudo -cf /etc/sudoers.d/ansible
```

**Защо.** Ansible влиза като `ansible`, но за пакети и конфигурация му трябва root. `visudo -cf` хваща грешка във файла, преди тя да счупи sudo.

## 6. Ansible

Само на `ctrl`:

```
sudo dnf install -y ansible-core
ansible --version
```

**Защо само там.** Ansible е без агент. На node-овете им стигат SSH и Python.

Проверка:

```
ansible all -i node1,node2, -m ping
ansible all -i node1,node2, -b -a "whoami"
```

| Команда | Очакван резултат | Какво доказва |
|---|---|---|
| `-m ping` | `"ping": "pong"` | Влиза по SSH с ключа и Python работи. Не е ICMP ping |
| `-b -a "whoami"` | `root` | Става root през sudo |

`-i node1,node2,` е временен inventory. Запетаята накрая казва, че това са имена, а не файл.

## 7. Snapshot `clean`

Изключване от `ctrl`:

```
ssh node1 sudo poweroff
ssh node2 sudo poweroff
sudo poweroff
```

После за всяка машина: раздел Snapshots → Take... → име `clean`.

**Защо.** Ако hardening-ът заключи машина, връщането отнема секунди. Всяко демо може да започне от чиста система.

**Връщане:** изключи машината → Snapshots → избери `clean` → Restore...

> **Внимание:** връщаме само `node1` и `node2`. Проектът живее на `ctrl` и връщането му към `clean` трие всичко, което не е качено в GitHub.


## 8. Нарочно оставено за по-късно

| Какво | Защо |
|---|---|
| На node-овете не е пускан `dnf update` | За да има role `patching` какво да обновява |
| sudo е с `NOPASSWD` | Временно. CIS препоръчва sudo да иска парола, затова тя ще отиде в Ansible Vault |
| SSH, firewall и пароли са с настройките по подразбиране | За да покаже Lynis разликата преди и след hardening-а |
