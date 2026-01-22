# Homelab Infrastructure

Documentation for my self-hosted homelab setup focused on family services and media management.

## Hardware

**Proxmox Host:**
- CPU: Intel Core Ultra 7 265K (20 cores)
- RAM: 32GB
- GPU: NVIDIA RTX 2070 Super (CUDA + NVENC)
- Storage: 2x 2TB NVMe (ZFS mirror)

**TrueNAS Storage:**
- Network storage via NFS

## Services

- **[Immich](./docker/immich/)** - Family photo management with GPU-accelerated ML
- **[Beszel](./docker/beszel/)** - System and container monitoring
- **[Komodo](./docker/komodo/)** - Container orchestration platform
- **[Nginx Proxy Manager](./docker/nginxpm/)** - Management of reverse proxies, SSL certificates, and access control
- **Plex** *(in progress)* - Media streaming

## Architecture Philosophy

- **Security-first**: Local-only by default, Tailscale for remote access
- **No internet exposure**: Services not directly exposed to internet
- **Organized structure**: Consistent `~/docker/[service]/` layout with bind mounts
- **GPU acceleration**: Leveraging RTX 2070 for both ML (CUDA) and transcoding (NVENC)

## Structure
```
homelab/
├── docker/          # Container service configurations
│   ├── immich/     # Photo management
│   ├── beszel/     # Monitoring
│   └── komodo/     # Orchestration
└── docs/           # Architecture documentation
```

## Getting Started

Each service directory contains:
- `docker-compose.yml` - Service configuration
- `.env.example` - Required environment variables
- `README.md` - Setup notes and troubleshooting

Copy `.env.example` to `.env` and customize for your environment.
