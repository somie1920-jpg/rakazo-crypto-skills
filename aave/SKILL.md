---
name: aave
description: Supply, borrow, and manage positions on Aave V3 using the official web app via browser. Use when the user wants to lend or borrow on Aave.
type: tool
lifecycle: active
---

# Aave V3 Skill

Prefer the official Aave web app via the browser tool. Follow the efficient-browser skill.

## Primary Method: Browser

1. Go directly to https://app.aave.com/
2. Snapshot. Handle modals.
3. **Connect wallet if needed:**
   - Look for “Connect” or “Connect Wallet”.
   - User says “login” → Connect Wallet. Signup only if required or requested.
4. Select the correct market/chain if prompted.
5. For Supply or Borrow: navigate to the asset, enter amount, review health factor.
6. Show health factor and details to the user and wait for confirmation.
7. Click Supply / Borrow and let the user approve.

## Rules
- Keep health factor > 1.2.
- Confirm every write action.
- Prefer the web app.
- Follow efficient-browser practices.
