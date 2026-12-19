# CK-X Simulator Deployment Guide

This guide provides instructions for deploying the CK-X Simulator on different operating systems.

## Prerequisites

- Docker Desktop (Windows/Mac) or Docker Engine (Linux)
- 4GB RAM minimum (8GB recommended)
- 10GB free disk space
- Internet connection
- Port 30080 available

## Quick Install

### Linux & macOS

Open Terminal and run:

```bash
curl -fsSL https://raw.githubusercontent.com/sailor-sh/CK-X/master/scripts/install.sh | bash   
```

or, if the current user does not have the permission to run docker commands:

```bash
curl -fsSL https://raw.githubusercontent.com/sailor-sh/CK-X/master/scripts/install.sh | sudo bash
```

### Windows

Open PowerShell as Administrator and run:

```powershell
irm https://raw.githubusercontent.com/sailor-sh/CK-X/master/scripts/install.ps1 | iex
```

## Manual Installation

# By cloning the repository

1. Clone the repository:
   ```bash
   git clone https://github.com/sailor-sh/CK-X.git
   cd CK-X
   ```

2. Build and start the services using Docker Compose:
   ```bash
   docker compose up -d
   ```

### Via Script 

If you prefer to install manually or the quick install doesn't work:

1. Download the installation script:
   - Linux/macOS: [install.sh](https://raw.githubusercontent.com/sailor-sh/CK-X/master/scripts/install.sh)
   - Windows: [install.ps1](https://raw.githubusercontent.com/sailor-sh/CK-X/master/scripts/install.ps1)

2. Run the script:
   - Linux/macOS:
     ```bash
     chmod +x install.sh
     ./install.sh
     ```
   - Windows (in PowerShell as Administrator):
     ```powershell
     .\install.ps1
     ```

## Post-Installation

After successful installation, you can access CK-X Simulator at:
```
http://localhost:30080
```

## Managing CK-X Simulator

### Start Services
```bash
docker compose up -d
```

### Stop Services
```bash
docker compose down
```

### View Logs
```bash
docker compose logs -f
```

### Update

For a quick-install deployment, run these commands from the installer's
`ck-x-simulator` directory. This updates published images, not local source:

```bash
docker compose pull
docker compose up -d
```

For a repository deployment, rebuild services after changing local source:

```bash
docker compose up -d --build
```

New exam definitions and `facilitator/assets/exams/labs.json` are bundled into
the facilitator image. Restarting a container or pulling a published image
does not include unpublished local tests.

If you used the quick installer but want to deploy local exam changes, run
the following from the repository root, targeting the **existing** installer
project rather than starting a second stack:

```bash
docker compose -p ck-x-simulator -f docker-compose.yaml build facilitator
docker compose -p ck-x-simulator -f docker-compose.yaml up -d --no-deps --no-build --pull never facilitator
docker compose -p ck-x-simulator -f docker-compose.yaml restart nginx
```

Use `docker compose ls` to confirm the project name and substitute it if your
installation uses a different name. Then refresh the browser and select the
appropriate exam category.

## Troubleshooting

### Common Issues

1. **Port 30080 Already in Use**
   - Check what's using the port: 
     - Windows: `netstat -ano | findstr :30080`
     - Linux/Mac: `lsof -i :30080`
   - Stop the conflicting service or change the port in docker-compose.yml

2. **Docker Not Running**
   - Windows/Mac: Start Docker Desktop
   - Linux: `sudo systemctl start docker`

3. **Permission Issues**
   - Windows: Run PowerShell as Administrator
   - Linux: Add user to docker group or use sudo

4. **Services Not Starting**
   - Check logs: `docker compose logs -f`
   - Ensure sufficient system resources

### Jumphost build fails with `curl: (60)`

If the kubectl download fails with `SSL certificate problem: unable to get
local issuer certificate`, the build container cannot verify the server's
certificate chain. The jumphost already installs `ca-certificates`; on a
corporate proxy/VPN with HTTPS inspection, it may also need your organization's
CA certificate. Trust on the Windows host is separate from trust inside the
Linux image.

1. Obtain the trusted proxy/organization CA certificate from IT, or export the
   appropriate CA from the Windows certificate store as **Base-64 encoded
   X.509 (.CER)**. Use public CA certificates only, never private keys or an
   arbitrary certificate from an unverified server.
2. Place each PEM-encoded certificate in `jumphost/certs/` with a `.crt`
   extension (one certificate per file). For example, from the repository root:
   ```powershell
   Copy-Item -LiteralPath C:\certs\company-root.cer -Destination .\jumphost\certs\company-root.crt
   ```
   Renaming is sufficient only for a Base-64/PEM certificate; binary DER exports
   must first be converted to PEM. Local certificates are ignored by Git.
3. Rebuild and start:
   ```bash
   docker compose build --no-cache jumphost
   docker compose up -d
   ```

The jumphost Dockerfile imports these certificates and runs
`update-ca-certificates` before downloading kubectl and Helm. An empty
`jumphost/certs/` directory is supported when no additional CA is needed.
Do not use `curl -k` or disable TLS verification to download executables.

If you are not using HTTPS inspection, investigate the network/server
certificate chain instead. If another service fails with the same error, its
image needs its own CA trust configuration; this change applies only to
jumphost. Errors pulling base images require Docker host/daemon trust
configuration, rather than this image-level fix.

### Getting Help

If you encounter issues:
1. Check the logs: `docker compose logs -f`
2. Visit our [GitHub Issues](https://github.com/sailor-sh/CK-X/issues)
3. Contact support with logs and system information

## Uninstallation

To completely remove CK-X Simulator:

```bash
# Stop and remove containers
docker compose down

# Remove downloaded files
cd ..
rm -rf ck-x-simulator
```
