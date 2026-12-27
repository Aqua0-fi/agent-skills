---
name: aqua0-integration-review
description: Review finished Aqua0 SDK integration code before release and return a go or no-go verdict. Use when a user asks to review, audit or check code that uses @aqua0/sdk, or before shipping a bot, app or service that deposits, commits, withdraws, swaps, opens a market or creates a vault on Aqua0.
---

# Aqua0 integration review

Run this on finished code that uses `@aqua0/sdk`. Read the code, run every check below, then give one verdict. Do not fix code during the review. List the fixes instead.

## How to run

1. Find every file that imports `@aqua0/sdk`, `@aqua0/sdk/evm`, `@aqua0/sdk/solana` or `@aqua0/sdk/verify`.
2. Trace each write from input to `execute`: where amounts come from, which wallet is used, how errors are handled.
3. Run each check. Mark it PASS, FAIL or N/A, with the file and line as evidence.
4. Give the verdict.

## Blockers

Any FAIL here is a no-go.

| # | Check | Pass when |
|---|---|---|
| B1 | Verify is never bypassed | Every signed transaction comes from a `prepare*` function, then `execute`. No code sends `prepared.steps` to a wallet directly, calls the API's prepare endpoints with `fetch`, or edits a `Prepared` value. A separate signing system runs `verify` from `@aqua0/sdk/verify` before it signs. |
| B2 | Verification errors stop the flow | A `VerificationError` or any subclass is never caught and ignored, never retried with the same value, and never followed by signing. |
| B3 | The wallet is the owner | `owner` is left out, or is the address of the client's own wallet. No code signs for one address and prepares for another. |
| B4 | Amounts are exact | Amounts are `bigint` or decimal strings in the token's smallest unit. No `parseFloat`, `Number(...)`, `toFixed`, `Math.*` or float math on an amount. Decimal to unit conversion uses `parseUnits` or bigint math. |
| B5 | Errors are handled by `code` | API errors are matched with `isAqua0ApiError(error, "CODE")` or `error.code`, using the codes the SDK names, such as `SUBMIT_REFUSED`. No branch reads `error.message`. Unknown codes are not treated as success. |
| B6 | No retry on submit | `execute` and the submit methods under `advanced` are not wrapped in a retry loop. After `PartialExecutionError` or `ExecutionError`, the code reads state before it prepares again and never resends landed steps. After `TradeOutcomeUnknownError`, it reads `swapStatus({ tradeId })` before it prepares another swap. After `CommitOutcomeUnknownError`, it reads `multiChainCommitStatus(approvalId)`. After `MarketNotOpenedError`, it prepares again with `error.payments` and never pays twice. |
| B7 | Solana expiry is respected | A Solana `Prepared` value is executed right after it is prepared. It is not stored, queued or shown to a user for a slow confirm. `PreparedExpiredError` leads to a fresh prepare. |
| B8 | No hardcoded vault addresses | No asset vault address is in code or config. The client's `wallet` or `evmReader` uses your own RPC on every EVM chain it writes to. |
| B9 | Swap results are read | Code that swaps reads `result.status` after `execute`. `refunded`, `expired` and `started` are never shown or booked as a paid swap. |
| B10 | Swap limits are yours | `minAmountOut` or `maxAmountIn` is chosen by the code or its user from a price. It is never `0`, `1` or another value that accepts any price. |
| B11 | No key leaks | Private keys and Solana secret keys come from a secret store or env, never from source, logs, errors or analytics. |

## Warnings

A FAIL here allows a go with notes. Three or more warnings make it a no-go.

| # | Check | Pass when |
|---|---|---|
| W1 | Bounded retries | Long running bots set `retry.maxAttempts` or pass an `AbortSignal`. Reads and prepare calls have no attempt cap by default. With a cap, `RetriesExhaustedError` is handled and its `cause` is read for the API code. |
| W2 | Pair and tick order | `amounts` follow `pair` order. Ticks are in pool order, token0 first. A range is aligned to the pool's tick spacing. |
| W3 | A commitment is a total | Code passes the new total per strategy, not an increase. Clearing uses both amounts `0`. |
| W4 | Chain kind is checked | Results of `markets`, `tokens` and `feeYield` are narrowed on `kind` before `data` is read. Chain ids come from `chains()`, `EVM_CHAIN_IDS` or `SOLANA_CHAIN_ID`, and are compared as numbers. No code compares a chain id from an answer with a string such as `"8453"`. |
| W5 | Wallet on the right chain | Browser and Privy wallets are switched to the chain they pay on before `prepare*`. `WrongChainError` is handled. |
| W6 | Solana wallets do not change transactions | The app does not ask a wallet to add a priority fee or edit the transaction. `SolanaTransactionModifiedError` is shown as a refusal. |
| W7 | Solana RPC is set | The client gets `solanaRpc` when it writes on Solana. |
| W8 | One pass at a time | A bot never runs two write passes for the same LP at once. |
| W9 | Withdrawals stay open | Nothing in the app blocks or hides withdraw when a vault refuses deposits with `VAULT_PAUSED`. Withdrawals are never paused. |
| W10 | No unsupported flows | A Safe does not start a cross-chain or waiting swap. `allowWaiting: true` is set only where a held input is fine. |
| W11 | Opening a market is deliberate | The code looks for an open market first. The user agrees to `maxNetworkFee` or the Solana setup cost. A new Solana pool's `startSqrtPrice` is compared with the expected price before `execute`. |
| W12 | A commit on several chains is finished | `CommitIncompleteError` leads to `retryMultiChainCommit` for each `failed` chain. Every chain gets the same amounts, in that chain's own decimals. |
| W13 | Copy | User facing text says "deposit" and "commit" and does not promise returns. |

## Verdict

Reply in this shape:

```
Verdict: GO | GO WITH NOTES | NO-GO

Blockers: <n> failed
- B4 FAIL src/bot.ts:42 parseFloat on the deposit amount. Fix: parseUnits(value, decimals).

Warnings: <n> failed
- W1 FAIL src/bot.ts:10 no retry cap. Fix: retry: { maxAttempts: 8 }.

Passed: B1 B2 B3 B5 B6 B7 B8 B9 W2 W3 ...
N/A: W5 W6 (no browser wallet)
```

- GO: no blocker and no warning failed.
- GO WITH NOTES: no blocker failed, one or two warnings failed.
- NO-GO: any blocker failed, or three or more warnings failed.

When the code needs a flow the SDK lacks, point to the `aqua0-sdk` skill and the REST API at docs.aqua0.xyz.
