# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files actually in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

TradingCalendar is a Uniswap v4 dynamic-fee hook that gives a pool a weekly trading session in UTC: swaps pay a low sessionFee inside the session and a higher closedFee outside it, with a linear ramp between the two, and no swap is ever reverted.

- Homepage: https://trading-calendar-6bp.pages.dev
- Source: https://github.com/nirholas/trading-calendar
- Primary language: Solidity
- License: Apache License 2.0 (see the LICENSE file)

## Repository layout

- `src/hooks/TradingCalendarHook.sol`: the hook (callbacks `afterInitialize`, `beforeSwap`; mask `0x1080`).
- `src/base/`: `ForgeFeeHook` (OpenZeppelin `BaseOverrideFee` plus metadata), `ForgeMetadata`, `PoolConfigurable` (per-pool `configure`, locked once the pool exists).
- `src/libraries/`: `FeeMath` (fee validation and interpolation), `Chains` (PoolManager address book).
- `src/demo/`: faucet tokens and a router used only by `script/DeployLocal.s.sol` and the site demo.
- `test/TradingCalendarHook.t.sol`: hook tests, including a fuzz test on fee bounds.
- `script/Deploy.s.sol`: mines a CREATE2 salt and deploys with the chain's `PoolManager`. `script/DeployLocal.s.sol`: local stack for the site demo.
- `hook.json`: generated manifest that `specURI()` points at. Its deterministic addresses depend on the contract's init code, so recompute them when `src/` changes. `web/`: the static site (`node web/build.mjs`, output in the gitignored `web/dist`). `docs/`: deploying and integrating notes.
- `lib/`: git submodules (forge-std, v4-core, v4-periphery, uniswap-hooks, openzeppelin-contracts).

## Setup

```bash
git clone --recurse-submodules https://github.com/nirholas/trading-calendar
cd trading-calendar
```

## Commands

| Task | Command |
|---|---|
| build | `forge build` |
| test | `forge test` |
| build the site | `node web/build.mjs` |

There is no npm install step: `package.json` only holds metadata and script aliases.

## Rules for this repo

- The hook has no owner and no admin function. Do not add one.
- A closed session must stay expensive, never a revert: no swap may revert because of the calendar.
- `configure` terms are final once the pool exists. Keep that property.
- Compute the address mask from `getHookPermissions()` (`0x1080`) and keep `script/Deploy.s.sol` `FLAGS` equal to it.
- Never claim a deployment: `hook.json` addresses are deterministic and have no code at them.

## Conventions

- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Read the surrounding code before adding to it, and match its naming, file organisation and error-handling style.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind. Finish what you start or leave it out.
- Small, focused commits with a subject line that describes the change, not the act of committing.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/trading-calendar/issues
- Questions and ideas: https://github.com/nirholas/trading-calendar/discussions
- Security issues: report privately at https://github.com/nirholas/trading-calendar/security/advisories/new, never in a public issue.
