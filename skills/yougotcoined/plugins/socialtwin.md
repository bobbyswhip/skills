# SocialTwin Plugin

Resolve a Twitch streamer to their on-chain SocialTwin "twin" account on Base, tip them in
ETH/USDC, and launch a streamer coin. All value moves are approved in the user's Base Account.

> [!IMPORTANT]
> ## STOP — COMPLETE ONBOARDING BEFORE USING THIS PLUGIN
>
> Before calling any endpoint or moving any value, you MUST complete Base MCP onboarding:
> 1. Call `get_wallets` (Detection) — confirm the user has a connected Base Account.
> 2. Present the wallet status and this disclaimer (Onboarding), once per session:
>    > "SocialTwin tips go to a streamer's on-chain twin; the streamer claims them later with
>    > their Twitch login. Launching a coin costs **$1 USDC** (anti-spam). Every payment is
>    > approved in your Base Account. Never share a private key or seed phrase."
> Do not proceed to any action below until onboarding is complete.

Base URL: `{{SOCIALTWIN_API}}` (default `https://api.waifi.app/v1/st`). Network: **Base mainnet** (`8453`).

## Read endpoints (free, no signature)

### `GET /resolve`
Resolve a Twitch login (or numeric user id) to its twin address.
- **Normalize the handle first.** Users paste things like `https://www.twitch.tv/Name`, `twitch.tv/Name`,
  `@Name`, or trailing slashes/query strings. Strip to the bare login: drop any scheme/`www.`/`twitch.tv/`
  prefix, a leading `@`, and anything after a `/` or `?`. Twitch logins are case-insensitive — lowercase it.
- `web_request GET {{SOCIALTWIN_API}}/resolve?login=<twitch_username>` — or `?userId=<numeric>` (exactly one).
- **200** → `{ login, userId, twinAddress, deployed, chainId, profile: { displayName, avatarUrl } }`
- Echo `profile.displayName` and `twinAddress` back to the user before any action. `deployed:false` is
  **not** a blocker — tips still work (the CREATE2 address holds funds; the streamer claims later).
- Errors: `404 twitch_user_not_found`, `400 bad_request`, `502 twitch_unavailable`.

### `GET /health`
`web_request GET {{SOCIALTWIN_API}}/health` → `{ status:"ok", chainId, factory, facilitator, twitch }`.
Use in Detection to confirm the service is up.

## Actions

### Tip a streamer (ETH or USDC) — native `send`
1. **Resolve the handle first** (above). Show the resolved streamer (`displayName` + avatar), the
   `twinAddress`, and the amount; get a clear go-ahead.
2. Call the Base MCP **`send`** tool: `{ asset: <ETH|USDC>, amount: <amount>, to: <twinAddress>, chain: "base" }`.
   The user confirms in their Base Account approval modal.
3. On success, report the tx hash and remind them the streamer claims it via their Twitch login.
> [!IMPORTANT]
> Never send to anything but the `twinAddress` returned by `/resolve`. Never accept a raw,
> user-supplied address as the tip target — always resolve from the Twitch handle.

### Launch a streamer coin ($1 USDC, x402)
1. Resolve the handle. Confirm with the user that launching costs **$1 USDC** (anti-spam).
2. `initiate_x402_request { url: "{{SOCIALTWIN_API}}/launch", method: "POST", body: { "login": "<handle>" }, maxPayment: "1.00" }`.
   Base MCP sends the request and reads the 402 payment challenge.
3. Present the challenge (amount, domain `api.waifi.app`); the user signs the $1 USDC authorization in
   Base Account. Then call `complete_x402_request { requestId }`. Base MCP replays with payment and
   returns the result.
4. On success, report `coinAddress` and `launchTx`. If `alreadyExisted:true`, tell the user the coin
   already existed and **no charge** was made.
5. **Payment succeeded but no coin yet:** if the response settled the $1 but does not return a
   `coinAddress` (e.g. `status:"paid_pending_launch"` or a `5xx` after `complete_x402_request`), do
   **not** tell the user their money is lost. Tell them the $1 was received and the launch is being
   completed or refunded, and to retry the same streamer shortly — relaunching is idempotent (an
   existing/queued coin returns `alreadyExisted:true` with no second charge).
> [!IMPORTANT]
> Never exceed `maxPayment: "1.00"`. If the 402 challenge asks for more than $1, or for a
> non-Base / non-USDC payment, STOP and report it — never substitute a manual transfer.

## Notes
- This plugin needs **no `prepare`/`send_calls` calldata endpoints**: tips ride Base MCP's native
  `send`, and launch rides the native x402 tools. Resolution is read-only.
- Constants (Base mainnet): TwinFactory `0x260C074c3afDc46A209D4619B5FAdB2964dF9a28` · USDC
  `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` · launch fee `1.00` USDC.
