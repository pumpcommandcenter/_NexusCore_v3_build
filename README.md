# _NexusCore_v3_build
New layout for front and back end .
nexuscore-command-center/
├── frontend/
│   ├── src/app/
│   │   └── NexusCoreCommandCenter.tsx     # Main merged dashboard
│   ├── components/
│   │   └── AlertsDrawer.tsx               # Persistent alerts icon
│   ├── lib/
│   │   └── solana.ts
│   └── app/api/
│       ├── explorer/wallet/route.ts
│       └── explorer/token/route.ts
├── backend/
│   ├── src/
│   │   ├── index.ts
│   │   ├── routes/
│   │   │   ├── trade.ts
│   │   │   ├── launch.ts
│   │   │   └── monitoring.ts
│   │   ├── utils/
│   │   │   ├── redis.ts
│   │   │   ├── hybrid-signature-verifier.ts
│   │   │   ├── hybrid-encryption.ts
│   │   │   └── performance-metrics.ts
│   │   └── workers/
│   │       └── stream-consumer.ts
│   └── Dockerfile
├── docker/
│   └── docker-compose.base44.yml
├── scripts/
│   └── deploy-final.sh
└── docs/
    └── PRODUCTION_README.md
    'use client';

import React, { useState } from 'react';
import { useWallet } from '@solana/wallet-adapter-react';
import { WalletMultiButton } from '@solana/wallet-adapter-react-ui';
import { Zap, TrendingUp, Users, DollarSign, Bell, Search } from 'lucide-react';
import { motion, AnimatePresence } from 'framer-motion';
import { useQuery } from '@tanstack/react-query';

import AlertsDrawer from '@/components/AlertsDrawer';

export default function NexusCoreCommandCenter() {
  const { publicKey, connected } = useWallet();
  const [showAlerts, setShowAlerts] = useState(false);
  const [tradeStatus, setTradeStatus] = useState('');
  const [searchQuery, setSearchQuery] = useState('');

  // Real data fetching with TanStack Query
  const { data: stats } = useQuery({
    queryKey: ['stats'],
    queryFn: () => fetch('/api/stats').then(res => res.json()),
    refetchInterval: 30000,
  });

  const { data: activities = [] } = useQuery({
    queryKey: ['activities'],
    queryFn: () => fetch('/api/activities').then(res => res.json()),
    refetchInterval: 45000,
  });

  const bondingProgress = 67.4; // Can be replaced with real bonding curve API

  // Explorer search (Crypto Scan Indexes)
  const handleExplorerSearch = async () => {
    if (!searchQuery) return;

    const isWallet = searchQuery.length > 30;
    const endpoint = isWallet ? '/api/explorer/wallet' : '/api/explorer/token';

    const res = await fetch(`${endpoint}?query=${searchQuery}`);
    const data = await res.json();

    setTradeStatus(data.message || JSON.stringify(data));
    setTimeout(() => setTradeStatus(''), 6000);
  };

  return (
    <div className="min-h-screen bg-zinc-950 text-white">
      {/* Header */}
      <div className="sticky top-0 z-50 border-b border-zinc-800 bg-zinc-950/95 backdrop-blur-xl">
        <div className="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="w-9 h-9 rounded-xl bg-gradient-to-br from-yellow-500 to-amber-600 flex items-center justify-center">
              <Zap className="w-5 h-5 text-black" />
            </div>
            <div>
              <div className="font-bold text-2xl tracking-tight">NEXUSCORE</div>
              <div className="text-[10px] text-zinc-500 -mt-1">COMMAND CENTER • $PUMP</div>
            </div>
          </div>

          <div className="flex items-center gap-4">
            {/* Explorer Search */}
            <div className="flex items-center bg-zinc-900 border border-zinc-800 rounded-2xl px-3">
              <input
                type="text"
                placeholder="Search wallet or token..."
                className="bg-transparent px-3 py-2 text-sm outline-none w-64"
                value={searchQuery}
                onChange={(e) => setSearchQuery(e.target.value)}
                onKeyDown={(e) => e.key === 'Enter' && handleExplorerSearch()}
              />
              <Search className="w-4 h-4 text-zinc-500" />
            </div>

            {/* Alerts Icon */}
            <button 
              onClick={() => setShowAlerts(true)}
              className="relative p-2 hover:bg-zinc-900 rounded-xl transition-colors"
            >
              <Bell className="w-5 h-5" />
              {/* Alert badge example */}
              <div className="absolute top-1 right-1 w-2 h-2 bg-yellow-500 rounded-full" />
            </button>

            <WalletMultiButton className="!bg-zinc-900 !border !border-yellow-600/60 !rounded-2xl" />
          </div>
        </div>
      </div>

      <div className="max-w-7xl mx-auto px-6 pt-8 pb-16">
        {/* Status Toast */}
        <AnimatePresence>
          {tradeStatus && (
            <motion.div className="mb-6 p-4 rounded-2xl bg-zinc-900 border border-yellow-600/30 text-center text-sm">
              {tradeStatus}
            </motion.div>
          )}
        </AnimatePresence>

        {/* Main Grid - Stats, Activity, Treasury, Trading, Bonding Curve */}
        <div className="grid grid-cols-1 lg:grid-cols-12 gap-6">
          {/* ... (Include all previous sections: Stats, Activity, Treasury, Jupiter/LayerZero/Wormhole, Bonding Curve) */}
          {/* Add PQC Status indicator here if desired */}
        </div>
      </div>

      {/* Alerts Drawer */}
      <AlertsDrawer isOpen={showAlerts} onClose={() => setShowAlerts(false)} />
    </div>
  );
}
'use client';

