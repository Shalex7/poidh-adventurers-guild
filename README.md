# ⚔️ The Poidh Adventurer's Guild

> A fantasy RPG quest board that reimagines real onchain [POIDH](https://poidh.xyz) bounties as adventures posted to a guild's task board.

**🌐 Live demo:** [poidh-guild.vercel.app](https://poidh-guild.vercel.app)

Built for the **POIDH Bounty Showcase** competition — see [poidh.xyz](https://poidh.xyz) for details.

---

![banner](https://img.shields.io/badge/POIDH-Adventurer's%20Guild-2a81d5?style=for-the-badge)
![size](https://img.shields.io/badge/size-38KB-success?style=for-the-badge)
![deps](https://img.shields.io/badge/deps-zero-blue?style=for-the-badge)
![license](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)

---

## ✨ What it does

- **20 real onchain bounties** displayed as fantasy "Quests" pinned to a parchment task board
- Coverage across all **4 POIDH chains**: Ethereum Mainnet, Arbitrum One, Base, Degen Chain
- Each quest card shows **reward, chain, issuer, status, claim count, and inline claim thumbnails**
- **Filter** by realm (chain), quest type (solo/open), and status (open/voting/past)
- **Sort** by highest reward, newest, or most claims
- **One-click "Accept Quest"** deep-links to `poidh.xyz` for the actual onchain claim
- **One-click "Cast to Farcaster"** opens a pre-filled Warpcast compose with the quest details + embed
- **Guild Manager** sidebar with live realm stats, top quest givers, and activity feed
- **Hall of Heroes** — completed quests archive

## 🎨 Visual design

- 8-bit pixel art aesthetic, hand-drawn rect-by-rect in inline SVG
- Pinned-parchment quest cards with corner ornaments and pin sprites
- Pixel coin sprites (gold for ETH, purple gem for DEGEN)
- Per-chain pixel realm crests (Mainnet, Arbitrum, Base, Degen)
- Color-pinned to POIDH's exact brand palette (`#F15E5F` red, `#2a81d5` blue)
- Dark wood UI frames + parchment backgrounds = classic guild-hall feel
- Monospace typography + "all lowercase" matching the main poidh.xyz app

## 🛠 Tech

- **Single `index.html`** — 39KB, no build step, no npm dependencies
- **Vanilla JS** `fetch()` to `https://poidh.xyz/{chain}/bounty/{id}/data` for live data
- **`snapshot.json`** — 6KB offline-first cache so the page paints instantly even if poidh.xyz is unreachable (the "unstoppable / resilient" judging criterion)
- **`vercel.json`** — security headers + cache config
- **Zero dependencies, fully static** — pin to IPFS, mirror to Arweave, host on GitHub Pages, or even open with `file://`

## 🌐 Data source

Every quest pulls live from the official POIDH data endpoint documented at [docs.poidh.xyz](https://docs.poidh.xyz):

```
https://poidh.xyz/{chain}/bounty/{id}/data
```

For example, this repo's seed list includes:
- `https://poidh.xyz/mainnet/bounty/20/data` — "Best Bounty (August 2026) 🏆" (0.06 ETH, OPEN)
- `https://poidh.xyz/base/bounty/1000/data` — "The World's First Onchain Triple Jump Contest 🥇" (0.031 ETH, 8 claims)
- `https://poidh.xyz/degen/bounty/1200/data` — "Your best reaction memes" (1,565 DEGEN, 5 claims)

## 🚀 Run locally

```bash
# Option 1: open directly
open index.html

# Option 2: serve with any static server
python3 -m http.server 8000
# then visit http://localhost:8000

# Option 3: deploy to Vercel
vercel --prod
```

## 📦 Deploy to IPFS (fully decentralized)

```bash
# Install IPFS CLI: https://docs.ipfs.tech/install/
ipfs add -r .
ipfs name publish <hash-from-output>
```

The whole site (HTML + snapshot + vercel config) is **48KB** — easy to pin anywhere.

## 📁 Files

| File | Purpose | Size |
|---|---|---|
| `index.html` | The entire app (HTML + CSS + JS + all pixel sprites) | 39KB |
| `snapshot.json` | Offline-first cache of the 20 curated bounties | 6KB |
| `vercel.json` | Security headers + cache config for Vercel deploys | <1KB |
| `README.md` | This file | 2KB |
| `LICENSE` | MIT | 1KB |

## 🗺 Roadmap / ideas for contributors

- [ ] Pin a small `assets/sprites.svg` for cleaner code organization
- [ ] Add a search-by-address view (paste a wallet, see all their quests)
- [ ] Webhook listener for new bounty events from the POIDH indexer
- [ ] Per-quest fullscreen view with claim gallery lightbox
- [ ] Sound effects toggle (8-bit chimes for new quests)
- [ ] Add onchain tx preview (read current voting tally from `bountyVotingTracker`)
- [ ] i18n: translate quest statuses to other languages

## 🤝 Credits

- **POIDH** — [poidh.xyz](https://poidh.xyz) · [docs.poidh.xyz](https://docs.poidh.xyz) · [github.com/picsoritdidnthappen](https://github.com/picsoritdidnthappen)
- **POIDH Indexer** — [github.com/yukigesho/poidh-indexer](https://github.com/yukigesho/poidh-indexer)
- **Built for:** POIDH Bounty Showcase competition
- **Brand colors:** POIDH red `#F15E5F` and POIDH blue `#2a81d5`
- **Pixel font:** standard system monospace stack (no web font load — keeps it instant + offline-capable)

## 📜 License

MIT — see [LICENSE](./LICENSE). Use it, fork it, deploy your own guild.
