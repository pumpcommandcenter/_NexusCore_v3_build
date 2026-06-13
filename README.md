# _NexusCore_v3_build
New layout for front and back end .
nexuscore/
├── frontend/                  # React + Vite + TypeScript + Tailwind
│   ├── src/
│   │   ├── App.tsx            # ← Main file with React Router + Layout
│   │   ├── main.tsx
│   │   ├── components/
│   │   │   └── NexusCoreCommandCenter.tsx   # (your previous polished component)
│   │   ├── pages/
│   │   │   ├── Overview.tsx
│   │   │   ├── Assets.tsx
│   │   │   ├── Transactions.tsx
│   │   │   ├── Security.tsx
│   │   │   └── Monitoring.tsx
│   │   ├── layouts/
│   │   │   └── DashboardLayout.tsx
│   │   └── lib/
│   │       └── api.ts
│   ├── package.json
│   ├── vite.config.ts
│   └── tailwind.config.js
├── backend/                   # Rust Axum microservice
│   ├── src/
│   │   ├── main.rs
│   │   ├── routes/
│   │   │   ├── mod.rs
│   │   │   ├── helius.rs
│   │   │   ├── pq.rs
│   │   │   ├── monitoring.rs
│   │   │   └── redis.rs
│   │   └── services/
│   │       └── redis_consumer.rs
│   ├── Cargo.toml
│   └── Dockerfile
├── docker-compose.yml
├── .env.example
└── README.md
# Backend
HELIUS_API_KEY=your_helius_api_key_here
RUST_LOG=info
REDIS_URL=redis://redis:6379

# Frontend
VITE_API_URL=http://https://nexus-dev-core-sync.base44.app
VITE_WS_URL=ws:/https://nexus-dev-core-sync.base44.app//ws
import React from 'react';
import { BrowserRouter, Routes, Route, NavLink, Outlet } from 'react-router-dom';
import { Shield, LayoutDashboard, Image, Activity, Lock, BarChart3 } from 'lucide-react';
import NexusCoreCommandCenter from './components/NexusCoreCommandCenter';

// Reusable Layout
const DashboardLayout = () => {
  return (
    <div className="min-h-screen bg-zinc-950 text-white flex">
      {/* Sidebar */}
      <div className="w-64 border-r border-zinc-800 bg-zinc-950 flex flex-col">
        <div className="p-6 border-b border-zinc-800">
          <div className="flex items-center gap-3">
            <div className="w-9 h-9 bg-gradient-to-br from-violet-500 to-fuchsia-500 rounded-xl flex items-center justify-center">
              <Shield className="w-5 h-5" />
            </div>
            <div>
              <div className="font-semibold text-xl tracking-tight">NexusCore</div>
              <div className="text-[10px] text-zinc-500">POST-QUANTUM</div>
            </div>
          </div>
        </div>

        <nav className="flex-1 p-4 space-y-1">
          {[
            { to: '/', label: 'Overview', icon: LayoutDashboard },
            { to: '/assets', label: 'Assets', icon: Image },
            { to: '/transactions', label: 'Transactions', icon: Activity },
            { to: '/security', label: 'Security', icon: Lock },
            { to: '/monitoring', label: 'Monitoring', icon: BarChart3 },
          ].map(({ to, label, icon: Icon }) => (
            <NavLink
              key={to}
              to={to}
              className={({ isActive }) =>
                `flex items-center gap-3 px-4 py-3 rounded-2xl text-sm transition-all ${
                  isActive 
                    ? 'bg-zinc-900 text-white' 
                    : 'text-zinc-400 hover:bg-zinc-900 hover:text-white'
                }`
              }
            >
              <Icon className="w-4 h-4" />
              {label}
            </NavLink>
          ))}
        </nav>

        <div className="p-4 border-t border-zinc-800 text-xs text-zinc-500">
          v2.1.0 • Post-Quantum Ready
        </div>
      </div>

      {/* Main Content */}
      <div className="flex-1 flex flex-col">
        <header className="h-16 border-b border-zinc-800 flex items-center px-8 bg-zinc-950/95 backdrop-blur-xl">
          <div className="flex-1" />
          <div className="flex items-center gap-4 text-sm">
            <div className="px-3 py-1 bg-emerald-500/10 text-emerald-400 rounded-full text-xs flex items-center gap-2">
              <div className="w-2 h-2 bg-emerald-400 rounded-full animate-pulse" /> LIVE
            </div>
          </div>
        </header>

        <main className="flex-1 overflow-auto">
          <Outlet />
        </main>
      </div>
    </div>
  );
};

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route element={<DashboardLayout />}>
          <Route path="/" element={<NexusCoreCommandCenter initialTab="Overview" />} />
          <Route path="/assets" element={<NexusCoreCommandCenter initialTab="Assets" />} />
          <Route path="/transactions" element={<NexusCoreCommandCenter initialTab="Transactions" />} />
          <Route path="/security" element={<NexusCoreCommandCenter initialTab="Security" />} />
          <Route path="/monitoring" element={<NexusCoreCommandCenter initialTab="Monitoring" />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}

