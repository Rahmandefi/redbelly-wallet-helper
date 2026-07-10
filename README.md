# Redbelly Wallet Helper

A single-page tool for the Redbelly Network community that solves two recurring wallet problems:

1. **One-click network setup.** Adds Redbelly Mainnet or Testnet to the wallet with the canonical RPC endpoint, chain ID and explorer, via `wallet_addEthereumChain` (EIP-3085). No more copying settings field by field.
2. **Token logos.** Wallets show a placeholder icon for tokens they do not recognise, because logos come from each wallet's own registry rather than from the chain. This tool reads a token's symbol and decimals directly from the chain, then registers it in the wallet together with a logo image via `wallet_watchAsset` (EIP-747). Supported wallets (MetaMask, Rabby, OKX Wallet and others) display the logo immediately.

**Use it here:** https://rahmandefi.github.io/redbelly-wallet-helper/

## Why the per-wallet fix matters

Getting a token logo to appear everywhere by default requires entries in the public registries: explorer token information on Routescan, a CoinGecko or CoinMarketCap listing, and the individual wallet registries. Those submissions take time and are outside a developer's control. EIP-747 is the immediate, standards-based fix a project can offer its users today: a single "Add token" button on the project site that registers the token with its logo in one click.

This tool is the companion to the [Redbelly troubleshooting wiki](https://github.com/Rahmandefi/Redbelly-troubleshooting-wiki), which documents the full registry submission path and 22 other common Redbelly developer issues.

## Network parameters used

| | Mainnet | Testnet |
|---|---|---|
| Chain ID | `151` (hex `0x97`) | `153` (hex `0x99`) |
| RPC URL | `https://governors.mainnet.redbelly.network` | `https://governors.testnet.redbelly.network` |
| Explorer | https://redbelly.routescan.io | https://redbelly.testnet.routescan.io |
| Gas token | RBNT (native) | RBNT (native) |

Parameters verified against the live network in July 2026 and consistent with the [ethereum-lists/chains](https://github.com/ethereum-lists/chains) registry entries for chains 151 and 153.

## Running locally

It is a single static file with no dependencies or build step:

```bash
git clone https://github.com/Rahmandefi/redbelly-wallet-helper.git
cd redbelly-wallet-helper
# open index.html in a browser with a wallet extension installed
```

The token lookup calls the public Redbelly RPC directly; the page never asks for signatures and never handles keys. Both wallet interactions (`wallet_addEthereumChain`, `wallet_watchAsset`) are add-only requests the user approves in the wallet.

## Licence

MIT
