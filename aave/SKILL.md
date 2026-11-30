---
name: aave
description: Supply, borrow, and check positions on Aave V3. Use when the user wants to lend or borrow on Aave.
type: tool
lifecycle: active
---

# Aave V3 Skill

Interact with Aave V3 Pool using Foundry cast.

## Prerequisites
- `cast` installed
- RPC URL in $RPC
- User private key for writes. Never store it.

## Ethereum Mainnet Addresses
- Pool: 0x87870Bca3F3fD6335C3F4ce8392d69350B4fA4E2

## Core Commands

### Check User Account Data (health factor, etc.)
```bash
cast call 0x87870Bca3F3fD6335C3F4ce8392d69350B4fA4E2 \
  "getUserAccountData(address)(uint256,uint256,uint256,uint256,uint256,uint256)" \
  $USER \
  --rpc-url $RPC
```
Returns: totalCollateralBase, totalDebtBase, availableBorrowsBase, currentLiquidationThreshold, ltv, healthFactor

### Supply
1. Approve Pool
2. `cast send $POOL "supply(address,uint256,address,uint16)" $ASSET $AMOUNT $USER 0 --private-key $PK --rpc-url $RPC`

### Borrow
```bash
cast send 0x87870Bca3F3fD6335C3F4ce8392d69350B4fA4E2 \
  "borrow(address,uint256,uint256,uint16,address)" \
  $ASSET $AMOUNT 2 0 $USER \
  --private-key $PK --rpc-url $RPC
```
(interestRateMode 2 = variable)

## Rules
- Always check health factor before and after borrow.
- Keep health factor > 1.2.
- Confirm with user before any write transaction.
