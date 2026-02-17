# Git and Linux SSH Script Lab

## Overview
This lab covers version control with Git and SSH hardening through scripting. The goal is to manage configurations across multiple systems (docker01, web01, mgmt01) using Git repositories, and create a script that automates secure SSH user creation with key-based authentication.

---

## Part 1: Git Setup and Configuration

### Installing Git on docker01
```bash
sudo apt update
sudo apt install git -y
```

### Cloning the Repository
```bash
git clone https://github.com/yourusername/SYS-265.git
cd SYS-265
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Directory Structure
Organize your repository to capture configuration files:
```
SYS-265/
├── linux/
│   ├── docker01/
│   └── web01/
│   
├── windows/
│   └── mgmt01/
└── README.md
```

### Git Workflow Commands
```bash
# Stage changes
git add .

# Commit with message
git commit -m "Added configuration files"

# Push to remote
git push origin main
```

### Recovering Deleted Files
If you accidentally delete a file locally:
```bash
git checkout README.md
```

### Syncing Repositories (Git Pull)
When another system pushes changes, sync with:
```bash
git pull origin main
```

---

## Part 2: SSH Hardening

### Generating RSA Key Pair on web01
```bash
ssh-keygen -t rsa -b 4096
```
- When prompted for passphrase, press Enter (no passphrase for this lab)
- This creates `~/.ssh/id_rsa` (private key) and `~/.ssh/id_rsa.pub` (public key)

>  **Security Note:** Never commit private keys to a repository. Only the public key (`id_rsa.pub`) should be stored in Git.

### Copying Public Key to Repository
```bash
cp ~/.ssh/id_rsa.pub ~/SYS-265/linux/web01/
cd ~/SYS-265
git add .
git commit -m "Added web01 public key"
git push origin main
```

---

## Part 3: Secure SSH Script

### Manual User Creation Process
Before scripting, understand the manual steps to create a passwordless SSH user:

1. Create user with home directory
2. Lock the password (prevents password-based login)
3. Create `.ssh` directory with proper permissions
4. Add the public key to `authorized_keys`
5. Set correct ownership and permissions

### The secure-ssh.sh Script

```bash
#!/bin/bash

# secure-ssh.sh
# Creates a user with SSH key-based authentication only (no password login)
# Usage: ./secure-ssh.sh <username>

# Check if username parameter was provided
if [ -z "$1" ]; then
    echo "Usage: ./secure-ssh.sh <username>"
    exit 1
fi

USERNAME=$1

# Create user with home directory and bash shell
sudo useradd -m -s /bin/bash "$USERNAME"

# Lock the password (user cannot login with password)
sudo passwd -l "$USERNAME"

# Create .ssh directory
sudo mkdir -p /home/$USERNAME/.ssh

# Set ownership on .ssh directory
sudo chown -R $USERNAME:$USERNAME /home/$USERNAME/.ssh

# Set permissions on .ssh directory (700 = owner read/write/execute only)
sudo chmod 700 /home/$USERNAME/.ssh

# Copy the public key from web01 (stored in repo)
sudo cp ~/SYS-265/linux/web01/id_rsa.pub /home/$USERNAME/.ssh/authorized_keys

# Set permissions on authorized_keys (600 = owner read/write only)
sudo chmod 600 /home/$USERNAME/.ssh/authorized_keys

# Set ownership on authorized_keys
sudo chown $USERNAME:$USERNAME /home/$USERNAME/.ssh/authorized_keys

echo "User $USERNAME created with SSH key authentication only"
```

### Running the Script
```bash
# Make executable
chmod +x secure-ssh.sh

# Run with username parameter
./secure-ssh.sh testuser12
```

### Testing Passwordless SSH Login
From web01:
```bash
ssh testuser12@docker01-yourname
```
You should connect without being prompted for a password.

---

## Key Concepts

### Why Lock the Password?
The command `passwd -l` locks the user's password, which:
- Prevents anyone from logging in with a password
- Forces SSH key-based authentication
- Improves security by eliminating password-based attacks

### SSH Directory Permissions
| Path | Permission | Meaning |
|------|------------|---------|
| `~/.ssh/` | 700 | Only owner can read/write/access |
| `~/.ssh/authorized_keys` | 600 | Only owner can read/write |

These permissions are critical—SSH will refuse to work if permissions are too open.

### PermitRootLogin Setting
The `/etc/ssh/sshd_config` file controls SSH behavior. The `PermitRootLogin` setting:
- `no` - Root cannot SSH in at all
- `prohibit-password` - Root can only use key-based auth (Ubuntu default)
- `yes` - Root can use password (insecure)

Ubuntu defaults to `prohibit-password`, which is secure for this lab.

---
## My Thoughts

This lab was quite interesting, it is really cool how I can create a script and then push it to GitHub, then pull it on to another device, something I have noticed in recent labs is the idea of automation in the world of cyber security, making the technology work for you instead of you working for it. I definitely will use the information that I learned in this lab in future labs to make it easier for me. I also liked working with scripts a lot because right now they are a little confusing but I am starting to grasp the concept of how they work.

## References
- [SSH Key Authentication](https://www.ssh.com/academy/ssh/public-key-authentication)
- [Git Documentation](https://git-scm.com/doc)
- [Ubuntu SSH Server Configuration](https://ubuntu.com/server/docs/service-openssh)