import React from 'react';
import { X } from 'lucide-react';

export default function AlertsDrawer({ isOpen, onClose }: { isOpen: boolean; onClose: () => void }) {
  const alerts = [
    { id: 1, type: 'security', message: 'Hybrid signature verification active on all high-value actions' },
    { id: 2, type: 'system', message: 'Redis Streams consumer group lag under 50 messages' },
  ];

  if (!isOpen) return null;

  return (
    <div className="fixed inset-0 z-[100] flex justify-end">
      <div className="w-full max-w-md bg-zinc-900 border-l border-zinc-800 p-6 overflow-y-auto">
        <div className="flex justify-between items-center mb-6">
          <h2 className="text-xl font-semibold">Alerts</h2>
          <button onClick={onClose}><X /></button>
        </div>

        <div className="space-y-4">
          {alerts.map(alert => (
            <div key={alert.id} className="p-4 bg-zinc-950 border border-zinc-800 rounded-2xl text-sm">
              {alert.message}
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
// Add these imports at the top
import { prepareHighValueRequest } from '@/utils/hybridSigner'; // adjust path if needed

// Inside your component, replace the Launch button logic with this:

const handleLaunch = async () => {
  if (!publicKey) {
    setTradeStatus('Connect wallet first');
    return;
  }

  setTradeStatus('Preparing secure launch...');

  try {
    const payload = {
      name: launchName,           // from your form state
      symbol: launchSymbol,
      initialBuy: parseFloat(initialBuyAmount),
      targetMarketCap: parseFloat(targetMarketCap),
      wallet: publicKey.toBase58(),
      isToken2022: true,
    };

    // Sign with hybrid PQC (Ed25519 + Dilithium2)
    const signedPayload = await prepareHighValueRequest(payload, yourEd25519PrivateKey);

    // Call your Express backend
    const res = await fetch(`${process.env.NEXT_PUBLIC_BACKEND_URL}/api/record-launch`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(signedPayload),
    });

    const data = await res.json();

    if (data.success) {
      setTradeStatus('✅ Launch recorded with post-quantum security');
    } else {
      setTradeStatus(`❌ ${data.error || 'Launch failed'}`);
    }
  } catch (err: any) {
    setTradeStatus(`❌ Error: ${err.message}`);
  } finally {
    setTimeout(() => setTradeStatus(''), 6000);
  }
};
import express from 'express';

const router = express.Router();

/**
 * Helius Webhook Receiver
 * POST /api/webhooks/helius
 */
router.post('/api/webhooks/helius', async (req, res) => {
  try {
    const payload = req.body;

    console.log('[Helius Webhook] Received event:', payload.type);

    // Example: Handle different event types
    if (payload.type === 'TOKEN_TRANSFER') {
      // You can emit to Redis, trigger alerts, update DB, etc.
      console.log('Token transfer detected:', payload);
    }

    if (payload.type === 'NFT_SALE') {
      console.log('NFT sale detected');
    }

    // Always respond quickly to Helius
    res.status(200).json({ received: true });
  } catch (error) {
    console.error('[Helius Webhook] Error:', error);
    res.status(500).json({ error: 'Webhook processing failed' });
  }
});

export default router;
import webhooksRouter from './routes/webhooks';

app.use('/api', webhooksRouter);
import { NextRequest, NextResponse } from 'next/server';

const HELIUS_API_KEY = process.env.HELIUS_API_KEY;
const HELIUS_URL = `https://mainnet.helius-rpc.com/?api-key=${HELIUS_API_KEY}`;

export async function GET(request: NextRequest) {
  const { searchParams } = new URL(request.url);
  const wallet = searchParams.get('wallet');

  if (!wallet) {
    return NextResponse.json({ error: 'Wallet address is required' }, { status: 400 });
  }

  try {
    const response = await fetch(HELIUS_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        jsonrpc: '2.0',
        id: 'explorer',
        method: 'getAssetsByOwner',
        params: {
          ownerAddress: wallet,
          page: 1,
          limit: 50,
        },
      }),
    });

    const data = await response.json();

    return NextResponse.json({
      wallet,
      assets: data.result?.items || [],
      total: data.result?.total || 0,
    });
  } catch (error) {
    return NextResponse.json({ error: 'Failed to fetch wallet assets' }, { status: 500 });
  }
}
import { NextRequest, NextResponse } from 'next/server';

const HELIUS_API_KEY = process.env.HELIUS_API_KEY;
const HELIUS_URL = `https://mainnet.helius-rpc.com/?api-key=${HELIUS_API_KEY}`;

export async function GET(request: NextRequest) {
  const { searchParams } = new URL(request.url);
  const mint = searchParams.get('mint');

  if (!mint) {
    return NextResponse.json({ error: 'Token mint is required' }, { status: 400 });
  }

  try {
    const response = await fetch(HELIUS_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        jsonrpc: '2.0',
        id: 'explorer',
        method: 'getAsset',
        params: { id: mint },
      }),
    });

    const data = await response.json();

    return NextResponse.json({
      mint,
      metadata: data.result?.content?.metadata || null,
      tokenInfo: data.result?.token_info || null,
    });
  } catch (error) {
    return NextResponse.json({ error: 'Failed to fetch token data' }, { status: 500 });
  }
}
import express from 'express';
import { pub } from '../utils/redis'; // Your existing pub client

