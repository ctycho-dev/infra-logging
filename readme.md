# Infrastructure Logging with Fluent Bit

Ship Docker logs to Elasticsearch over HTTPS.

## Quick Setup

```bash
# 1. Configure
cp .env.example .env
nano .env  # Add your credentials

# 2. Create directories
sudo mkdir -p /var/log/flb-storage/
sudo chown $(whoami):$(whoami) /var/log/flb-storage/

# 3. Test Elasticsearch connection
curl -u "elastic:password" https://elk.nounsintern.wtf:9200/_cluster/health

# 4. Start
docker-compose up -d

# 5. Check logs
docker-compose logs -f fluent-bit
```

## Environment Variables

```bash
ELK_HOST=elk.nounsintern.wtf
ELK_PORT=9200
ES_USER=elastic
ES_PASSWORD=your_password
SERVER_NAME=vps1-app
ENVIRONMENT=production
```

## Architecture

```
App → Docker logs → Fluent Bit → HTTPS/TLS → Elasticsearch
```

## Troubleshooting

**No logs appearing?**
```bash
docker-compose logs -f fluent-bit
```

**Test Elasticsearch:**
```bash
curl -u elastic:pass https://elk.nounsintern.wtf:9200/
```

**Common errors:**
- `unexpected EOF` - Elasticsearch HTTPS not configured
- `HTTP status=401` - Wrong password in `.env`
- `connection failed` - Check DNS: `dig elk.nounsintern.wtf`

## What Gets Logged

- `request_id` - Trace requests
- `user_email` - User activity
- `latency_s` - Performance metrics
- `levelname` - ERROR/INFO/DEBUG
- `server_name` - Which VPS
- `environment` - prod/staging/dev
