# Error Codes Reference

## StellarSend Core

| Code | Name | Description |
|:-----|:-----|:------------|
| 1 | NotInitialized | Contract not initialized |
| 2 | AlreadyInitialized | Already initialized |
| 3 | Unauthorized | Caller lacks authorization |
| 4 | InvalidAmount | Zero or negative amount |
| 5 | InvalidFee | Fee bps out of range (0-9999) |
| 6 | InsufficientBalance | Balance too low |

## Escrow

| Code | Name | Description |
|:-----|:-----|:------------|
| 101 | EscrowNotFound | No escrow with given ID |
| 102 | UnlockTimeInPast | Past unlock time |
| 103 | GracePeriodActive | Cannot refund during grace |
| 104 | AlreadyReleased | Already released/refunded |

## Token Bridge

| Code | Name | Description |
|:-----|:-----|:------------|
| 201 | InsufficientWrapped | Not enough wrapped tokens |
| 202 | WrapFailed | Transfer failed during wrap |
