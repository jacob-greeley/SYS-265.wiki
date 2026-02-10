
## Overview

Provisioned a fresh Ubuntu 24.04.2 Server VM as a dedicated Docker host for the `jacob.local` lab environment. This system joins the existing infrastructure alongside `ad01-jacob`, `web01-jacob`, and `nmon01-jacob` on the `10.0.5.0/24` network.

---

## 1. Network Configuration

### Static IP via Netplan

The default config file on a fresh Ubuntu Server cloud-init install is `/etc/netplan/50-cloud-init.yaml`. Edited directly with `nano` because `netplan set` commands were finicky with YAML quoting.

```yaml
# /etc/netplan/50-cloud-init.yaml
network:
  version: 2
  ethernets:
    ens18:
      addresses:
        - 10.0.5.12/24
      nameservers:
        addresses:
          - 10.0.5.5
        search:
          - jacob.local
      routes:
        - to: default
          via: 10.0.5.2
          table: 254
          metric: 100
```

> [!NOTE]
> `gateway4` is deprecated in newer Netplan versions. Use the `routes` block with `to: default` instead.

Applied the configuration:

```bash
sudo netplan generate && sudo netplan apply
```

### Fixing DNS Resolution

After applying Netplan, `/etc/resolv.conf` was empty and DNS resolution failed because `systemd-resolved` wasn't running.

```bash
sudo systemctl enable --now systemd-resolved
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
```

This populated `/etc/resolv.conf` with DNS server `10.0.5.5` and search domain `jacob.local`. A corresponding DNS A record on `10.0.5.5` is still needed for full hostname resolution within the lab.

---

## 2. Hostname and User Setup

### Set Hostname

```bash
sudo hostnamectl set-hostname docker01-jacob
```

Added local hosts entry:

```
# /etc/hosts
10.0.5.12    docker01-jacob    docker01-jacob.jacob.local
```

### Create User and Grant Sudo

```bash
sudo adduser jacob
sudo usermod -aG sudo jacob
```

> [!TIP]
> Ubuntu uses the `sudo` group for admin privileges, while Rocky Linux uses `wheel`.

### Harden SSH

Edited `/etc/ssh/sshd_config`:

```
PermitRootLogin no
```

Then restarted the SSH service:

```bash
sudo systemctl restart sshd
```

---

## 3. Docker Installation (2026 Keyring Method)

### Install Prerequisites and Add Docker Repo

```bash
sudo apt update
sudo apt install ca-certificates curl gnupg

# Add Docker's official GPG key
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Install Docker Engine

```bash
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

### Post-Install — Add User to Docker Group

```bash
sudo usermod -aG docker jacob
# Log out and back in for group change to take effect
```

### Validate Installation

```bash
docker run hello-world
```

---

## 4. Verifying Kernel Sharing

A key Docker concept: containers share the host kernel rather than running their own.

```bash
# Host kernel
uname -r
# Output: 6.8.0-58-generic

# Container kernel
docker run -it --rm ubuntu:latest uname -r
# Output: 6.8.0-58-generic
```

Both return `6.8.0-58-generic`, confirming containers use the host kernel via Linux namespaces and cgroups — they are not full VMs.

---

## 5. Docker Flags Learned

| Flag | Purpose                                                      |
|------|--------------------------------------------------------------|
| `-P` | Publishes all exposed ports to random high ports on the host |
| `-d` | Runs container in detached (background) mode                 |

---

## 6. WordPress + MariaDB Stack (Docker Compose)

### Compose File

Created `~/wordpress/compose.yaml`:

```yaml
# ~/wordpress/compose.yaml
services:
  db:
    image: mariadb:latest
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppass
    volumes:
      - db_data:/var/lib/mysql

  wordpress:
    image: wordpress:latest
    restart: always
    depends_on:
      - db
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppass
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wp_data:/var/www/html

volumes:
  db_data:
  wp_data:
```

> [!WARNING]
> Docker Compose requires strict 2-space YAML indentation. Tabs or inconsistent spacing will cause "must be a mapping" errors.

### Deploy and Validate

```bash
cd ~/wordpress
docker compose up -d
```

WordPress is now accessible at **http://10.0.5.12:8080** with the preconfigured MariaDB backend.

---

## Lab Infrastructure Summary

| Host                 | IP                    | Role                                        |
|----------------------|-----------------------|---------------------------------------------|
| `ad01-jacob`         | `10.0.5.x`            | Active Directory Domain Controller          |
| `web01-jacob`        | `10.0.5.x`            | IIS / Apache Web Server                     |
| `nmon01-jacob`       | `10.0.5.x`            | Monitoring (Grafana/Loki/Alloy)             |
| **`docker01-jacob`** | **`10.0.5.12`**       | **Docker Host (Ubuntu 24.04.2)**            |

All hosts follow the `*-jacob.jacob.local` naming convention with consistent `10.0.5.0/24` addressing and DNS resolution through `10.0.5.5`.
