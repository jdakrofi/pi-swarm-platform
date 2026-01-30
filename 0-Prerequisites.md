# Prerequisites

## Hardware
- 4 Raspberry Pi devices (recommended: Pi 4 with 2GB+ RAM)
- MicroSD cards (16GB+ each)
- Power supplies
- Ethernet recommended (WiFi works but less stable)

## OS on each Pi
- Raspberry Pi OS Lite or other Debian-based OS
- SSH enabled
- A non-root user account available (`pi` or your user)

## Networking
You need stable IPs for each Pi:
- Either set static IPs on the Pis
- Or configure DHCP reservations in your router

Record:
- hostname (pi1, pi2, pi3, pi4)
- IP address
- user for SSH login

## Control machine
A machine that can reach the Pis on the network and run:
- Terraform
- Ansible
- SSH client

Linux/macOS is easiest, but Windows works via WSL.

## SSH keys
On control machine:
```bash
ssh-keygen -t ed25519
```
Copy to each Pi:
```bash
ssh-copy-id pi@PI_IP
```

Confirm:
```bash
ssh pi@PI_IP
```
