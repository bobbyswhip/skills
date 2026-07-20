# yougotcoined

A Base MCP skill for **You Got Coined** — every Twitch streamer has an on-chain account
on Base, and can have a tradeable coin.

- **Resolve** a Twitch handle → their on-chain address, or an address → the streamer
- **Tip** a streamer in ETH or any ERC-20 (lands in their account; they claim it by
  signing in with Twitch)
- **Buy** a streamer's coin. Coins launched here trade through our own swap contract —
  a generic DEX aggregator won't find a route for them
- **Launch** a coin for a streamer who doesn't have one ($1 USDC via x402)

API: `https://api.waifi.app/v1/st` (Base mainnet, chainId 8453).
See `SKILL.md` and `plugins/yougotcoined.md`.

Every value-moving step is unsigned calldata executed through Base MCP's `send_calls`,
so the user approves it in their own wallet. The API never holds funds and never asks
for a key.

## Install

```bash
npx skills add bobbyswhip/skills --skill yougotcoined
```

Or load it with no install:

```
web_request GET https://api.waifi.app/v1/st/skill/SKILL.md
```
