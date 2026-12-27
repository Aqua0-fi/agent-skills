# Reads

```ts
import { createAqua0Client, SOLANA_CHAIN_ID } from "@aqua0/sdk";

const aqua0 = createAqua0Client();
const { chains } = await aqua0.chains();
const base = await aqua0.markets(8453);             // { kind: "evm", data }
const sol = await aqua0.markets(SOLANA_CHAIN_ID);   // { kind: "solana", data }
const all = await aqua0.markets();                  // { evm, solana }, every chain
const mine = await aqua0.commitments("0xYourAddress"); // every EVM chain, or Solana for a Solana address
```

| Read | Notes |
|---|---|
| `markets(chainId?)`, `feeYield(chainId?)` | One chain returns `{ kind, chainId, data }`. No chain returns `{ evm, solana }`. |
| `tokens(chainId)` | `{ kind, chainId, data }`. `data.tokens` has the same fields on every chain. |
| `positions(owner, chainId?)`, `commitments(owner, chainId?)` | No chain means every EVM chain for a 0x address, and Solana for a Solana one. |
| `vaults(chainId?)`, `pools(chainId)`, `strategies(chainId?)` | Every chain, Solana included. `strategies()` with no chain covers the EVM chains only. `strategies` and `feeYield` are longer than `markets`, which leaves out 1inch Aqua ranges with too little liquidity to be live. A listed market can still be too thin for a swap, so quote first. |
| `swapQuote({ srcChainId, dstChainId, tokenIn, tokenOut, amountIn })` | Prices a swap. `kind` is `instant` or `trade`. |
| `swapStatus({ tradeId })` or `swapStatus({ chainId, transaction })` | One swap |
| `swapHistory(wallet)`, `crossChainHistory(wallet)` | A wallet's settled swaps, and its cross-chain and waiting ones |
| `market({ chainId, strategyId })`, `marketTrades(ref, { limit, cursor })` | One market, and its swaps |
| `marketLiquidity(ref)`, `volumeHistory(ref)`, `priceHistory({ chainId, token0, token1 })` | Each LP's commitment to a market, its volume and the pair's price over time |
| `lpRanges({ owner, solanaOwner })`, `lpEarnings(owner, chainId?)`, `lpActivity(owner, { limit, cursor })` | An LP's ranges, swap fees and history. `lpRanges` takes either account or both. |
| `depositEligibility({ chainId, asset, owner, amount })` | Whether a deposit would be accepted now, and why not |
| `marketOptions(pair)`, `launchPrice(chainId, token)`, `lanes()` | Orca and Raydium options, a start price, and which chains a token moves between |
| `priceChanges(pairs)`, `marketWaitingTrades({ chainId, strategyId }, { lp, limit, cursor })` | 24 hour price change for up to 150 pairs, and the waiting and cross-chain swaps a market paid |
| `lpMarketHistory(owner, { chainId, strategyId })`, `lpRangeFills(owner, range, { limit, cursor })` | An LP's last 30 days in one market, and the swaps that filled through one range. Take the range from `lpEarnings` |
| `commitStatus(approvalId)` | How a commit on several chains stands on each one |
| `solanaBalances(wallet)`, `solanaNetworkCosts(wallet, mint?)`, `solanaLinks({ evm })` or `solanaLinks({ solana })` | Solana only: balances of vault assets, the SOL each action costs, and which accounts are linked |
| `commitSetupCost(input)`, `marketSetupCost(input)`, `vaultCreationCost({ owner, asset })` | Solana only: the SOL a wallet pays before `prepareCommit`, `prepareOpenMarket` and `prepareCreateVault` |
| `minTradeSize()`, `swapCapacity({ chainId, tokenIn, tokenOut })` | Limits |

Every read and every `prepare*` call takes an `AbortSignal` as its last argument.

Check `kind` before you read `data`. When you ask for every chain, a non-empty `pendingChainIds` (on `evm` for `markets()`) means ask again shortly.

## Fields you will use

| Answer | Fields |
|---|---|
| `markets(chainId).data.markets[]`, EVM | `strategyId`, `venue`, `token0`, `token1`, `fee`, `tickSpacing`, `poolId` |
| `pools(chainId).pools[]` | `poolId`, `currentTick`, `tickSpacing`, `token0`, `token1`. On Solana also `venue`. |
| `markets(SOLANA_CHAIN_ID).data.strategies[]` | `strategy` (the id you commit to), `pools[0].tickCurrent`, `pools[0].tickSpacing`, `pools[0].mints` in pool order |
| `tokens(chainId).data.tokens[]` | `symbol`, `address` (the mint on Solana), `decimals`. Look token addresses up here. |
| `positions(...).positions[]` | `asset`, `vault`, `principal`, `freePrincipal` (what you can withdraw) |
| `commitments(...).positions[]` | `strategyId`, `position`, `asset`, `amount`, `tickLower`, `tickUpper`. One row per token, so a two-sided position is two rows. |

The current tick of an EVM market: find the market by `strategyId`, then the pool with the same `poolId`, and read `currentTick`. A tick is in range when `tickLower <= tick && tick < tickUpper`.
