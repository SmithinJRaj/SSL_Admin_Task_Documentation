# Smithin's SSL Admin Task Documentation

## 1. Initial Setup

### 1. Create an Ubuntu VM in Azure
I first started by making a VM in Azure using the nitc student pack offer. 

![alt text](screenshot_1775322504.png)

*My VM's specifications*

### 2. System Updates and Security
To update system packages we do
```bash
sudo apt update
sudo apt upgrade -y
```

to setup unattended-upgrades we do
```bash
sudo apt install unattended-upgrades -y
```
To enable the service
```bash
sudo dpkg-reconfigure -plow unattended-upgrades
```

To allow both general and security update we add the below instruction to /etc/apt/apt.conf.d/50unattended-upgrades
```bash
"${distro_id}:${distro_codename}";
"${distro_id}:${distro_codename}-security";
```
## 2. Enhanced SSH Security

### 1. SSH Configuration
In /etc/ssh/sshd_config we add these
```bash
PermitRootLogin no #(Disables direct root access)
PasswordAuthentication no #(Disables all password logins)
PubkeyAuthentication yes #(Enables SSH key logins) This is yes by default anyway
```
We are not going to do the restricted IP for SSH access since we may get locked out of this due to Ip not being static

We now setup fail2ban

To install fail2ban we use
```bash
sudo apt install fail2ban -y
```

Now we create a local config for this in /etc/fail2ban/jail.local
```bash
[sshd]
enabled = true
port = 22
logpath = /var/log/auth.log
filter = sshd-local
maxretry = 3
bantime = 600
findtime = 600
ignoreip = 127.0.0.1 117.250.237.122
```

And then start the service
```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

I also created a custom filter for fail2ban that detects if the person used a fake username to login. Its in file /etc/fail2ban/filter.d/sshd-local.conf

```bash
[Definition]
failregex = ^.*Invalid user .* from <HOST>.*$
ignoreregex =
```

The custom filter searches /var/log/auth.log and detects if a fake user is trying to login, after 3 tries the fail2ban bans them.

## 3. Firewall and Network Security 

### 1. Firewall Configuration

We first add Port 2222 to /etc/ssh/sshd_config

then restart the service using
```bash
sudo systemctl restart ssh
```

we first setup ufw using these
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

then allow essential ports
```bash
sudo ufw allow 2222/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

For the ufw to log attempts on it, we do
```bash
sudo ufw logging on
```
Log setting is low by default

Now we enable the ufw using
```bash
sudo ufw enable
```
![alt text](screenshot_1775327712.png)

*Note: I have allowed port 22 since the hostel wifi blocks port 2222 and its a hassle to do this tasks purely on cellular netowrk. Rest of the port is the result of coming tasks*

![alt text](screenshot_1775327695.png)

## 4. User and Permission Management

### 1. User Setup

To create the users and make sure they only have access to their own home directory we use
```bash
sudo adduser exam_1
sudo adduser exam_2
sudo adduser exam_3
sudo chmod 700 /home/exam_1
sudo chmod 700 /home/exam_2
sudo chmod 700 /home/exam_3
```

Now we create he examadmin and mgive it root privilege
```bash
sudo adduser examadmin
sudo usermod -aG sudo examadmin
```
Examaudit part is tricky, We use acl instead of going through the hassle of adding examaudit to every group

To install acl, create examaudit and assign read only permission as default we do this
```bash
sudo apt install acl -y
sudo adduser examaudit
sudo setfacl -R -m u:examaudit:r-x /home
sudo setfacl -d -m u:examaudit:r-x /home
```
### 2. Home Directory Security

We have already done it, But to make it sure only users can access their home directory, and examaudit has its own access we do this

```bash
sudo chmod 700 /home/exam_1
sudo chmod 700 /home/exam_2
sudo chmod 700 /home/exam_3
sudo chmod 700 /home/examadmin
sudo setfacl -m u:examaudit:r-x /home/exam_1
sudo setfacl -m u:examaudit:r-x /home/exam_2
sudo setfacl -m u:examaudit:r-x /home/exam_3
```

To setup disk quota, We first install linux-modules-extra
```bash
sudo apt install linux-modules-extra-$(uname -r)
```

Then we add usrquota and grpquota in the mount options for / in /etc/fstab

Then we apply the mount changes using
```bash
sudo mount -o remount /
```

Then we initialize quota files
```bash
sudo quotacheck -cgm /
sudo quotaon -v /
```

