Linux & Nginx Troubleshooting Lab

Overview

A hands-on Linux infrastructure lab focused on deploying, configuring, securing, and troubleshooting an Nginx web server on Rocky Linux.

What I Practiced

- Linux services and systemd
- Nginx installation and configuration
- Network connectivity and ports
- DNS troubleshooting
- Firewall troubleshooting with firewalld
- SSH remote administration
- SSH key authentication
- SSH hardening
- Linux users, groups, and permissions
- Linux logs and troubleshooting
- Nginx configuration validation

Troubleshooting Workflow

Service
   ↓
Configuration
   ↓
Process
   ↓
Port
   ↓
Application
   ↓
Firewall
   ↓
DNS / Network
   ↓
Logs

Important Commands

systemctl status nginx
nginx -t
ss -lntp | grep :80
curl http://localhost
journalctl -u nginx

Goal

Build practical infrastructure and troubleshooting skills as part of my journey toward Cloud Infrastructure, DevOps/SRE, and AI Infrastructure.
## Git Workflow

This project uses Git branches to manage changes safely before merging them into main.


## Troubleshooting Checklist

1. Check the service status.
2. Check the configuration.
3. Check the process.
4. Check the listening port.
5. Check the application locally.
6. Check the firewall.
7. Check DNS and network connectivity.
8. Check the logs.
