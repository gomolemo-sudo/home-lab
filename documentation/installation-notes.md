# Installation Notes

This document records the current home-lab setup and provides a repeatable checklist for rebuilding or extending it. Update it when hardware, operating-system, network, or service configuration changes. Do not publish passwords, tokens, private keys, or sensitive network details.

## Current server

| Item | Current setup |
|---|---|
| Hardware | Connex L1430-Pro repurposed laptop |
| Hostname | `lemonpawpi` |
| Operating system | Ubuntu Server 24.04.5 LTS |
| Architecture | x86_64 |
| Memory | 4 GB (about 3.6 GiB available) |
| Network | Wi-Fi; interface `wlp1s0` |
| Administration | SSH and Tailscale |

## Setup checklist

### 1. Install and confirm Ubuntu Server

Install Ubuntu Server on the host using the official Ubuntu installation media and record the release and hardware details. Once the first boot is complete, confirm the system identity and network state:

```bash
 hostnamectl
 ip -brief address
```

Keep the server on a trusted network during initial setup. Apply operating-system updates using the normal Ubuntu package-management process, and record any non-default configuration made during installation.

### 2. Configure remote administration

Confirm that SSH works from a trusted device on the local network before relying on remote access. Tailscale is also installed on the server, Windows computer, and iPhone for remote connectivity. Test access before disconnecting a local console, and do not expose SSH directly to the public internet.

Example SSH connection:

```bash
ssh lemonpaw@<tailscale-ip>
```

Replace the placeholder with the server's current Tailscale address; do not commit private addresses or credentials to this repository.

### 3. Install and verify Docker

Docker is used to run containerised applications. Use Docker's official Ubuntu installation documentation for the chosen installation method, then verify the installation and service state:

```bash
docker --version
sudo systemctl status docker
sudo docker ps
```

Official guide: [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/).

Before deploying a container, record its purpose, image, ports, persistent data location, restart behaviour, and how to verify that it is healthy. Back up persistent data before changing or removing a service.

### 4. Record application status

- **Uptime Kuma:** operational; the dashboard is accessible and a first monitor has reported **UP**.
- **CasaOS:** installation is pending. An earlier attempt failed with `curl: (6) Could not resolve host: get.casaos.io`. Resolve and verify normal system DNS first; do not treat successful direct DNS queries alone as proof that applications can resolve hostnames.
- **Pi-hole:** removed. Network-wide DNS filtering was not configured because access to the ISP router administration interface was unavailable.

For each new service, note its installation date, deployment method, configuration files, data locations, access method, and rollback or removal steps. Keep secrets out of the notes.

## Troubleshooting checks

When an installation cannot reach a host, check the network and system resolver before retrying:

```bash
ip -brief address
resolvectl status
getent hosts get.casaos.io
```

Record the exact error, the checks performed, and any changes made. See the project's troubleshooting and network-configuration documentation when those pages are available.

## Change log

| Date | Change |
|---|---|
| December 2026 | Recorded the current Ubuntu Server, remote-access, Docker, and service status from the project README. |
