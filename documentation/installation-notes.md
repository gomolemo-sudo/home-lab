# Installation Notes

This document records the installation, configuration and setup procedures performed during the development of my home lab.

## 1. Server Environment

| Component | Details |
|---|---|
| Hostname | `lemonpawpi` |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Architecture | x86_64 |
| RAM | 4 GB |
| Primary Server | Connex L1430-Pro |

## 2. Installed Software

| Software | Purpose | Status |
|---|---|---|
| Ubuntu Server | Server operating system | Installed |
| OpenSSH | Remote server administration | Configured |
| Tailscale | Secure remote connectivity | Installed |
| Docker | Application containerisation | Installed |
| Uptime Kuma | Service availability monitoring | Operational |
| CasaOS | Server application management | Pending installation |

## 3. Installation Records

### Ubuntu Server
- Installed Ubuntu Server on repurposed laptop hardware.
- Configured the hostname.
- Configured network connectivity.
- Established remote administration.

### Docker
- Installed Docker to run containerised applications.
- Deployed Uptime Kuma as an initial application.

### Uptime Kuma
- Accessed the web dashboard.
- Created an account.
- Configured the first monitoring check.
- Verified that the monitor reported an UP status.

## 4. Future Installation Records

Additional installations and configuration procedures will be documented here as the home lab expands.

## 5. References

Official documentation:
- [Ubuntu Server](https://ubuntu.com/server/docs)
- [Docker Documentation](https://docs.docker.com/)
- [Tailscale Documentation](https://tailscale.com/kb/)
- [Uptime Kuma](https://github.com/louislam/uptime-kuma)
