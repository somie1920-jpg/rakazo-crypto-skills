---
name: aave
description: Supply, borrow, and manage positions on Aave V3 using the official web app via browser. Use when the user wants to lend or borrow on Aave.
type: tool
lifecycle: active
---

# Aave V3 Skill

Prefer the official Aave web app via the browser tool.

## Primary Method: Browser

1. Open https://app.aave.com/
2. **Connect wallet (do not sign up):**
   - Look for the **"Connect"** or **"Connect Wallet"** button (usually top-right).
   - Never click "Sign up", "Create account", or any registration flow.
   - User must approve the wallet connection.
3. Select the correct market/chain.
4. For Supply: choose asset → enter amount → Supply.
5. For Borrow: ensure health factor stays safe → choose asset → Borrow.
6. Always review health factor and confirm with user before any transaction.

## Rules
- Keep health factor > 1.2.
- Confirm every write action with the user.
- Prefer the web app.
- On login requests: only use "Connect Wallet" / "Connect". Avoid any signup buttons.
