# Swaps and refunds

```ts
const swap = await aqua0.prepareSwap({
  srcChainId: 8453,  // you pay here
  dstChainId: 42161, // you receive here, the same value for a same-chain swap
  tokenIn: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",  // USDC on Base
  tokenOut: "0xFd086bC7CD5C481DCC9C85ebE478A1C0b69FCbb9", // USDT0 on Arbitrum
  amountIn: 10_000_000n,
  minAmountOut: 9_950_000n,
});
const { status } = await aqua0.execute(swap);
```

## Quote

`swapQuote` takes the same chains, tokens and `amountIn` or `amountOut`, plus `allowWaiting`.

| `kind` | Meaning | Read |
|---|---|---|
| `instant` | One transaction on one chain | The route with `status: "ok"` in `data.routes`, best first. `data.best` only names that route, and is `null` when nothing fills it now. |
| `trade` | Cross-chain or waiting. Your input is held until it is paid or refunded. | `data.amountOut`, `data.etaSeconds` |

A cross-chain quote that cannot be filled throws `Aqua0ApiError`. Only `prepareSwap` throws `NoSwapRouteError`.

From a quote to your own limit, with a slippage in basis points:

```ts
const pair = { srcChainId: 8453, dstChainId: 42161, tokenIn: USDC, tokenOut: USDT0, amountIn: 10_000_000n };
const quote = await aqua0.swapQuote(pair);
const quoted = quote.kind === "trade" ? quote.data.amountOut : quote.data.routes.find((r) => r.status === "ok")?.amountOut;
if (!quoted) throw new Error("No market fills this now");
const swap = await aqua0.prepareSwap({ ...pair, minAmountOut: (BigInt(quoted) * BigInt(10_000 - slippageBps)) / 10_000n });
```

## Who pays and who receives

| Route | Client needs | `recipient` |
|---|---|---|
| EVM to EVM | `wallet` on the chain you pay on | Defaults to your EVM address |
| EVM to Solana | `wallet` | The Solana address. Defaults to `solanaWallet` when you passed one, required otherwise. |
| Solana to EVM | `solanaWallet`, `solanaRpc` and `wallet` | Defaults to your EVM address |
| Solana to Solana | `solanaWallet`, `solanaRpc`, and `wallet` when it may wait | The payer |

Paying from Solana, the EVM `wallet` only signs a message. It sends nothing and needs no gas.

## Results

| `result.status` | Meaning |
|---|---|
| `completed` | Paid. The only status a same-chain swap that fills at once can return. |
| `refunded` | Not paid. Your input came back. |
| `expired` | Your input was never taken. |
| `started` | Still running. Either you passed `waitForPayout: false`, or its refund is late. |

`execute(swap, { onStatus, waitForPayout, pollIntervalMs, signal })`. `onStatus` reports each step, see [SKILL.md](../SKILL.md). For a cross-chain or waiting swap it also gets `{ kind: "trade", trade }` each time the swap is read. `trade.status` goes `signing`, `locked`, `moving`, `locked_for_you`, then `paid`, `refunded` or `expired`. `result.trade.tradeId` is the id for `swapStatus({ tradeId })`, which returns the same `status` values.

## Never pay twice

A cross-chain or waiting swap has an id before it starts. Save it first:

```ts
if (swap.kind === "trade") await save(swap.tradeId);
const result = await aqua0.execute(swap);
```

If your process stops, or `execute` throws `TradeOutcomeUnknownError`, read `swapStatus({ tradeId })` first. Prepare a new swap only when that says `expired` or `refunded`. A swap you never sent reads `signing`, then `expired`.

An `instant` swap has no id until it is sent. If your process stops during `execute`, check the wallet's last transactions or its token balances before you swap again.

## Rules

- Both chain ids are always required.
- Give `amountIn` with `minAmountOut`, or `amountOut` with `maxAmountIn`. The limit is yours: read a price with `swapQuote`, then choose it.
- Prepare and execute without a pause. A Uniswap V4 swap lasts under a minute, a cross-chain one about two.
- `execute` can take from seconds up to the refund time, often an hour, for a cross-chain swap. Pass `waitForPayout: false` to return once it started, then poll `swapStatus({ tradeId })`.
- When a same-chain swap finds too little liquidity you get `NoSwapRouteError`. Only then, and only when a held input is fine, set `allowWaiting: true` to let it wait for liquidity from other chains.
- A cross-chain swap always holds your input until it is paid or refunded, so `allowWaiting` changes nothing there.
- `maxPriceImpactBps` works for every swap. A same-chain swap uses 500 when you set none. A cross-chain or waiting swap has no default, and its bridge fee counts.
- `slippageBps` is at most 5000 on an EVM chain and 500 on Solana.
- `slippageBps` and `route` are for same-chain swaps. `venue` and `fee` are for cross-chain ones. The wrong one is refused with `InvalidInputError`.
- The two tokens must be different. Moving a token to itself is refused with `CROSSCHAIN_SAME_TOKEN`.
- Refunds need no action. `prepareRefund({ prepared: swap })` is for a refund that did not come after its time passed.
