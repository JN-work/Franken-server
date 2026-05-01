# Franken-server
My old dusty gaming PC, resurrected with various parts into a self-hosted Linux server. Built this to learn backend concepts hands-on, networking, databases, containers, self-hosting, and raising my blood pressure to new records. Running multiple services via Docker, exposed securely to the internet through a Cloudflare tunnel.
 
 
---
 
## Hardware
 
| Component | Details |
|-----------|---------|
| CPU | Intel i5-2500K @ 3.30GHz (4 cores) OC @4.5Ghz 
| RAM | 16GB |
| OS Drive | 109GB |
| Data Drive | 458GB |
| OS | Ubuntu (Linux) |
 
---
 
## Services
 
```
├── website       → Personal website (PHP 8.2 / Apache)
├── postgres      → PostgreSQL 16 database (local only)
├── plex          → Plex Media Server
├── n8n           → Workflow automation 
└── cloudflared   → Cloudflare tunnel (secure internet access, no open router ports)
```
 
---
 
## Networking
 
- All services run in isolated Docker networks
- External access handled exclusively via Cloudflare tunnel
- PostgreSQL bound to localhost only, for my Portfolio
---
 

## Projects Hosted
 
- [Quebec UFO Interactive Map](https://github.com/JN-work/Quebec-ufo-interactive-map)
- Portfolio Website 
- Sales Ops Project -> PostgreSQL database
 
