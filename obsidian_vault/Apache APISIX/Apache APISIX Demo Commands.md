
# Demo Commands

Run commands from the `demo/` directory unless noted otherwise.
## Stack Lifecycle

### Start or update services

```bash
docker compose up -d

# Starts 'etcd', 'apisix', and 'backend' in the background according to 'compose.yaml'.
```
### Check running containers

```bash
docker compose ps

# Shows current container names, statuses, and port mappings.
```
### Recreate APISIX after config changes

```bash
docker compose up -d --force-recreate apisix

# Forces Docker Compose to recreate the `apisix` container so updates to `config.yaml` take effect.
```
### Stop and remove containers + volumes

```bash
docker compose down -v

# Stops and deletes the demo containers, network, and named/anonymous volumes (resets 'etcd' state between runs).
```
## Admin API & Routing

### List existing routes

```bash
curl -i "http://127.0.0.1:9180/apisix/admin/routes" -H "X-API-KEY: edd1c9f034335f136f87ad84b625c8f1"

# Queries the Admin API on port '9180' to verify authentication and inspect configured routes.
```
### Create or update route `1`

```bash
curl -X PUT "http://127.0.0.1:9180/apisix/admin/routes/1"
	-H "X-API-KEY: edd1c9f034335f136f87ad84b625c8f1"
	-H "Content-Type: application/json"
	-d '{"uri": "/anything/*", "upstream": {"type": "roundrobin", "nodes": {"backend:80": 1}}}'

# Creates or replaces route '1' so requests matching '/anything/*' are forwarded via round-robin to 'backend:80'.
```
## Gateway Traffic Test

### Send a test request through APISIX

```bash
curl -i "http://127.0.0.1:9080/anything/hello"

# Sends a request to the APISIX data plane on port '9080', which routes it to 'backend' and returns the response headers and body.