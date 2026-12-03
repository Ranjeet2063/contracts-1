# Testing Guide

## Running Tests

```bash
cargo test --workspace
```

## Test Snapshots

Each contract uses `test_snapshots/` to capture expected ledger state. Regenerate after logic changes:

```bash
UPDATE_EXPECT=1 cargo test --workspace
```

## Writing New Tests

1. Create test functions in the contract's `test.rs`
2. Use `soroban_sdk::testutils` for mock environments
3. Test both happy paths and expected error cases
4. Each test should be independent

## Coverage

```bash
cargo install cargo-tarpaulin
cargo tarpaulin --workspace --out html
```
