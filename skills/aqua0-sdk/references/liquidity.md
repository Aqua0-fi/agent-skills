# Deposit, commit, withdraw

## Deposit and withdraw

- `prepareDeposit({ chainId, asset, amount })`. On EVM it may add an approval of exactly the amount before the deposit.
- `prepareWithdraw({ chainId, asset, amount, receiver? })`. Withdraw takes free principal. On EVM `receiver` defaults to `owner`. On Solana a withdrawal pays the owner only.
- On Solana, `asset` is the token's mint address.
- `execute` returns `status: "completed"` for a deposit, a commit or a withdrawal. Any other outcome is an error.

## Commit

```ts
const prepared = await aqua0.prepareCommit({
  chainId: 8453,
  pair: [EURC, USDC],
  amounts: [50_000_000n, 50_000_000n],
  range: { tickLower: -6260, tickUpper: -5860 },
  strategies: [{ strategyId: "7851027818572978357995820302698177499932744383461863028783351837457544282432" }],
});
```

- `amounts` are the new totals for each strategy and position, not an increase. Both `0` clears it. One `0` and one above `0` is refused.
- `amounts` follow your `pair` order. Ticks are always in pool order, token0 first. On EVM token0 is the lower address. On Solana it is the mint whose 32 key bytes sort first.
- A `null` range is (0, 0), for 1inch Aqua strategies on EVM. A Solana backing always needs a range.
- `strategyId` is a decimal uint256 on EVM and the strategy's base58 address on Solana. `position` defaults to 0.
- Each strategy may carry its own `amounts` and `range`.
- On EVM each token of the pair is a separate transaction. If the second fails, the first stays. See `PartialExecutionError` in [errors.md](errors.md).

## Commit on several chains

```ts
const prepared = await aqua0.prepareCommit({
  solanaOwner, // only to count a linked Solana wallet's deposits, and required to commit on Solana
  commitments: [
    { chainId: 8453, pair, amounts, range, strategies: [{ strategyId }] },
    { chainId: 42161, pair: pairArbitrum, amounts, range: rangeArbitrum, strategies: [{ strategyId: strategyIdArbitrum }] },
  ],
});
const { commit } = await aqua0.execute(prepared); // commit.chains: one { chainId, state, transaction } per chain
```

- Use it when liquidity should also fill swaps that pay out on another chain. For one chain, call `prepareCommit` without `commitments`: the wallet sends it, pays the fee, and it fills on that chain only. Never pass `chainId`, `pair`, `amounts`, `range` or `strategies` next to `commitments`.
- The wallet signs typed data once, sends nothing and pays no network fee.
- It is one balance on every chain, so give each chain the same amounts, in that chain's own decimals.
- It needs $10 of each token across the chains named. Chains count together only for the same pair and fee, so pick the same fee on each.
- At most 8 Solana positions in one commit.
- `CommitIncompleteError`: the other chains keep the commit. Call `retryCommit(approvalId, chainId)` for each chain that is `failed`, until `expiresAt`. It throws `CommitIncompleteError` when that chain fails again, so catch it per chain.
- `CommitOutcomeUnknownError`: read `commitStatus(approvalId)` before preparing another.
- A Safe cannot sign it. Use `prepareCommit` on each chain, with `solanaOwner` when it linked a Solana wallet.

Link a Solana wallet once, before the first commit that names it. The Solana wallet signs and pays:

```ts
const link = await aqua0.prepareLinkSolana(); // evmOwner: null removes it, safeChainId is for a Safe
await aqua0.execute(link);
```

A linked EVM wallet can commit the Solana wallet's deposits. It can never withdraw them. Ask the user before linking.

## Withdrawals are never paused

Deposits and new commitments can be refused with `VAULT_PAUSED`. Withdrawals have no pause. An LP can always withdraw free principal, on EVM and on Solana.

## Market maker loop

Run on a timer. Each pass:

1. `commitments(address)` for EVM and `commitments(address, SOLANA_CHAIN_ID)` for Solana.
2. For each strategy and position, read the pool's current tick: `markets(chainId)` plus `pools(chainId)` on EVM, `markets(SOLANA_CHAIN_ID)` on Solana.
3. Skip it if the tick is inside the range.
4. Otherwise `prepareCommit` with the same amounts and a new range around the tick, aligned to the pool's tick spacing.
5. `execute` at once. On `Aqua0ApiError`, log `code` and `message`, skip this range and try again on the next pass. On `RetriesExhaustedError`, log `cause` and wait for the next pass. On `VerificationError`, stop the bot.

One pass at a time. Never run two passes for the same LP at once.

```ts
const pools = (await aqua0.pools(8453)).pools ?? [];
const markets = await aqua0.markets(8453);
const market = markets.kind === "evm" ? markets.data.markets.find((m) => m.strategyId === strategyId) : undefined;
const tick = pools.find((p) => p.poolId === market?.poolId)?.currentTick;

// A new range around the tick, aligned to the pool's spacing.
const spacing = market!.tickSpacing;
const base = Math.floor(tick! / spacing) * spacing;
const range = { tickLower: base - 20 * spacing, tickUpper: base + 20 * spacing };
```

The full loop, for EVM and Solana with a dry run mode, is [examples/market-maker-loop.ts](https://github.com/Aqua0-fi/sdk/blob/main/examples/market-maker-loop.ts).
