# _NexusCore_v3_build
New layout for front and back end .
version: '3.8'

services:
  # ===================== REDIS =====================
  redis:
    image: redis:7-alpine
    container_name: nexuscore-redis
    restart: unless-stopped
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ===================== BACKEND API =====================
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: nexuscore-backend
    restart: unless-stopped
    ports:
      - "4000:4000"
    environment:
      - NODE_ENV=production
      - PORT=4000
      - REDIS_URL=redis://redis:6379
      - HYBRID_PUBLIC_KEY=${HYBRID_PUBLIC_KEY}
      - HYBRID_PRIVATE_KEY=${HYBRID_PRIVATE_KEY}
    depends_on:
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:4000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # ===================== STREAM WORKER =====================
  stream-worker:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: nexuscore-stream-worker
    restart: unless-stopped
    command: node dist/workers/stream-consumer.js
    environment:
      - REDIS_URL=redis://redis:6379
    depends_on:
      redis:
        condition: service_healthy
      backend:
        condition: service_started

  # ===================== TRADE DESK (Frontend) =====================
  trade-desk:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: nexuscore-trade-desk
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - NEXT_PUBLIC_PUMP_MINT=${NEXT_PUBLIC_PUMP_MINT}
      - NEXT_PUBLIC_NEW_TOKEN_MINT=${NEXT_PUBLIC_NEW_TOKEN_MINT}
      - NEXT_PUBLIC_SOLANA_RPC=${NEXT_PUBLIC_SOLANA_RPC}
      - NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID=${NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID}
      - NEXT_PUBLIC_BACKEND_URL=http://backend:4000
    depends_on:
      backend:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000"]
      interval: 30s
      timeout: 10s
      retries: 3

  # ===================== PROMETHEUS =====================
  prometheus:
    image: prom/prometheus:v2.53.0
    container_name: nexuscore-prometheus
    restart: unless-stopped
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
    profiles:
      - monitoring

  # ===================== GRAFANA =====================
  grafana:
    image: grafana/grafana:11.1.0
    container_name: nexuscore-grafana
    restart: unless-stopped
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_ADMIN_PASSWORD:-StrongPassword123!}
    volumes:
      - ./grafana:/etc/grafana/provisioning
      - grafana_data:/var/lib/grafana
    ports:
      - "3001:3000"
    depends_on:
      - prometheus
    profiles:
      - monitoring

volumes:
  prometheus_data:
  grafana_data:
  redis_data:
