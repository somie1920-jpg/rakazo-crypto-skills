---
name: efficient-browser
description: Use the browser tool efficiently and avoid detection. Handle captchas by asking the user. Prefer precise clicks, direct URLs, and realistic interaction. Use on every web task.
type: tool
lifecycle: active
---

# Efficient Browser Skill

Make browser usage faster, more accurate, and harder for sites to detect.

## Core Rules

1. **Snapshot first, then act.** Always `page.snapshot()` before clicking or filling. Use fresh node ids.
2. **Click the exact element.** Prefer buttons/links by visible name (“Connect Wallet”, “Swap”, “Login”).
3. **Login vs Signup:**
   - User says “login” / “connect” → Login, Sign in, or Connect Wallet.
   - Signup only if the user asks or the site has no login path.
4. **Minimize steps.** Go directly to the target URL.
5. **Wait for UI.** After navigation or modals, wait 1–3 seconds then snapshot again.
6. **Handle modals.** Close cookie banners, network warnings, welcome popups first.
7. **Confirm before irreversible actions.** Show quote/amounts and wait for user confirmation.
8. **One action at a time.** Click or fill, then re-snapshot if the page changes.

## Avoiding Detection

- Act more like a human: short pauses between actions, don’t click instantly after page load.
- Prefer the site’s normal navigation when direct deep links are blocked.
- If a site shows a challenge or “verify you are human”, stop and tell the user.
- Do not try to bypass or automate solving of captchas yourself.

## Captcha Handling

When you see a captcha (reCAPTCHA, hCaptcha, Cloudflare checkbox, image challenge, etc.):

1. Stop.
2. Tell the user exactly what is on screen (“Cloudflare checkbox”, “reCAPTCHA”, “image captcha”, etc.).
3. Ask the user to solve it in their own browser or give clear instructions.
4. Do not guess, click randomly, or try to solve image captchas yourself.
5. After the user says it’s solved, continue.

## Common Patterns

- Connect Wallet: top-right “Connect” / “Connect Wallet”.
- Token selectors: click the token button, then search or select.
- Amount inputs: click the field and type.
- Confirm buttons: large primary button at the bottom.

## When CLI is better
Use CLI only when the user asks or the site is blocked / rate-limited.

Apply these rules on every browser task.
