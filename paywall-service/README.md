# Design Paywall Service

A Node.js server that sells access to proprietary `design.md` files using **X402** — the HTTP payment protocol for AI agents. Agents pay a USDC micropayment (e.g. $0.01) and receive your design tokens in return. You receive the payment in your wallet automatically.

Built in response to open aggregators (getdesign.md, awesome-design-md) that distribute design systems for free. This lets you monetise your own proprietary design work.

---

## How It Works

```
Agent wants design tokens
        │
        ▼
GET /.well-known/design-catalog.json   ← free, lists all designs + prices
        │
        ▼
Agent picks "example-minimal" at $0.01
        │
        ▼
GET /design-systems/example-minimal
        │
        ▼
← HTTP 402 + X-PAYMENT-REQUIRED header
  { price: "$0.01", network: "base-sepolia", payTo: "0x..." }
        │
        ▼
Agent signs EIP-712 payload with its wallet
        │
        ▼
GET /design-systems/example-minimal
  X-PAYMENT: <base64 signed payload>
        │
        ▼
Server → Coinbase Facilitator
  POST /verify   (validates signature)
  POST /settle   (submits USDC transfer on Base L2, ~2 sec)
        │
        ▼
← HTTP 200  Content-Type: text/markdown
  [your design.md content]
        │
        ▼
Agent uses tokens to generate consistent UI
You received $0.01 USDC
```

---

## Quick Start

### 1. Install dependencies

```bash
cd paywall-service
npm install
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env`:

| Variable | Required | Description |
|----------|----------|-------------|
| `WALLET_ADDRESS` | Yes | Your EVM wallet address on Base — receives USDC payments |
| `ADMIN_API_KEY` | Yes | Secret key for the `/admin/publish` endpoint |
| `NETWORK` | No | `base-sepolia` (testnet, default) or `base` (mainnet) |
| `PORT` | No | Server port, default `3000` |
| `FACILITATOR_URL` | No | Default: `https://x402.org/facilitator` (free, no key needed on testnet) |

**Start with `NETWORK=base-sepolia`** — testnet costs nothing and the flow is identical.

### 3. Start the server

```bash
npm run dev
```

You should see:

```
  Design Paywall Service
  ─────────────────────────────────────────────
  URL:      http://localhost:3000
  Network:  base-sepolia
  Wallet:   0x...
  Designs:  1 published

  Discovery: http://localhost:3000/.well-known/design-catalog.json
```

### 4. Verify it's working

```bash
# Free discovery (should return JSON catalog)
curl http://localhost:3000/.well-known/design-catalog.json

# Paywall check (should return HTTP 402)
curl -v http://localhost:3000/design-systems/example-minimal
# Look for: HTTP/1.1 402 and X-PAYMENT-REQUIRED header in the response
```

---

## Publishing Your Own Design Systems

### Option A — CLI (recommended)

Put your `.md` file in `design-systems/`, then:

```bash
npm run publish-design -- \
  --id    stripe-inspired \
  --file  design-systems/stripe-inspired.md \
  --name  "Stripe-Inspired Design System" \
  --price 0.05 \
  --desc  "Fintech tokens inspired by Stripe's design language" \
  --tags  fintech,stripe,clean
```

The server picks up the change immediately — no restart needed.

### Option B — HTTP API (while server is running)

```bash
curl -X POST http://localhost:3000/admin/publish \
  -H "Content-Type: application/json" \
  -H "X-Admin-Key: your-admin-key-here" \
  -d '{
    "id": "stripe-inspired",
    "file": "stripe-inspired.md",
    "name": "Stripe-Inspired Design System",
    "price_usd": "0.05",
    "description": "Fintech tokens inspired by Stripe",
    "tags": ["fintech", "stripe"]
  }'
```

### Option C — Edit the registry directly

Open `design-systems/.registry.json` and add an entry. The server reads the file on every request.

---

## Writing a design.md File

Each design system is a Markdown file with YAML front matter. The front matter contains machine-readable tokens; the Markdown body contains human-readable rationale that helps agents understand _when_ to apply each token.

Minimum viable structure:

```markdown
---
name: My Design System
version: 1.0.0
colors:
  primary: "#2563EB"
  background: "#FFFFFF"
  text:
    primary: "#0F172A"
typography:
  fontFamily: "Inter, sans-serif"
  scale:
    base: "1rem"
spacing:
  unit: "4px"
---

## Design Principles
[Why these choices exist]

## Colour Usage
[When to use each colour]

## Component Patterns
[Common patterns for buttons, forms, cards, etc.]
```

See `design-systems/example-minimal.md` for a complete reference implementation.

---

## API Reference

### `GET /.well-known/design-catalog.json`

Free. Returns the machine-readable catalog of all published design systems.

**Response:**
```json
{
  "owner": { "wallet": "0x...", "name": "...", "url": "..." },
  "total": 1,
  "base_url": "http://localhost:3000",
  "design_systems": [
    {
      "id": "example-minimal",
      "name": "Minimal SaaS Design System",
      "description": "Clean, minimal tokens for B2B SaaS",
      "price_usd": "0.01",
      "tags": ["minimal", "saas"],
      "access_url": "http://localhost:3000/design-systems/example-minimal",
      "payment_required": true
    }
  ]
}
```

---

### `GET /design-systems/:id`

**Payment required.** Returns the design.md content after payment is settled.

**Without payment (or with invalid payment):**

