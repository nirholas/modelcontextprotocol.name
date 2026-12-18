# @sperax/x402-facilitator

@sperax/x402-facilitator is a legacy self-hostable [x402](https://github.com/coinbase/x402) payment facilitator that verifies and settles EIP-3009 USDC micropayments on Base, Arbitrum, and Ethereum. It implements x402 version 1 (scheme `exact`). The hosted Sperax service at `https://x402.sperax.io` is a separate x402 v2 deployment, described in [`../sperax-facilitator/`](../sperax-facilitator/).

## Status: legacy, do not use on mainnet

This directory is an older x402 **v1** snapshot. The maintained facilitator is [nirholas/x402-facilitator](https://github.com/nirholas/x402-facilitator) (x402 v2 on `@x402/core` and `@x402/evm` 2.34.0, with tests for every item below). This copy is MIT-licensed and not maintained. Known defects, found in the 2026-12-18 review:

| Where | Defect | Severity |
|---|---|---|
| `src/core/facilitator.ts:216` | A broadcast whose receipt wait times out (or whose RPC response fails) returns `success: false` with no transaction hash. The seller tells the buyer it failed, the buyer signs again, and both transfers can land. The spec answer is `settlement_pending` with the hash. A reverted transaction also comes back without its hash. | high (double payment) |
| `src/config/env.ts:24-28` | `z.coerce.boolean()` turns the string `"false"` into `true`, so `ENABLE_ETHEREUM=false` enables Ethereum. Base mainnet is on by default with the rate-limited public RPC `mainnet.base.org`. | high |
| wire format | x402 v1 (`chainId`, `maxAmountRequired`, network names like `base`). No `@x402/*` v2 seller or buyer can use it. | high (interop) |
| `src/core/verifier.ts:78`, `src/core/requirements.ts:18` | Amount check is "at least", not "exactly" as the exact scheme requires. | medium |
| `src/config/tokens.ts:41` | Base Sepolia USDC domain name is `"USD Coin"`; on chain it is `"USDC"`, so Base Sepolia payments never verify. | medium (testnet) |
| `src/routes/supported.ts` | Chains are advertised whether or not the gas wallet holds any ETH. | medium |
| `src/middleware/rateLimit.ts:21` | The rate limit keys on the client-supplied `X-Forwarded-For`, so it can be bypassed. | medium |
| any token | Any token with `transferWithAuthorization` in the registry is settled; only the registry limits it, and there is no check of `name()`/`version()` against the chain. | low |

Built with [Hono](https://hono.dev), [viem](https://viem.sh), and [Zod](https://zod.dev).

## How It Works

The x402 protocol enables HTTP 402-based micropayments. This facilitator acts as the trusted intermediary:

```
Client                    Resource Server              Facilitator            Blockchain
  │                            │                           │                      │
  ├── GET /resource ──────────►│                           │                      │
  │◄── 402 + payment reqs ────┤                           │                      │
  │                            │                           │                      │
  │  (sign EIP-712 authorization)                          │                      │
  │                            │                           │                      │
  ├── GET /resource + X-402 ──►│                           │                      │
  │                            ├── POST /settle ──────────►│                      │
  │                            │                           ├── transferWith ──────►│
  │                            │                           │   Authorization      │
  │                            │                           │◄── tx receipt ────────┤
  │                            │◄── { success, txHash } ───┤                      │
  │◄── 200 + resource ────────┤                           │                      │
```

1. Client requests a paid resource, gets a 402 with payment requirements
2. Client signs an EIP-712 `TransferWithAuthorization` (EIP-3009) message
3. Resource server forwards the payment to this facilitator for verification and settlement
4. Facilitator verifies the signature, checks on-chain state, and calls `transferWithAuthorization` to move USDC
5. Resource server grants access

## Quick Start

```bash
pnpm install
cp .env.example .env
# Edit .env with your private key and RPC URLs
pnpm dev
```

## Scripts

| Command | Description |
|---|---|
| `pnpm dev` | Start dev server with hot reload |
| `pnpm start` | Start production server |
| `pnpm build` | Build for production |
| `pnpm test` | Run tests (35 pass, 3 todo; the on-chain full-flow suite is skipped) |
| `pnpm typecheck` | Type-check without emitting |

## API Endpoints

### `POST /verify`

Verify an EIP-3009 payment signature without settling.

```json
{
  "x402Version": 1,
  "payment": {
    "chainId": 8453,
    "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
    "authorization": {
      "from": "0x...",
      "to": "0x...",
      "value": "1000000",
      "validAfter": "0",
      "validBefore": "1735689600",
      "nonce": "0x..."
    },
    "signature": "0x..."
  },
  "paymentRequirements": {
    "chainId": 8453,
    "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
    "payTo": "0x...",
    "maxAmountRequired": "1000000"
  }
}
```

Response:
```json
{ "valid": true, "isValid": true }
```

### `POST /settle`

Verify and settle a payment on-chain via `transferWithAuthorization`.

Response:
```json
{
  "success": true,
  "txHash": "0x...",
  "transaction": "0x...",
  "network": "base",
  "payer": "0x..."
}
```

### `GET /health`

Per-chain RPC connectivity check.

```json
{
  "status": "ok",
  "version": "1.0.0",
  "uptime": 3600,
  "chains": [
    { "chainId": 8453, "network": "base", "connected": true, "blockNumber": 12345678 }
  ]
}
```

### `GET /info`

Facilitator metadata: address, supported chains, and tokens.

## Supported Chains

Base is enabled by default. Every other chain needs its `ENABLE_*` flag and `*_RPC_URL` set (see `src/config/env.ts`).

| Chain | Chain ID | USDC Address |
|---|---|---|
| Base | 8453 | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` |
| Base Sepolia | 84532 | `0x036CbD53842c5426634e7929541eC2318f3dCF7e` |
| Arbitrum One | 42161 | `0xaf88d065e77c8cC2239327C5EDb3A432268e5831` |
| Arbitrum Sepolia | 421614 | `0x75faf114eafb1BDbe2F0316DF893fd58CE46AA4d` |
| Ethereum | 1 | `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` |

## Environment Variables

See [`.env.example`](.env.example) for all options. Required:

- `FACILITATOR_PRIVATE_KEY`: 32-byte hex private key (the wallet that submits settlement transactions)
- `BASE_RPC_URL`: RPC endpoint for Base (enabled by default)

Optional:

- `REDIS_URL`: when set, used-nonce records are kept in Redis instead of the in-process LRU cache, so multiple facilitator instances share replay protection. Without it the facilitator falls back to the in-memory store.

The facilitator wallet needs ETH on each enabled chain to pay gas for `transferWithAuthorization` calls.

## Deployment

### Docker

```bash
docker build -t x402-facilitator .
docker run -p 3402:3402 --env-file .env x402-facilitator
```

### Railway

The repo includes `railway.json` for one-click Railway deployment. Set environment variables in the Railway dashboard.

## Security

- **Private key**: Stored as an environment variable, never committed. The facilitator wallet only needs enough ETH for gas. It does not custody user funds.
- **EIP-712 verification**: All payment signatures are cryptographically verified against the sender's address before settlement.
- **Nonce protection**: Each authorization nonce is checked on-chain before submission to prevent replay attacks. In-flight nonces are tracked in memory to prevent concurrent double-settlement.
- **Rate limiting**: Configurable per-IP rate limiting via middleware.
- **Input validation**: All request bodies are validated with Zod schemas before processing.

## Architecture

```
src/
├── index.ts                  # Hono server entry point
├── server.ts                 # Empty module kept for backward compatibility
├── core/
│   ├── facilitator.ts        # Orchestrates verify → settle flow
│   ├── verifier.ts           # EIP-712 signature + requirements validation
│   ├── settler.ts            # On-chain transferWithAuthorization
│   └── nonce-store.ts        # Nonce dedup store (in-memory LRU, or Redis when REDIS_URL is set)
├── config/
│   ├── chains.ts             # Chain configs (Base, Arbitrum, Ethereum)
│   ├── tokens.ts             # Token registry + EIP-712 domains
│   └── env.ts                # Zod-validated environment
├── routes/
│   ├── verify.ts             # POST /verify
│   ├── settle.ts             # POST /settle
│   ├── supported.ts          # GET /supported
│   ├── health.ts             # GET /health
│   └── info.ts               # GET /info
├── middleware/
│   ├── cors.ts               # CORS configuration
│   ├── rateLimit.ts          # Per-IP rate limiting
│   ├── validate.ts           # Request validation
│   └── x402-resource-server.ts  # x402 resource server middleware
├── types/
│   └── index.ts              # TypeScript interfaces
└── utils/
    ├── logger.ts             # Structured JSON logging (pino)
    ├── metrics.ts            # Prometheus-style counters
    ├── errors.ts             # Error classes
    └── hex.ts                # Hex utilities
```

## License

MIT
