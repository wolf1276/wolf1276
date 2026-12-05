# Ahir Sarkar

**Backend & systems development · Rust + TypeScript**

I'm a third-year engineering student at IEM Kolkata. I build backend services and blockchain prototypes, with a focus on how they behave when requests retry, state changes fail, or work runs out of order. I'm currently reading Ethereum and Solana client code to get better at execution, storage, and concurrency.

## Selected projects

| Project | What to look at |
| --- | --- |
| [Aftertrace](https://github.com/wolf1276/aftertrace) | Data incident investigation prototype in Python. It connects a HydraDB catalog to a synthetic DuckDB warehouse and checks reproducible data invariants. |
| [Avensdex](https://github.com/wolf1276/avensdex) | Avalanche Fuji exchange prototype. The interesting parts are the deterministic order matcher, signed settlement, and collateral accounting. |
| [PayGig](https://github.com/wolf1276/doodle-hexafalls) | Solana milestone escrow prototype. The Rust/Anchor programs model gigs, escrow, and on-chain reputation. |
| [ShadowCompute](https://github.com/wolf1276/shadowcompute) | Prepaid AI credits prototype. The local demo ties together a treasury, a proof service, and a receipt-checked inference gateway. |
| [ZK Competitor Benchmarking](https://github.com/wolf1276/ZK-Competitor-Benchmarking) | Midnight proof-of-concept for verifying a KPI percentile threshold without exposing the raw metric. |
| [SignBridge](https://github.com/wolf1276/signbridge) | Local PyTorch prototype for recognizing static ASL letters, with reproducible training, evaluation, and an HTTP demo. |

## Open source

I wrote a regression test and a Rust fix for a [Monad REVM staking behavior mismatch](https://github.com/category-labs/monad-revm/issues/57): a zero-value delegation to an unknown validator should succeed without changing state. My current focus is tracing transaction execution in [Reth](https://github.com/paradigmxyz/reth) and [Agave](https://github.com/anza-xyz/agave).

[LinkedIn](https://www.linkedin.com/in/ahir-sarkar-290b17345) · [X](https://x.com/d2ahir)
