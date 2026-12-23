# Solana

- A prepared Solana value can be signed for about 50 seconds. After that `execute` throws `PreparedExpiredError`. Prepare again and execute right away. Never hold a Solana `Prepared` value for later.
- Pass `solanaRpc: createSolanaRpc(url)` to `createAqua0Client`. Transactions that use a lookup table need it, or they throw `MissingSolanaRpcError`.
- Opening a new range may add setup steps, such as tick arrays. They are checked like the rest. Default cost caps are 0.05 SOL per transaction and 1 SOL for all setup of one prepared value. Change them with `solanaCostCaps: { main, setup }` in lamports.
