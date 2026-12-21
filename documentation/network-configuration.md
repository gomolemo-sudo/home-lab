# Network Configuration

This document describes the network configuration of my home lab and the technologies used to provide connectivity and remote administration.

## 1. Network Overview

The home lab currently uses a home internet connection and a wireless connection for its primary server.

### Primary Server

| Setting | Configuration |
|---|---|
| Hostname | `lemonpawpi` |
| Network interface | `wlp1s0` |
| Connection type | Wi-Fi |
| Remote access | SSH |
| Remote connectivity | Tailscale |

## 2. Remote Administration

### SSH

Secure Shell (SSH) is used to remotely administer the Ubuntu Server.

Example connection:

```bash
ssh lemonpaw@<server-ip>
```

### Tailscale

Tailscale provides secure connectivity between authorised devices.

It allows remote access to the home lab without requiring direct exposure of SSH to the public internet.

## 3. DNS Configuration

DNS translates domain names into IP addresses.

DNS configuration has been an area of experimentation in this home lab, particularly during Pi-hole deployment and CasaOS installation attempts.

Further DNS configuration and troubleshooting will be documented here.

## 4. Network Architecture

The current network architecture consists of:

- Home router.
- Primary Ubuntu Server.
- Windows administration computer.
- iPhone.
- Tailscale connectivity.

A network topology diagram will be added as the infrastructure develops.

## 5. Future Improvements

- Document the current LAN addressing scheme.
- Improve network monitoring.
- Investigate DNS configuration.
- Explore firewall management.
- Document secure remote access.
- Explore network segmentation.

## 6. Security Considerations

- Avoid exposing unnecessary services to the public internet.
- Use SSH authentication securely.
- Keep server software updated.
- Protect Tailscale authentication credentials.
- Never publish private IP details, passwords or access tokens unnecessarily.
