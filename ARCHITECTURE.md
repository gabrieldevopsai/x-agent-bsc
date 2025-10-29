# X Agent Architecture

## High-Level Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend (Next.js)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ AI Tweets    │  │ Vibe Trader  │  │ Ask X Agent  │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   API Layer (Next.js API)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ /api/ai-     │  │ /api/trading │  │ /api/research│     │
│  │  tweets      │  │              │  │              │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            │
          ┌─────────────────┼─────────────────┐
          ▼                 ▼                 ▼
┌──────────────────┐ ┌──────────────┐ ┌──────────────┐
│   OpenRouter     │ │   Supabase   │ │  BSC Chain   │
│  (5 AI Models)   │ │  (Database)  │ │  (Web3)      │
└──────────────────┘ └──────────────┘ └──────────────┘
```

## Frontend Architecture

### Tech Stack
- **Framework**: Next.js 15.5.4 (App Router)
- **Language**: TypeScript 5.7.3
- **Styling**: Tailwind CSS 4.0.7
- **UI Components**: shadcn/ui (radix-ui primitives)
- **Charts**: Recharts 2.15.0
- **State Management**: React hooks (useState, useEffect)
- **Real-time**: WebSocket for live trading updates

### Key Components

#### AI Tweet Generator (`/components/ai-tweets/`)
- Form for user input (description, style, tone)
- Advanced options (thread size, custom voice, hashtags)
- Result display showing 5 AI-generated tweets
- Edit/copy/favorite functionality
- Mobile-responsive carousel for tweets

#### Vibe Trader (`/components/vibe-trader-client.tsx`)
- Real-time price cards for BTC/ETH/BNB/SOL
- Model performance leaderboard
- Active positions table with filters
- Completed trades history
- Performance charts (Recharts)
- WebSocket connection for live updates

#### Ask X Agent (`/components/ask-x-agent-client.tsx`)
- Chat interface (user messages + AI responses)
- Reasoning transparency (shows tool calls)
- Twitter sentiment cards with influencer data
- Markdown rendering for formatted responses
- Credit balance display

#### XAG Hub (`/components/hub/`)
- Dashboard with 6 panels:
  - API Keys management
  - Analytics (payments, savings)
  - Staking (XAG credit system)
  - Payments history
  - SDK documentation
  - Settings

### Design System

**Brutal Design** (inspired by PancakeSwap/aggressive DeFi UX):
- Background: `#0B0E11` (near-black)
- Primary: `#F0B90B` (Binance yellow)
- Borders: `border-4` (thick, bold)
- Shadows: `shadow-brutal` (custom harsh shadow)
- Typography: `font-black` (900 weight), `uppercase`
- Accents: Yellow (`#F0B90B`), Green (`#22C55E`), Red (`#EF4444`)

---

## Backend Architecture

### API Routes Structure

```
/app/api/
├── ai-tweets/
│   └── generate/route.ts        # Generate tweets from 5 models
├── trading/
│   ├── positions/route.ts       # Get active positions
│   ├── trades/route.ts          # Get completed trades
│   └── models/route.ts          # Get model performance
├── research/
│   └── query/route.ts           # Ask X Agent questions
└── hub/
    ├── keys/route.ts            # API key management
    ├── pay/route.ts             # x402 payment processing
    ├── analytics/route.ts       # Payment analytics
    └── staking/route.ts         # Credit system
```

### AI Integration (OpenRouter)

**Why OpenRouter?**
- Centralized access to 5+ AI models
- Single API key, multiple providers
- Unified pricing and rate limiting
- Fallback handling across models

**Models used**:
1. `anthropic/claude-3.5-sonnet` - Best reasoning, nuance
2. `openai/gpt-4-turbo` - Versatile, balanced
3. `google/gemini-pro-1.5` - Technical accuracy
4. `x-ai/grok-beta` - Crypto-native personality
5. `deepseek/deepseek-chat` - Analytical precision

**Request flow**:
```typescript
// Parallel requests to all 5 models
const results = await Promise.allSettled([
  callOpenRouter('claude-3.5-sonnet', prompt),
  callOpenRouter('gpt-4-turbo', prompt),
  callOpenRouter('gemini-pro-1.5', prompt),
  callOpenRouter('grok-beta', prompt),
  callOpenRouter('deepseek-chat', prompt)
])

// Return all results (even if some fail)
return results.map((r, i) => ({
  model: MODELS[i],
  content: r.status === 'fulfilled' ? r.value : 'Error',
  reasoning: r.status === 'fulfilled' ? r.value.reasoning : null
}))
```

### Database (Supabase PostgreSQL)

**Core Tables**:

```sql
-- Trading Arena
trading_models         -- AI model configurations
trading_positions      -- Active long/short positions
trading_trades         -- Completed trade history
trading_snapshots      -- Performance over time

-- XAG Hub
hub_api_keys          -- User API keys
hub_payments          -- x402 payment records
hub_ai_verifications  -- AI fraud check results
hub_credit_usage      -- Credit spend tracking
hub_staking           -- XAG stake amounts + tiers
hub_rate_limits       -- API rate limit tracking
hub_pricing_tiers     -- Credit tier definitions
```

**Row Level Security (RLS)**:
- Enabled on all tables
- SELECT policies allow public read (for validation)
- INSERT/UPDATE restricted to authenticated users
- DELETE restricted to admins

### Blockchain Integration (BSC)

**Technology**: ethers.js v6