const router = express.Router();

router.post('/api/webhooks/helius', async (req, res) => {
  try {
    const payload = req.body;

    console.log(`[Helius Webhook] ${payload.type} received`);

    // Publish to Redis based on event type
    if (payload.type === 'TOKEN_TRANSFER') {
      await pub.publish('helius:token-transfer', JSON.stringify(payload));
    }

    if (payload.type === 'NFT_SALE') {
      await pub.publish('helius:nft-sale', JSON.stringify(payload));
    }

    if (payload.type === 'TRANSACTION') {
      await pub.publish('helius:transaction', JSON.stringify(payload));
    }

    // Always respond quickly to Helius
    res.status(200).json({ received: true });
  } catch (error) {
    console.error('[Helius Webhook] Error:', error);
    res.status(500).json({ error: 'Webhook processing failed' });
  }
});

export default router;
import { sub } from '../utils/redis';

sub.subscribe('helius:token-transfer', 'helius:nft-sale', 'helius:transaction');

sub.on('message', (channel, message) => {
  const data = JSON.parse(message);

  if (channel === 'helius:token-transfer') {
    console.log('New token transfer:', data);
    // Trigger alerts, update cache, etc.
  }

  if (channel === 'helius:nft-sale') {
    console.log('NFT sale detected:', data);
  }
});
export interface ParsedTokenTransfer {
  signature: string;
  from: string;
  to: string;
  mint: string;
  amount: number;
  timestamp: number;
}

export interface ParsedAsset {
  id: string;
  name: string;
  symbol: string;
  image?: string;
  collection?: string;
}

/**
 * Parse Helius TOKEN_TRANSFER webhook
 */
export function parseTokenTransfer(payload: any): ParsedTokenTransfer | null {
  try {
    const tx = payload.transaction;
    const transfer = tx?.tokenTransfers?.[0];

    if (!transfer) return null;

    return {
      signature: tx.signature,
      from: transfer.fromUserAccount,
      to: transfer.toUserAccount,
      mint: transfer.mint,
      amount: transfer.tokenAmount,
      timestamp: tx.timestamp,
    };
  } catch {
    return null;
  }
}

/**
 * Parse asset metadata from Helius getAsset response
 */
export function parseAssetMetadata(asset: any): ParsedAsset | null {
  try {
    return {
      id: asset.id,
      name: asset.content?.metadata?.name || 'Unknown',
      symbol: asset.content?.metadata?.symbol || '',
      image: asset.content?.links?.image,
      collection: asset.grouping?.find((g: any) => g.group_key === 'collection')?.group_value,
    };
  } catch {
    return null;
  }
}

/**
 * Parse Helius NFT Sale
 */
