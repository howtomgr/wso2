# wso2 Installation Guide

wso2 is a free and open-source API management platform. WSO2 provides complete open source API management platform

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 4+ cores
  - RAM: 4GB minimum
  - Storage: 10GB for data
  - Network: HTTP/HTTPS
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port 9443 (default wso2 port)
  - Various service ports
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install wso2
sudo dnf install -y wso2

# Enable and start service
sudo systemctl enable --now wso2

# Configure firewall
sudo firewall-cmd --permanent --add-port=9443/tcp
sudo firewall-cmd --reload

# Verify installation
wso2 --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install wso2
sudo apt install -y wso2

# Enable and start service
sudo systemctl enable --now wso2

# Configure firewall
sudo ufw allow 9443

# Verify installation
wso2 --version
```

### Arch Linux

```bash
# Install wso2
sudo pacman -S wso2

# Enable and start service
sudo systemctl enable --now wso2

# Verify installation
wso2 --version
```

### Alpine Linux

```bash
# Install wso2
apk add --no-cache wso2

# Enable and start service
rc-update add wso2 default
rc-service wso2 start

# Verify installation
wso2 --version
```

### openSUSE/SLES

```bash
# Install wso2
sudo zypper install -y wso2

# Enable and start service
sudo systemctl enable --now wso2

# Configure firewall
sudo firewall-cmd --permanent --add-port=9443/tcp
sudo firewall-cmd --reload

# Verify installation
wso2 --version
```

### macOS

```bash
# Using Homebrew
brew install wso2

# Start service
brew services start wso2

# Verify installation
wso2 --version
```

### FreeBSD

```bash
# Using pkg
pkg install wso2

# Enable in rc.conf
echo 'wso2_enable="YES"' >> /etc/rc.conf

# Start service
service wso2 start

# Verify installation
wso2 --version
```

### Windows

```bash
# Using Chocolatey
choco install wso2

# Or using Scoop
scoop install wso2

# Verify installation
wso2 --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/wso2

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
wso2 --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable wso2

# Start service
sudo systemctl start wso2

# Stop service
sudo systemctl stop wso2

# Restart service
sudo systemctl restart wso2

# Check status
sudo systemctl status wso2

# View logs
sudo journalctl -u wso2 -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add wso2 default

# Start service
rc-service wso2 start

# Stop service
rc-service wso2 stop

# Restart service
rc-service wso2 restart

# Check status
rc-service wso2 status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'wso2_enable="YES"' >> /etc/rc.conf

# Start service
service wso2 start

# Stop service
service wso2 stop

# Restart service
service wso2 restart

# Check status
service wso2 status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start wso2
brew services stop wso2
brew services restart wso2

# Check status
brew services list | grep wso2
```

### Windows Service Manager

```powershell
# Start service
net start wso2

# Stop service
net stop wso2

# Using PowerShell
Start-Service wso2
Stop-Service wso2
Restart-Service wso2

# Check status
Get-Service wso2
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream wso2_backend {
    server 127.0.0.1:9443;
}

server {
    listen 80;
    server_name wso2.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name wso2.example.com;

    ssl_certificate /etc/ssl/certs/wso2.example.com.crt;
    ssl_certificate_key /etc/ssl/private/wso2.example.com.key;

    location / {
        proxy_pass http://wso2_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName wso2.example.com
    Redirect permanent / https://wso2.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName wso2.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/wso2.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/wso2.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:9443/
    ProxyPassReverse / http://127.0.0.1:9443/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend wso2_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/wso2.pem
    redirect scheme https if !{ ssl_fc }
    default_backend wso2_backend

backend wso2_backend
    balance roundrobin
    server wso21 127.0.0.1:9443 check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R wso2:wso2 /etc/wso2
sudo chmod 750 /etc/wso2

# Configure firewall
sudo firewall-cmd --permanent --add-port=9443/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status wso2

# View logs
sudo journalctl -u wso2 -f

# Monitor resource usage
top -p $(pgrep wso2)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/wso2"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/wso2-backup-$DATE.tar.gz" /etc/wso2 /var/lib/wso2

echo "Backup completed: $BACKUP_DIR/wso2-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop wso2

# Restore from backup
tar -xzf /backup/wso2/wso2-backup-*.tar.gz -C /

# Start service
sudo systemctl start wso2
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u wso2 -n 100
sudo tail -f /var/log/wso2/wso2.log

# Check configuration
wso2 --version

# Check permissions
ls -la /etc/wso2
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep 9443

# Test connectivity
telnet localhost 9443

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep wso2)

# Check disk I/O
iotop -p $(pgrep wso2)

# Check connections
ss -an | grep 9443
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  wso2:
    image: wso2:latest
    ports:
      - "9443:9443"
    volumes:
      - ./config:/etc/wso2
      - ./data:/var/lib/wso2
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update wso2

# Debian/Ubuntu
sudo apt update && sudo apt upgrade wso2

# Arch Linux
sudo pacman -Syu wso2

# Alpine Linux
apk update && apk upgrade wso2

# openSUSE
sudo zypper update wso2

# FreeBSD
pkg update && pkg upgrade wso2

# Always backup before updates
tar -czf /backup/wso2-pre-update-$(date +%Y%m%d).tar.gz /etc/wso2

# Restart after updates
sudo systemctl restart wso2
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/wso2

# Clean old logs
find /var/log/wso2 -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/wso2
```

## Additional Resources

- Official Documentation: https://docs.wso2.org/
- GitHub Repository: https://github.com/wso2/wso2
- Community Forum: https://forum.wso2.org/
- Best Practices Guide: https://docs.wso2.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
