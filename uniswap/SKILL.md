---
name: uniswap
description: Swap tokens on Uniswap V2/V3. Get quotes with QuoterV2 and execute swaps with cast or scripts. Use when the user wants to swap tokens on Uniswap.
type: tool
lifecycle: active
---

# Uniswap Skill

Execute Uniswap swaps on EVM chains using Foundry cast.

## Prerequisites
- `cast` installed (Foundry)
- RPC URL in $RPC
- User must provide private key or sign. Never store keys.

## Quick Swap Workflow (V3)

### 1. Get Quote (example: 1 WETH → USDC on Ethereum)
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

### 2. Approve (if needed)
```bash
cast send 0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2 \
  "approve(address,uint256)" \
  0x68b3465833fb72A70ecDF485E0e4C7bD8665Fc45 \
  1000000000000000000 \
  --private-key $PK --rpc-url $RPC
```

### 3. Swap
Use SwapRouter02 `exactInputSingle`. Always set amountOutMinimum (e.g. quote * 0.995 for 0.5% slippage) and deadline.

See references/uniswap-addresses.md for router and quoter addresses per chain.

## Rules
- Always simulate with `cast call` first.
- Confirm amounts and slippage with the user before sending.
- Prefer official routers.
