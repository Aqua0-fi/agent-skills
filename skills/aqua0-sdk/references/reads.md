# Reads

```ts
import { createAqua0Client, SOLANA_CHAIN_ID } from "@aqua0/sdk";

const aqua0 = createAqua0Client();
const { chains } = await aqua0.chains();
const base = await aqua0.markets(8453);             // { kind: "evm", data }
const sol = await aqua0.markets(SOLANA_CHAIN_ID);   // { kind: "solana", data }
const all = await aqua0.markets();                  // { evm, solana }, every chain
const mine = await aqua0.commitments("0xYourAddress"); // every EVM chain
```

| Read | Notes |
|---|---|
| `markets(chainId?)`, `feeYield(chainId?)` | One chain returns `{ kind, chainId, data }`. No chain returns `{ evm, solana }`. |
| `tokens(chainId)` | `{ kind, chainId, data }` |
| `positions(owner, chainId?)`, `commitments(owner, chainId?)` | No chain means every EVM chain. A Solana account needs `SOLANA_CHAIN_ID`. |
| `vaults(chainId)`, `pools(chainId)`, `strategies(chainId)` | EVM only |
| `swapQuote({ srcChainId, dstChainId, tokenIn, tokenOut, amountIn })` | Prices a swap. `kind` is `instant` or `trade`. |
| `swapStatus({ tradeId })` or `swapStatus({ chainId, transaction })` | One swap |
| `swapHistory(wallet)`, `crossChainHistory(wallet)` | A wallet's settled swaps, and its cross-chain and waiting ones |
| `minTradeSize()`, `swapCapacity({ chainId, tokenIn, tokenOut })` | Limits |

Every read and every `prepare*` call takes an `AbortSignal` as its last argument.

Check `kind` before you read `data`. When you ask for every chain, a non-empty `pendingChainIds` (on `evm` for `markets()`) means ask again shortly.

## Fields you will use

| Answer | Fields |
|---|---|
| `markets(chainId).data.markets[]`, EVM | `strategyId`, `venue`, `token0`, `token1`, `fee`, `tickSpacing`, `poolId` |
| `pools(chainId).pools[]`, EVM | `poolId`, `currentTick`, `tickSpacing` |
| `markets(SOLANA_CHAIN_ID).data.strategies[]` | `strategy` (the id you commit to), `pools[0].tickCurrent`, `pools[0].tickSpacing`, `pools[0].mints` in pool order |
| `tokens(chainId).data.tokens[]`, EVM | `symbol`, `address`, `decimals`. Look token addresses up here. |
| `tokens(SOLANA_CHAIN_ID).data.assets[]` | `mint` only. Symbols and decimals are not in this answer. Pass a mint you know, such as USDC, `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`. |
| `positions(...).positions[]` | `asset`, `vault`, `principal`, `freePrincipal` (what you can withdraw) |
| `commitments(...).positions[]` | `strategyId`, `position`, `asset`, `amount`, `tickLower`, `tickUpper`. One row per token, so a two-sided position is two rows. |

The current tick of an EVM market: find the market by `strategyId`, then the pool with the same `poolId`, and read `currentTick`. A tick is in range when `tickLower <= tick && tick < tickUpper`.
