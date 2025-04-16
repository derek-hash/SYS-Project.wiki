# 🔧 Windows Setup for OpenSSH & WinRM (Ansible Ready)

This guide configures a Windows system for remote access using **OpenSSH** and **WinRM**, making it compatible with tools like **Ansible**.

---

## 🚀 Step 1: Install and Start OpenSSH Server

```powershell
# Install OpenSSH Server
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

# Start the SSH service
Start-Service sshd

# Set the service to start automatically on boot
Set-Service -Name sshd -StartupType 'Automatic'

# Confirm SSH firewall rule exists
Get-NetFirewallRule -Name *ssh*

# If needed, create an SSH firewall rule
New-NetFirewallRule -Name sshd -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22

Enable-PSRemoting -Force

# Quick WinRM setup
winrm quickconfig -q

# Allow unencrypted connections
winrm set winrm/config/service '@{AllowUnencrypted="true"}'

# Enable Basic authentication (client and service)
winrm set winrm/config/service/auth '@{Basic="true"}'
winrm set winrm/config/client/auth '@{Basic="true"}'

New-NetFirewallRule -Name "WinRM-HTTP" -DisplayName "WinRM HTTP" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 5985

