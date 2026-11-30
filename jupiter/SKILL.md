---
name: jupiter
description: Swap tokens on Solana using the Jupiter web app via browser. Use for Solana token swaps.
type: tool
lifecycle: active
---

# Jupiter Swap Skill

Prefer the official Jupiter web app via the browser tool. Follow the efficient-browser skill.

## Primary Method: Browser

1. Go directly to https://jup.ag/
2. Snapshot. Handle modals.
3. **Connect wallet if needed:**
   - Look for “Connect” or “Connect Wallet”.
   - User says “login” → Connect Wallet. Signup only if required or requested.
4. Select tokens and amount.
5. Snapshot to read the quote and route.
6. Show the quote to the user and wait for confirmation.
7. Click Swap and let the user approve in their Solana wallet.

## Rules
- Always show the quote before confirming.
- Never store private keys.
- Prefer the web app.
- Follow efficient-browser practices.
