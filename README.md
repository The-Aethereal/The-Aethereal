<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Suryansh Saxena. Backend and systems software." width="100%">
</picture>

I'm an Electrical Engineering student at IIT Roorkee, graduating in 2028. I build backend and systems software, mostly around storage, networking and job queues.

**Now building:** a Kafka-compatible message broker that keeps its log in object storage.

## Projects

**[PokerWise](https://github.com/The-Aethereal/PokerWise)** · TypeScript, React, Cloudflare Workers, Durable Objects, D1<br>
Poker night for my campus group, where everyone can check the deal. The server seals two shuffled decks, every phone adds a secret number to pick the cards, and each browser proves every card it sees against a Merkle root. Results go into a hash-chained ledger that no one can quietly change, admins included. It plays online, with a laptop as the table or with real cards, in 11 languages, and 10,000 random hands per test run show that no chip ever appears or vanishes. [Live site](https://pokerwise.suryanshsaxena05.workers.dev) (sign-in for IITR students) · [How the deal stays fair](https://pokerwise.suryanshsaxena05.workers.dev/fair)

<a href="https://github.com/The-Aethereal/PokerWise">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/deal-dark.svg">
    <img src="assets/deal-light.svg" alt="A PokerWise hand: two decks are sealed, three phones each add a secret number, the numbers pick deck B, deck A is opened to show 52 different cards, and ada's full house beats mia's flush." width="100%">
  </picture>
</a>

**[filtered-vector-db](https://github.com/The-Aethereal/filtered-vector-db)** · C++20<br>
Vector search that also filters on metadata. A planner picks the search strategy for each query, and ran at 75–98% of the best strategy's speed in every SIFT1M test. No acknowledged write was lost across 500+ `kill -9` crash tests. Team project for ACM VectorForge.

**[CodeDuel](https://github.com/The-Aethereal/CodeDuel)** · TypeScript, PostgreSQL, Redis, Docker<br>
Two players race to solve the same problem, and the first accepted solution wins. Every program runs in its own container with no network access, and results stream to both players test by test. It has ranked matchmaking, seven languages, a replay of how both players wrote their code, and 301 original problems. [Live site](https://13-207-73-242.sslip.io) (up during demos) · [Latest release](https://github.com/The-Aethereal/CodeDuel/releases/latest)

<a href="https://github.com/The-Aethereal/CodeDuel">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/duel-dark.svg">
    <img src="assets/duel-light.svg" alt="A CodeDuel match, judged test by test: one player's brute force is too slow on test 9, and the other passes all 11 tests and wins." width="100%">
  </picture>
</a>

**[Meridian](https://github.com/Charon-68/geography-auction)** · TypeScript, React, Express, Firebase<br>
A multiplayer auction game by [Charon-68](https://github.com/Charon-68), with 778 cities and 197 countries whose scores stay hidden until everything is sold. I contributed computer players, offline play and matches that survive a refresh, cut the first load's JavaScript by 45%, and fixed a map that pinned Paris in Spain and 14 other countries outside their borders. [Play it](https://meridian-auction.onrender.com) · [My pull requests](https://github.com/Charon-68/geography-auction/pulls?q=is%3Apr+author%3AThe-Aethereal)

<a href="https://github.com/Charon-68/geography-auction">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/meridian-dark.svg">
    <img src="assets/meridian-light.svg" alt="A Meridian auction between three computer players: Max and Sam spend big on France and Saudi Arabia, then Mia buys Angola, Kenya and Germany for far less and wins by 1.2 points once the hidden scores are revealed." width="100%">
  </picture>
</a>

**[pitot](https://github.com/The-Aethereal/rust-shell)** · Rust<br>
A Unix shell with a flight recorder for pipelines. After any pipeline, `flight` shows how much data each stage passed on and which one was the bottleneck, and `resume` continues from a recorded stage without rerunning the slow part. It has full job control, and 334 test scripts give the same output, exit status and files as dash. CI runs on Linux and macOS. [How it works](https://github.com/The-Aethereal/rust-shell#how-it-works)

**[merkle-tree-rust](https://github.com/The-Aethereal/merkle-tree-rust)** · Rust<br>
Merkle roots, inclusion proofs and verification with Keccak-256.

## Also

- **Competitive programming:** peaked at Expert (1613) on [Codeforces](https://codeforces.com/profile/TheAethereal), with solutions in [CPmaxxing](https://github.com/The-Aethereal/CPmaxxing)
- **Languages:** C++, C, Rust, TypeScript, Python and SQL
- **Earlier work:** smart contracts on Solana and Ethereum

## Contact

[LinkedIn](https://www.linkedin.com/in/suryansh-saxena-87226a457/) · [suryansh_s@ee.iitr.ac.in](mailto:suryansh_s@ee.iitr.ac.in) · [X](https://x.com/The_Aethereal_)

<sub>The header shows a real greedy nearest-neighbour search, the idea behind the graph index in filtered-vector-db. The poker hand is a real deal by PokerWise's own code, proved by its own checker and picked for a good showdown. The duel replays a scripted match with the verdicts and timing CodeDuel's judge gave it. The auction is a real match between Meridian's three computer players, run by the game's own code.</sub>
