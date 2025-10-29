# X Agent Documentation

Welcome to X Agent technical documentation!

## Quick Navigation

### Getting Started
- [Setup Guide](../SETUP.md) - Install and run locally
- [Features Overview](../FEATURES.md) - What X Agent does
- [Architecture](../ARCHITECTURE.md) - How it's built

### Core Features
- [AI Tweet Generator](#ai-tweet-generator) - Generate tweets in your style
- [AI Trading Arena](#ai-trading-arena) - Multi-AI market analysis
- [Ask X Agent](#ask-x-agent) - Crypto research assistant
- [XAG Hub](#xag-hub) - x402 micropayment infrastructure

### For Developers
- [API Reference](#api-reference) - Endpoint documentation
- [Database Schema](#database-schema) - Table structures
- [Component Guide](#component-guide) - Frontend components

### Community
- [Contributing](../CONTRIBUTING.md) - How to help
- [License](../LICENSE.md) - Usage terms
- [Roadmap](#roadmap) - What's coming next

---

## AI Tweet Generator

### How It Works

1. **Input**: User describes what to tweet about
2. **Processing**: 5 AI models generate tweets independently
3. **Output**: User sees 5 different perspectives
4. **Selection**: Pick the one that sounds most like you

### API Endpoint

```typescript
POST /api/ai-tweets/generate

Request:
{
  "description": "BTC breaking all-time high",
  "tweetStyle": "alpha",
  "tweetTone": "professional",
  "threadSize": "small" // optional
}

Response:
{
  "tweets": [
    {
      "model": "claude-3.5-sonnet",
      "modelName": "Claude",
      "content": "BTC just broke $69k...",
      "reasoning": "Focused on price action..."
    },
    // ... 4 more tweets
  ]
}
```

### Customization Options

**Styles**: thesis, alpha, meme, ta, news, educational
**Tones**: professional, degen, thought-leader, technical, casual

---

## AI Trading Arena

### Architecture

```
Price Data (Binance API)
        ↓
5 AI Models Analyze
        ↓
Each Makes Decision (BUY/SELL/HOLD)
        ↓
Positions Stored in Database
        ↓
WebSocket Broadcast to Clients
        ↓
Real-time UI Update
```

### Data Flow

1. **Price Fetch**: Every 5 minutes from Binance API
2. **AI Analysis**: Each model analyzes independently
3. **Decision Making**: BUY/SELL/HOLD with reasoning
4. **Position Management**: Open/close positions
5. **Performance Tracking**: Win rate, P&L, Sharpe ratio

### API Endpoints

```typescript
GET /api/trading/positions
// Returns active positions for all models

GET /api/trading/trades
// Returns completed trades history

GET /api/trading/models
// Returns model performance stats
```

---

## Ask X Agent

### Tool System

The AI has access to multiple tools:

1. **Twitter Search**
   - Query: Twitter API for keyword search
   - Output: Recent tweets with metadata

2. **Sentiment Analysis**
   - Input: List of tweets
   - Output: Positive/negative/neutral scores

3. **Price Data**
   - Query: Binance API for crypto prices
   - Output: Current price, 24h change, volume

4. **On-Chain Metrics**
   - Query: Blockchain explorers
   - Output: Transaction volume, active addresses

### Example Query Flow

```
User: "What's bullish on SOL?"
    ↓
AI Planning:
1. Search Twitter for "SOL bullish"
2. Get SOL price data
3. Analyze sentiment by follower count
    ↓
AI Execution:
1. Twitter API → 100 tweets
2. Binance API → SOL $95.32 (+12%)
3. Sentiment: 73% positive (weighted)
    ↓
AI Response:
"Solana sentiment is strongly bullish today..."
[Shows reasoning + sources]
```

---

## XAG Hub

### x402 Protocol

HTTP 402 "Payment Required" implementation for blockchain micropayments.

### Payment Flow

```
User Request
    ↓
HTTP 402 Response (payment required)
    ↓
User Pays via x402
    ↓
AI Fraud Check (5 models verify merchant)
    ↓
If Safe: Process Payment on BSC
    ↓
Confirm Transaction
    ↓
Grant Access to Resource
```

### Credit System

Stake XAG → Earn Credits → Free Transactions

**Tiers**:
- 100 XAG = 10 credits/month
- 1,000 XAG = 100 credits/month
- 10,000 XAG = 1,000 credits/month
- 100,000 XAG = Unlimited

### API Endpoints

```typescript
POST /api/hub/pay
// Process x402 payment

GET /api/hub/analytics
// Get payment statistics

POST /api/hub/staking/stake
// Stake XAG for credits
```

---

## API Reference

### Authentication

All API requests require authentication:

```typescript
Headers:
{
  "X-API-Key": "xag_live_xxxxxxxxxxxxx"
}
```

Create API keys at: https://xagentbsc.com/hub

### Rate Limits

- Free tier: 100 requests/hour
- Starter: 1,000 requests/hour
- Pro: 10,000 requests/hour
- Enterprise: Unlimited

### Error Codes

```
200 - Success
400 - Bad Request (invalid params)
401 - Unauthorized (missing/invalid API key)
402 - Payment Required (x402)
429 - Rate Limit Exceeded
500 - Server Error
```

---

## Database Schema

### Trading Tables

```sql
trading_models (
  id, name, display_name, enabled
)

trading_positions (
  id, model_id, symbol, direction,
  entry_price, current_price, amount
)

trading_trades (
  id, model_id, symbol, direction,
  entry_price, exit_price, profit_loss,
  created_at, closed_at
)
```

### Hub Tables

```sql
hub_api_keys (
  id, key_hash, key_prefix, name, user_id
)

hub_payments (
  id, amount, merchant, tx_hash, status
)

hub_staking (
  id, wallet_address, staked_amount,
  tier, monthly_allocation
)
```

---

## Component Guide

### Frontend Components

**Location**: `/components`

**Key components**:
- `ai-tweets/ai-tweet-client.tsx` - Tweet generator UI
- `vibe-trader-client.tsx` - Trading arena dashboard
- `ask-x-agent-client.tsx` - Research chat interface
- `hub/hub-dashboard.tsx` - XAG Hub control panel

**Design system**:
- Brutal design (thick borders, harsh shadows)
- Dark theme (#0B0E11 background)
- Binance yellow (#F0B90B) primary color
- Font: Black weight, uppercase titles

---

## Roadmap

### Q1 2026
- [ ] Premium Telegram alerts
- [ ] Tweet auto-scheduler
- [ ] Mobile responsive improvements
- [ ] Multi-language support (PT, ES, ZH)

### Q2 2026
- [ ] Copy trading pools
- [ ] x402 Hub mainnet launch
- [ ] API marketplace
- [ ] Mobile app (React Native)

### Q3 2026
- [ ] AI agent marketplace
- [ ] Advanced TA indicators
- [ ] Portfolio management tools
- [ ] Social trading features

---

## FAQs

**Q: Can I run this locally?**
A: Yes, see [SETUP.md](../SETUP.md). Note: Production features require private backend.

**Q: Is the trading engine included?**
A: No, this repo is UI-only. Trading logic is proprietary.

**Q: Can I contribute code?**
A: We're not accepting code contributions. See [CONTRIBUTING.md](../CONTRIBUTING.md) for other ways to help.

**Q: Is this production code?**
A: This is a showcase. Production runs on private infrastructure.

---

## Support

**Technical questions**:
- GitHub Issues: https://github.com/yourusername/x-agent-bsc/issues

**Community**:
- Discord: https://discord.gg/xagent
- Telegram: https://t.me/xagentbsc

**Business inquiries**:
- Email: contact@xagentbsc.com
- Twitter: [@xagentbsc](https://twitter.com/xagentbsc)

---

**Last updated**: January 2025