Then we apply the limit to the user using
```bash
sudo setquota -u exam_1 51200 61440 0 0 /
sudo setquota -u exam_2 51200 61440 0 0 /
sudo setquota -u exam_3 51200 61440 0 0 /
```

### 3. Backup Script

We prepare the the backup folder for the script
```bash
sudo mkdir -p /var/backups/exam_users
sudo chown examadmin:examadmin /var/backups/exam_users
sudo chmod 700 /var/backups/exam_users
```

Now we create the backup script in /usr/local/bin/exam_backup.sh

```bash
#!/bin/bash
# Exit immediately if a command exits with a non-zero status
set -e

BACKUP_DIR="/var/backups/exam_users"
DATE=$(date +%F)

# Loop through all users starting with 'exam_'
for user in $(getent passwd | cut -d: -f1 | grep '^exam_'); do
    # Use -C to change directory to /home and then grab the user folder
    # This prevents the "Removing leading /" warning in your logs
    tar -czf "$BACKUP_DIR/${user}_$DATE.tar.gz" -C /home "$user"
done

# Final safety check: ensure the new files are only readable by examadmin
chmod 600 "$BACKUP_DIR"/*.tar.gz
```

now we set the permissions for the script file

```bash
sudo chown examadmin:examadmin /usr/local/bin/exam_backup.sh
700 /usr/local/bin/exam_backup.sh
```
To make the script run everyday, We use cron

```bash
sudo -u examadmin crontab -e
0 2 * * * /usr/local/bin/exam_backup.sh
```

## 5. Web Server Deployment and Secure Configuration

### 1. Reverse Proxy Configuration
I created a dedicated system user appuser with no sudo access to run the backend applications.
```bash
sudo useradd -r -s /usr/sbin/nologin -m appuser
```
I downloaded the application and its SHA256 signature to verify integrity before execution.
```bash
sudo -u appuser wget https://do.edvinbasil.com/ssl/app -O /home/appuser/app1
sudo -u appuser wget https://do.edvinbasil.com/ssl/app.sha256.sig -O /home/appuser/app1.sig
sha256sum /home/appuser/app1
```
This app requires the Bun runtime. Since I installed Bun under my main user, I moved it to /opt and created a symlink so appuser could access it system-wide.
```bash
sudo mkdir -p /opt/bun
sudo cp -r ~/.bun/* /opt/bun/
sudo ln -sf /opt/bun/bin/bun /usr/local/bin/bun
```
App installation
```bash
sudo -u appuser git clone https://gitlab.com/tellmeY/issslopen.git /home/appuser/issslopen
cd /home/appuser/issslopen
sudo -u appuser bun install
```
I configured Nginx to handle the SSL termination and route traffic to the internal ports (8008 and 3000). I used the ssl-cert-snakeoil for the initial HTTPS setup.

In /etc/nginx/sites-available/default:
```bash
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;
    server_name _;

    ssl_certificate /etc/ssl/certs/ssl-cert-snakeoil.pem;
    ssl_certificate_key /etc/ssl/private/ssl-cert-snakeoil.key;

    # Requirement 1: Should print path: /server1/
    location /server1/ {
        proxy_pass http://127.0.0.1:8008;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Requirement 2: Should print path: /
    location /server2/ {
        proxy_pass http://127.0.0.1:8008/; # The trailing slash strips /server2/
        proxy_set_header Host $host;
    }

    # Requirement 3: Open IsSSLOpen app
    location /sslopen {
        proxy_pass http://127.0.0.1:3000/sslopen;
        proxy_set_header Host $host;
    }
}
```
UFW Rules: I explicitly denied public access to the backend ports.
```bash
sudo ufw deny 8008
sudo ufw deny 3000
sudo ufw allow 443/tcp
```
I added an Inbound Security Rule in the Azure Portal to allow traffic on port 443, ensuring the VM could actually receive HTTPS requests.

To start nginx, we do
```bash
sudo ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

The website is available
[here](https://52.230.96.163/sslopen)

*Note: I have kept the tokens as the same ones as given in gitlab. That is token1 and token2*

### 2. Content Security Policy (CSP)

I chose to implement the CSP at the Nginx Reverse Proxy level rather than the application level. This ensures that the policy is enforced globally across all proxied applications (app1 and app2) from a single point of control.

I added the CSP directive into the Port 443 (HTTPS) server block in /etc/nginx/sites-available/default

```bash
# HTTP to HTTPS Redirect
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    return 301 https://$host$request_uri;
}

