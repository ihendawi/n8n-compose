# n8n-compose

A Docker Compose setup for running n8n with Traefik reverse proxy and automatic SSL certificates.

## Setup Instructions

Follow these steps to set up and run n8n with Docker Compose:

### 1. Clone the repository
```bash
git clone https://github.com/ihendawi/n8n-compose.git
```

### 2. Navigate to the project directory
```bash
cd n8n-compose
```

### 3. Create the local-files directory
```bash
mkdir local-files
```

### 4. Create the environment file
Create a `.env` file in the root directory with the following content:

```env
# Domain configuration
DOMAIN_NAME=your-domain.com
SUBDOMAIN=n8n

# SSL Email for Let's Encrypt
SSL_EMAIL=your-email@example.com

# Timezone
GENERIC_TIMEZONE=UTC
```

**Note:** Replace `your-domain.com` with your actual domain name and `your-email@example.com` with your actual email address.

### 5. Start the services
```bash
docker compose -f n8ncompose.yml up -d
```

This will start both Traefik (reverse proxy) and n8n services. n8n will be accessible at `https://n8n.your-domain.com` (replace with your actual domain).

## Alternative: Local Development Setup

If you want to run n8n locally for development or testing purposes without SSL and domain configuration, you can access n8n directly at `http://localhost:5678`.

### Option 1: Use only n8n service (recommended for local development)
Create a `docker-compose.local.yml` file:

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - WEBHOOK_URL=http://localhost:5678/
      - GENERIC_TIMEZONE=UTC
      - TZ=UTC
    volumes:
      - n8n_data:/home/node/.n8n
      - ./local-files:/files

volumes:
  n8n_data:
```

Then run:
```bash
docker compose -f docker-compose.local.yml up -d
```

### Option 2: Use existing compose file with port mapping
If you prefer to use the existing `n8ncompose.yml` file, n8n is already configured to be accessible at `http://localhost:5678` through the port mapping `127.0.0.1:5678:5678`. Just create a minimal `.env` file:

```env
DOMAIN_NAME=localhost
SUBDOMAIN=n8n
SSL_EMAIL=test@example.com
GENERIC_TIMEZONE=UTC
```

Then run:
```bash
docker compose -f n8ncompose.yml up -d
```

**Note:** With this setup, you can access n8n at `http://localhost:5678` directly, bypassing Traefik.
