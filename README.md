<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Suryansh Saxena. Backend and systems software." width="100%">
</picture>

I'm an Electrical Engineering student at IIT Roorkee, graduating in 2028. I build backend and systems software, mostly around storage, networking and job queues.

**Now building:** a Kafka-compatible message broker that keeps its log in object storage.

## Projects

**[filtered-vector-db](https://github.com/The-Aethereal/filtered-vector-db)** · C++20<br>
Vector search that also filters on metadata. A planner picks the search strategy for each query, and ran at 75–98% of the best strategy's speed in every SIFT1M test. No acknowledged write was lost across 500+ `kill -9` crash tests. Team project for ACM VectorForge.

**[CodeDuel](https://github.com/The-Aethereal/CodeDuel)** · TypeScript, PostgreSQL, Redis, Docker<br>
Two players race to solve the same problem. Submissions go through a queue to a worker that runs them in Docker containers with no network access, and results stream back test by test.

**[Low-latency audio over a lossy network](https://github.com/The-Aethereal/plivo-systems-24115151)** · C<br>
A UDP sender and receiver that rebuild lost packets instead of asking for them again. In testing, under 1% of frames missed their 50–100 ms deadline, for 1.55× the bandwidth.

**[rust-shell](https://github.com/The-Aethereal/rust-shell)** · Rust<br>
A Unix shell with pipelines built directly on `fork`, `exec`, `pipe` and `dup2`.

**[merkle-tree-rust](https://github.com/The-Aethereal/merkle-tree-rust)** · Rust<br>
Merkle roots, inclusion proofs and verification with Keccak-256.

## Also

- **Competitive programming:** peaked at Expert (1613) on [Codeforces](https://codeforces.com/profile/TheAethereal), with solutions in [CPmaxxing](https://github.com/The-Aethereal/CPmaxxing)
- **Languages:** C++, C, Rust, TypeScript, Python and SQL
- **Earlier work:** smart contracts on Solana and Ethereum

## Contact

[LinkedIn](https://www.linkedin.com/in/suryansh-saxena-87226a457/) · [suryansh_s@ee.iitr.ac.in](mailto:suryansh_s@ee.iitr.ac.in) · [X](https://x.com/The_Aethereal_)

<sub>The header shows a real greedy nearest-neighbour search, the idea behind the graph index in filtered-vector-db.</sub>
