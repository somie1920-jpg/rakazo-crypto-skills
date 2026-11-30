---
name: defillama
description: Query DeFi analytics from DefiLlama: TVL, yields, stablecoins, protocol data, and prices. Use for research on DeFi protocols, yields, and market metrics.
type: tool
lifecycle: active
---

# DefiLlama Analytics Skill

Free public API for DeFi data. No key required for basic endpoints.

## Base URLs
- TVL: https://api.llama.fi
- Yields: https://yields.llama.fi
- Stablecoins: https://stablecoins.llama.fi
- Prices: https://coins.llama.fi

## Common Queries

### All Protocols TVL
```bash
curl -s "https://api.llama.fi/protocols" | jq '.[0:5]'
```

### Specific Protocol
```bash
curl -s "https://api.llama.fi/protocol/aave" | jq '.tvl'
```

### Yield Pools
```bash
curl -s "https://yields.llama.fi/pools" | jq '.data[:5]'
```

### Chain TVL
```bash
curl -s "https://api.llama.fi/v2/chains" | jq '.[0:10]'
```

## Tips
- Filter large responses with jq.
- For yields, look at apy, apyBase, tvlUsd, chain, project.
- Cite DefiLlama as the source.
