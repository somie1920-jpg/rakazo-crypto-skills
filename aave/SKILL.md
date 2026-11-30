---
name: aave
description: Interact with Aave V3 for supplying collateral, borrowing, repaying, and checking health factors on EVM chains. Use when the user wants to lend, borrow, or manage Aave positions.
type: tool
lifecycle: active
---

# Aave V3 Skill

Guide for Aave V3 lending and borrowing on Ethereum, Base, Arbitrum, and other supported chains.

## Prerequisites
- Foundry cast or a TypeScript client (viem/ethers).
- RPC URL.
- User wallet for transactions.

## Core Operations

### Supply Collateral
1. Approve the Aave Pool to spend the token.
2. Call `supply` on the Pool contract.

### Borrow
1. Ensure health factor remains > 1.2 (safe buffer).
2. Call `borrow` with interestRateMode 2 (variable).

### Check Position
Use the PoolDataProvider or UI data provider to get user account data, health factor, and available borrows.

Example (health factor via Pool):
```bash
cast call <POOL_ADDRESS> "getUserAccountData(address)(uint256,uint256,uint256,uint256,uint256,uint256)" <USER> --rpc-url $RPC
```

## Key Addresses (Ethereum)
- Pool: 0x87870Bca3F3fD6335C3F4ce8392d69350B4fA4E2
- PoolAddressesProvider: 0x2f39d218133AFaB8F2B819B1066c7E434Ad94E9e

See references/aave-addresses.md for more chains.

## Safety
- Never borrow near the liquidation threshold.
- Always check health factor before and after.
- Prefer variable rate unless fixed is specifically needed.
