> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# InterChangableTrade-Protocol

> Soroban smart contracts that power decentralized trading on Stellar.

## Overview

InterChangableTrade-Protocol contains the on-chain logic for the InterChangableTrade ecosystem. It implements the core business rules that enable secure, transparent, and decentralized trading of tokenized assets using Soroban smart contracts.

## Contracts

The workspace contains **16** standalone contracts, with one crate per contract under
`contracts/`. See [docs/architecture.md](docs/architecture.md) for how they fit
together and for the known integration gaps.

| Contract | Responsibility |
| --- | --- |
| `access-control` | Role-based access control with ADMIN, OPERATOR, PAUSER, and GOVERNOR roles. |
| `asset-registry` | An admin-curated list of tokenized assets that are eligible to trade. |
| `marketplace` | Fixed-price listings: sellers offer assets, buyers fill them, and sellers can cancel. |
| `escrow` | Holds a buyer's deposit per trade; releases it to the seller or refunds it to the buyer. |
| `trade-settlement` | Atomic bilateral settlement with retry, batching, and netting. |
| `fee-commission` | Calculates, collects, and distributes protocol fees and maker/taker fees. |
| `liquidity-incentives` | LP rewards via a reward-per-liquidity accumulator. |
| `orderbook` | Minimal flat order list (legacy scaffold; see the architecture doc). |
| `matching-engine` | Price-time priority order book with partial fills and match simulation. |
| `price-oracle` | Price feeds with deviation/freshness checks and a fallback source. |
| `margining-liquidation` | Margin accounts, collateral, and liquidation of leveraged positions. |
| `risk-management` | Market pause switch and order-size limits. |
| `governance` | Proposals, voting, timelock, and execution into a parameter store. |
| `cross-chain-bridge` | Asset locking, validator attestations, and emergency withdrawals for cross-chain transfers. |
| `notification` | Per-user on-chain notifications with read/unread state and email preferences. |
| `trade-matching` | Matches listings by category, tags, and price range; ranked trade suggestions. |

## Technology Stack

- Rust
- Soroban SDK
- Stellar CLI

## Project Structure

```
contracts/   one crate per contract (see docs/architecture.md)
docs/        architecture and per-module documentation
scripts/     build / test / deploy helpers
```

## Getting Started

```bash
git clone https://github.com/Chulilee/InterChangableTrade-Protocol.git

cd InterChangableTrade-Protocol

cargo build

cargo test --workspace
```

To deploy to Stellar testnet or mainnet, see
[docs/deployment.md](docs/deployment.md) for network configuration, build order,
initialization arguments, and verification.

For a status snapshot covering what is ready, what is not, and what to do before a
contributor sprint, see [docs/DRIPS_WAVE_READINESS.md](docs/DRIPS_WAVE_READINESS.md).
For onboarding contributors and the initial Wave shortlist, see
[docs/DRIPS_WAVE.md](docs/DRIPS_WAVE.md).

## Related Repositories

- **[InterChangabletrade-fricks](https://github.com/Chulilee/InterChangabletrade-fricks)** —
  Next.js frontend for trading tokenized assets on Stellar.
- **[InterChangableTrade-Core](https://github.com/Chulilee/InterChangableTrade-Core)** —
  application services, APIs, and blockchain indexer.

## Contributing

Contributions, security reviews, and audits are highly encouraged. See
[docs/CONTRIBUTING.md](docs/CONTRIBUTING.md).

## License

Apache-2.0
<!-- Updated documentation references -->

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
