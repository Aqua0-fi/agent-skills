# Wallets

| Wallet | Pass |
|---|---|
| Private key on one chain | `wallet: createWalletClient({ account, chain, transport })` |
| Private key on several chains | `wallet: { 8453: walletClient, 42161: walletClient }`, the same account in each |
| Browser wallet or Privy embedded wallet | `wallet: createWalletClient({ account, transport: custom(provider) })` |
| Safe | `wallet: safeWallet({ safe, sender, owners })` from `@aqua0/sdk/evm` |
| Solana key | `solanaWallet: await createKeyPairSignerFromBytes(bytes)` from `@solana/kit`, or any kit signer |
| Phantom, Solflare, Backpack, a Privy Solana wallet | `solanaWallet: solanaWalletFromStandard(wallet, wallet.accounts[0])` from `@aqua0/sdk/solana` |

Both kinds go in one client:

```ts
const aqua0 = createAqua0Client({ wallet, solanaWallet, solanaRpc: createSolanaRpc(process.env.SOLANA_RPC!) });
```

A Privy embedded wallet, from `useWallets()` in `@privy-io/react-auth`:

```ts
await embedded.switchChain(8453);
const wallet = createWalletClient({
  account: embedded.address as `0x${string}`,
  transport: custom(await embedded.getEthereumProvider()),
});
```

In the Solana rows, `wallet` is the Wallet Standard object your wallet library gives you once the user connected, typed `Wallet` in `@wallet-standard/base`. A Solana key is 64 bytes, as in the JSON array that `solana-keygen` writes.

- A browser wallet must be on the chain you pay on before you prepare. A wallet on another chain gets `WrongChainError` and nothing is sent. With Privy, call `await wallet.switchChain(chainId)` first.
- A Safe can deposit, commit, withdraw and swap on one chain, all steps in one transaction. It cannot start a cross-chain or waiting swap, and gets `SafeTradeNotAllowedError`.
- A Solana wallet must sign the transaction exactly as prepared. A wallet that changes anything, even only the priority fee, is refused with `SolanaTransactionModifiedError`.

## Signing in another system

A `Prepared` value is JSON. Send it to the signing system, compare `prepared.intent` with what you meant to do, run `verify(prepared, { evmReader, solanaRpc })` from `@aqua0/sdk/verify` there, then sign. The low-level submit methods are under `aqua0.advanced`. [Sign in another system](https://docs.aqua0.xyz/docs/developers/sdk-wallets#sign-in-another-system) lists each step.
