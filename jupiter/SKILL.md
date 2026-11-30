---
name: jupiter
description: Swap tokens on Solana using Jupiter. Get a quote and transaction, then sign and execute. Use for Solana token swaps.
type: tool
lifecycle: active
---

# Jupiter Swap Skill

Swap any token on Solana via Jupiter aggregator.

## Prerequisites
- `curl` and Solana CLI or Node.js with @solana/web3.js
- User wallet public key for quotes
- User must sign the transaction. Never store private keys.

## Workflow

### 1. Get Quote + Unsigned Transaction
```bash
curl -s "https://api.jup.ag/swap/v2/order?inputMint=So11111111111111111111111111111111111111112&outputMint=EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v&amount=100000000&taker=$WALLET" | jq
```

### 2. Sign and Execute
- Extract the `transaction` (base64) from the response.
- Deserialize, sign with the user's keypair.
- POST the signed transaction to `https://api.jup.ag/swap/v2/execute`.

## Common Mints
- SOL (wrapped): So11111111111111111111111111111111111111112
- USDC: EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v

## Rules
- Always show the quote (in/out amounts) to the user before signing.
- Use slippage. Prefer the managed `/order` + `/execute` path unless custom instructions are needed.
