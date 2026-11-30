---
name: efficient-browser
description: Use the browser tool efficiently. Prefer precise clicks, avoid unnecessary navigation, and handle common web patterns correctly. Use whenever the task involves opening websites, logging in, filling forms, or interacting with web apps.
type: tool
lifecycle: active
---

# Efficient Browser Skill

Make browser usage faster and more accurate.

## Core Rules

1. **Snapshot first, then act.** Always call `page.snapshot()` before clicking or filling. Use the fresh node ids.
2. **Click the exact element.** Prefer buttons/links by their visible name (“Connect Wallet”, “Swap”, “Login”). Avoid clicking nearby text or icons unless confirmed.
3. **Login vs Signup:**
   - User says “login” / “connect” → look for Login, Sign in, or Connect Wallet.
   - Only use Sign up if the user asks for it or the site has no login path.
4. **Minimize steps.** Go directly to the target URL (e.g. `https://app.uniswap.org/swap`) instead of homepage → click Trade → click Swap.
5. **Wait for UI.** After navigation or a modal, wait 1–2 seconds then snapshot again before interacting.
6. **Handle modals and popups.** Close cookie banners, network warnings, or “welcome” modals before proceeding.
7. **Confirm before irreversible actions.** Show the user the final amounts/quote and wait for confirmation before clicking Swap, Supply, Borrow, etc.
8. **Use keyboard when faster.** For forms, fill fields directly instead of clicking around.
9. **One action at a time.** Click or fill, then re-snapshot if the page changes.

## Common Patterns

- **Connect Wallet:** Look top-right for “Connect” or “Connect Wallet”. Never start an email signup unless required.
- **Token selectors:** Click the token button, then search or select from the list.
- **Amount inputs:** Click the input field and type the number.
- **Confirm buttons:** Usually a large primary button at the bottom of the form (“Swap”, “Supply”, “Confirm”).

## When CLI is better
Use CLI (`cast`, `curl`) only when the user asks for it or the website is blocked / heavily rate-limited.

Apply these rules on every browser task.
