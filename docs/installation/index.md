# Installation Overview

Poweradmin can be installed on various operating systems and with different database backends. This section provides installation guides for different environments.

## Operating Systems

- [Debian](debian.md) - Installation guide for Debian
- [Ubuntu](ubuntu.md) - Installation guide for Ubuntu
- [CentOS/RHEL](centos.md) - Installation guide for CentOS, Rocky Linux, AlmaLinux, and Red Hat Enterprise Linux
- [FreeBSD](freebsd.md) - Installation guide for FreeBSD

## Installation Methods

- [Web Installer Wizard](wizard.md) - Recommended for first-time installs; an 8-step browser-based walkthrough
- [Manual Installation](manual.md) - Set everything up by hand without the wizard (suitable for automated deployments)
- [Composer Installation](composer.md) - Installing Poweradmin using Composer
- [Docker](docker.md) - Run Poweradmin in a container
- [Docker Secrets](docker-secrets.md) - Use Docker / Swarm secrets for credentials
- [Reverse Proxy](reverse-proxy.md) - Front Poweradmin with nginx, Traefik, or Caddy as a reverse proxy
- [Proxmox VE](proxmox.md) - LXC container with PowerDNS and Poweradmin from the community helper script
- [Remote Setup Guide](remote-setup-guide.md) - Install Poweradmin and PowerDNS on separate hosts

## Database Setup

- [MySQL/MariaDB](../database/mysql-configuration.md) - Setting up with MySQL or MariaDB
- [PostgreSQL](../database/postgresql-configuration.md) - Setting up with PostgreSQL
- [SQLite](../database/sqlite.md) - Setting up with SQLite

## Distribution Packages

Some distributions and community repositories package Poweradmin, but the packages are not maintained by this project and most are far behind the current release:

- **Fedora and EPEL**: version 2.1.7, which no longer gets fixes.
- **PLD Linux**: version 2.1.5.
- **Arch User Repository** (`poweradmin`, `poweradmin-git`): old versions; check the package page before using it.
- **Debian and Ubuntu**: no package. Use the [Debian](debian.md) or [Ubuntu](ubuntu.md) guide.
- **FreeBSD**: the `dns/poweradmin` port is maintained. See the [FreeBSD](freebsd.md) guide.

Do not install Poweradmin from the outdated packages above. Use the release tarball, [Composer](composer.md) or the [Docker image](docker.md) instead, and see [Version Support](../getting-started/lifecycle.md) for the supported branches.

Choose the installation method that best fits your environment and requirements.