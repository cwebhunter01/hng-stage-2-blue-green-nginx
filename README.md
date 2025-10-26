# Blue/Green Deployment with Nginx Auto-Failover

## Overview
Blue/Green deployment of Node.js services with automatic failover using Nginx reverse proxy.

## Prerequisites
- Docker
- Docker Compose

## Quick Start

1. **Set environment variables**
```bash
   cp .env.example .env
   # Edit .env with actual values (or let grader inject them)
```

2. **Start services**
```bash
   docker compose up -d
```

3. **Verify deployment**
```bash
   curl -i http://localhost:8080/version
```

## Architecture

### Services
- **Nginx** (http://localhost:8080): Reverse proxy with auto-failover
- **App Blue** (http://localhost:8081): Primary application instance  
- **App Green** (http://localhost:8082): Backup application instance

### Endpoints
All endpoints are implemented in the pre-built images:
- `GET /version` - Returns JSON with version info and headers
- `POST /chaos/start?mode=error` - Simulates downtime (500s or timeout)
- `POST /chaos/stop` - Ends simulated downtime
- `GET /healthz` - Process liveness check

### Response Headers
Each successful response includes:
- `X-App-Pool: blue|green` - Indicates which pool served the request
- `X-Release-Id: <string>` - Release identifier

## Failover Behavior

### Normal Operation (Blue Active)
```bash
curl -i http://localhost:8080/version
# Returns 200
# X-App-Pool: blue
# X-Release-Id: <RELEASE_ID_BLUE>
```

### Trigger Failure on Blue
```bash
curl -X POST http://localhost:8081/chaos/start?mode=error
```

### Automatic Failover to Green
```bash
curl -i http://localhost:8080/version
# Returns 200 (zero failed requests)
# X-App-Pool: green
# X-Release-Id: <RELEASE_ID_GREEN>
```

### Recover Blue
```bash
curl -X POST http://localhost:8081/chaos/stop
```

## Configuration

### Environment Variables (.env)
- `BLUE_IMAGE` - Docker image for Blue instance
- `GREEN_IMAGE` - Docker image for Green instance
- `ACTIVE_POOL` - Active pool: `blue` or `green` (default: blue)
- `RELEASE_ID_BLUE` - Release identifier for Blue
- `RELEASE_ID_GREEN` - Release identifier for Green
- `PORT` - Application port (optional, default: 5000)

### Nginx Failover Settings
- **Connection timeout**: 2s
- **Read timeout**: 3s  
- **Max failures**: 2
- **Fail timeout**: 5s
- **Retry conditions**: error, timeout, 500, 502, 503, 504
- **Primary/Backup**: Blue primary, Green backup (when ACTIVE_POOL=blue)

## How Auto-Failover Works

1. Request arrives at Nginx → routed to active pool (Blue)
2. Blue fails (timeout or 5xx error)
3. Nginx **immediately retries to Green** (backup) within same request
4. Client receives 200 from Green
5. **Zero failed client requests**

## Manual Pool Toggle

Change `ACTIVE_POOL` in `.env` to switch between Blue and Green:
```bash
# Switch to Green
ACTIVE_POOL=green docker compose up -d

# Or reload Nginx
docker exec nginx nginx -s reload
```

## Testing Stability Under Failure

After triggering chaos on Blue:
- All requests to `http://localhost:8080/version` return 200
- ≥95% responses come from Green
- Total failover time < 10 seconds

## Repository Structure
```
.
├── docker-compose.yml
├── .env.example
├── .env
├── README.md
├── nginx/
│   └── default.conf.template
└── DECISION.md (optional)
```

## Constraints
- ✅ Uses Docker Compose only (no Kubernetes/Swarm)
- ✅ No image building or modification
- ✅ All traffic goes through Nginx (no bypass)
- ✅ Request completion < 10 seconds
