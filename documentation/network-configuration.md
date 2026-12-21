# Network Configuration

This document describes the network architecture, connectivity and remote administration configuration of my home lab.

## 1. Network Overview

The primary home server connects to the home network using Wi-Fi. It also uses Tailscale for remote connectivity and Docker for container networking.

## 2. Primary Server Network Configuration

| Setting | Configuration |
|---|---|
| Hostname | `lemonpawpi` |
| Network interface | `wlp1s0` |
| Connection type | Wi-Fi |
| LAN address | DHCP-assigned |
| Default gateway | Home router |
| Remote connectivity | Tailscale |
| Docker interface | `docker0` |
| Docker network | `172.17.0.0/16` |

*Private IP addresses are intentionally omitted from this public document.*

## 3. Network Interfaces

The following interfaces were identified using:

```bash
ip -br addr
```

| Interface | Purpose |
|---|---|
| `lo` | Local loopback interface |
| `wlp1s0` | Wireless LAN connectivity |
| `tailscale0` | Tailscale virtual network interface |
| `docker0` | Docker bridge network |
| `veth` | Virtual Ethernet interface connecting container networking |

## 4. Routing Configuration

The server uses the home router as its default gateway.

The routing table was inspected using:

```bash
ip route
```

The following networks were identified:

- Default route through the home router.
- Local home network route.
- Docker bridge network route.

## 5. Remote Administration

### SSH

SSH is used to administer the Ubuntu Server remotely.

Example:

```bash
ssh lemonpaw@<server-ip>
```

### Tailscale

Tailscale provides a separate virtual network interface for remote connectivity.

The server has an assigned Tailscale IPv4 address.

This allows authorised devices to connect remotely without requiring direct public exposure of SSH.

## 6. Docker Networking

Docker uses a bridge network to provide connectivity to containers.

The primary Docker interface is:

`docker0`

The default bridge network uses:

`172.17.0.0/16`

### Uptime Kuma

Uptime Kuma is deployed inside a Docker container.

| Setting | Value |
|---|---|
| Container name | `uptimekuma` |
| Container status | Healthy |
| Container port | `3001` |
| Published host port | `3001` |
| Protocol | TCP |

The application is published on the host's network interfaces.

Firewall rules and external accessibility should be reviewed as part of the server security configuration.

## 7. Network Architecture

The home lab currently consists of:

- Home router.
- Ubuntu Server.
- Wireless network connectivity.
- Tailscale remote connectivity.
- Docker bridge networking.
- Uptime Kuma monitoring service.

A network topology diagram will be maintained as the infrastructure develops.

## 8. Future Improvements

- Investigate DHCP reservations or static addressing.
- Document firewall configuration.
- Review Docker port exposure.
- Verify remote connectivity from authorised devices.
- Improve network monitoring.
- Investigate DNS configuration.
- Explore network segmentation.

## 9. Security Considerations

- Avoid unnecessary public exposure of services.
- Use secure SSH authentication.
- Restrict access to administrative dashboards.
- Keep the operating system and containers updated.
- Protect Tailscale authentication credentials.
- Avoid publishing private IP addresses, passwords and access tokens.
