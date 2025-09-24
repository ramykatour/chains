## 📁 Project Structure

```
├── chains/                    # Chain JSON files
│   ├── eip155-1.json         # Ethereum
│   ├── eip155-56.json        # BSC
│   ├── eip155-137.json       # Polygon
│   └── eip155-265.json       # QNMAX
├── icons/                    # Icon JSON files
│   ├── ethIcon.json
│   ├── bscIcon.json
│   ├── polygonIcon.json
│   └── qnmaxIcon.json
```

## 📋 Chain JSON Format

Each chain must follow this JSON structure:

```json
{
  "name": "Network Name",
  "chain": "CHAIN",
  "icon": "iconName",
  "rpc": ["https://rpc-url.com"],
  "faucets": [],
  "nativeCurrency": {
    "name": "Currency Name",
    "symbol": "SYM",
    "decimals": 18
  },
  "infoURL": "https://network-website.com",
  "shortName": "SYM",
  "chainId": 1,
  "networkId": 1,
  "status": "active",
  "explorers": [
    {
      "name": "Explorer Name",
      "url": "https://explorer.com",
      "standard": "EIP3091"
    }
  ]
}
```

## 🖼️ Icon JSON Format

Each icon must follow this JSON structure:

```json
[
  {
    "url": "ipfs://...",
    "width": 512,
    "height": 512,
    "format": "png"
  }
]
```