# The Main Proxy Block
server {
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;
    server_name _;

    ssl_certificate /etc/ssl/certs/ssl-cert-snakeoil.pem;
    ssl_certificate_key /etc/ssl/private/ssl-cert-snakeoil.key;

    add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inl>

    # Requirement 1: Should print path: /server1/
    location /server1/ {
        proxy_pass http://127.0.0.1:8008;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Requirement 2: Should print path: /
    location /server2/ {
        proxy_pass http://127.0.0.1:3000/; # The trailing slash strips /server2/
        proxy_set_header Host $host;
    }

    # Requirement 3: Open IsSSLOpen app
    location /sslopen {
        proxy_pass http://127.0.0.1:3000/sslopen;
        proxy_set_header Host $host;
    }
}
```

To verify i did this

![alt text](screenshot_1775370853.png)

## 6. Database Security

### 1. Database Setup

I installed MariaDB and ensured the service was persistent across system reboots
```bash
sudo apt update && sudo apt install mariadb-server -y
sudo systemctl enable --n
```
I executed the mysql_secure_installation utility to establish a baseline security posture.

Unix Socket Authentication: Enabled (Y). This ties the DB root access to the OS root user, removing the need for a separate root password and reducing the attack surface.

Anonymous Users: Removed (Y).

Remote Root Login: Disallowed (Y).

Test Database: Removed (Y).

We now create the db

```sql
CREATE DATABASE secure_onboarding;
```
Then we create a dedicated user for it
```sql
CREATE USER 'secure_user'@'localhost' IDENTIFIED BY 'StrongPass@123';
```

Then we tweak its privileges
```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON secure_onboarding.*
TO 'secure_user'@'localhost';
FLUSH PRIVILEGES;
```

To verify I did this

![alt text](screenshot_1775371918.png)

### 2. Database Security

I audited the mysql.user table to identify any unauthorized remote root access points.

```sql
SELECT User, Host FROM mysql.user WHERE User='root';
```

I modified the MariaDB server configuration to make sure no external network can acess the database in /etc/mysql/mariadb.conf.d/50-server.cnf

I added this to the file bind-address = 127.0.0.1

I created a dedicated backup directory with restrictive permissions (700), ensuring that only the root user can read or enter the directory. This prevents other system users from stealing database dumps.

```bash
sudo mkdir -p /var/backups/mariadb
sudo chown root:root /var/backups/mariadb
sudo chmod 700 /var/backups/mariadb
```

I made a bash script that will do the full backup

```bash
#!/bin/bash
DATE=$(date +%F)
BACKUP_DIR="/var/backups/mariadb"
# Dump and Compress
mysqldump secure_onboarding | gzip > $BACKUP_DIR/secure_onboarding_$DATE.sql.gz
```

For the script to run every day, I used crontab

```bash
# sudo crontab -e
0 3 * * * /usr/local/bin/db_backup.sh
```

## 7. VPN Configuration 

### 1. VPN Setup

I installed the wireguard tools and generated unique Curve25519 key pairs for the server and two distinct client peers to ensure cryptographically secure identity verification.

```bash
wg genkey | sudo tee /etc/wireguard/server_private.key | wg pubkey | sudo tee /etc/wireguard/server_public.key
```

/etc/sysctl.conf
```bash
net.ipv4.ip_forward=1
```

/etc/wireguard/wg0.conf
```bash
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = [REDACTED_SERVER_KEY]
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

# Client 1
[Peer]
PublicKey = [CLIENT_1_PUBLIC_KEY]
AllowedIPs = 10.0.0.2/32

# Client 2
[Peer]
PublicKey = [CLIENT_2_PUBLIC_KEY]
AllowedIPs = 10.0.0.3/32
```

Issue faced : Required Key Not Available: The client was sending data but receiving no response.

Fix: Corrected the AllowedIPs in the client configuration from a malformed subnet to 10.0.0.0/24 (internal only) and finally 0.0.0.0/0 (full tunnel).

To verify the system is actually working I connected to my Host computer.
Proof:
```bash
sudo wg
```

![alt text](screenshot_1775373304.png)

## 8. Docker Fundamentals and Personal Website Deployment

### 1. Basic Docker Setup

To ensure the system receives the latest security patches and features (such as docker-buildx), I bypassed the default Ubuntu repositories in favor of the official Docker GPG-signed repository.

I encountered an initial NO_PUBKEY error due to an improperly dearmored GPG key. I resolved this by manually importing and dearmoring the official Docker key into the system's trusted keyrings.

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
Now we install the engine
```bash
sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io
sudo systemctl enable --now docker
```

then I added the primary user lesmithbro to the docker Unix group.
```bash
sudo usermod -aG docker $USER
newgrp docker
```

Verification:

![alt text](screenshot_1775377563.png)

### 2. Deploying a Portfolio Website via Docker and Nginx

Instead of baking the website files into a static image (which makes updates difficult), I utilized Docker Volumes to mount the host's filesystem into the container.

I made a folder for index.html and added index.html

```html
<!DOCTYPE html>
<html>
<head>
  <title>My Portfolio</title>
</head>
<body>
  <h1>Smithin's Portfolio</h1>
  <p>If you see this, Docker + Nginx is working.</p>
</body>
</html>
```
Now we create the portfolio container
```bash
docker run -d \
  --name portfolio-container \
  -p 127.0.0.1:8081:80 \
  -v ~/portfolio-site:/usr/share/nginx/html:ro \
  --restart unless-stopped \
  nginx:alpine
```
I combined the earlier nginx config and my current portfolio container to create this unified config
/etc/nginx/sites-available/unified-proxy

```bash
# HTTP to HTTPS Redirect
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    return 301 https://$host$request_uri;
}

