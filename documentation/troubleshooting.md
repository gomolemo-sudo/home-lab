# Troubleshooting Log

This document records technical problems encountered during the development and maintenance of my home lab.

Each entry includes the problem, investigation, troubleshooting steps, outcome and lessons learned.

## 1. DNS Resolution Failure

**Date:** December 2026

**Affected service:** CasaOS installation

**Problem:**

During the CasaOS installation attempt, the following error occurred:

```bash
curl: (6) Could not resolve host: get.casaos.io
```

**Investigation:**

- Investigated DNS resolution on Ubuntu Server.
- Examined `/etc/resolv.conf`.
- Investigated `systemd-resolved`.
- Tested DNS resolution using Linux networking utilities.

**Outcome:**

DNS resolution remained problematic for normal system applications, preventing the CasaOS installation from proceeding.

**Status:** Requires further investigation.

**Lessons learned:**

- Understanding Linux DNS resolution.
- The role of `/etc/resolv.conf`.
- The purpose of `systemd-resolved`.
- Differentiating DNS problems from general network connectivity problems.

---

## 2. Pi-hole Network Configuration

**Date:** December 2026

**Affected service:** Pi-hole

**Problem:**

Configuring network-wide DNS filtering was difficult without administrative access to the ISP-provided router.

**Action taken:**

Pi-hole was uninstalled while the home lab infrastructure was being reorganised.

**Outcome:**

Pi-hole is no longer running on the server.

**Status:** Removed.

**Lessons learned:**

- DNS filtering and network configuration.
- The relationship between routers and DNS servers.
- The importance of understanding existing network infrastructure before deploying network services.

---

## 3. External Hard Drive Investigation

**Date:** December 2026

**Affected hardware:** Toshiba MQ04UBF100 1 TB external hard drive.

**Problem:**

The external drive reported an unknown or RAW filesystem.

**Investigation:**

- Examined available drive health information.
- Reviewed SMART information.
- Investigated filesystem identification and recovery options.

**Outcome:**

Further diagnosis is required before the drive can be used for additional home lab storage.

**Status:** Investigation ongoing.

**Lessons learned:**

- Disk health monitoring.
- SMART attributes.
- Filesystem identification.
- Safe storage troubleshooting.

---

## 4. Future Troubleshooting Records

New incidents will be documented using the same structure:

- Date and affected component.
- Problem description.
- Investigation performed.
- Commands and tools used.
- Outcome and current status.
- Lessons learned.
