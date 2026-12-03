# Upgrading StellarSend Contracts

## Soroban SDK Version Bumps

1. Update `soroban-sdk` version in each crate's `Cargo.toml`
2. Run `cargo update` to refresh lockfile
3. Run full test suite: `cargo test --workspace`
4. Check for deprecated API usage with `cargo clippy --workspace`

## Contract Redeployment

Soroban contracts are immutable once deployed. To upgrade:

1. Deploy the new WASM binary to a fresh contract ID
2. Migrate storage if the schema changed (factory handles this)
3. Update the factory registry to point to the new contract
4. Frontend and backend must update their contract address configs

## Breaking Changes Checklist

- [ ] Review `events.rs` for changed event signatures
- [ ] Check `error.rs` for new or renamed error codes
- [ ] Verify test snapshots are regenerated
- [ ] Update deploy scripts with new WASM hashes
