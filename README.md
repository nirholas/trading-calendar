# TradingCalendar

TradingCalendar is a Uniswap v4 dynamic-fee hook that gives a pool a weekly trading session in UTC: swaps pay a low sessionFee inside the session and a higher closedFee outside it, with a linear ramp between the two, and no swap is ever reverted.

**Unaudited.** No third party has reviewed this code. This repository publishes no deployed address: the deterministic addresses in `hook.json` have no code at them, so you mine a salt and deploy your own copy.

- **Site:** https://trading-calendar-6bp.pages.dev
- **Catalogue:** https://hookforge.pages.dev
- **Contract:** [`src/hooks/TradingCalendarHook.sol`](src/hooks/TradingCalendarHook.sol)
- **Licence:** Apache-2.0

## What it does

| | |
| --- | --- |
| Callbacks | `afterInitialize`, `beforeSwap` (2 of 14) |
| Address mask | `0x1080` (`AFTER_INITIALIZE` 1<<12, `BEFORE_SWAP` 1<<7) |
| Fee | Dynamic, from the calendar and `block.timestamp` only. `sessionFee` mid-session, `closedFee` when closed, a linear ramp between them. The pool must be created with `LPFeeLibrary.DYNAMIC_FEE_FLAG`. |
| Where the fee goes | To in-range liquidity providers. It is an LP fee override: the hook takes none and no return-delta flag is set. |
| Calendar | One session per pool: an open and a close in UTC seconds after midnight (an overnight session is allowed) on the weekdays in `daysMask`. |
| Funds | None held. No per-swap state, only each pool's six parameters. |
| Pools served | Any number. Each pool key has its own calendar. |
| Admin | None. No owner, no pause, no upgrade path. |

## What it does not do

- It does not close the pool. A swap outside the session still executes, at up to `closedFee`. Nothing reverts.
- It does not know about holidays, half days or daylight-saving changes: the calendar is a fixed weekly pattern in UTC.
- It does not follow a session across midnight into the next day's mask. The weekday is the UTC day of the swap's own timestamp, not the day the session opened. With `daysMask` Monday to Friday and a 22:00 to 06:00 session, the fee jumps from the session level to `closedFee` at 00:00 on Saturday, and early Monday morning counts as in session with no Sunday evening. Likewise, if the ramp before an open crosses midnight and the previous day is not a trading day, the fee jumps at 00:00. The no-cliff property holds inside a run of trading days.
- It does not read a price, an oracle or the reference market. It only reads the clock.
- It does not take any of the fee for itself.
- It does not allow the calendar to change once the pool exists.
- It does not work on a static-fee pool: initialization is rejected with `NotDynamicFee`.

## How it works

Some assets should not be quoted around the clock at the same spread. A pool whose reference market is open for part of the day is being priced blind the rest of the time, and the liquidity sitting in it overnight is providing a free option to anyone with better information about where the asset will open. The obvious hook for this reverts outside session hours, and several published ones do exactly that.

Reverting is the wrong instrument. A pool that reverts is a pool that every router, aggregator and quoting service must special case; it fails after the user has signed; it strands liquidity providers who wanted to exit; and it converts a pricing problem into a liveness problem. Worse, it does not stop informed flow at all, it just moves it to the first second after the open, where it hits the same liquidity at the same stale price.

This hook keeps the pool open and quotable at every instant and expresses the session in the fee instead:

- Inside the session, swaps pay `sessionFee`.
- Outside it, swaps pay `closedFee`, which is meant to be punitive rather than prohibitive.
- The fee falls linearly from `closedFee` to `sessionFee` over the `rampSeconds` before the open, and rises linearly back to `closedFee` over the `rampSeconds` before the close. The open and the close are gradients rather than cliffs, so there is no single block worth racing to.

The ramp is the part that matters. A cliff at the open creates a race: the first swap after the boundary captures the whole overnight gap at the session spread. A ramp means the trader who wants that gap must choose between paying for it early and waiting for a lower fee while the price moves against them, which is precisely the tradeoff that makes the gap get closed gradually and by more than one participant.

Sessions are expressed in UTC seconds-of-day and may wrap midnight (`openSecond > closeSecond` describes an overnight session). `daysMask` selects the days of the week the session runs, bit 0 being Monday. A pool with `daysMask` covering all seven days and a 24-hour session (`openSecond == closeSecond`, `rampSeconds` 0) is always in session, which is a valid way to disable the calendar.

