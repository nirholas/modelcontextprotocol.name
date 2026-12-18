# Sperax x402 Facilitator

The Sperax x402 facilitator is a hosted payment service by [SperaxOS](https://sperax.io) that lets MCP servers and other HTTP APIs accept USDC and USDs micropayments through the x402 protocol, with the facilitator wallet paying settlement gas.

- Endpoint: https://x402.sperax.io
- Reports itself as: "Sperax x402 facilitator", version 2.0.0, x402 version 2
- OpenAPI description: https://x402.sperax.io/openapi.json

The hosted service runs [Sperax/USDs-x402-facilitator](https://github.com/Sperax/USDs-x402-facilitator). It is not the code in [`../x402-facilitator/`](../x402-facilitator/), which is a legacy x402 v1 implementation. The tables below describe the hosted service as it answered on 2026-12-18.

## How it works with MCP

MCP servers can gate tool access behind x402 payments. When an agent calls a paid tool:

1. The server returns `402 Payment Required` with payment requirements.
2. The agent signs a payment authorization for the asset and network named in the requirements.
3. The server sends the payload to the facilitator's `/verify` and `/settle` endpoints.
4. The server grants access after settlement is confirmed.

## Supported networks

| Network | CAIP-2 id | Status on 2026-12-18 |
|---------|-----------|----------------------|
| Arbitrum One | `eip155:42161` | listed in `/supported` |
| Base | `eip155:8453` | configured, not listed (settlement wallet unfunded on Base) |

`/supported` is the source of truth; check it before advertising a network.

## Supported assets

| Token | Network | Transfer method |
|-------|---------|-----------------|
| USDC | Arbitrum One (Base when enabled) | EIP-3009 `transferWithAuthorization` |
| USDs | Arbitrum One | Permit2, with `erc20ApprovalGasSponsoring` |

`GET /supported` also lists the gas-sponsoring extensions `eip2612GasSponsoring` and `erc20ApprovalGasSponsoring`. `GET /assets` returns the per-asset details (addresses, decimals, EIP-712 domain).

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/supported` | Payment kinds, extensions and signer address |
| GET | `/assets` | Supported assets per network |
| POST | `/verify` | Verify a payment payload |
| POST | `/settle` | Verify and settle on-chain |
| GET | `/health` | Health check |
| GET | `/ready` | Readiness check |
| GET | `/stats` | Usage statistics |
| GET | `/demo` | Demo page |
| GET | `/openapi.json` | OpenAPI description |
| GET | `/discovery/resources` | Discovery listing |

## Try it

```bash
curl https://x402.sperax.io/supported
```

## Run your own

Run [nirholas/x402-facilitator](https://github.com/nirholas/x402-facilitator) (x402 v2, EIP-3009 USDC on Base, Arbitrum and Ethereum) or the hosted service's own source, [Sperax/USDs-x402-facilitator](https://github.com/Sperax/USDs-x402-facilitator). The legacy [`../x402-facilitator/`](../x402-facilitator/) directory here is x402 v1 and should not be used on mainnet.

## About SperaxOS

SperaxOS is an AI Agent Workspace where agents can autonomously pay for premium APIs and trade with other agents using x402 micropayments.

- Website: [sperax.io](https://sperax.io)
- App: [chat.sperax.io](https://chat.sperax.io)
