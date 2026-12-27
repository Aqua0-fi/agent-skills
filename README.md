# Aqua0 agent skills

Skills that teach coding agents to build with the Aqua0 TypeScript SDK, `@aqua0/sdk`, and to review the result before release.

| Skill | Mode | What it does |
|---|---|---|
| `aqua0-sdk` | Build | Install, chain ids, the prepare and execute flow, wallets, liquidity on one or several chains, opening markets, swaps and refunds, amounts, errors, retries and a market maker loop. |
| `aqua0-integration-review` | Review | A checklist an agent runs on finished integration code, with a go or no-go verdict. |

## Install

Any agent that supports the Agent Skills standard:

```sh
npx skills add Aqua0-fi/agent-skills
```

Claude Code, as a plugin:

```text
/plugin marketplace add Aqua0-fi/agent-skills
/plugin install aqua0@aqua0
```

Codex, as a plugin:

```sh
codex plugin marketplace add Aqua0-fi/agent-skills
codex plugin add aqua0@aqua0
```

## How it is laid out

`aqua0-sdk` starts with one short page. It points the agent to a topic file only when the task needs it: liquidity, markets, swaps, reads, wallets, Solana or errors.

## Use

- "Build a bot that deposits USDC on Base and commits it to a strategy with @aqua0/sdk."
- "Review this Aqua0 integration before we ship it."

The SDK lives at [github.com/Aqua0-fi/sdk](https://github.com/Aqua0-fi/sdk). The REST API is documented at docs.aqua0.xyz.

## Terms

The SDK code is open source under the MIT license. Using Aqua0 through it is covered by the Aqua0 Terms of Use at aqua0.xyz/terms, the same terms the app asks every user to sign.

By using the SDK with the Aqua0 contracts, you confirm that you are not a US person, you are not in the United States or any other restricted place, and you are not a restricted person. The contracts have not been audited by an independent security firm. You use them at your own risk and are responsible for any loss of funds.

## License

MIT. See [LICENSE](./LICENSE).