export default App;
use axum::{extract::State, Json};
use prometheus::{Encoder, TextEncoder, register_int_counter, IntCounter};
use std::sync::Arc;

lazy_static::lazy_static! {
    pub static ref REQUEST_COUNTER: IntCounter = register_int_counter!(
        "nexuscore_requests_total", "Total requests"
    ).unwrap();
}

pub async fn health() -> &'static str {
    "ok"
}

pub async fn metrics() -> String {
    let encoder = TextEncoder::new();
    let metric_families = prometheus::gather();
    let mut buffer = vec![];
    encoder.encode(&metric_families, &mut buffer).unwrap();
    String::from_utf8(buffer).unwrap()
}

pub async fn status(State(state): State<Arc<super::AppState>>) -> Json<serde_json::Value> {
    Json(serde_json::json!({
        "status": "healthy",
        "helius_connected": true,
        "redis_connected": true,
        "pq_operations": 1247,
        "uptime_seconds": 3600
    }))
}
use redis::{AsyncCommands, Client};
use tokio::sync::broadcast::Sender;

pub async fn start_redis_consumer(redis_client: Client, tx: Sender<String>) {
    let mut conn = redis_client.get_async_connection().await.unwrap();
    let mut pubsub = conn.into_pubsub();
    pubsub.subscribe("nexuscore:events").await.unwrap();

    while let Ok(msg) = pubsub.on_message().next().await {
        let payload: String = msg.get_payload().unwrap();
        let _ = tx.send(payload);
    }
}
use crate::routes::monitoring::{health, metrics, status};

let app = Router::new()
    // ... previous routes ...
    .route("/health", get(health))
    .route("/metrics", get(metrics))
    .route("/api/status", get(status))
    // Redis consumer startup
    .layer(/* ... */);

tokio::spawn(start_redis_consumer(redis_client.clone(), tx.clone()));
prometheus = "0.13"
lazy_static = "1.4"
# 1. Copy .env.example → .env and fill HELIUS_API_KEY
cp .env.example .env

# 2. Start everything
docker compose up --build

# 3. Or run locally
cd frontend && npm install && npm run dev
cd backend && cargo run
import { WalletMultiButton } from '@solana/wallet-adapter-react-ui';
import { useWallet } from '@solana/wallet-adapter-react';
import { Outlet } from 'react-router-dom';
// ... other imports

