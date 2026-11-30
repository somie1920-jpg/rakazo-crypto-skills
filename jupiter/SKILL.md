---
name: jupiter
description: Swap tokens on Solana using Jupiter aggregator. Get quotes and execute swaps via the Jupiter Swap API. Use for best-price Solana token swaps.
type: tool
lifecycle: active
---

# Jupiter Swap Skill

Use Jupiter for aggregated swaps on Solana.

## Prerequisites
- Solana CLI or @solana/web3.js available.
- User wallet keypair for signing (never store it).

## Workflow

### 1. Get Quote + Transaction
```bash
curl "https://api.jup.ag/swap/v2/order?inputMint=So11111111111111111111111111111111111111112&outputMint=EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v&amount=100000000&taker=<WALLET_ADDRESS>"
```

### 2. Sign and Execute
- Deserialize the transaction.
- Sign with the user's keypair.
- POST to `/execute` with the signed transaction.

### 3. Alternative: /build path
Use `/build` if you need custom instructions or your own landing.

## Common Mints
- SOL: So11111111111111111111111111111111111111112
- USDC: EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v

## Notes
- Quotes work without API key (rate limited).
- For production use an API key from the Jupiter portal.
- Always set slippage.
