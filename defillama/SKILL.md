---
name: defillama
description: Get DeFi TVL, yields, and protocol data from DefiLlama API. Use for research on protocols, chains, and yield opportunities.
type: tool
lifecycle: active
---

# DefiLlama Skill

Query free public DefiLlama APIs. No key required.

## Base URLs
- TVL: https://api.llama.fi
- Yields: https://yields.llama.fi

## Useful Commands

### Top Protocols by TVL
```bash
curl -s "https://api.llama.fi/protocols" | jq 'sort_by(-.tvl) | .[0:10] | .[] | {name, tvl, chain: .chains[0]}'
```

### Specific Protocol
```bash
curl -s "https://api.llama.fi/protocol/aave" | jq '{name, tvl, chains: .chains}'
```

### Chain TVLs
```bash
curl -s "https://api.llama.fi/v2/chains" | jq 'sort_by(-.tvl) | .[0:10] | .[] | {name, tvl}'
```

### Yield Pools (filter example)
```bash
curl -s "https://yields.llama.fi/pools" | jq '.data | map(select(.chain == "Ethereum" and .tvlUsd > 1000000)) | sort_by(-.apy) | .[0:5] | .[] | {project, symbol, apy, tvlUsd}'
```

## Rules
- Always cite DefiLlama as the source.
- Filter large responses with jq before showing to the user.
