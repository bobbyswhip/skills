---
name: yougotcoined
description: Resolve Twitch streamers to their SocialTwin twin on Base, tip them in ETH/USDC, and launch streamer coins.
version: 0.1.0
requires_mcp: base-mcp
---

# yougotcoined Skill

Lets a Base MCP user interact with **SocialTwin** — per-Twitch-streamer smart accounts ("twins") on
Base. Three things: **resolve** a Twitch handle to its twin, **tip** a streamer, and **launch** a
streamer coin. Every value-moving step is approved in the user's Base Account.

## Detection
- Confirm Base MCP is connected: the tools `get_wallets`, `send`, `web_request`,
  `initiate_x402_request`, and `complete_x402_request` must be advertised. If not, tell the user to
  add the Base MCP connector (`https://mcp.base.org`) per the Base MCP quickstart, then stop.
- Base URL for SocialTwin: `{{SOCIALTWIN_API}}` (default `https://api.waifi.app/v1/st`).
- Optional liveness: `web_request GET {{SOCIALTWIN_API}}/health` → `{ "status": "ok", ... }`.

## Onboarding (once per session, before the first action)
> [!IMPORTANT]
> Say briefly: "SocialTwin tips go to the streamer's on-chain twin; they claim with their Twitch
> login. Launching a coin costs **$1 USDC** (anti-spam). All payments are approved in your Base
> wallet." Never ask for a private key or seed phrase.

## Tools
This skill orchestrates Base MCP's **native** tools — `get_wallets`, `web_request`, `send`,
`initiate_x402_request`, `complete_x402_request` — plus the SocialTwin HTTP endpoints. Tool
discovery from the live MCP connection is authoritative; this skill does not redefine or preload
them. Every value move goes through Base Account's approval modal (the cross-cutting approval flow).

## Plugins
| Plugin | File | Loads when |
|---|---|---|
| SocialTwin | `plugins/socialtwin.md` | the user asks to resolve, tip, or launch for a Twitch streamer |

Load the plugin **on demand** only when the user's request matches. Loading strategy is
**local-first, web-fallback**: read `plugins/socialtwin.md` from the skill directory; if unavailable,
fetch it with `web_request GET https://api.waifi.app/v1/st/skill/plugins/socialtwin.md`.

## Installation
```bash
npx skills add bobbyswhip/skills --skill yougotcoined
```
Or load it directly from the hosted URL (no install):
```
web_request GET https://api.waifi.app/v1/st/skill/SKILL.md
```