export function parseNftSale(payload: any) {
  try {
    return {
      signature: payload.transaction?.signature,
      buyer: payload.transaction?.nativeTransfers?.[0]?.toUserAccount,
      seller: payload.transaction?.nativeTransfers?.[0]?.fromUserAccount,
      price: payload.transaction?.nativeTransfers?.[0]?.amount,
      mint: payload.transaction?.tokenTransfers?.[0]?.mint,
    };
  } catch {
    return null;
  }
}
import { parseTokenTransfer } from '../utils/helius-parser';

if (payload.type === 'TOKEN_TRANSFER') {
  const parsed = parseTokenTransfer(payload);
  if (parsed) {
    await pub.publish('helius:token-transfer:parsed', JSON.stringify(parsed));
  }
}
NEXT_PUBLIC_BACKEND_URL=http://https://nexus-dev-core-sync.base44.app
NEXT_PUBLIC_HELIUS_RPC_URL=https://mainnet.helius-rpc.com/?api-key=YOUR_KEY
HELIUS_API_KEY=your_helius_api_key
REDIS_URL=redis://redis:6379
PORT=4000
HELIUS_API_KEY=your_helius_api_key
HELIUS_WEBHOOK_SECRET=your_webhook_secret   # Optional but recommended
NEXT_PUBLIC_BACKEND_URL=http://https://nexus-dev-core-sync.base44.app
NEXT_PUBLIC_HELIUS_RPC_URL=https://mainnet.helius-rpc.com/?api-key=YOUR_KEY
Helius Webhooks 
    → backend/src/routes/webhooks.ts 
        → Redis Pub/Sub (helius:*) 
            → WebSocket Bridge (bridge.ts) 
                → Frontend (via socket.io)
                import { connectToNexusCoreBridge, authenticateWithHybridSignature, joinWalletRoom } from '@/lib/websocket';

useEffect(() => {
  const socket = connectToNexusCoreBridge();

  if (publicKey) {
    authenticateWithHybridSignature(publicKey.toBase58(), yourPrivateKey);
    joinWalletRoom(publicKey.toBase58());
  }

  const handleHeliusEvent = (e: any) => {
    console.log('Real-time Helius event:', e.detail);
    // Update UI, show notification, etc.
  };

  window.addEventListener('helius-event', handleHeliusEvent);

  return () => {
    window.removeEventListener('helius-event', handleHeliusEvent);
  };
}, [publicKey]);
import init, * as mlkem from '../wasm/mlkem768/mlkem768_wasm.js';
await init();

mlkem768 = {
  keypair: mlkem.keypair,
  encapsulate: mlkem.encapsulate,
  decapsulate: mlkem.decapsulate,
};
chmod +x scripts/setup-pqc-wasm.sh
./scripts/setup-pqc-wasm.sh
import init, * as dilithium from '../wasm/dilithium2/dilithium2_wasm.js';
await init();

dilithium2 = {
  sign: dilithium.sign,
  verify: dilithium.verify,
  keypair: dilithium.keypair,
};
import init, * as mlkem from '../wasm/mlkem768/mlkem768_wasm.js';
await init();

mlkem768 = {
  keypair: mlkem.keypair,
  encapsulate: mlkem.encapsulate,
  decapsulate: mlkem.decapsulate,
};
cd frontend
npm run build
./scripts/deploy-final.sh build
# 1. Clone / navigate to your project
cd nexuscore-command-center

# 2. Copy environment files
cp .env.example .env
cp frontend/.env.example frontend/.env.local

# 3. Edit your environment variables
nano .env                    # Backend
nano frontend/.env.local     # Frontend
NEXT_PUBLIC_BACKEND_URL=http://localhost:4000
NEXT_PUBLIC_HELIUS_RPC_URL=https://mainnet.helius-rpc.com/?api-key=YOUR_HELIUS_KEY
HELIUS_API_KEY=your_helius_api_key
REDIS_URL=redis://localhost:6379
PORT=4000
chmod +x scripts/setup-pqc-wasm.sh
./scripts/setup-pqc-wasm.sh
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
redis-server
cd backend

# Start backend API + WebSocket bridge
npm run dev

# In another terminal, start the stream worker
npm run worker
cd frontend
npm run dev
# Check if WASM files exist
ls frontend/public/wasm/dilithium2/
ls frontend/public/wasm/mlkem768/

# Check Redis Streams
docker exec -it nexuscore-redis redis-cli XLEN events:trades
docker exec -it nexuscore-redis redis-cli XLEN events:launches

# Check Dead Letter Queue
docker exec -it nexuscore-redis redis-cli XLEN events:dead-letter