```
HTTP/1.1 402 Payment Required
X-PAYMENT-REQUIRED: <base64 encoded JSON>
Content-Type: application/json

{
  "x402Version": 1,
  "accepts": [{
    "scheme": "exact",
    "network": "base-sepolia",
    "maxAmountRequired": "10000",
    "resource": "/design-systems/example-minimal",
    "description": "Minimal SaaS Design System",
    "mimeType": "text/markdown",
    "payTo": "0xYOUR_WALLET",
    "maxTimeoutSeconds": 300,
    "asset": "0x036CbD53842c5426634e7929541eC2318f3dCF7e"
  }],
  "error": "Payment of $0.01 USDC required..."
}
```

**With valid payment:**

```
HTTP/1.1 200 OK
Content-Type: text/markdown; charset=utf-8
X-Design-System-Id: example-minimal
X-Design-System-Name: Minimal SaaS Design System
X-PAYMENT-RESPONSE: <base64 settlement receipt>

[design.md content]
```

**Payment header format:**

The client sends an `X-PAYMENT` request header containing a base64-encoded JSON `PaymentPayload`:

```json
{
  "x402Version": 1,
  "scheme": "exact",
  "network": "base-sepolia",
  "payload": {
    "signature": "0x...",
    "authorization": {
      "from": "0xClientWallet",
      "to": "0xYourWallet",
      "value": "10000",
      "validAfter": "0",
      "validBefore": "9999999999",
      "nonce": "0x..."
    }
  }
}
```

---

### `GET /design-systems`

Alias for `/.well-known/design-catalog.json`. Returns the same catalog JSON.

---

### `GET /health`

```json
{ "status": "ok", "network": "base-sepolia", "wallet": "0x..." }
```

---

### `POST /admin/publish`

Registers a new design system. The `.md` file must already exist in `design-systems/`.

**Headers:** `X-Admin-Key: <your ADMIN_API_KEY>`

**Body:**
```json
{
  "id": "string (lowercase, hyphens only)",
  "file": "filename.md",
  "name": "Human Display Name",
  "description": "One-sentence summary",
  "price_usd": "0.01",
  "tags": ["optional", "array"]
}
```

---

## Testing with a Real Payment

### Testnet (base-sepolia) — recommended first step

1. Create a wallet (MetaMask, Coinbase Wallet, or any EVM wallet)
2. Get Base Sepolia test ETH from the [Coinbase Sepolia faucet](https://portal.cdp.coinbase.com/products/faucet)
3. Get Base Sepolia test USDC from [Circle's testnet faucet](https://faucet.circle.com/)
4. Use an X402-compatible client:

```bash
# Install the x402-axios interceptor
npm install x402-axios viem

# Test client script
node -e "
const axios = require('axios');
const { x402Axios } = require('x402-axios');
const { privateKeyToAccount } = require('viem/accounts');

const account = privateKeyToAccount('0xYOUR_TEST_PRIVATE_KEY');
const client = x402Axios(account, axios, { testnet: true });

client.get('http://localhost:3000/design-systems/example-minimal')
  .then(r => console.log('Got design.md:', r.data.slice(0, 200)))
  .catch(e => console.error(e.message));
"
```

### Manual inspection (no wallet needed)

```bash
# See the raw 402 response
curl -v http://localhost:3000/design-systems/example-minimal 2>&1 | grep -A 20 "< HTTP"

# Decode the X-PAYMENT-REQUIRED header
curl -si http://localhost:3000/design-systems/example-minimal \
  | grep -i x-payment-required \
  | cut -d' ' -f2 \
  | base64 -d \
  | python3 -m json.tool
```

---

## Going to Mainnet

1. Set `NETWORK=base` in `.env`
2. Set `WALLET_ADDRESS` to your real mainnet wallet
3. For high volume (>1,000 tx/month), replace `FACILITATOR_URL` with the Coinbase CDP facilitator and add `COINBASE_CDP_API_KEY` — see [portal.cdp.coinbase.com](https://portal.cdp.coinbase.com)
4. Deploy to any Node.js host (Railway, Fly.io, Render, EC2, etc.)

USDC arrives in your wallet directly after each settled payment. No intermediary holds your funds.

---

## Project Structure

```
paywall-service/
├── src/
│   ├── types.ts        — TypeScript interfaces for registry, API, and X402 protocol
│   ├── catalog.ts      — Registry read/write (fresh from disk on every call)
│   ├── discovery.ts    — Free discovery endpoint handler
│   ├── x402.ts         — Custom X402 paywall middleware (dynamic per-entry pricing)
│   └── server.ts       — Express server wiring all routes together
├── scripts/
│   └── publish.ts      — CLI: register a design.md file with a price
├── design-systems/
│   ├── .registry.json  — The registry: metadata + pricing for every design system
│   └── example-minimal.md  — Complete example design system ready to sell
├── package.json
├── tsconfig.json
└── .env.example
```

---

## Pricing Strategy

| Tier | Price | Use case |
|------|-------|----------|
| Basic | $0.01 | Generic utility tokens (grids, spacing scales) |
| Standard | $0.05 | Brand-specific with full component patterns |
| Premium | $0.10–$0.25 | Niche or highly detailed (accessibility-first, specific industry) |
| Enterprise | $1.00+ | Custom tokens sold to specific companies via direct link |

Agents pay per-access, not per-subscription. Price discovery is free, so agents can evaluate cost vs. utility before committing.

---

## How Agents Find You

1. **Direct URL** — share `https://yourserver.com/.well-known/design-catalog.json`. Agents that understand X402 will read this and navigate to individual design systems.

2. **llms.txt** — Add a reference to your design catalog in your site's `llms.txt` file so crawlers index it.

3. **Agent marketplaces** — As X402 adoption grows, discovery aggregators will index `.well-known/design-catalog.json` endpoints automatically, similar to how search engines index `sitemap.xml`.

4. **MCP servers** — You can wrap this service in a Model Context Protocol tool that lets Claude, GPT-4, and other agents call `get_design_system(id)` directly from within their tool-use loop.