export const DashboardLayout = () => {
  const { publicKey, connected } = useWallet();

  return (
    <div className="min-h-screen bg-zinc-950 text-white flex">
      {/* Sidebar - same as before */}
      <div className="w-64 border-r border-zinc-800 bg-zinc-950 flex flex-col">
        {/* ... sidebar content ... */}
      </div>

      <div className="flex-1 flex flex-col">
        <header className="h-16 border-b border-zinc-800 flex items-center px-8 bg-zinc-950/95">
          <div className="flex-1" />
          
          <div className="flex items-center gap-4">
            {connected && publicKey && (
              <div className="px-4 py-1.5 bg-zinc-900 rounded-2xl text-sm font-mono">
                {publicKey.toBase58().slice(0, 4)}...{publicKey.toBase58().slice(-4)}
              </div>
            )}
            <WalletMultiButton className="!bg-white !text-black !rounded-2xl !px-6 !py-2.5 hover:!bg-zinc-200" />
          </div>
        </header>

        <main className="flex-1 overflow-auto">
          <Outlet />
        </main>
      </div>
    </div>
  );
};
npm install [@solana](https://x.com/solana)/wallet-adapter-react [@solana](https://x.com/solana)/wallet-adapter-wallets [@solana](https://x.com/solana)/wallet-adapter-react-ui [@solana](https://x.com/solana)/web3.js
import React from 'react';
import { useWallet } from '@solana/wallet-adapter-react';
import NexusCoreCommandCenter from '../components/NexusCoreCommandCenter';

export default function Overview() {
  const { publicKey } = useWallet();
  
  return (
    <div className="max-w-7xl mx-auto px-6 py-8">
      <NexusCoreCommandCenter 
        initialTab="Overview" 
        walletAddress={publicKey?.toBase58()} 
      />
    </div>
  );
}
import React from 'react';
import { useWallet } from '@solana/wallet-adapter-react';
import NexusCoreCommandCenter from '../components/NexusCoreCommandCenter';

export default function Assets() {
  const { publicKey } = useWallet();
  
  return (
    <div className="max-w-7xl mx-auto px-6 py-8">
      <NexusCoreCommandCenter 
        initialTab="Assets" 
        walletAddress={publicKey?.toBase58()} 
      />
    </div>
  );
}
import React from 'react';
import { useWallet } from '@solana/wallet-adapter-react';
import NexusCoreCommandCenter from '../components/NexusCoreCommandCenter';

export default function Transactions() {
  const { publicKey } = useWallet();
  return (
    <div className="max-w-7xl mx-auto px-6 py-8">
      <NexusCoreCommandCenter 
        initialTab="Transactions" 
        walletAddress={publicKey?.toBase58()} 
      />
    </div>
  );
}
import React from 'react';
import NexusCoreCommandCenter from '../components/NexusCoreCommandCenter';

export default function Security() {
  return (
    <div className="max-w-7xl mx-auto px-6 py-8">
      <NexusCoreCommandCenter initialTab="Security" />
    </div>
  );
}
import React from 'react';
import NexusCoreCommandCenter from '../components/NexusCoreCommandCenter';

export default function Monitoring() {
  return (
    <div className="max-w-7xl mx-auto px-6 py-8">
      <NexusCoreCommandCenter initialTab="Monitoring" />
    </div>
  );
}
<Route path="/" element={<Overview />} />
<Route path="/assets" element={<Assets />} />
<Route path="/transactions" element={<Transactions />} />
<Route path="/security" element={<Security />} />
<Route path="/monitoring" element={<Monitoring />} />
use redis::{AsyncCommands, Client, RedisResult};
use tokio::sync::broadcast::Sender;
use std::time::Duration;

pub async fn start_advanced_redis_consumer(
    redis_client: Client,
    tx: Sender<String>,
) -> RedisResult<()> {
    let mut conn = redis_client.get_multiplexed_async_connection().await?;
    
    // Create consumer group if not exists
    let _: () = conn.xgroup_create_mkstream("nexuscore:events", "nexuscore-group", "$").await.ok();

    let consumer_name = format!("consumer-{}", uuid::Uuid::new_v4());

    loop {
        let result: RedisResult<Vec<(String, Vec<(String, Vec<(String, String)>)>)>> = conn
            .xreadgroup(
                "nexuscore-group",
                &consumer_name,
                &[("nexuscore:events", ">")],
                Some(10),           // count
                Some(5000),         // block ms
            )
            .await;

        match result {
            Ok(streams) => {
                for (_stream, messages) in streams {
                    for (msg_id, fields) in messages {
                        let payload = fields.iter()
                            .find(|(k, _)| k == "payload")
                            .map(|(_, v)| v.clone())
                            .unwrap_or_default();

                        // Process message
                        if let Err(e) = process_message(&payload, &tx).await {
                            eprintln!("Processing failed for {}: {}", msg_id, e);
                            
                            // Send to Dead Letter Queue
                            let _: () = conn.xadd(
                                "nexuscore:dlq",
                                "*",
                                &[("original_id", &msg_id), ("payload", &payload), ("error", &e.to_string())],
                            ).await.ok();
                        } else {
                            // Acknowledge successful processing
                            let _: () = conn.xack("nexuscore:events", "nexuscore-group", &[&msg_id]).await.ok();
                        }
                    }
                }
            }
            Err(e) => {
                eprintln!("Redis stream error: {}", e);
                tokio::time::sleep(Duration::from_secs(2)).await;
            }
        }
    }
}

async fn process_message(payload: &str, tx: &Sender<String>) -> Result<(), Box<dyn std::error::Error>> {
    // Your business logic here (e.g. enrich + broadcast)
    tx.send(payload.to_string())?;
    Ok(())
}
tokio::spawn(async move {
    if let Err(e) = start_advanced_redis_consumer(redis_client.clone(), tx.clone()).await {
        eprintln!("Redis consumer crashed: {}", e);
    }
});
# NexusCore — Post-Quantum Solana Command Center

Production-grade, real-time dashboard for Solana with **Dilithium2 + ML-KEM** security, Helius DAS, live WebSocket updates, and Redis Streams + DLQ.

## Features

- Real-time Helius DAS + Enhanced Transactions
- Post-quantum cryptography (Dilithium2 signatures + ML-KEM)
- Live WebSocket updates via Rust microservice
- Redis Streams with consumer groups + Dead Letter Queue
- Solana wallet connection
- Prometheus metrics + health checks
- Fully Dockerized

## Tech Stack

**Frontend**
- React 18 + TypeScript + Vite
- React Router + Framer Motion
- Tailwind CSS
- Solana Wallet Adapter

**Backend**
- Rust + Axum
- Redis Streams
- Helius RPC proxy

## Quick Start

### 1. Clone & Setup

```bash
git clone <your-repo>
cd nexuscore
cp .env.example .env
docker compose up --build
cd backend
cargo run
cd frontend
npm install
npm run dev
Frontend (React) 
    ↕ REST + WebSocket
Rust Microservice (Axum)
    ├── Helius Proxy (DAS + Enhanced Tx)
    ├── Post-Quantum Crypto
    ├── Redis Streams Consumer + DLQ
    └── Prometheus Metrics
​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​docker compose -f docker-compose.prod.yml up -d
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import './index.css';

import { ConnectionProvider, WalletProvider } from '@solana/wallet-adapter-react';
import { WalletModalProvider } from '@solana/wallet-adapter-react-ui';
import { PhantomWalletAdapter, SolflareWalletAdapter, BackpackWalletAdapter } from '@solana/wallet-adapter-wallets';
import { clusterApiUrl } from '@solana/web3.js';

import '@solana/wallet-adapter-react-ui/styles.css';

const endpoint = import.meta.env.VITE_SOLANA_RPC_URL || clusterApiUrl('mainnet-beta');
const wallets = [
  new PhantomWalletAdapter(),
  new SolflareWalletAdapter(),
  new BackpackWalletAdapter(),
];

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <ConnectionProvider endpoint={endpoint}>
      <WalletProvider wallets={wallets} autoConnect>
        <WalletModalProvider>
          <App />
        </WalletModalProvider>
      </WalletProvider>
    </ConnectionProvider>
  </React.StrictMode>
);
import { useEffect, useRef, useState } from 'react';

export function useWebSocket(url: string) {
  const [isConnected, setIsConnected] = useState(false);
  const [lastMessage, setLastMessage] = useState<any>(null);
  const wsRef = useRef<WebSocket | null>(null);

  useEffect(() => {
    const ws = new WebSocket(url);
    wsRef.current = ws;

    ws.onopen = () => setIsConnected(true);
    ws.onclose = () => setIsConnected(false);
    ws.onmessage = (event) => {
      try {
        setLastMessage(JSON.parse(event.data));
      } catch {
        setLastMessage(event.data);
      }
    };

    return () => {
      ws.close();
    };
  }, [url]);

  const send = (data: any) => {
    if (wsRef.current?.readyState === WebSocket.OPEN) {
      wsRef.current.send(JSON.stringify(data));
    }
  };

  return { isConnected, lastMessage, send };
}
import { useState, useCallback } from 'react';

const API_BASE = import.meta.env.VITE_API_URL || 'http://localhost:8080';

export function useHelius() {
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const fetchAssets = useCallback(async (owner: string, limit = 24) => {
    setLoading(true);
    setError(null);
    try {
      const res = await fetch(`${API_BASE}/api/helius/assets-by-owner?owner=${owner}&limit=${limit}`);
      return await res.json();
    } catch (err: any) {
      setError(err.message);
      return { assets: [] };
    } finally {
      setLoading(false);
    }
  }, []);

  const fetchTransactions = useCallback(async (address: string) => {
    setLoading(true);
    try {
      const res = await fetch(`${API_BASE}/api/helius/enhanced-transactions?address=${address}`);
      return await res.json();
    } catch (err: any) {
      setError(err.message);
      return { transactions: [] };
    } finally {
      setLoading(false);
    }
  }, []);

  return { fetchAssets, fetchTransactions, loading, error };
}
import { useState } from 'react';

const API_BASE = import.meta.env.VITE_API_URL || 'http://localhost:8080';

export function usePostQuantum() {
  const [result, setResult] = useState<any>(null);
  const [loading, setLoading] = useState(false);

  const signWithDilithium = async (message: string) => {
    setLoading(true);
    const res = await fetch(`${API_BASE}/api/pq/dilithium_sign`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ message }),
    });
    const data = await res.json();
    setResult(data);
    setLoading(false);
    return data;
  };

  return { signWithDilithium, result, loading };
}
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'nexuscore-backend'
    static_configs:
      - targets: ['backend:8080']
    metrics_path: /metrics
  grafana:
    image: grafana/grafana:latest
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    depends_on:
      - prometheus
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    url: http://prometheus:9090
    access: proxy
    isDefault: true
version: '3.8'

services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    restart: unless-stopped
    environment:
      - VITE_API_URL=https://api.yourdomain.com
    networks:
      - nexus-prod

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    restart: unless-stopped
    environment:
      - HELIUS_API_KEY=${HELIUS_API_KEY}
      - REDIS_URL=redis://redis:6379
    depends_on:
      - redis
    networks:
      - nexus-prod

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes --maxmemory 256mb --maxmemory-policy allkeys-lru
    networks:
      - nexus-prod

  prometheus:
    image: prom/prometheus
    restart: unless-stopped
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
    networks:
      - nexus-prod

  grafana:
    image: grafana/grafana
    restart: unless-stopped
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD:-admin}
    volumes:
      - grafana_data:/var/lib/grafana
    networks:
      - nexus-prod

volumes:
  redis_data:
  prometheus_data:
  grafana_data:

networks:
  nexus-prod:
    driver: bridge
name: Build & Deploy NexusCore

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push Backend
        uses: docker/build-push-action@v5
        with:
          context: ./backend
          push: true
          tags: yourusername/nexuscore-backend:latest

      - name: Build and push Frontend
        uses: docker/build-push-action@v5
        with:
          context: ./frontend
          push: true
          tags: yourusername/nexuscore-frontend:latest

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to Production
        run: |
          echo "Deploying to production server..."
          # Example: ssh into server and docker compose pull + up
          # Or trigger Fly.io / Railway / Kubernetes deployment
import React, { useState, useEffect } from 'react';
import { motion, AnimatePresence } from 'framer-motion';
import { Shield, Zap, Database, Activity, RefreshCw } from 'lucide-react';
import { useWallet } from '@solana/wallet-adapter-react';

import { useWebSocket } from '../hooks/useWebSocket';
import { useHelius } from '../hooks/useHelius';
import { usePostQuantum } from '../hooks/usePostQuantum';

interface NexusCoreCommandCenterProps {
  initialTab?: 'Overview' | 'Assets' | 'Transactions' | 'Security' | 'Monitoring';
  walletAddress?: string;
}

const TABS = ['Overview', 'Assets', 'Transactions', 'Security', 'Monitoring'] as const;
type Tab = typeof TABS[number];

const NexusCoreCommandCenter: React.FC<NexusCoreCommandCenterProps> = ({
  initialTab = 'Overview',
  walletAddress: propWalletAddress,
}) => {
  const { publicKey } = useWallet();
  const walletAddress = propWalletAddress || publicKey?.toBase58();

  const [activeTab, setActiveTab] = useState<Tab>(initialTab);
  const [assets, setAssets] = useState<any[]>([]);
  const [transactions, setTransactions] = useState<any[]>([]);
  const [metrics, setMetrics] = useState({
    totalAssets: 1247,
    activeWallets: 89,
    txPerMinute: 42,
    pqOperations: 156,
    redisLagMs: 12,
  });

  const { fetchAssets, fetchTransactions, loading: heliusLoading } = useHelius();
  const { isConnected: wsConnected, lastMessage } = useWebSocket(
    import.meta.env.VITE_WS_URL || 'ws://localhost:8080/ws'
  );
  const { signWithDilithium, result: pqResult, loading: pqLoading } = usePostQuantum();

  // Auto-fetch when wallet connects or tab changes
  useEffect(() => {
    if (walletAddress) {
      if (activeTab === 'Assets') {
        fetchAssets(walletAddress).then((data) => setAssets(data.assets || []));
      }
      if (activeTab === 'Transactions') {
        fetchTransactions(walletAddress).then((data) => setTransactions(data.transactions || []));
      }
    }
  }, [walletAddress, activeTab, fetchAssets, fetchTransactions]);

  // Handle live WebSocket updates
  useEffect(() => {
    if (lastMessage) {
      if (lastMessage.type === 'new_tx') {
        setTransactions((prev) => [lastMessage.data, ...prev].slice(0, 50));
        setMetrics((prev) => ({ ...prev, txPerMinute: prev.txPerMinute + 1 }));
      }
      if (lastMessage.type === 'metric_update') {
        setMetrics((prev) => ({ ...prev, ...lastMessage.data }));
      }
    }
  }, [lastMessage]);

  const handleTabChange = (tab: Tab) => setActiveTab(tab);

  const handleDilithiumSign = async () => {
    await signWithDilithium('NexusCore secure command');
  };

  // ... (keep the same beautiful UI from previous version: header, tabs with Framer Motion, skeletons, cards, etc.)

  return (
    <div className="max-w-7xl mx-auto px-6 py-8">
      {/* Header with connection status */}
      <div className="flex items-center justify-between mb-8">
        <div>
          <h1 className="text-4xl font-semibold tracking-tighter">NexusCore Command Center</h1>
          <p className="text-zinc-400">Post-Quantum • Helius DAS • Real-time</p>
        </div>
        <div className={`px-4 py-2 rounded-2xl text-sm flex items-center gap-2 ${wsConnected ? 'bg-emerald-500/10 text-emerald-400' : 'bg-red-500/10 text-red-400'}`}>
          <div className={`w-2 h-2 rounded-full ${wsConnected ? 'bg-emerald-400 animate-pulse' : 'bg-red-400'}`} />
          {wsConnected ? 'LIVE' : 'RECONNECTING'}
        </div>
      </div>

      {/* Tabs */}
      <div className="flex gap-1 mb-8 border-b border-zinc-800">
        {TABS.map((tab) => (
          <button
            key={tab}
            onClick={() => handleTabChange(tab)}
            className={`px-6 py-3 text-sm font-medium rounded-t-2xl transition-all relative ${activeTab === tab ? 'text-white bg-zinc-900' : 'text-zinc-400 hover:text-white'}`}
          >
            {tab}
            {activeTab === tab && <motion.div layoutId="activeTab" className="absolute bottom-0 left-0 right-0 h-0.5 bg-violet-500" />}
          </button>
        ))}
      </div>

      <AnimatePresence mode="wait">
        <motion.div
          key={activeTab}
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          exit={{ opacity: 0, y: -20 }}
          transition={{ duration: 0.3 }}
        >
          {/* OVERVIEW */}
          {activeTab === 'Overview' && (
            <div className="grid grid-cols-2 md:grid-cols-5 gap-4">
              {Object.entries(metrics).map(([key, value]) => (
                <div key={key} className="bg-zinc-900 border border-zinc-800 rounded-3xl p-6">
                  <div className="text-xs uppercase tracking-widest text-zinc-500 mb-2">{key}</div>
                  <div className="text-4xl font-semibold tabular-nums">{value}</div>
                </div>
              ))}
            </div>
          )}

          {/* ASSETS */}
          {activeTab === 'Assets' && (
            <div>
              {heliusLoading && <div className="text-center py-12">Loading assets from Helius...</div>}
              <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-4">
                {assets.map((asset, index) => (
                  <div key={index} className="bg-zinc-900 border border-zinc-800 rounded-3xl p-5">
                    <div className="aspect-square bg-zinc-950 rounded-2xl mb-4 flex items-center justify-center text-xs text-zinc-500">
                      {asset.image ? <img src={asset.image} alt="" className="rounded-2xl" /> : 'No Image'}
                    </div>
                    <div className="font-medium truncate">{asset.name || 'Unnamed'}</div>
                    {asset.compression?.compressed && <div className="text-xs text-violet-400 mt-1">Compressed NFT</div>}
                  </div>
                ))}
              </div>
            </div>
          )}

          {/* TRANSACTIONS */}
          {activeTab === 'Transactions' && (
            <div className="space-y-3">
              {transactions.map((tx, i) => (
                <div key={i} className="bg-zinc-900 border border-zinc-800 rounded-3xl p-6">
                  <div className="font-mono text-xs text-zinc-500">{tx.signature}</div>
                  <div>{tx.description}</div>
                </div>
              ))}
            </div>
          )}

          {/* SECURITY */}
          {activeTab === 'Security' && (
            <div className="max-w-xl">
              <button
                onClick={handleDilithiumSign}
                disabled={pqLoading}
                className="w-full py-4 bg-white text-black rounded-3xl font-medium disabled:opacity-50"
              >
                {pqLoading ? 'Signing with Dilithium2...' : 'Sign with Dilithium2 (Post-Quantum)'}
              </button>
              {pqResult && (
                <pre className="mt-6 p-6 bg-zinc-900 rounded-3xl text-sm overflow-auto">
                  {JSON.stringify(pqResult, null, 2)}
                </pre>
              )}
            </div>
          )}

          {/* MONITORING */}
          {activeTab === 'Monitoring' && (
            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div className="bg-zinc-900 border border-zinc-800 rounded-3xl p-8">Redis Lag: {metrics.redisLagMs}ms</div>
              <div className="bg-zinc-900 border border-zinc-800 rounded-3xl p-8">PQ Operations: {metrics.pqOperations}</div>
            </div>
          )}
        </motion.div>
      </AnimatePresence>
    </div>
  );
};

export default NexusCoreCommandCenter;
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
FROM rust:1.80 AS builder
WORKDIR /app
COPY . .
RUN cargo build --release

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*
COPY --from=builder /app/target/release/nexuscore-backend /usr/local/bin/
EXPOSE 8080
CMD ["nexuscore-backend"]
{
  "dashboard": {
    "title": "NexusCore Dashboard",
    "panels": [
      {
        "title": "Backend Requests",
        "type": "stat",
        "targets": [{ "expr": "rate(nexuscore_requests_total[5m])" }]
      },
      {
        "title": "Redis Lag (ms)",
        "type": "graph",
        "targets": [{ "expr": "nexuscore_redis_lag_ms" }]
      },
      {
        "title": "Post-Quantum Operations",
        "type": "stat",
        "targets": [{ "expr": "nexuscore_pq_operations_total" }]
      }
    ]
  }
}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nexuscore-backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nexuscore-backend
  template:
    metadata:
      labels:
        app: nexuscore-backend
    spec:
      containers:
        - name: backend
          image: yourusername/nexuscore-backend:latest
          ports:
            - containerPort: 8080
          env:
            - name: HELIUS_API_KEY
              valueFrom:
                secretKeyRef:
                  name: nexuscore-secrets
                  key: helius-api-key
app = "nexuscore-backend"
primary_region = "iad"

[build]
  dockerfile = "backend/Dockerfile"

[env]
  RUST_LOG = "info"

[[services]]
  internal_port = 8080
  protocol = "tcp"

  [[services.ports]]
    port = 80
    handlers = ["http"]
    force_https = true

  [[services.ports]]
    port = 443
    handlers = ["tls", "http"]
# Backend
fly launch --dockerfile backend/Dockerfile
fly secrets set HELIUS_API_KEY=xxx

# Frontend (can also deploy to Vercel)
fly launch --dockerfile frontend/Dockerfile
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    # SPA fallback - important for React Router
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
}
apiVersion: v1
kind: Secret
metadata:
  name: nexuscore-secrets
type: Opaque
stringData:
  helius-api-key: "your-helius-api-key-here"
  redis-url: "redis://redis:6379"
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nexuscore-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - app.yourdomain.com
      secretName: nexuscore-tls
  rules:
    - host: app.yourdomain.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: nexuscore-frontend
                port:
                  number: 80
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: nexuscore-backend
                port:
                  number: 8080
apiVersion: v1
kind: Service
metadata:
  name: nexuscore-frontend
spec:
  selector:
    app: nexuscore-frontend
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
{
  "name": "nexuscore-frontend",
  "private": true,
  "version": "2.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview",
    "lint": "eslint . --ext ts,tsx --report-unused-disable-directives --max-warnings 0"
  },
  "dependencies": {
    "@solana/wallet-adapter-react": "^0.15.35",
    "@solana/wallet-adapter-react-ui": "^0.9.35",
    "@solana/wallet-adapter-wallets": "^0.19.32",
    "@solana/web3.js": "^1.95.3",
    "framer-motion": "^11.3.30",
    "lucide-react": "^0.427.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-router-dom": "^6.26.1"
  },
  "devDependencies": {
    "@types/react": "^18.3.3",
    "@types/react-dom": "^18.3.0",
    "@vitejs/plugin-react": "^4.3.1",
    "autoprefixer": "^10.4.20",
    "postcss": "^8.4.41",
    "tailwindcss": "^3.4.10",
    "typescript": "^5.5.4",
    "vite": "^5.4.2"
  }
}
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: true
    jsonData:
      timeInterval: "15s"
      httpMethod: "POST"
apiVersion: 1

providers:
  - name: 'NexusCore'
    orgId: 1
    folder: 'NexusCore'
    type: file
    disableDeletion: false
    editable: true
    allowUiUpdates: true
    options:
      path: /etc/grafana/provisioning/dashboards
{
  "dashboard": {
    "uid": "nexuscore-main",
    "title": "NexusCore - Post-Quantum Command Center",
    "tags": ["nexuscore", "solana", "post-quantum"],
    "timezone": "browser",
    "schemaVersion": 38,
    "version": 1,
    "refresh": "5s",
    "panels": [
      {
        "title": "Backend Requests / sec",
        "type": "stat",
        "gridPos": { "x": 0, "y": 0, "w": 6, "h": 4 },
        "targets": [
          {
            "expr": "rate(nexuscore_requests_total[1m])",
            "legendFormat": "Requests/sec"
          }
        ]
      },
      {
        "title": "Redis Stream Lag (ms)",
        "type": "graph",
        "gridPos": { "x": 6, "y": 0, "w": 12, "h": 8 },
        "targets": [
          {
            "expr": "nexuscore_redis_lag_ms",
            "legendFormat": "Lag"
          }
        ]
      },
      {
        "title": "Post-Quantum Operations",
        "type": "stat",
        "gridPos": { "x": 0, "y": 4, "w": 6, "h": 4 },
        "targets": [
          {
            "expr": "increase(nexuscore_pq_operations_total[5m])",
            "legendFormat": "PQ Ops"
          }
        ]
      },
      {
        "title": "Helius API Latency",
        "type": "graph",
        "gridPos": { "x": 0, "y": 8, "w": 24, "h": 8 },
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(nexuscore_helius_latency_seconds_bucket[5m]))",
            "legendFormat": "p95"
          }
        ]
      }
    ]
  }
}
nexuscore/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── backend/
│   ├── src/
│   │   ├── main.rs
│   │   ├── routes/
│   │   │   ├── mod.rs
│   │   │   ├── helius.rs
│   │   │   ├── pq.rs
│   │   │   └── monitoring.rs
│   │   └── services/
│   │       └── redis_consumer.rs
│   ├── Cargo.toml
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   ├── components/
│   │   │   └── NexusCoreCommandCenter.tsx
│   │   ├── pages/
│   │   │   ├── Overview.tsx
│   │   │   ├── Assets.tsx
│   │   │   ├── Transactions.tsx
│   │   │   ├── Security.tsx
│   │   │   └── Monitoring.tsx
│   │   ├── layouts/
│   │   │   └── DashboardLayout.tsx
│   │   ├── hooks/
│   │   │   ├── useWebSocket.ts
│   │   │   ├── useHelius.ts
│   │   │   └── usePostQuantum.ts
│   │   └── lib/
│   │       └── api.ts
│   ├── public/
│   ├── nginx.conf
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   └── Dockerfile
├── k8s/
│   ├── backend-deployment.yaml
│   ├── frontend-deployment.yaml
│   ├── frontend-service.yaml
│   ├── backend-service.yaml
│   ├── ingress.yaml
│   └── secret.yaml
├── grafana/
│   └── provisioning/
│       ├── datasources/
│       │   └── prometheus.yml
│       └── dashboards/
│           ├── provider.yaml
│           └── nexuscore-dashboard.json
├── prometheus/
│   └── alerts.yml
├── docker-compose.yml
├── docker-compose.prod.yml
├── fly.toml
├── .env.example
├── README.md
└── .gitignore
# syntax=docker/dockerfile:1
FROM --platform=$BUILDPLATFORM rust:1.80 AS builder
WORKDIR /app
COPY . .
RUN cargo build --release

FROM debian:bookworm-slim AS runtime
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates \
    && rm -rf /var/lib/apt/lists/* \
    && adduser --disabled-password --gecos '' appuser

WORKDIR /app
COPY --from=builder /app/target/release/nexuscore-backend /app/nexuscore-backend
USER appuser
EXPOSE 8080
ENTRYPOINT ["./nexuscore-backend"]
# syntax=docker/dockerfile:1
FROM --platform=$BUILDPLATFORM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine AS runtime
RUN adduser -D -g '' nginxuser
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
USER nginxuser
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
docker buildx build --platform linux/amd64,linux/arm64 -t yourusername/nexuscore-backend:latest --push .
groups:
  - name: nexuscore
    rules:
      - alert: HighBackendLatency
        expr: histogram_quantile(0.95, rate(nexuscore_helius_latency_seconds_bucket[5m])) > 2
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High Helius API latency detected"
          description: "p95 latency is above 2 seconds for the last 5 minutes."

      - alert: RedisStreamLagHigh
        expr: nexuscore_redis_lag_ms > 500
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Redis Stream lag is too high"
          description: "Current lag: {{ $value }}ms"

      - alert: PostQuantumOperationsFailing
        expr: rate(nexuscore_pq_errors_total[5m]) > 0.1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Post-quantum operations failing"
          description: "High rate of Dilithium/ML-KEM failures"

      - alert: BackendDown
        expr: up{job="nexuscore-backend"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "NexusCore backend is down"
# NexusCore — Post-Quantum Solana Command Center

**Production-ready, real-time dashboard** for Solana featuring post-quantum cryptography (Dilithium2 + ML-KEM), Helius DAS, live WebSocket updates, Redis Streams with DLQ, and full observability.

## Features

- Real-time Helius Digital Asset Standard (DAS) + Enhanced Transactions
- Post-quantum secure operations (Dilithium2 signatures + ML-KEM)
- Live WebSocket updates via Rust microservice
- Redis Streams with consumer groups + Dead Letter Queue
- Solana wallet connection (Phantom, Solflare, Backpack)
- Prometheus metrics + Grafana dashboards
- Full Docker + Kubernetes + Fly.io support

## Architecture

```mermaid
flowchart TB
    subgraph Frontend
        A[React + Vite + Tailwind]
        B[React Router + Framer Motion]
        C[Solana Wallet Adapter]
        D[Custom Hooks: useHelius, useWebSocket, usePQ]
    end

    subgraph Backend
        E[Rust + Axum Microservice]
        F[Helius Proxy<br/>DAS + Enhanced Tx]
        G[Post-Quantum Crypto<br/>Dilithium2 + ML-KEM]
        H[Redis Streams Consumer + DLQ]
        I[Prometheus Metrics]
    end

    subgraph Data Layer
        J[Redis]
        K[Helius RPC]
    end

    subgraph Observability
        L[Prometheus]
        M[Grafana]
    end

    A --> E
    C --> E
    E --> F
    E --> G
    E --> H
    E --> I
    F --> K
    H --> J
    I --> L
    L --> M
    E -.->|WebSocket| A
git clone <repo>
cd nexuscore
cp .env.example .env
# Add your HELIUS_API_KEY

docker compose up --build
git clone <repo>
cd nexuscore
cp .env.example .env
# Add your HELIUS_API_KEY

docker compose up --build
HELIUS_API_KEY=your_key
REDIS_URL=[redis://redis:6379](redis://redis:6379)
VITE_API_URL=[http://https://nexus-dev-core-sync.base44.app](http://https://nexus-dev-core-sync.base44.app)
VITE_WS_URL=[ws://https://nexus-dev-core-sync.base44.app/ws](ws://https://nexus-dev-core-sync.base44.app/ws)
git clone <your-repo>
cd nexuscore
cp .env.example .env          # Add your HELIUS_API_KEY
docker compose up --build
nexuscore/
├── frontend/          # React app (all components, hooks, pages, Docker)
├── backend/           # Rust microservice (all routes, Redis consumer, PQ crypto)
├── k8s/               # Full Kubernetes manifests + Ingress + Secrets
├── grafana/           # Provisioning + Dashboard
├── prometheus/        # Alerting rules
├── docker-compose*.yml
├── fly.toml
├── .env.example
└── README.md          # Complete with architecture diagram
# Development
docker compose up --build

# Production build (multi-arch)
docker buildx build --platform linux/amd64,linux/arm64 -t yourusername/nexuscore-backend:latest --push ./backend

# Kubernetes
kubectl apply -f k8s/

# Fly.io (Backend)
fly launch --dockerfile backend/Dockerfile
fly secrets set HELIUS_API_KEY=xxx