## Prior art

The published calendar hooks ("New York Trading Hours", "Trading Hours") revert outside a window. Continuous fee ramps around a single scheduled event appear in the UniCast design. Expressing a recurring weekly calendar as a continuous fee surface, with no revert path and no oracle, is the contribution here.

## Where it does not help

The calendar is a fixed weekly pattern in UTC. It does not know about holidays, half days, or daylight-saving shifts in the reference market, so a pool tracking an asset with an irregular schedule has to pick a session that is correct most weeks and accept that it is wrong on the exceptions.

## Using it

The constructor takes one argument, the chain's Uniswap v4 `PoolManager`. The address must carry the `0x1080` permission bits, so it is deployed with a mined CREATE2 salt (`script/Deploy.s.sol` mines it and resolves the `PoolManager` from the chain id).

Uniswap v4 removed `hookData` from `initialize`, so per-pool parameters arrive out of band. Call `configure` for a pool key whose pool does not exist yet, then initialize. Once the pool exists the calendar is final. Until then anyone can call `configure` again for the same key and replace it, so configure and initialize in one transaction (or read `configOf` right before you initialize).

```solidity
TradingCalendarHook hook = new TradingCalendarHook{salt: salt}(poolManager);

hook.configure(
    key, // key.fee must be LPFeeLibrary.DYNAMIC_FEE_FLAG and key.hooks the hook
    TradingCalendarHook.Config({
        openSecond: 13 hours + 30 minutes, // 13:30 UTC
        closeSecond: 20 hours,             // 20:00 UTC
        rampSeconds: 30 minutes,
        sessionFee: 500,                   // 0.05% in session
        closedFee: 20_000,                 // 2% when closed
        daysMask: 0x1F                     // Monday to Friday
    })
);

poolManager.initialize(key, startingSqrtPriceX96);
```

That calendar is 09:30 to 16:00 in New York while New York is on daylight saving time. It does not move when the clocks change. With those terms a swap pays 2% until 13:00 UTC, 1.025% (halfway) at 13:15, 0.05% from 13:30 until 19:30, and rises back to 2% by 20:00. Read the fee at any time with `feeAt(id, timestamp)` (it also returns whether the session is fully open), the live fee with `quoteFee(id)`, and the weekday rule with `isTradingDay(id, timestamp)`. Each swap emits `SessionPriced`.

### Parameters

| Parameter | Type | Units |
| --- | --- | --- |
| `openSecond` | `uint32` | seconds after UTC midnight, below 86,400 |
| `closeSecond` | `uint32` | seconds after UTC midnight, below 86,400. Below `openSecond` means an overnight session, equal means the whole day |
| `rampSeconds` | `uint32` | seconds. Twice the ramp must fit in both the session and the break, or `configure` reverts with `RampTooLong` |
| `sessionFee` | `uint24` | hundredths of a bip (`3000` = 0.30%) |
| `closedFee` | `uint24` | hundredths of a bip. At least `sessionFee` and at most 1,000,000 |
| `daysMask` | `uint8` | bit 0 Monday to bit 6 Sunday. 1 to 127 |

## What it reverts with

| Error | Meaning |
| --- | --- |
| `ClosedFeeBelowSessionFee()` | `closedFee` must be at least `sessionFee`; a session that is cheaper when closed is a configuration error. |
| `FeeTooLarge(uint24)` | A fee was configured above the protocol maximum of 100%. |
| `InvalidSecondOfDay()` | A seconds-of-day field was at or above 86400. |
| `NoTradingDays()` | `daysMask` selected no days, which would close the pool permanently. |
| `NotDynamicFee()` | The hook was attempted to be initialized with a non-dynamic fee. |
| `PoolAlreadyInitialized()` | The pool already exists, so its configuration is final. |
| `PoolNotConfigured()` | The pool was initialized without a configuration for this hook. |
| `RampTooLong()` | The ramp cannot be longer than the session or the gap between sessions it has to fit inside. |

## The callbacks it claims

Uniswap v4 reads a hook's permissions from the low fourteen bits of its own address, which is why deploying one means mining a CREATE2 salt. This hook claims 2 of the fourteen:

