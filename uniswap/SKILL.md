---
name: uniswap
description: Swap tokens on Uniswap using the official web app via browser. Use when the user wants to swap on Uniswap.
type: tool
lifecycle: active
---

# Uniswap Skill

Prefer the official Uniswap web app via the browser tool for swaps.

## Primary Method: Browser

1. Open https://app.uniswap.org/swap
2. **Connect wallet (do not sign up):**
   - Look for the **"Connect"** or **"Connect Wallet"** button (usually top-right).
   - Never click "Sign up", "Create account", or any email/password registration.
   - User must approve the wallet connection in their browser wallet (MetaMask, etc.).
3. Select tokens and amount.
4. Review quote, slippage, and price impact.
5. Confirm with user, then click Swap and approve the transaction.

## Fallback: CLI (Foundry cast)
Only if the browser path is blocked or the user specifically asks for CLI.

## Rules
- Always show the quote and price impact to the user before confirming.
- Never store private keys.
- Prefer the web app for simplicity.
- On login requests: only use "Connect Wallet" / "Connect". Avoid any signup or account creation buttons.
