# Docker Swarm Stacks

This directory contains Docker Compose stack files for services running on Hetzner node0 Docker Swarm.

## Traefik Reverse Proxy

**File:** `traefik-stack.yaml`

Traefik is a cloud-native reverse proxy and load balancer with:

- Automatic service discovery via Docker Swarm labels
- Let's Encrypt HTTPS certificate management with auto-renewal
- Static routes for services that can't use Docker labels (e.g., Tailscale)
- Dashboard at `https://traefik.jpatrick.io`

### Deployment

```bash
# SSH to node0
ssh root@node1.jpatrick.io

# Deploy the stack
docker stack deploy -c traefik-stack.yaml traefik

# View status
docker service ls
docker service logs traefik
```

### Accessing the Dashboard

```
https://traefik.jpatrick.io
```

### Adding Services

#### Docker Swarm Services

Add these labels to your service:

```yaml
labels:
  traefik.enable: "true"
  traefik.http.routers.myservice.rule: "Host(`myservice.jpatrick.io`)"
  traefik.http.routers.myservice.entrypoints: websecure
  traefik.http.routers.myservice.tls.certResolver: letsencrypt
  traefik.http.services.myservice.loadbalancer.server.port: "8080"
```

#### Tailscale/External Services

Edit `traefik-dynamic.yaml` and add your route:

```yaml
http:
  routers:
    my-external-service:
      rule: "Host(`external.jpatrick.io`)"
      service: my-external-service
      entryPoints:
        - websecure
      tls:
        certResolver: letsencrypt
  services:
    my-external-service:
      loadBalancer:
        servers:
          - url: "http://100.x.x.x:8080"  # Tailscale IP
```

Then restart Traefik or wait for hot-reload.

### Logs

```bash
# Real-time logs
docker service logs -f traefik

# Access logs
docker exec $(docker ps | grep traefik | awk '{print $1}') tail -f /var/log/traefik/access.log
```

### Configuration

- **Static config**: Environment variables in `traefik-stack.yaml`
- **Dynamic config**: `traefik-dynamic.yaml` (watched for changes)
- **Certificates**: Stored in `traefik-acme` volume (persisted across restarts)

### Troubleshooting

```bash
# Check service status
docker service ps traefik

# Inspect logs for errors
docker service logs traefik | grep -i error

# Verify configuration file
docker exec $(docker ps | grep traefik | awk '{print $1}') cat /etc/traefik/dynamic.yaml
```

## Deploying Other Stacks

To add new stacks to this directory:

1. Create a new `<service>-stack.yaml` file
2. Deploy with: `docker stack deploy -c <service>-stack.yaml <service>`
3. Update this README with deployment instructions
