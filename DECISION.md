# Architecture & Design Decisions

## Nginx Upstream Strategy

### Why Primary/Backup Pattern?
The task requires:
- "Blue is active by default, Green is backup"
- "On Blue's failure: Nginx automatically switches to Green with zero failed client requests"

I implemented this using Nginx's `backup` directive:
```nginx
upstream blue {
    server app_blue:5000 max_fails=2 fail_timeout=5s;
    server app_green:5000 backup;
}
```

This ensures:
- All traffic goes to Blue normally
- On Blue failure, Nginx retries to Green **within the same client request**
- Zero 500s reach the client

### Why Both Upstreams?
```nginx
upstream blue { ... }
upstream green { ... }
```

The `ACTIVE_POOL` variable allows manual toggling between Blue and Green as the primary pool. When `ACTIVE_POOL=green`, traffic routes to the `green` upstream which has Green as primary and Blue as backup.

## Timeout Configuration

### Connection Timeout: 2s
Fast detection of unreachable servers. If Blue is down, we know within 2 seconds.

### Read Timeout: 3s
Quick identification of hanging requests or slow responses that indicate failure.

### Total Failover: ~5s
From initial request to receiving response from Green backup.

**Why these values?**
- Task requires: "requests should not be more than 10 seconds"
- Tight timeouts enable fast failover
- `max_fails=2` with `fail_timeout=5s` prevents flapping

## Retry Strategy
```nginx
proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
proxy_next_upstream_tries 2;
proxy_next_upstream_timeout 10s;
```

**Rationale:**
- Retry on all retriable conditions (error, timeout, 5xx)
- Max 2 tries (primary + backup)
- 10s total timeout (task requirement)

## Header Forwarding
```nginx
proxy_pass_request_headers on;
```

Critical for task compliance:
> "Do not strip upstream headers; forward app headers to clients"

The apps return `X-App-Pool` and `X-Release-Id` headers. Nginx must forward them unchanged.

## Environment Variable Strategy

**Passed to containers:**
- `RELEASE_ID` - So apps can return correct `X-Release-Id` header
- `PORT` - Allows flexibility in app port configuration

**Used in Nginx template:**
- `ACTIVE_POOL` - Determines which upstream to route to
- `PORT` - Configures upstream server addresses

## Port Exposure

Task requires direct access to Blue and Green for chaos triggers:
- Blue: `8081:${PORT}` - Grader calls `http://localhost:8081/chaos/start`
- Green: `8082:${PORT}` - For testing/manual chaos
- Nginx: `8080:80` - Public entrypoint for client traffic

## Network Strategy

Single bridge network (`devops_network`) ensures:
- Service discovery (app_blue, app_green hostname resolution)
- Network isolation
- Clean Docker Compose orchestration

## Why This Works

**Zero Failed Requests:**
When Blue returns 500 or times out:
1. Nginx detects failure condition
2. `proxy_next_upstream` triggers retry
3. Request sent to Green (backup)
4. Green returns 200
5. Client receives 200 (never saw the failure)

**Fast Failover:**
- Tight timeouts (2-3s) detect failures quickly
- Backup server is pre-configured (no discovery lag)
- Total time from failure to recovery: ~5s

**Manual Toggle:**
- Change `ACTIVE_POOL=green` in `.env`
- Reload: `docker exec nginx nginx -s reload`
- Zero downtime switch

## Alternative Approaches Considered

### 1. Health Checks
Could add `health_check` directive, but:
- Requires Nginx Plus (not open source)
- Task doesn't mandate it
- Passive health checks (`max_fails`) sufficient

### 2. Load Balancing
Could distribute traffic across Blue and Green, but:
- Task requires "Blue active, Green backup"
- `backup` directive enforces this strictly

### 3. Weighted Routing
Could use `weight` parameter, but:
- Doesn't match task requirement for clear primary/backup
- More complex than needed

## Conclusion

This implementation strictly adheres to task requirements:
- ✅ Zero failed client requests during failover
- ✅ Automatic switch from Blue to Green on failure
- ✅ Request retry within same client request
- ✅ Headers forwarded unchanged
- ✅ All traffic through Nginx
- ✅ <10s request completion
- ✅ Fully parameterized via .env
- ✅ No image building/modification