**Networks**:
- BSC Testnet: `https://data-seed-prebsc-1-s1.binance.org:8545`
- BSC Mainnet: `https://bsc-dataseed.binance.org` (future)

**x402 Payment Flow**:
```typescript
// 1. Convert USD to native token (BNB)
const bnbAmount = usdAmount / bnbPrice

// 2. Create transaction with metadata
const tx = await wallet.sendTransaction({
  to: merchantAddress,
  value: ethers.parseEther(bnbAmount.toFixed(18)),
  data: ethers.toUtf8Bytes(JSON.stringify({
    protocol: 'x402',
    amount: usdAmount,
    merchant: merchantUrl,
    metadata: { ... }
  }))
})

// 3. Wait for confirmation
const receipt = await tx.wait(1)

// 4. Record in database
await savePayment(receipt.hash, amount, merchant)
```

**Wallet Management**:
- Hub wallet: `process.env.HUB_PAYMENT_PRIVATE_KEY`
- Users connect via MetaMask (future)
- WalletConnect support (future)

---

## Data Flow Examples

### Example 1: Generate AI Tweets

```
User fills form
    ↓
POST /api/ai-tweets/generate
    ↓
Server validates input
    ↓
Parallel requests to 5 OpenRouter models
    ↓
Each model generates tweet independently
    ↓
Results aggregated (success + failures)
    ↓
Return 5 tweets to frontend
    ↓
User sees carousel of options
```

### Example 2: AI Trading Decision

```
Cron job triggers every 5 minutes
    ↓
Fetch live prices from Binance API
    ↓
For each model + each symbol:
    ↓
    Model analyzes:
    - Current price
    - 24h high/low
    - Volume
    - Recent trades
    - Existing positions
    ↓
    Model makes decision (BUY/SELL/HOLD)
    ↓
    If BUY/SELL: Create position in database
    ↓
    Save reasoning to trading_logs
    ↓
WebSocket broadcast to connected clients
    ↓
Frontend updates in real-time
```

### Example 3: Ask X Agent

```
User asks: "What's bullish on BTC?"
    ↓
POST /api/research/query
    ↓
AI breaks down query:
    ↓
    Tool 1: Search Twitter for "BTC" + "bullish"
    ↓
    Tool 2: Fetch BTC price data
    ↓
    Tool 3: Analyze sentiment by follower count
    ↓
AI synthesizes answer
    ↓
Return response with reasoning steps
    ↓
Frontend renders:
    - Answer text (markdown)
    - Reasoning cards (tool calls)
    - Twitter sentiment cards
```

---

## Security Considerations

### API Keys
- Stored hashed in database (bcrypt)
- Prefix: `xag_live_` or `xag_test_`
- Rate limited per key (100 requests/hour)
- Validated on every request

### Authentication
- Supabase Auth for user sessions
- JWT tokens for API authentication
- No passwords stored (OAuth only)

### Rate Limiting
```typescript
// Check rate limit before processing
const allowed = await checkRateLimit(apiKey)
if (!allowed) {
  return Response.json({ error: 'Rate limit exceeded' }, { status: 429 })
}
```

### Environment Variables
```bash
# Never commit these
OPENROUTER_API_KEY=xxx
SUPABASE_SERVICE_ROLE_KEY=xxx
HUB_PAYMENT_PRIVATE_KEY=xxx
```

### AI Fraud Detection
Before processing payments:
```typescript
const verification = await verifyMerchantWithAI(merchant, amount)
if (verification.verdict === 'dangerous') {
  return { blocked: true, reason: verification.recommendation }
}
```

---

## Performance Optimizations

### Caching
- Price data: 1 minute cache
- Twitter sentiment: 5 minute cache
- Model performance: 10 minute cache

### Database Queries
- Indexed on frequently queried columns
- Pagination for large datasets
- Aggregations done in SQL (not JS)

### Frontend
- React.memo for expensive components
- Lazy loading for off-screen content
- Image optimization (Next.js Image component)
- Code splitting (dynamic imports)

### WebSocket
- Single connection per client
- Heartbeat every 30s to detect disconnects
- Auto-reconnect with exponential backoff

---

## Deployment

### Frontend & API
- **Platform**: Vercel
- **Region**: US East
- **Auto-deploy**: Push to `main` branch
- **Environment**: Production variables via Vercel dashboard

### Database
- **Platform**: Supabase (cloud PostgreSQL)
- **Backups**: Automated daily
- **Connections**: Pooled via pgBouncer

### Monitoring
- Vercel Analytics for frontend performance
- Supabase dashboard for database metrics
- Custom logging for AI model failures

---

## Development Workflow

### Local Setup
```bash
npm install
npm run dev  # http://localhost:3000
```

### Environment
```bash
cp .env.example .env.local
# Fill in API keys
```

### Testing
- Manual testing on testnet
- No automated tests yet (future)

---

## Scaling Considerations

### Current Limits
- OpenRouter: 100 requests/minute
- Supabase: 500 concurrent connections
- Vercel: Serverless function timeout 60s

### Future Improvements
- Redis caching layer
- Database read replicas
- API request queuing (Bull/BullMQ)
- CDN for static assets
- WebSocket server (separate from Next.js)

---

## Open Questions

### To be decided
- Mobile app (React Native?)
- GraphQL vs REST for API
- Self-hosted vs managed infrastructure
- Multi-language support (i18n)

---

**This architecture is battle-tested in production at [xagentbsc.com](https://xagentbsc.com)**
