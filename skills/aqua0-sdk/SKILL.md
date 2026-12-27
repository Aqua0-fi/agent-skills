---
name: aqua0-sdk
description: Build an Aqua0 integration with the TypeScript SDK (@aqua0/sdk). Use when code reads Aqua0 vaults, markets, positions or commitments, or deposits, commits, withdraws, swaps, opens a market or creates an asset vault on Aqua0 on EVM chains or Solana, on one chain or across chains. Covers install, chain ids, the prepare and execute flow, every wallet option, amounts, swaps and refunds, errors, retries and the market maker loop.
---

# Aqua0 SDK

`@aqua0/sdk` is the TypeScript SDK for liquidity and swaps on Aqua0, on eight EVM chains and Solana. The Aqua0 API builds every transaction. The SDK checks each one against what you asked for, then signs it with the wallet you choose. Nothing is signed until the check passes.

An LP deposits tokens into an asset vault, then commits that principal to a market at a price range. Withdraw takes free principal back out. A trader swaps on one chain or across chains.

## Install

```sh
npm install @aqua0/sdk viem          # EVM
npm install @aqua0/sdk @solana/kit   # Solana
```

`viem` and `@solana/kit` are optional peers. Install the ones for the chains you write to. Reads need neither. No API key is needed. This guide needs `@aqua0/sdk` 0.4.0 or later, so update an older install first.

| Import | Holds |
|---|---|
| `@aqua0/sdk` | `createAqua0Client`, `verify`, errors, `SOLANA_CHAIN_ID`, `EVM_CHAIN_IDS` |
| `@aqua0/sdk/evm` | `safeWallet`, `evmReader`, `tradeTypedData` |
| `@aqua0/sdk/solana` | `solanaWalletFromStandard`, `signSolanaStep` |
| `@aqua0/sdk/verify` | `verify(prepared, context)` for a separate signing system |

## Read next

This page is enough to start. Open only the file your task needs.

| Task | File |
|---|---|
| Deposit, commit to a range, withdraw, run a market maker bot | [references/liquidity.md](references/liquidity.md) |
| Open a new market, create an asset vault | [references/markets.md](references/markets.md) |
| Swap on one chain or across chains, waiting swaps, refunds | [references/swaps.md](references/swaps.md) |
| Read markets, positions, quotes or history | [references/reads.md](references/reads.md) |
| Browser wallets, Privy, Safe, Solana wallets, a separate signing system | [references/wallets.md](references/wallets.md) |
| Anything that writes on Solana | [references/solana.md](references/solana.md) |
| Handle an error, an API code or a retry | [references/errors.md](references/errors.md) |

## Chains

| Chain | Id |
|---|---|
| Polygon | 137 |
| Monad | 143 |
| Robinhood | 4663 |
| Arc | 5042 |
| Base | 8453 |
| Arbitrum | 42161 |
| Celo | 42220 |
| Avalanche | 43114 |
| Solana | 1151111081099710 (`SOLANA_CHAIN_ID`) |

Every method takes Solana's id like any other. Read the live list with `aqua0.chains()`. `isSolanaChain(id)` and `isEvmChain(id)` tell them apart.

Every API answer carries a chain id as a JSON integer, Solana's included. Compare chain ids as numbers, never as strings such as `"8453"`.

## Amounts

- Always in the token's smallest unit, as a `bigint` or a string of digits such as `"50000000"`.
- Never a float, never a `number`, never `"50.0"`. Convert with `parseUnits` from viem or plain bigint math.
- The SDK refuses anything else with `InvalidInputError`.

## Writes: prepare, then execute

| Function | What it does |
|---|---|
| `prepareCreateVault` | Create the asset vault of a token that has none |
| `prepareDeposit` | Add liquidity |
| `prepareOpenMarket` | Open a market for a pair that has none |
| `prepareCommit` | Put it to work at a price range. With `commitments`, on several chains with one signature |
| `prepareLinkSolana` | Link a Solana wallet to an EVM account |
| `prepareWithdraw` | Take it out |
| `prepareSwap` | Any swap, same-chain or cross-chain |
| `prepareRefund` | Backup only. Refunds are automatic. |
| `execute` | Sign, send and wait for the result |

`execute(prepared, { onStatus })` reports every action, one update at a time. Branch on `kind`:

| `kind` | Meaning | Fields |
|---|---|---|
| `signing` | The wallet is asked to sign or send | `description`, `chainId` unless one signature covers every chain |
| `sent` | A transaction is on its way. It comes again with a new `id` when the wallet sped it up | `chainId`, `index`, `id`, `requestId` on Solana |
| `landed` | That transaction succeeded on chain | The same |
| `waiting` | The wallet is done and Aqua0 is finishing: opening the market or listing the vault | `description`, `chainId` |
| `trade` | A cross-chain or waiting swap, as last read | `trade` |
| `commit` | A commit on several chains, as last read | `commit` |

Save the `id` from `sent`, `prepared.tradeId` or `prepared.approvalId`, so the action can be looked up after a restart. An error thrown inside `onStatus` is dropped and never stops a transaction.

1. Read what you need: markets, pools, positions, commitments or a quote.
2. Call a `prepare*` function. It calls the API and verifies the answer before it returns. A mismatch throws a `VerificationError`. Nothing is signed or sent.
3. Optional: `await aqua0.verify(prepared)` returns a report of every check that passed.
4. `await aqua0.execute(prepared)` verifies again, checks the wallet is the owner, then signs and sends each step in order and waits. Read `result.status`.

```ts
import { createAqua0Client } from "@aqua0/sdk";
import { createWalletClient, http, type Hex } from "viem";
import { privateKeyToAccount } from "viem/accounts";
import { base } from "viem/chains";

const wallet = createWalletClient({
  account: privateKeyToAccount(process.env.PRIVATE_KEY as Hex),
  chain: base,
  transport: http(process.env.BASE_RPC),
});
const aqua0 = createAqua0Client({ wallet });
const USDC = "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913";

const deposit = await aqua0.prepareDeposit({ chainId: 8453, asset: USDC, amount: 50_000_000n });
const result = await aqua0.execute(deposit);
console.log(result.status, result.steps.map((s) => s.id));
```

Rules:

- `owner` defaults to your wallet's address. The wallet that signs must be the owner. Any other account gets `SignerMismatchError` and nothing is sent.
- The SDK reads each asset vault from the Aqua0 vault registry through your wallet's RPC. It never takes a vault address from the API, so never hardcode one either.
- Your wallet always pays its own network fees.
- The types are exported too: `import type { SwapInput, Prepared, ExecutionResult, Trade } from "@aqua0/sdk"`.
- A `Prepared` value is plain JSON. You can store it or send it to another system, but `execute` verifies it again and refuses any change.

## Always

- Read `result.status` after a cross-chain swap. `refunded` and `expired` are not errors, so code that ignores `status` takes them for a success.
- Never wrap `execute` in a retry loop. After an error, read state, then prepare again.
- Stop on a `VerificationError`. Never sign or retry that value.
- Branch on an error's class or `code`, never on `message`.
- Choose your own `minAmountOut` or `maxAmountIn` from a price. Never `0`.

## Before release

Run the `aqua0-integration-review` skill on the finished code.
