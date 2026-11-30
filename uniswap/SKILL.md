---
name: uniswap
description: Perform Uniswap V2/V3/V4 swaps, check quotes, manage liquidity, and interact with Uniswap pools on EVM chains. Use when the user wants to swap tokens, get quotes, or work with Uniswap liquidity.
type: tool
lifecycle: active
---

# Uniswap Skill

Use this for token swaps and liquidity operations on Uniswap across EVM chains (Ethereum, Base, Arbitrum, etc.).

## Prerequisites
- Foundry (`cast`) installed, or Node.js with viem/ethers.
- RPC URL for the target chain.
- For writes: user provides private key or signs via wallet. Never store private keys.

## Core Workflows

### 1. Get a Quote
Use Uniswap's Quoter or the trade API. Prefer the public API when available.

For V3 QuoterV2 (example on Ethereum):
```bash
cast call 0x61fFE014bA17989E743c5F6cB21bF9697530B21e \
  "quoteExactInputSingle((address,address,uint256,uint24,uint160))(uint256,uint160,uint32,uint256)" \
  0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2 \
  0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48 \
  1000000000000000000 \
  500 \
  0 \
  --rpc-url $RPC
```

### 2. Execute a Swap (via cast or script)
1. Approve token if needed (`cast send` approve).
2. Call the SwapRouter exactInputSingle or exactInput.
3. Always set amountOutMinimum with slippage tolerance.

See references/uniswap-addresses.md for common router and quoter addresses.

### 3. Liquidity
- Use NonfungiblePositionManager for V3 positions.
- Query positions via the position NFT.

## Safety
- Always simulate with `cast call` or eth_call first.
- Confirm slippage and deadline.
- Prefer official routers.

See references/ for addresses and examples.
