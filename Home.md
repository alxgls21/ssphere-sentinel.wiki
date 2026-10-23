# SSphere Sentinel

SSphere Sentinel is a self-hosted infrastructure monitoring platform. It collects
server telemetry (CPU, memory, disk, uptime), discovers Docker containers, runs
ICMP and TCP checks, polls SNMP devices, draws a topology, evaluates alert rules,
opens incidents and sends them by email.

## Guides

- [Install the server](Install-the-server): Docker Compose, PostgreSQL 18 and an
  HTTPS entry point through Cloudflare Tunnel.

## Reference

The repository's `docs/` folder is the technical reference and stays the single
source of truth:

- [Server deployment](https://github.com/alxgls21/ssphere-sentinel/blob/main/docs/server-deployment.md)
- [Agent deployment](https://github.com/alxgls21/ssphere-sentinel/blob/main/docs/agent-deployment.md)
- [Operations](https://github.com/alxgls21/ssphere-sentinel/blob/main/docs/operations.md)
- [SNMP](https://github.com/alxgls21/ssphere-sentinel/blob/main/docs/snmp.md)
- [Security](https://github.com/alxgls21/ssphere-sentinel/blob/main/docs/security.md)

## Status

Sentinel is in beta. Install it on a server you can rebuild, and take a database
backup before you rely on its data.
