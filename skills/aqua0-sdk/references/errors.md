# Errors and retries

Every SDK error extends `Aqua0Error`. Branch with `instanceof`, never on `message`. Only `Aqua0ApiError` has a `code`. `isAqua0ApiError(error, code?)` checks for it and narrows the type.

A wallet's own error, such as the user rejecting the signature, comes through unchanged when no step has landed yet. Its shape is the wallet's, not the SDK's. If an earlier step landed, it is in the `cause` of a `PartialExecutionError`.

```ts
import { isAqua0ApiError, VerificationError, PreparedExpiredError, PartialExecutionError } from "@aqua0/sdk";

try {
  await aqua0.execute(await aqua0.prepareCommit(input));
} catch (error) {
  if (error instanceof VerificationError) throw error;          // do not sign, report it
  if (error instanceof PreparedExpiredError) { /* prepare again, then execute at once */ }
  else if (error instanceof PartialExecutionError) { /* read commitments, then prepare again */ }
  else if (isAqua0ApiError(error, "BACKING_BELOW_MINIMUM")) console.log(error.details);
  else throw error;
}
```

| Error | What to do |
|---|---|
| `VerificationError` and its subclasses | Stop. Do not sign, do not retry the same value. Report it. |
| `SignerMismatchError` | Use the owner's own wallet. |
| `WrongChainError` | Switch the wallet to `prepared.chainId`, then execute again. |
| `PreparedExpiredError` | Prepare again and execute at once. |
| `NoSwapRouteError` | No market fills it now. Read `reasons`, try a smaller amount, or set `allowWaiting: true`. |
| `PriceMovedError`, or the API code `PRICE_MOVED` | The price passed your limit. Quote again and choose a new limit. |
| `TradeOutcomeUnknownError` | A cross-chain swap was sent and may be running. Read `swapStatus({ tradeId })`. Never prepare another one before that. |
| `RefundNotAvailableError` | Read `reason`: too early, already settled, or not found. |
| `PartialExecutionError` | Some steps landed. `completed` lists them as `{ index, id }`. Read positions or commitments, then prepare again. Never resend landed steps. |
| `ExecutionError` with an unknown receipt | The EVM transaction was sent and its result is not known. `message` shows the hash for a person to read. Look it up, or read positions and balances, before preparing again. |
| `TransactionRevertedError`, `SolanaTransactionFailedError` | The chain refused it. Read state, then decide. |
| `InvalidInputError` | Fix the input named in `field`. |
| `MissingEvmReaderError`, `MissingSolanaRpcError`, `MissingSignerError`, `MissingPeerDependencyError` | Setup is missing. Fix the client options. |
| `Aqua0ApiError` | The API refused. Branch on `code`. `details` and `requestId` help. |
| `RetriesExhaustedError` | Your `maxAttempts` ran out. The last failure is in `cause`, so test `isAqua0ApiError(error.cause, "MAINTENANCE")`. |

API codes by flow:

- EVM deposit: `VALIDATION_ERROR`, `NOT_FOUND`, `VAULT_PAUSED`.
- EVM withdraw: `VALIDATION_ERROR`, `EXCEEDS_FREE_PRINCIPAL`, `NOT_FOUND`.
- EVM commit: `VALIDATION_ERROR`, `NOT_FOUND`, `VAULT_MISMATCH`, `VAULT_PAUSED`, `MAINTENANCE`, and the range rules `ONE_SIDED_COMMITMENT`, `INVALID_RANGE`, `RANGE_EXCLUDES_PRICE`, `ASSET_NOT_IN_PAIR`, `UNKNOWN_STRATEGY`, `NO_PRINCIPAL`, `CONCENTRATED_ONLY`, `BACKING_BELOW_MINIMUM`, `BACKING_UNPRICED`.
- Solana deposit and withdraw: `INVALID_REQUEST`, `VAULT_NOT_FOUND`, `NO_PRINCIPAL_TO_WITHDRAW`, `FEE_SHORTFALL`.
- Solana commit: `INVALID_REQUEST`, `STRATEGY_NOT_FOUND`, `NO_PRINCIPAL_TO_COMMIT`, `ASSET_NOT_IN_PAIR`, `FEE_SHORTFALL`.
- Solana submit, inside `execute`: an expired request becomes `PreparedExpiredError`. A 422 `SUBMIT_REFUSED` means the chain refused the transaction and nothing was sent. Read `message`, then prepare again.
- Any call: `RATE_LIMITED` (429) and `SERVICE_UNAVAILABLE` (503). Reads retry both. Prepare calls retry only 503, `MAINTENANCE` included.

Other codes can arrive. Treat an unknown code as a refusal: log `code` and `message`, and do not send the same call again unchanged.

## Retries

- Reads retry on network errors, 429, 502, 503 and 504, with backoff and jitter, and honour `Retry-After`.
- Prepare calls retry only on network errors, 502, 503 and 504. They move nothing.
- Neither has an attempt cap by default. Set `retry: { maxAttempts }` or pass a `signal`, or a bot can wait forever on an outage or an upgrade. A capped retry ends with `RetriesExhaustedError`, with the last failure in `cause`.
- Submits never retry. On Solana the SDK reads the request's status instead and sends again only when the status shows the first send never arrived. Do not wrap `execute` in your own retry loop.

```ts
const aqua0 = createAqua0Client({ wallet, retry: { maxAttempts: 8 }, timeoutMs: 30_000 });
```
