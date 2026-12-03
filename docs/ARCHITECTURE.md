# Contract Architecture

## Workspace Layout

```
contracts/
  stellar_send/   — Core payment, batch, subscription, payment request
  escrow/         — Time-locked escrow with arbiter release
  fee_collector/  — Protocol fee collection and distribution
  factory/        — Deploys and registers contract instances
  token_bridge/   — Wraps external tokens for StellarSend use
```

## Contract Interactions

```
User → StellarSend → FeeCollector (fee split)
                   → Token (SAC transfer)
User → Escrow → Token (lock/release)
Admin → Factory → deploys all contracts
```

## Design Principles

- Reentrancy guards on every token-moving entry point
- Atomic batch payments — all-or-nothing
- Fee logic isolated in FeeCollector
- All state changes emit Soroban events
