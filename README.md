# Arbitrum Bridge redesign prototype

A clickable **design prototype** of a unified token and network selector for the Arbitrum Bridge.
It is **not the live bridge**: wallets, balances, quotes and transactions are simulated, and nothing connects to a real wallet or sends anything on-chain.

- Prototype: https://milobooke.github.io/arbitrum-bridge-prototype/
- Live bridge: https://portal.arbitrum.io/bridge

Prototype last updated 7 December 2026.

## What the prototype shows

### Picker

- One token-and-network picker per side replaces the four network and token dropdowns.
- From / To tabs in the picker header switch sides without closing it.
- Network list: "All networks" plus every bridge chain and Solana, grouped and searchable, with wallet value per network. On mobile it is a chip strip.
- Token order: gas token, then wallet tokens by value, then the top 1,000 by 24h volume from LiFi. No curated list.
- Token rows show symbol, verified tick and name, then network and short address, with wallet balance and dollar value. Copy and explorer links appear on hover.
- Search by name, symbol or contract address. A network word narrows results ("usdc base") or suggests that network as a filter.
- An unknown address offers an import with a warning. LiFi-flagged tokens are hidden.
- A "Recent" row of recently picked tokens.
- Arrow keys to move, Enter to select, Escape to close.

### Source and destination logic

- The destination defaults to the same asset as the source until the user picks one. The To side flashes "Matched to your source" when it follows.
- The destination list leads with the same token on other networks, then tokens the source can deliver. The rest sit under "Needs a different source".
- "Suggested" marks the default where a network has more than one version of a token, such as USDC and USDC.e.
- Picking a destination the source can't reach changes the source, with a notice. If no source can reach it, nothing changes.
- Picking the token already on the other side swaps the two sides.

### Testnet mode

- A switch at the foot of the network list and in settings swaps every list to testnets.
- The card is marked "Testnet", dollar values are hidden, and routes use only the Arbitrum Bridge or Circle CCTP.

### Card and routes

- Routes sit beside the card, tagged Best return, Fastest or Arbitrum native, with amount received, network cost and time.
- Slow routes show an arrival date and the claim step, with a one-tap switch to the fastest route.
- A receiving-wallet row appears when the two sides use different wallet types (EVM and Solana), with a custom address option.

## Not final

- Route rules are more generous than the live bridge will be. The prototype allows swaps on one network and some routes with no Arbitrum chain on either side.
- Testnet logos are borrowed from each network's mainnet counterpart, and testnet balances are demo values.

## Data

Token lists, prices, 24h volume and logos are a LiFi snapshot from 18 November 2026.
Network names, chain IDs and testnet token addresses come from the Arbitrum Portal repository.

## Files

This repository holds the built site only: `index.html`, `app.js`, `styles.css`, `tokens.json` and image assets.
