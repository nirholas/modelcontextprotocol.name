# Getting started with modelcontextprotocol.name

x402 payment-facilitator content for the modelcontextprotocol.name domain: TypeScript facilitator source and the Sperax facilitator listing.

## Run a facilitator

Use the maintained x402 v2 facilitator, [nirholas/x402-facilitator](https://github.com/nirholas/x402-facilitator):

```bash
git clone https://github.com/nirholas/x402-facilitator
cd x402-facilitator
cp .env.example .env   # FACILITATOR_PRIVATE_KEY, ENABLE_BASE_SEPOLIA=true, BASE_SEPOLIA_RPC_URL
pnpm install
pnpm dev
curl http://localhost:3402/supported
```

The `x402-facilitator/` directory in this repository is a legacy x402 v1 snapshot with known defects (see its README). Do not run it on mainnet.

## Use the hosted Sperax facilitator

```bash
curl https://x402.sperax.io/supported
```

## Next steps

- [Examples](./examples.md) shows runnable snippets.
- The [README](https://github.com/nirholas/modelcontextprotocol.name#readme) is the complete reference.
- Found a problem? [Open an issue](https://github.com/nirholas/modelcontextprotocol.name/issues).
