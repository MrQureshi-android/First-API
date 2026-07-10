# BE-01 Minimal Backend

Tiny Node.js backend with two JSON endpoints.

## Run locally

```bash
node server.js
```

Server: http://localhost:3000

## Endpoints

- GET / -> { "message": "Hello from BE-01" }
- GET /status -> { "ok": true }

## Test with curl

```bash
curl http://localhost:3000/
curl http://localhost:3000/status
```
