# How to Install docker

Follow steps 1-3 of this page https://docs.docker.com/engine/install/ubuntu/



# Vaultwarden Docker Setup

## Step 1 — Create project directory
```
mkdir ~/vaultwarden-docker
cd ~/vaultwarden-docker
```

## Step 2 — Create SSL certificate
```
mkdir ssl
openssl req -x509 -newkey rsa:4096 -keyout ssl/key.pem -out ssl/cert.pem -days 365 -nodes -subj "/CN=docker01-trevor"
this is needed because vaultwarden is run on https
```

## Step 3 — Create docker-compose.yml
Create a file called docker-compose.yml with the following contents:
```yaml
version: '3.8'

services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    ports:
      - "8443:80"
    volumes:
      - vaultwarden-data:/data
      - ./ssl:/ssl
    environment:
      - DATABASE_URL=postgresql://vaultwarden:password@postgres:5432/vaultwarden
      - ADMIN_TOKEN=mysecrettoken
      - WEBSOCKET_ENABLED=true
      - ROCKET_TLS={certs="/ssl/cert.pem",key="/ssl/key.pem"}
    depends_on:
      - postgres
    restart: always

  postgres:
    image: postgres:15-alpine
    container_name: vaultwarden-postgres
    volumes:
      - postgres-data:/var/lib/postgresql/data
    environment:
      - POSTGRES_USER=vaultwarden
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=vaultwarden
    restart: always

volumes:
  vaultwarden-data:
  postgres-data:
```

## Step 4 — Start the containers
```
docker-compose up -d
```

## Step 5 — Verify containers are running
```
docker ps
```
You should see both vaultwarden and vaultwarden-postgres running and healthy.

<img width="1276" height="102" alt="image" src="https://github.com/user-attachments/assets/0b906ade-c7b9-42e2-8f60-7fe14bc57053" />