# The Main Proxy Block
server {
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;
    server_name _;

    # Using standard local certificates to ensure Nginx starts
    ssl_certificate /etc/ssl/certs/ssl-cert-snakeoil.pem;
    ssl_certificate_key /etc/ssl/private/ssl-cert-snakeoil.key;

    # --- ADDED: Content Security Policy (CSP) ---
    # This hardens your site against XSS and injection attacks
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; connect-src 'self';" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    # 1. Portfolio (Docker Container)
    location / {
        proxy_pass http://127.0.0.1:8081;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # 2. Server1
    location /server1/ {
        proxy_pass http://127.0.0.1:8008; 
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # 3. Server2 (Strip prefix)
    location /server2/ {
        proxy_pass http://127.0.0.1:3000/; 
        proxy_set_header Host $host;
    }

    # 4. IsSSLOpen app
    location /sslopen {
        proxy_pass http://127.0.0.1:3000/sslopen;
        proxy_set_header Host $host;
    }
}
```

Then i enabled the new config and test and reload

```bash
sudo ln -s /etc/nginx/sites-available/unified-proxy /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

## 9. Ansible Automation in Dockerized Lab Environment

### 1. Ansible Setup and Basics

*Note: The main limitation I had while doing this was the low memory of my VM. So, the way I have done this is optmized for my VM's RAM capacity*

To simulate a real-world server fleet on my 1GB RAM Azure VM, I created a dedicated Docker network and deployed a three-tier container architecture.

```bash
docker network create ansible-net
```

I then initialized the containers. I chose a Control-Target model to separate the orchestration logic from the execution nodes.

Control Node: The "brain" where Ansible is installed.

Target1 & Target2: Managed nodes running openssh-server.

To enable seamless automation, I generated an RSA keypair on the control node and distributed it. This allows Ansible to "handshake" with targets without interactive password prompts.

```bash
ssh-keygen -t rsa -b 4096 -N "" -f ~/.ssh/id_rsa
ssh-copy-id root@target1
ssh-copy-id root@target2
```
### 2. Lab Configuration Management

Now to setup the playbook for lab

lab_setup.yml
```yaml
---
- name: Azure Ubuntu 22.04 Lab Setup
  hosts: all
  become: yes
  # Critical for 1GB: Run tasks sequentially to prevent OOM
  serial: 1 
  # Reduces memory overhead by not collecting massive hardware metadata
  gather_facts: yes 

  vars:
    # Use a single list for efficiency
    required_packages: [python3, git, vim, htop, curl, wget, tmux, ufw]
    ssh_port: 22

  tasks:
    # 1. Memory-Safe Package Installation
    - name: Update apt and install packages
      apt:
        name: "{{ required_packages }}"
        state: present
        update_cache: yes
        # Crucial for low RAM: skip documentation and extra 'suggested' bloat
        install_recommends: no
        # Prevent the 'apt' process from hanging on interactive prompts
        force_apt_get: yes 

    # 2. Global Shell & Editor Customization
    - name: Set global bash aliases
      copy:
        dest: /etc/profile.d/lab_vars.sh
        content: |
          alias ll='ls -alF'
          alias update='sudo apt update && sudo apt upgrade -y'
        mode: '0644'

    - name: Ensure Vim is the default editor
      alternatives:
        name: editor
        path: /usr/bin/vim.basic

    # 3. Azure-Specific Security (SSH Hardening)
    - name: Configure SSH Security
      lineinfile:
        path: /etc/ssh/sshd_config
        regexp: "{{ item.regexp }}"
        line: "{{ item.line }}"
      loop:
        - { regexp: '^PermitRootLogin', line: 'PermitRootLogin no' }
        - { regexp: '^PasswordAuthentication', line: 'PasswordAuthentication no' }
      notify: Reload SSH

    # 4. UFW Implementation
    - name: Configure UFW (Firewall)
      ufw:
        state: enabled
        rule: allow
        port: "{{ item }}"
        proto: tcp
      loop:
        - "22"
        - "80"
        - "443"

  handlers:
    - name: Reload SSH
      service:
        name: ssh
        state: reloaded
```

Now to build it, we do
```bash
ansible-playbook -i hosts.ini site.yml --forks=1 --limit all
```
*Note: To execute the automation without over-provisioning the limited 1GB RAM of the Azure B1s instance, I utilized the --forks=1 constraint. This ensured a linear execution path, where the Control Node managed each Target Container sequentially.*

### 3. Ansible Roles for Lab Management

My ansible directory for roles
```bash
site.yml
hosts.ini
roles/
  ├── lab-base/
  │   ├── tasks/ main.yml
  │   ├── handlers/ main.yml
  │   └── defaults/ main.yml
  └── student-workstation/
      ├── tasks/ main.yml
      ├── vars/ main.yml
      └── templates/ student_readme.j2
```

Now, the first role is focused on making a base for the server to build on

roles/lab-base/tasks/main.yml

```yaml
---
- name: Ensure tzdata is installed
  apt:
    name: tzdata
    state: present

- name: Set system timezone
  timezone:
    name: "Etc/UTC"

- name: Update all packages to latest version
  apt:
    upgrade: dist
    update_cache: yes
  register: upgrade_res
  until: upgrade_res is success
  retries: 5

- name: Install Netdata (Monitoring)
  apt:
    name: netdata
    state: present

- name: SSH Hardening - Allow Root via Key Only
  lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^PermitRootLogin'
    line: 'PermitRootLogin prohibit-password'
  notify: Restart SSH Service
```

Now second role is focused on creating a student accounts and deploying dev tools

roles/student-workstation/tasks/main.yml
```yaml
---
- name: Create a student user account
  user:
    name: student_user
    shell: /bin/bash
    groups: sudo
    append: yes

- name: Install Development Environments
  apt:
    name: [build-essential, python3-pip, nodejs, npm]
    state: present

- name: Deploy Student Welcome Template
  template:
    src: welcome.j2
    dest: /home/student_user/WELCOME.txt
    owner: student_user
    mode: '0644'
```
During the deployment, I hit a critical failure where the timezone task crashed because "UTC" was not recognized by the minimal Ubuntu container.

To fic it I updated the role to ensure tzdata was present before the timezone task and switched the variable to Etc/UTC.

To tie it all together, I created a master site.yml that applies both roles sequentially.

```yaml
- name: Apply Lab Roles
  hosts: all
  become: yes
  roles:
    - lab-base
    - student-workstation
```

To execute it all i did
```bash
ansible-playbook -i hosts.ini site.yml --forks=1
```

## 10. Final Project Reflections & Conclusion
### 1. The "1GB RAM" Challenge
The recurring theme of this project was resource optimization. Running a full security suite, a database, a VPN, multiple Docker containers, and an Ansible control node on a 1GB Azure B1s instance required more than just "installing software." It required tactical configuration:

Using--forks=1 in Ansible to prevent Out-Of-Memory (OOM) crashes.

Opting for lightweight alternatives like Alpine Linux for Docker containers and Netdata for monitoring.

Implementing Snakeoil certificates as a fallback when Let's Encrypt reached its limits.

### 2. Security Posture Summary
By the end of these tasks, the VM has been transformed from a default cloud instance into a hardened environment:

Perimeter: UFW denies all but essential traffic; Fail2Ban actively jails brute-force attempts.

Access: Password-based login is dead. Only cryptographically signed keys (SSH and WireGuard) allow entry.

Application: Nginx acts as a high-security gatekeeper, enforcing a strict Content Security Policy (CSP) and masking backend services.

Data: Automated, compressed backups for both the MariaDB database and user home directories ensure recovery from failure.

### 3. Conclusion
This project demonstrates the transition from a System User to a System Administrator. The implementation of Ansible roles ensures that this entire setup is now "Infrastructure as Code"—it is repeatable, documentable, and scalable. Whether it is managing student accounts or securing a Sanskrit-meter-classification app, the underlying principle remains the same: Minimum Privilege, Maximum Automation.

**Smithin J Raj**
**B240304CS**