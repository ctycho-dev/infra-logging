# Infrastructure Logging with Fluent Bit

Lightweight log aggregation for Docker containers using Fluent Bit.

## What This Does

Fluent Bit reads logs from your Docker containers and ships them to Elasticsearch (or other destinations). Your applications don't need to know about Fluent Bit - they just write to stdout as usual.

## Quick Start

**1. Start your application:**
cd /path/to/your-app
docker-compose up -d

**2. Start Fluent Bit:**
cd /path/to/infra-logging
cp .env.example .env
docker-compose up

**3. Make requests to your app - watch logs appear in real-time**

## How It Works

### Fluent Bit reads from Docker's log files
Docker writes container logs to /var/lib/docker/containers/. Fluent Bit tails these files.

### Parses nested JSON
Your app logs JSON → Docker wraps it in more JSON → Fluent Bit extracts both layers.

### Filters by application
Only logs with "name": "app.*" are kept (your FastAPI logs). Postgres, Redis, etc. are ignored.

## Troubleshooting

**No logs appearing?**
- Check Fluent Bit is running: docker ps | grep fluent-bit
- View Fluent Bit logs: docker-compose logs -f fluent-bit

## Resources

- Fluent Bit Docs: https://docs.fluentbit.io/
- Docker Logging: https://docs.docker.com/config/containers/logging/
