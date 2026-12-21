# Home Lab | Building, Learning & Experimenting

**Status:** In Progress  
**Started:** December 2026  
**Primary Server:** Connex L1430-Pro  
**Operating System:** Ubuntu Server 24.04.5 LTS

## 1. Project Overview

This project documents my journey of building and maintaining a personal home lab using repurposed computer hardware.

The goal is to create a small, functional home server environment where I can experiment with Linux system administration, networking, containerisation, self-hosted applications and cybersecurity.

Rather than relying entirely on cloud services or virtual machines, I want to understand how physical hardware, operating systems, network services and applications work together.

This is an ongoing learning project. As I develop my technical knowledge, introduce new services and solve problems, I will document my progress, configurations and lessons learned here.

## 2. Project Objectives

The main objectives are:

- Learn Linux server administration and command-line operations.
- Understand networking, DNS, IP addressing and remote access.
- Deploy and manage applications using Docker.
- Explore self-hosted services and infrastructure management.
- Learn basic server monitoring and maintenance.
- Repurpose old hardware into useful infrastructure.
- Develop practical troubleshooting and cybersecurity skills.
- Document technical work in a professional, reproducible format.

## 3. Hardware Infrastructure

### Primary Home Server

| Component | Specification |
|---|---|
| Manufacturer | Connex |
| Model | L1430-Pro |
| Hostname | `lemonpawpi` |
| Processor architecture | x86_64 |
| Memory | 4 GB (approximately 3.6 GiB available) |
| Operating system | Ubuntu Server 24.04.5 LTS |
| Storage | 27 GB root filesystem |
| Network connection | Wi-Fi |

The primary server is a repurposed laptop running Ubuntu Server. It serves as the foundation of my home lab.

### Additional Hardware

I am also exploring ways to repurpose additional hardware.

**Secondary laptop**

Planned use:
- Minecraft Bedrock server.
- Shared multiplayer world for mobile Minecraft.
- Learning about game server administration and network connectivity.

**External storage**

A Toshiba MQ04UBF100 1 TB external hard drive is being investigated for potential use as additional server storage.

The drive currently reports a RAW/unknown filesystem. Further diagnosis and repair are planned before it is put into service.

## 4. Operating System & Network Configuration

The primary server runs Ubuntu Server 24.04.5 LTS.

### Current configuration

| Setting | Value |
|---|---|
| Hostname | `lemonpawpi` |
| OS | Ubuntu Server 24.04.5 LTS |
| Kernel | 6.8.0-155-generic |
| Architecture | x86_64 |
| LAN interface | `wlp1s0` |
| Remote access | SSH |
| Remote connectivity | Tailscale |

### Remote Access

I configured SSH and Tailscale to access my home server remotely.

This allows me to administer the server without needing to connect a monitor, keyboard and mouse.

SSH connection:

```bash
ssh lemonpaw@<tailscale-ip>
```

Tailscale is also installed on my Windows computer and iPhone.

## 5. Services & Applications

### Docker

Docker is being used to run containerised applications.

Containerisation provides an opportunity to learn how applications are deployed, configured, monitored and maintained independently of the host operating system.

### Uptime Kuma

**Status: Operational**

Uptime Kuma is my first monitoring application deployed in the home lab.

I created an account, accessed its dashboard and configured my first monitor.

The first monitor successfully reported an **UP** status.

What I am learning:
- Service availability monitoring.
- Monitor configuration.
- Understanding uptime and downtime.
- Monitoring self-hosted applications.
- Identifying service interruptions.

### CasaOS

**Status: Planned / Installation pending**

CasaOS is an application management platform I intend to use to make managing my home server and self-hosted applications easier.

I attempted to install CasaOS but encountered DNS resolution problems.

The installation has not yet been completed.

### Pi-hole

**Status: Removed**

I initially experimented with Pi-hole for network-wide DNS filtering and ad blocking.

However, I encountered configuration limitations because I did not have access to the ISP router's administration interface.

I decided to uninstall Pi-hole and continue developing the home lab without it for now.

This experience helped me understand the relationship between DNS configuration, network infrastructure and router-level settings.

## 6. Technical Challenges & Troubleshooting

An important part of this project is documenting problems rather than simply recording successful installations.

### Challenge 1: DNS Resolution

While attempting to install CasaOS, I encountered:

```bash
curl: (6) Could not resolve host: get.casaos.io
```

I investigated the system's DNS configuration and the relationship between `/etc/resolv.conf` and `systemd-resolved`.

I restored the symbolic link to the systemd-resolved stub configuration and tested DNS resolution using `resolvectl`.

Although direct DNS queries worked, normal system name resolution using `getent` and `curl` remained problematic.

**What I learned:**
- Linux DNS resolution.
- The purpose of `/etc/resolv.conf`.
- `systemd-resolved`.
- Troubleshooting network connectivity separately from DNS resolution.

**Current status:** Further investigation required.

### Challenge 2: Pi-hole and Network Configuration

Pi-hole was removed after I encountered difficulties configuring network-wide DNS without access to the ISP router.

**What I learned:**
- DNS filtering.
- Local DNS configuration.
- Router administration requirements.
- Linux service management.

### Challenge 3: Repurposing External Storage

I investigated a Toshiba 1 TB external hard drive that was reporting an unknown filesystem.

The objective is to diagnose and repair the drive before using it for additional home lab storage.

**What I learned:**
- Disk health monitoring.
- SMART information.
- Filesystem identification.
- External storage troubleshooting.

**Current status:** Investigation ongoing.

## 7. Future Development Roadmap

This home lab will grow gradually as I gain more experience.

| Area | Planned development |
|---|---|
| Infrastructure management | Complete CasaOS installation |
| Monitoring | Expand Uptime Kuma monitoring |
| Storage | Diagnose and configure external HDD |
| Containerisation | Learn Docker Compose |
| Gaming infrastructure | Deploy Minecraft Bedrock server |
| Networking | Improve DNS and network configuration |
| Security | Explore firewall configuration and secure remote access |
| Documentation | Maintain technical notes and project updates |

## 8. Skills Developed

Through this project, I am developing practical experience in:

- Linux system administration
- Ubuntu Server
- SSH and remote server management
- Tailscale networking
- DNS troubleshooting
- Docker containerisation
- Service monitoring with Uptime Kuma
- Hardware troubleshooting
- Disk health and storage management
- Technical documentation

## 9. Project Documentation

I will continue updating this repository as the home lab develops.

Future updates will include:

- Hardware and infrastructure changes.
- Installation guides and configuration steps.
- Screenshots of dashboards and services.
- Troubleshooting reports.
- Network architecture diagrams.
- Lessons learned and technical explanations.

## 10. Disclaimer

This is a personal learning and experimentation environment.

Configurations and services may change as I test different technologies and improve my understanding of infrastructure management.

Sensitive information such as passwords, API keys, authentication tokens and private network details will not be published in this repository.

---

## 11. Infrastructure & Screenshots

The following screenshots provide visual evidence of the current home lab infrastructure and deployed services.

### Server Overview

Basic system information from the primary Ubuntu Server, including operating system, hardware resources and storage.

![Ubuntu Server Overview](images/server-overview.png)

### Docker Containers

Running Docker containers and their current statuses.

![Docker Containers](images/docker-containers.png)

### Uptime Kuma Monitoring

Uptime Kuma dashboard showing the initial monitoring configuration and service availability.

![Uptime Kuma Dashboard](images/uptime-kuma-dashboard.png)

**Project status:** Actively developing.

*Learn by building. Improve by troubleshooting. Document everything.*
