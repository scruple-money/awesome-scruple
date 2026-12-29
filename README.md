# Awesome Scruple

A curated list of community projects, tools, and resources for the **Scruple (`XSL` / `℈`)** ecosystem.

## Contents

- [Wallets](#wallets)
- [Exchanges](#exchanges)
- [Pooling Coordinators](#pooling-coordinators)
- [Mining Pools](#mining-pools)
- [Block Explorers](#block-explorers)
- [Dashboards](#dashboards)
- [Faucets](#faucets)
- [Payment Gateways](#payment-gateways)
- [Gaming](#gaming)
- [Nostr Clients](#nostr-clients)
- [Servers and Libraries](#servers-and-libraries)
- [Hardware](#hardware)
- [Self-Hosted Packages](#self-hosted-packages)
- [Official Links](#official-links)
- [Contributing](#contributing)

## Wallets

- [Garner Wallet](https://github.com/Letdown2491/garner-wallet) - Community Android wallet for Scruple (`XSL`) that works without running a full node. Your phone works out which payments are yours, so servers aren't told your addresses. Built on [Electuary](https://electuary.xyz). Early release, unaudited ([APK](https://github.com/Letdown2491/garner-wallet/releases/latest)).
- [Garner Wallet for browsers](https://github.com/Letdown2491/garner-extension) - Community browser extension wallet for Scruple (`XSL`), for Chrome and Firefox. Garner Wallet's sibling, with the same privacy: servers aren't told your addresses. Built on [Electuary](https://electuary.xyz). Early release, unaudited ([download](https://github.com/Letdown2491/garner-extension/releases/latest)).
- [Scruple Android](https://github.com/scruple-money/scruple-android) - Official non-custodial Android HD wallet, RandomX mobile miner, and JSON-RPC node manager.
- [Scruple Core GUI & CLI](https://github.com/scruple-money/scruple) - Official desktop GUI and CLI wallet bundled with the full node.
- [Scrumple](https://git.vanderwarker.family/stephen/scrumple) - Browser extension wallet (`window.scruple` provider) for Scruple (`XSL` / `℈`) with SQIsign Round-3 WASM signing, v2 M-of-N multisig, and SIP-0002 federated eCash.

## Exchanges

- [Scruple Talk P2P Trading Post](https://talk.scruple.money/c/p2p-trading) - Peer-to-peer Scruple (`XSL`) for Bitcoin trading post with an on-site orderbook and settlement coordination.

## Pooling Coordinators

- [Scruple-pool](https://github.com/TekkadanPlays/scruple-pool) - Standalone headless pure-Rust PPLNS mining pool coordinator; zero web-framework lock-in.

## Mining Pools

- [Argonpool](https://argonpool.com/xsl/) - Scruple (`XSL` / `℈`) PPLNS mining pool with 1% fee and hourly payouts.
- [Mycelium.social Pool](https://pool.mycelium.social/) - Scruple (`XSL` / `℈`) PPLNS mining pool.
- [Shaving Kiwi Pool](https://pool.shaving.kiwi/) - Scruple (`XSL`) mining pool.
- [Scruple.eu](https://scruple.eu/) - Scruple (`XSL`) mining pool.
- [GrainsReaper](https://pool.grainsreaper.com) - Scruple (`XSL` / `℈`) PPLNS mining pool with .9% fee. 0.001 XSL payouts.
- [spool.99kb.zip](https://spool.99kb.zip/) - Whoever's Scruple (`XSL`) Pool.
- [Nostr Scruple Pool](https://xsl.nostrwat.ch) - Scruple (`XSL` / `℈`) PPLNS mining pool (`wss://xsl.nostrwat.ch/ws`) with 1% fee.
- [Scruple Party](https://scruple.party) - Mario Party themed competitive mining pool (`wss://scruple.party/ws`).
- [fiatjaf's drivechain scruple pool](https://pool.fiatjaf.com/) - Scruple (`XSL` / `℈`) PPLNS mining pool (`wss://pool.fiatjaf.com/ws`) with 0.5% fee, 0.1 XSL minimum payout, and drivechain merge-mining.


## Block Explorers

- [Scruple Explorer](https://explorer.scruple.money) - Official mainnet (and `/testnet`) block explorer with live chain stats, mempool view, and address lookup ([GitHub](https://github.com/scruple-money/scruple-explorer)).

## Dashboards

- [Scruple Dashboard](https://scruple.hashboards.com/) - Live Scruple (`XSL`) network statistics including supply, blocks, mining, and mempool.

## Faucets
- [Graindrop](https://github.com/scuba323/graindrop) - Self-hosted Scruple (`XSL` / `℈`) faucet with Bech32m validation, PoW anti-spam, Nostr WoT gating, and nsite support.
- [Scruple PoW Faucet](https://faucet.xport.top) - Browser-based Scruple (`XSL` / `℈`) Proof-of-Work faucet powered by Rust + WebAssembly RandomX (`scruple-pool-v1`), paying out grains directly to `xsl1p...` Bech32m addresses with zero installation or accounts.

## Payment Gateways

- [ScruplePay](https://github.com/scruple-money/scruple-pay) - Official open-source, self-hosted payment processor and checkout server for Scruple (`XSL`).

## Gaming

- [Satoshi Stacks](https://satoshistacks.com) - Online no-limit Texas Hold'em poker site with Nostr sign-in.
- [Scruple Casino](https://casino.utxo.one) - Provably fair Scruple (`XSL`) eCash casino with Blackjack, Roulette, Baccarat, Craps, Keno, Plinko, Mines, and more.

## Nostr Clients

- [Satori](https://zapstore.dev/apps/io.github.letdown2491.satori.android) - Android Nostr client for posts, feeds, and private messages with on-device spam filtering, a built-in Scruple (`XSL`) eCash wallet, and Scruple eCash zaps and tipping (also supports Lightning via NWC). Open source, MIT.
- [Scroop](https://zapstore.dev/apps/com.scroop.app) - Minimal, performant Android Nostr client with a built-in post-quantum Scruple (`XSL`) eCash wallet and Scruple Tips (kind:9322), plus live streams, NIP-29 groups, hashtag feeds, NIP-50 search, and on-device spam detection. Open source, MIT.

## Servers and Libraries

- [Electuary](https://electuary.xyz) - Electrum-style server with Rust, Kotlin and JavaScript client libraries for building apps on Scruple (`XSL`) without running a full node. Unlike Electrum, the server isn't told which addresses you're interested in. Early release, unaudited ([GitHub](https://github.com/Letdown2491/electuary)).
- [Scruple PayJoin](https://github.com/jrsd86/scruple-payjoin) - Experimental Rust prototype for two-party payments without a third-party coordinator or consensus changes. Local devnet only, unaudited.

## Hardware

- [Scruple × TTGO T-Display](https://git.vanderwarker.family/has/) - ESP32 firmware sketches for the LILYGO TTGO T-Display (`XslChime` block clock, `XslWatch` node sentry, `XslMap` peer topology, `XslTill` ScruplePay QR display, and `XslGlyph` block art).

## Self-Hosted Packages

- [Scruple for StartOS](https://github.com/TurkeyNostr/scruple-startos) - Community-maintained [StartOS](https://start9.com) package: full node with a browser-streamed desktop wallet GUI (KasmVNC), one-click install and automatic backups on Start9 servers, optional LAN mining gateway.
- [Scruple for Umbrel](https://github.com/TurkeyNostr/scruple-umbrel) - The same node and wallet GUI as a Docker Compose app for umbrelOS (x86_64), with first-run web setup and optional LAN mining.

## Official Links

- [GitHub Organization](https://github.com/scruple-money) - All official Scruple repositories.
- [Scruple Core](https://github.com/scruple-money/scruple) - Reference post-quantum (SQIsign + RandomX) UTXO node, CLI, and desktop wallet.
- [Scruple Docs](https://docs.scruple.money) - Official documentation for nodes, mining, wallets, and RPC ([GitHub](https://github.com/scruple-money/scruple-docs)).
- [Scruple Improvement Proposals (SIPs)](https://github.com/scruple-money/sips) - Design documents for protocol features, upgrades, and standards.
- [Scruple Pools](https://pools.scruple.money) - Live mining pool aggregator and decentralization monitor with an interactive pool picker and public CORS JSON API ([GitHub](https://github.com/scruple-money/scruple-pools)).
- [Scruple Talk](https://talk.scruple.money) - Exclusive NIP-42/NIP-70 Nostr relay and web forum gated by 5,000 grains of Scruple ([GitHub](https://github.com/scruple-money/scruple-talk)).
- [Scruple Website](https://scruple.money) - Official site, [Whitepaper](https://scruple.money/whitepaper/), and [Protocol Spec](https://scruple.money/spec/) ([GitHub](https://github.com/scruple-money/scruple-web)).

## Contributing

Have a project or resource to share? Open a pull request adding your entry in the following format:

```markdown
- [Project Name](https://example.com) - Short description of what it does.
```

Please keep entries sorted alphabetically within each section and make sure links are active.

---

*Disclaimer: Projects listed here (outside of Official Links) are created and maintained by the community. Always do your own research before using third-party software or services.*
