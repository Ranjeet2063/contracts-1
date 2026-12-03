# Gas Cost Estimates

Approximate resource costs per operation on Stellar testnet.

## StellarSend Core

| Operation | CPU Instructions | Read Bytes | Write Bytes |
|:----------|:-----------------|:-----------|:------------|
| initialize | ~50,000 | ~200 | ~400 |
| send_payment | ~120,000 | ~800 | ~600 |
| send_batch (5) | ~450,000 | ~3,000 | ~2,500 |
| create_subscription | ~90,000 | ~500 | ~700 |
| execute_subscription | ~150,000 | ~1,000 | ~800 |

## Escrow

| Operation | CPU Instructions | Read Bytes | Write Bytes |
|:----------|:-----------------|:-----------|:------------|
| create_escrow | ~100,000 | ~600 | ~800 |
| release_escrow | ~80,000 | ~700 | ~400 |

## Tips

- Batch payments are cheaper per-recipient than individual sends
- Keep memo fields short to reduce write bytes
