# Sperax x402 Facilitator

The Sperax x402 facilitator is a hosted payment service by [SperaxOS](https://sperax.io) that lets MCP servers and other HTTP APIs accept USDC and USDs micropayments through the x402 protocol, with the facilitator wallet paying settlement gas.

- Endpoint: https://x402.sperax.io
- Reports itself as: "Sperax x402 facilitator", version 2.0.0, x402 version 2
- OpenAPI description: https://x402.sperax.io/openapi.json

The hosted service is not the code in [`../x402-facilitator/`](../x402-facilitator/). That directory is an x402 v1 implementation (version 1.0.0) that you can run yourself. The tables below describe the hosted service as it answered on 2026-12-10.

## How it works with MCP

MCP servers can gate tool access behind x402 payments. When an agent calls a paid tool:

1. The server returns `402 Payment Required` with payment requirements.
2. The agent signs a payment authorization for the asset and network named in the requirements.
3. The server sends the payload to the facilitator's `/verify` and `/settle` endpoints.
4. The server grants access after settlement is confirmed.

## Supported networks

| Network | CAIP-2 id |
|---------|-----------|
| Arbitrum One | `eip155:42161` |
| Base | `eip155:8453` |

## Supported assets

| Token | Network | Transfer method |
|-------|---------|-----------------|
| USDC | Base, Arbitrum One | EIP-3009 `transferWithAuthorization` |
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

[`../x402-facilitator/`](../x402-facilitator/) in this repository is a self-hostable x402 v1 facilitator for EIP-3009 USDC on Base (and Arbitrum, Ethereum and the testnets when enabled). Setup instructions are in its [README](../x402-facilitator/README.md). Its source is also published at [github.com/Sperax/x402-facilitator](https://github.com/Sperax/x402-facilitator).

## About SperaxOS

SperaxOS is an AI Agent Workspace where agents can autonomously pay for premium APIs and trade with other agents using x402 micropayments.

- Website: [sperax.io](https://sperax.io)
- App: [chat.sperax.io](https://chat.sperax.io)
