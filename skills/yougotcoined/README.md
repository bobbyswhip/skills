# yougotcoined

A Base MCP skill for **SocialTwin** — per-Twitch-streamer smart accounts ("twins") on Base.

- **Resolve** a Twitch handle → its on-chain twin address
- **Tip** a streamer in ETH/USDC (native `send` to the twin; they claim with their Twitch login)
- **Launch** a streamer coin ($1 USDC anti-spam fee via x402)

Backend: `https://api.waifi.app/v1/st` (Base mainnet). See `SKILL.md` + `plugins/socialtwin.md`.

## Install

```bash
npx skills add bobbyswhip/skills --skill yougotcoined
```
