# Open a market

First look for a market that fits: `markets(chainId)`. Open one only when none has your pair and fee. A market is permanent and shared, so never open one as a test on a live chain without the user's yes.

1. Both tokens need an asset vault. `vaults(chainId)` lists them on every chain. If one is missing: `execute(await prepareCreateVault({ chainId, asset }))`. Your wallet signs and pays on every chain.
2. `prepareOpenMarket`, then `execute`. Read `result.market.strategyId`. `result.market.created` is false when it was already open.
3. `prepareCommit` with that `strategyId`. See [liquidity.md](liquidity.md).

## EVM

```ts
const open = await aqua0.prepareOpenMarket({ chainId: 8453, venue: "v4", pair: [USDC, EURC], fee: 3000 });
const { market } = await aqua0.execute(open);
```

- `venue` is `"v4"` for Uniswap V4 or `"aqua"` for 1inch Aqua.
- `fee` is in hundredths of a basis point. Uniswap V4 takes 100, 500, 3000 and 10000. 1inch Aqua takes multiples of 100.
- 1inch Aqua needs `range`, because the range is part of the market. Uniswap V4 takes no `range` here.
- Your wallet pays the network fee of a new market. Without `maxNetworkFee`, or with one that is too low, it throws `NetworkFeeAboveMaxError` with `amount` in the native token's smallest unit. Show the user that amount, then pass `maxNetworkFee`. A market that is already open costs nothing. The payment goes to an address the API names, which the SDK cannot check on chain, so never set `maxNetworkFee` higher than needed.
- `MarketNotOpenedError` keeps your `payments`. Prepare again with `payments: error.payments` and you do not pay twice.

## Solana

```ts
const pair: [string, string] = [USDC, MYRC];
const { options } = await aqua0.marketOptions(pair);
const pool = options.find((o) => o.venue === "orca" && o.tickSpacing === 8 && o.usable)!;
const open = await aqua0.prepareOpenMarket({ chainId: SOLANA_CHAIN_ID, pair, pool, range: { tickLower: -15200, tickUpper: -13200 } });
const { market } = await aqua0.execute(open);
```

- Your wallet pays rent for the new accounts, over one or more rounds that `execute` signs. All rounds share the `solanaCostCaps.setup` cap.
- `range` is the range you will commit, in pool order, on multiples of the pool's `tickSpacing`.
- `open.market.startSqrtPrice` is set only when the pool is new. It is the square root price in Q64.64, read from the transaction. The SDK does not judge it, so compare it with the price you expect before `execute`.
- A `PartialExecutionError` means some accounts were created. Prepare again to go on. Nothing is paid twice.

## A token with no market price

`launchPrice(chainId, token)` returns `priced` and a `suggestion`. When `priced` is false, pass `launchPriceUsd`. When the token already has a price, the market opens at that price and `launchPriceUsd` is not used.
