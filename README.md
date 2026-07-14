# Capital Markets Atlas

**A visual encyclopedia of capital markets. Every concept — CCP, Clearing, Settlement, Swap, Repo, FIX, MT103 — explained in plain English with one unforgettable diagram.**

Live demo → https://bodhiprotocol.github.io/capital-markets-atlas/

---

## Why this exists

Someone joins a trading floor and on day one hears: *"the trade failed because the CCP rejected the novation after the FIX message."* They're lost. They open the Atlas, search one word, and understand it in under a minute.

Instead of a wall of Wikipedia text, every concept becomes a page with a **Plain English** definition, an **Imagine This** analogy, a **Trading Example**, and — the point — **one illustrated diagram** that makes it stick. Every concept links to its neighbours, so you're never learning ideas in isolation. You're building a knowledge graph.

## What's inside

- **16 fully-authored concepts** across Trading, Clearing, Settlement, Risk, Payments, and Messaging
- **Illustrated diagrams** for every concept — figure-based flows (Buyer ⇢ CCP ⇢ Seller) and exchange diagrams (Repo's Today/Tomorrow, Swap's fixed/floating)
- **Command-style search** — press `/`, type `CCP`, `Swap`, `MT103`…
- **Knowledge graph** — each page shows *Used In*, *Related Concepts*, and *Who Uses This?*
- **Learn section** — a numbered Learning Path, a Diagrams Library, and an A–Z Glossary
- **Bookmarks & History**, and a **light / dark** theme toggle

## Tech

One self-contained `index.html`. No frameworks, no build step, no API calls. All content lives in a single in-file JS object; diagrams are rendered from data, so every concept gets a consistent visual. Bookmarks, history, and theme persist in `localStorage`.

## Part of BodhiProtocol

Tools and games that make complex systems simple.
More at [github.com/BodhiProtocol](https://github.com/BodhiProtocol).

Sibling tool: [Capital Markets Blueprint Explorer](https://bodhiprotocol.github.io/capital-markets-blueprint-explorer/)
