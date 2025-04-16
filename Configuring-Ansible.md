# ⚙️ Setting Up mgmt2 (Ubuntu) for Ansible Control Node

This guide walks through configuring `mgmt2-SYS-265-02-Group05W-2025` as an Ansible control node on Ubuntu.

---

## 🖥️ 1. Log In

SSH into your machine or access it directly.

---

## 📦 2. Update System Packages

```bash
sudo apt update && sudo apt upgrade -y

🔧 3. Install Essential Packages
sudo apt install -y vim curl wget git python3 python3-pip openssh-server

🏷️ 4. Configure Hostname
sudo hostnamectl set-hostname mgmt2-sentinels

📝 5. Update Hosts File
sudo bash -c 'echo "127.0.1.1 mgmt2-sentinels" >> /etc/hosts'

🔐 6. Ensure SSH Is Running
sudo systemctl start ssh
sudo systemctl enable ssh

🔥 7. Configure Firewall for SSH
sudo apt install -y ufw
sudo ufw allow 22/tcp
sudo ufw enable

📦 8. Install Ansible
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible

✅ 9. Verify Ansible Installation
ansible --version

📁 10. Configure Ansible Base Directory
sudo mkdir -p /etc/ansible