- `afterInitialize`
- `beforeSwap`

Mask: `0x1080`, so every deployment of this hook has an address ending in those bits.

## It says what it is, on-chain

Every hook in this family implements `IHookMetadata`: four view functions that let an indexer, a wallet, a router or an agent identify a hook from its address alone, with no registry in the loop.

```bash
cast call $HOOK "hookName()(string)"    # TradingCalendar
cast call $HOOK "hookVersion()(string)" # 1.0.0
cast call $HOOK "specURI()(string)"     # the machine-readable manifest
cast call $HOOK "hookTags()(string[])"  # dynamic-fee, schedule, rwa, oracle-free
```

The manifest this repository ships as [`hook.json`](hook.json) is what `specURI()` points at.

## Build and test

```bash
git clone --recurse-submodules https://github.com/nirholas/trading-calendar
cd trading-calendar
forge build
forge test
```

Solidity 0.8.26, EVM version `cancun` (Uniswap v4 requires transient storage). The tests were run with Foundry 1.10.1.

## Deploy

```bash
# Dry run: mines the salt and prints the address without sending anything.
forge script script/Deploy.s.sol --rpc-url $RPC_URL

# For real.
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify
```

Needs `PRIVATE_KEY` in the environment and a funded deployer on the target chain. See [`docs/deploying.md`](docs/deploying.md).

## Status

**Unaudited.** The hook extends OpenZeppelin's `BaseHook` from the `uniswap-hooks` library and is tested against a real `PoolManager`. No third party has reviewed it. Read "where it does not help" above before putting money behind it.

Not affiliated with Uniswap Labs.

## FAQ

### What is TradingCalendar?

A Uniswap v4 hook (`TradingCalendarHook`) that overrides the pool's LP fee on every swap with a value taken from a weekly calendar. It is for pools whose reference market is only open part of the day, so the pool charges more for immediacy when the market is shut.

### Why not just revert outside the session?

A reverting pool has to be special-cased by every router, fails after the user has signed, strands liquidity providers who want out, and still lets informed flow in at the first second of the open. Here the pool stays open and the closed hours are only expensive.

### How is the fee computed?

On a trading day, the hook looks at the second of the UTC day. From the open to `rampSeconds` before the close the fee is `sessionFee`. It then rises linearly to `closedFee` at the close and stays there until `rampSeconds` before the next open, when it falls linearly back to `sessionFee`. On a day that is not in `daysMask` the fee is `closedFee`. With `rampSeconds` of 0 the fee switches in one step.

### Can I run a pool 24/7 with it?

Yes: set `openSecond` equal to `closeSecond`, `daysMask` to `0x7F` and `rampSeconds` to 0. Every second is then in session and every swap pays `sessionFee`. A full-day session cannot have a ramp, because there is no break to ramp into.

### Does it handle holidays and daylight saving time?

No. The calendar is a fixed weekly pattern in UTC. A pool that tracks a market with an irregular schedule has to choose a session that is right most weeks and accept it is wrong on the exceptions.

### What happens with an overnight session and a weekday mask?

The weekday is the UTC day of the swap's timestamp. A session from 22:00 to 06:00 on Monday to Friday therefore stops being in session at 00:00 on Saturday, and the fee jumps to `closedFee` there. See "What it does not do" above, and test the calendar you plan to use by calling `feeAt` across the week.

### Does the hook keep any of the fee?

No. The override sets the pool's LP fee, which is paid to in-range liquidity. The hook sets no return-delta flag and holds no tokens.

### Can the calendar change after the pool exists?

No. `configure` reverts with `PoolAlreadyInitialized` once the pool exists. Before that it has no one-shot guard, so anyone can call it again for the same key and overwrite the calendar: configure and initialize in one transaction.

### Which permission bits does it need, and is it deployed or audited?

`afterInitialize` and `beforeSwap`: mask `0x1080`. It is unaudited and this repository lists no live deployment. `forge test` runs 15 tests (one is a fuzz test that the fee stays within bounds), and `script/Deploy.s.sol` takes only the `PoolManager` for the current chain.

<!-- three.ws:growth -->
## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/trading-calendar/issues) or [start a discussion](https://github.com/nirholas/trading-calendar/discussions)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
