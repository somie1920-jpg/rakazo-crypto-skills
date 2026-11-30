---
name: jupiter
description: Swap tokens on Solana using the Jupiter web app via browser. Use for Solana token swaps.
type: tool
lifecycle: active
---

# Jupiter Swap Skill

Prefer the official Jupiter web app via the browser tool.

## Primary Method: Browser

1. Open https://jup.ag/
2. **Connect wallet (do not sign up):**
   - Look for the **"Connect"** or **"Connect Wallet"** button.
   - Never click "Sign up", "Create account", or any email/password registration.
   - User must approve the Solana wallet connection (Phantom, etc.).
3. Select input/output tokens and amount.
4. Review quote, route, and slippage.
5. Confirm with user, then click Swap and approve the transaction.

## Rules
- Always show the quote to the user before confirming.
- Never store private keys.
- Prefer the web app.
- On login requests: only use "Connect Wallet" / "Connect". Avoid any signup or account creation buttons.
