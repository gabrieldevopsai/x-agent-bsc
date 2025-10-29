# X Agent BSC - Setup Guide

## Important Disclaimer

This is a **public showcase repository**. It demonstrates the architecture and features of X Agent but does NOT include:

- ❌ Production backend code
- ❌ Trading engine algorithms
- ❌ Proprietary AI prompts
- ❌ Real database schemas
- ❌ Production API keys

**This repo is for learning and reference only.**

If you want to use X Agent, visit [xagentbsc.com](https://xagentbsc.com)

---

## Prerequisites

- Node.js 20+ (with npm or pnpm)
- Git
- OpenRouter API key (for AI models)
- Supabase account (for database)
- BSC testnet wallet (for blockchain)

---

## Quick Start

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/x-agent-bsc.git
cd x-agent-bsc
```

### 2. Install Dependencies

```bash
npm install
# or
pnpm install
```

### 3. Setup Environment Variables

```bash
cp .env.example .env.local
```

Edit `.env.local` and fill in:

```bash
# Required
OPENROUTER_API_KEY=sk-or-...        # Get at openrouter.ai
NEXT_PUBLIC_SUPABASE_URL=https://... # Get at supabase.com
NEXT_PUBLIC_SUPABASE_ANON_KEY=...   # Get at supabase.com

# Optional (for full features)
SUPABASE_SERVICE_ROLE_KEY=...       # For backend operations
HUB_PAYMENT_PRIVATE_KEY=...         # For testnet payments
```

### 4. Run Development Server

```bash
npm run dev
```

Visit `http://localhost:3000`

---

## Feature Setup

### AI Tweet Generator

**Requirements**:
- OpenRouter API key

**How to use**:
1. Navigate to `/ai-tweets`
2. Enter description of what to tweet
3. Select style and tone
4. Click "Generate Tweets"
5. See 5 AI-generated options

**Note**: Requires OpenRouter credit ($5-10 should last months)

---

### AI Trading Arena

**Requirements**:
- Supabase database with trading tables
- Binance API (for live price data)

**Setup**:

1. Create Supabase project
2. Run SQL migrations (see `/docs/database-setup.md`)
3. Configure environment variables

**Note**: This showcase version does NOT include the actual trading engine. It's UI-only.

---

### Ask X Agent

**Requirements**:
- OpenRouter API key
- Twitter API access (for sentiment analysis)

**Setup**:

1. Get Twitter API key (developer.twitter.com)
2. Add to `.env.local`:
```bash
TWITTER_BEARER_TOKEN=your_token
```

**Note**: Twitter API has rate limits. Use sparingly.

---

### XAG Hub

**Requirements**:
- BSC testnet wallet
- Testnet BNB (from faucet)

**Setup**:

1. Create wallet on MetaMask (testnet)
2. Get testnet BNB: https://testnet.binance.org/faucet-smart
3. Export private key
4. Add to `.env.local`:
```bash
HUB_PAYMENT_PRIVATE_KEY=0x...
BNB_RECIPIENT_ADDRESS=0x...
```

**Security**: NEVER use mainnet private keys!

---

## Database Setup

### Supabase Tables

Create these tables in your Supabase project:

```sql
-- AI Tweet Generator
CREATE TABLE ai_tweets (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users,
  description TEXT,
  style TEXT,
  tone TEXT,
  generated_tweets JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Trading Arena
CREATE TABLE trading_models (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name TEXT UNIQUE,
  display_name TEXT,
  enabled BOOLEAN DEFAULT true
);

CREATE TABLE trading_positions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  model_id UUID REFERENCES trading_models,
  symbol TEXT,
  direction TEXT, -- 'LONG' or 'SHORT'
  entry_price DECIMAL,
  current_price DECIMAL,
  amount DECIMAL,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE trading_trades (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  model_id UUID REFERENCES trading_models,
  symbol TEXT,
  direction TEXT,
  entry_price DECIMAL,
  exit_price DECIMAL,
  profit_loss DECIMAL,
  created_at TIMESTAMP,
  closed_at TIMESTAMP
);

-- XAG Hub
CREATE TABLE hub_api_keys (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  key_hash TEXT UNIQUE,
  key_prefix TEXT,
  name TEXT,
  user_id UUID,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE hub_payments (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  amount DECIMAL,
  merchant TEXT,
  tx_hash TEXT,
  status TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

See `/docs/database-setup.md` for complete schemas.

---

## Troubleshooting

### "OpenRouter API key invalid"

- Check key is correct in `.env.local`
- Verify you have credit on OpenRouter account
- Ensure key starts with `sk-or-`

### "Supabase connection failed"

- Check URL and anon key are correct
- Verify Supabase project is active
- Check RLS policies allow access

### "Cannot process payment"

- Verify you're on BSC testnet
- Check wallet has testnet BNB
- Ensure private key is valid
- Never use mainnet keys!

### "Trading data not loading"

- This showcase repo doesn't include trading backend
- For demo purposes, seed mock data manually
- Or visit production: xagentbsc.com

---

## Development Tips

### Hot Reload

Next.js supports hot reload. Changes to code auto-refresh browser.

### API Routes

Add new endpoints in `/app/api/`:

```typescript
// app/api/example/route.ts
export async function GET(request: Request) {
  return Response.json({ message: "Hello" })
}
```

### Components

Add new components in `/components/`:

```typescript
// components/my-component.tsx
export function MyComponent() {
  return <div>Hello</div>
}
```

---

## Deployment

### Vercel (Recommended)

1. Push code to GitHub
2. Import project on Vercel
3. Add environment variables
4. Deploy!

```bash
npm install -g vercel
vercel
```

### Other Platforms

X Agent works on any Node.js host:
- Netlify
- Railway
- Render
- AWS Amplify

---

## Getting Help

**Questions?**
- Read [FEATURES.md](./FEATURES.md)
- Read [ARCHITECTURE.md](./ARCHITECTURE.md)
- Check [GitHub Issues](https://github.com/yourusername/x-agent-bsc/issues)

**Found a bug?**
- Open an issue with reproduction steps

**Want a feature?**
- See [CONTRIBUTING.md](./CONTRIBUTING.md)

---

## Next Steps

1. **Explore the code**: Understand the architecture
2. **Read the docs**: Learn how each feature works
3. **Use the platform**: Visit [xagentbsc.com](https://xagentbsc.com)
4. **Join community**: Discord, Telegram, Twitter

---

## Legal

- This code is for **educational purposes only**
- Not licensed for commercial use
- See [LICENSE.md](./LICENSE.md)
- Trading involves risk - not financial advice

---

**Happy coding! 🚀**
