---
name: uniswap
description: Swap tokens on Uniswap using the official web app via browser. Use when the user wants to swap on Uniswap.
type: tool
lifecycle: active
---

# Uniswap Skill

Prefer the official Uniswap web app via the browser tool for swaps. Follow the efficient-browser skill.

## Primary Method: Browser

1. Go directly to https://app.uniswap.org/swap
2. Snapshot. Handle any modals.
3. **Connect wallet if needed:**
   - Look for “Connect” or “Connect Wallet” (usually top-right).
   - User says “login” → Connect Wallet. Do not start signup unless no other option.
4. Select tokens (click token buttons, search if needed) and enter amount.
5. Snapshot again to read the quote, price impact, and slippage.
6. Show the quote to the user and wait for confirmation.
7. Click the Swap button and let the user approve in their wallet.

## Rules
- Always show the quote before confirming.
- Never store private keys.
- Prefer the web app.
- Follow efficient-browser practices (snapshot first, precise clicks, minimize steps).
