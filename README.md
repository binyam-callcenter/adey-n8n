# adey-n8n

Free, self-hosted open-source **n8n** configuration for **`automation.adeyapps.com.et`** (project `adey-n8n`).

## What's Included

- **`docker-compose.yml`**: Runs the official `n8nio/n8n:latest` image with:
  - Persistent Docker volume (`adey_n8n_data` mounted at `/home/node/.n8n`)
  - Built-in `/healthz` container healthcheck
  - Reverse-proxy and webhook configuration (`WEBHOOK_URL`, `N8N_PROXY_HOPS`)
  - Default free local SQLite storage with optional external PostgreSQL support via environment variables
- **`.env.example`**: Safe placeholder environment variables (no real secrets or keys).
- **`.gitignore`**: Ensures `.env` is never committed.

---

## Quick Start

1. **Create your local `.env` file** from the example:
   ```bash
   cp .env.example .env
   ```

2. **Generate a strong encryption key** and set `N8N_ENCRYPTION_KEY` in `.env`:
   ```bash
   openssl rand -hex 32
   ```

3. **Start n8n**:
   ```bash
   docker compose up -d
   ```

4. **Check status & health**:
   ```bash
   docker compose ps
   curl -i http://127.0.0.1:5678/healthz
   ```

---

## Webhook & Reverse Proxy Notes (`automation.adeyapps.com.et`)

n8n binds to `127.0.0.1:5678` by default so it is not exposed directly to the public internet. Place a TLS reverse proxy in front of it for **`automation.adeyapps.com.et`**:

- **DNS**: Point an `A` (or `CNAME`) record for `automation.adeyapps.com.et` to your host server.
- **Proxy headers & WebSockets**: n8n's editor uses WebSockets/SSE for live execution updates. Ensure `Upgrade` and `Connection` headers are forwarded.
- **Webhook URL**: `WEBHOOK_URL=https://automation.adeyapps.com.et/` and `N8N_PROXY_HOPS=1` are preconfigured so OAuth callbacks and webhook triggers generate `https://automation.adeyapps.com.et/...` URLs.

### Example: Caddy (`/etc/caddy/Caddyfile`)
```caddy
automation.adeyapps.com.et {
    reverse_proxy 127.0.0.1:5678
}
```

### Example: Nginx
```nginx
server {
    listen 443 ssl http2;
    server_name automation.adeyapps.com.et;

    location / {
        proxy_pass http://127.0.0.1:5678;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        chunked_transfer_encoding off;
        proxy_buffering off;
        proxy_cache off;
    }
}
```

---

## Database Options (Free Tier)

- **Default (SQLite)**: Uses `DB_TYPE=sqlite` and stores workflows, credentials (encrypted with `N8N_ENCRYPTION_KEY`), and execution data in the persistent `adey_n8n_data` volume—zero external cost.
- **Optional PostgreSQL (e.g. existing Supabase Free Tier project)**:
  1. Set `DB_TYPE=postgresdb` in `.env`.
  2. Fill in `DB_POSTGRESDB_HOST`, `DB_POSTGRESDB_PORT`, `DB_POSTGRESDB_DATABASE`, `DB_POSTGRESDB_USER`, and `DB_POSTGRESDB_PASSWORD` using your existing free-tier database credentials.
  3. Restart with `docker compose up -d`.

> **Security note**: Back up your `N8N_ENCRYPTION_KEY` safely. Without it, stored credentials cannot be decrypted. Never commit `.env` to Git.

---

## አጭር የአማርኛ መመሪያ (Short Amharic Guide)

ይህ ፕሮጀክት (`adey-n8n`) ክፍት ምንጭ (open-source) የሆነውን **n8n** በነጻ በራስ ሰርቨር (self-host) ለማስኬድ የተዘጋጀ ውቅር ነው። ለወደፊቱ **`automation.adeyapps.com.et`** ላይ እንዲሰራ ተዘጋጅቷል።

- **አጀማመር**: `.env.example` ፋይልን ወደ `.env` ገልብጠው (`cp .env.example .env`)፣ የራስዎን `N8N_ENCRYPTION_KEY` ያስገቡና `docker compose up -d` ያስኪዱ።
- **መረጃ ማስቀመጫ (Storage)**: በነባሪነት ነጻ የሆነውን SQLite በቋሚ የDocker ቮሊዩም (`adey_n8n_data`) ውስጥ ይጠቀማል። ከፈለጉ በ`.env` ውስጥ `DB_TYPE=postgresdb` በማድረግ ከነጻ PostgreSQL (ለምሳሌ Supabase free tier) ጋር ማገናኘት ይችላሉ።
- **ደህንነት**: `.env` ፋይልን እና ምስጢራዊ ቁልፎችን በፍጹም ወደ GitHub አይላኩ (`.gitignore` ይከላከላል)።
