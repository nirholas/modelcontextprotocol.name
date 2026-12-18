# modelcontextprotocol.name

modelcontextprotocol.name is a repository of x402 payment-facilitator content for the `modelcontextprotocol.name` domain: the TypeScript source of an x402 facilitator that verifies and settles EIP-3009 USDC payments, and the listing for the hosted Sperax facilitator at `https://x402.sperax.io`, which lets MCP servers charge AI agents per call.

The domain's apex, `https://modelcontextprotocol.name`, is a separate Cloudflare Worker (the Sperax MCP Gateway). It answers `GET /` with a JSON list of the 27 MCP servers it fronts and serves each one over MCP JSON-RPC at `https://modelcontextprotocol.name/mcp/{server-id}`. The gateway source is not in this repository.

> **Which facilitator to run.** The maintained self-hosted facilitator is [nirholas/x402-facilitator](https://github.com/nirholas/x402-facilitator): x402 v2, built on `@x402/core` and `@x402/evm` 2.34.0, tested against the attack list in [nirholas/agenti `docs/x402-correctness.md`](https://github.com/nirholas/agenti/blob/main/docs/x402-correctness.md), with a go-live checklist. The [`x402-facilitator/`](x402-facilitator/) directory here is an older x402 v1 snapshot of the same code, under the MIT license (the maintained repository is proprietary). It cannot talk to `@x402/*` v2 sellers or buyers and has known defects that can lose track of a payment (listed in [its README](x402-facilitator/README.md#status-legacy-do-not-use-on-mainnet)). Do not run it on mainnet.

## Contents

- [`x402-facilitator/`](x402-facilitator/): legacy TypeScript source (Hono, viem, Zod) for an x402 **v1** facilitator that verifies and settles EIP-3009 `transferWithAuthorization` USDC payments. MIT-licensed. Not maintained; see the note above and its [README](x402-facilitator/README.md).
- [`sperax-facilitator/`](sperax-facilitator/): registry metadata and documentation for the hosted Sperax facilitator (`https://x402.sperax.io`, x402 v2; on 2026-12-18 it advertised Arbitrum One only).
- [`docs/`](docs/): a short getting-started page and examples.

## Quick start

To run a facilitator, use the maintained one:

```bash
git clone https://github.com/nirholas/x402-facilitator
cd x402-facilitator
cp .env.example .env   # FACILITATOR_PRIVATE_KEY, ENABLE_BASE_SEPOLIA=true
pnpm install
pnpm dev               # port 3402
curl http://localhost:3402/supported
```

Or use the hosted Sperax facilitator: `curl https://x402.sperax.io/supported`.

Call a tool on the hosted gateway:

```bash
curl -X POST https://modelcontextprotocol.name/mcp/binance-mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## FAQ

### What is an x402 facilitator?

An x402 facilitator is the service that checks and settles payments for HTTP 402 (Payment Required) responses. A resource server forwards the client's signed payment to the facilitator, which verifies it and submits it on-chain, so the server never has to run a wallet. The flow is described in the [facilitator README](x402-facilitator/README.md).

### Which payment scheme does the source in this repository settle?

EIP-3009 `transferWithAuthorization` for USDC, in the x402 v1 wire format. It is a legacy snapshot; [nirholas/x402-facilitator](https://github.com/nirholas/x402-facilitator) is the maintained x402 v2 version of the same idea.

### Why keep the legacy copy?

It is the MIT-licensed version (the maintained repository is proprietary). Its known defects are listed in [its README](x402-facilitator/README.md#status-legacy-do-not-use-on-mainnet) so nobody runs it by mistake.

### Is the hosted facilitator at x402.sperax.io the same code?

No. The hosted service runs [Sperax/USDs-x402-facilitator](https://github.com/Sperax/USDs-x402-facilitator) (x402 v2, version 2.0.0, USDC through EIP-3009 and USDs through Permit2). On 2026-12-18 its `/supported` listed Arbitrum One only. The source in `x402-facilitator/` is a different, older x402 v1 implementation. The hosted service's endpoints are listed in [`sperax-facilitator/`](sperax-facilitator/).

### What is modelcontextprotocol.name itself?

A Cloudflare Worker named Sperax MCP Gateway. It lists 27 MCP servers at `/` and exposes each at `/mcp/{server-id}`. This repository holds the facilitator material for the domain, not the gateway code.

### Can I reuse the code?

The facilitator in `x402-facilitator/` is MIT-licensed. Everything else in this repository is all rights reserved (see [LICENSE](LICENSE)).

### How do I report a security problem?

Use GitHub private reporting as described in [SECURITY.md](SECURITY.md). Do not open a public issue.

## License

Root repository content: all rights reserved, see [LICENSE](LICENSE). The `x402-facilitator/` subdirectory carries its own MIT license.

## Documentation

- [Getting started](docs/getting-started.md) points to the maintained facilitator and the hosted one.
- [Examples](docs/examples.md) has copy-paste snippets.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/modelcontextprotocol.name&type=Date)](https://www.star-history.com/#nirholas/modelcontextprotocol.name&Date)

<!-- three.ws:growth -->
## Support the project

If modelcontextprotocol.name saves you time, **[star it on GitHub](https://github.com/nirholas/modelcontextprotocol.name)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=modelcontextprotocol.name%3A%20x402%20payment%20facilitator%20source%20and%20listings%20for%20MCP%20servers&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmodelcontextprotocol.name) · [Share on Bluesky](https://bsky.app/intent/compose?text=modelcontextprotocol.name%3A%20x402%20payment%20facilitator%20source%20and%20listings%20for%20MCP%20servers%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fmodelcontextprotocol.name) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmodelcontextprotocol.name) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmodelcontextprotocol.name&t=modelcontextprotocol.name%3A%20x402%20payment%20facilitator%20source%20and%20listings%20for%20MCP%20servers) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmodelcontextprotocol.name&title=modelcontextprotocol.name%3A%20x402%20payment%20facilitator%20source%20and%20listings%20for%20MCP%20servers)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/modelcontextprotocol.name` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/modelcontextprotocol.name/issues) or [start a discussion](https://github.com/nirholas/modelcontextprotocol.name/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/modelcontextprotocol.name)](https://github.com/nirholas/modelcontextprotocol.name/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
