# XAU/USD decision engine (EA build v2.11, decision layers v2.01)

**Expert Advisor:** `XAUUSD_Cent_Breakout.mq5` → `XAUUSD_Cent_Breakout.ex5`
**Instrument:** XAU/USD on Headway. Sized from the symbol's *own* live contract
facts, so it runs on the standard 100 oz `XAUUSD` (USD account) and, from v2.08,
auto-selects a quoting smaller-contract / cent gold symbol when the account is
too small for the 100 oz minimum lot (see §Micro / cent accounts).
**Execution timeframe:** M5, **closed bars only**. The chart the EA sits on is
display only — it reads `PERIOD_M5` and the M15 context explicitly and never
consults `_Period`, so an M1 and an M5 chart produce identical decisions from
identical data.
**Verdict per bar:** `LONG`, `SHORT` or `NO_TRADE`

This is not a signal generator that was tuned until it produced trades. It is a
decision pipeline whose default answer is *no trade*, and whose job is to
explain every answer it gives — including the ones where it declined.

> **No performance claim is made anywhere in this repository.** No backtest of
> this engine has been run yet. There is no win rate, no expectancy and no
> Sharpe figure, because none has been measured. See `docs/AUDIT.md` §6.

---

## 1. Hard rules (enforced in code, not in comments)

1. **No martingale, grid, averaging down, pyramiding or recovery sizing.** One
   position at a time, `InpMaxOpenPositions = 1`.
2. **Every order carries a stop loss.** `OrderWithRetry()` refuses `sl <= 0`.
   A stop can only move in the direction that reduces risk.
3. **Closed bars only.** `CopyRates(..., start=1, ...)` never includes the
   forming bar, the engine independently refuses a series whose index 0 is still
   open, and since v2.01 the shell will not even start an evaluation until the
   confirmed bar has closed on `TimeTradeServer()`.
4. **Live trading is blocked by construction.** With
   `InpRequireDemoAccount = 1`, `OnInit()` returns `INIT_FAILED` on any account
   that is not `ACCOUNT_TRADE_MODE_DEMO`. Read that precisely, because the
   shortcut reading is wrong: this build is not incapable of trading. It holds a
   `CTrade` and sends market orders when a proposal clears the risk gate, so what
   actually keeps the demo account flat is the sizing veto in §5 refusing every
   `XAUUSD` proposal, not the absence of an order path. Verified state at the last
   check: 0 positions, 0 orders, and the engine's own trade journal holding a
   header and 0 data rows (`research/results/execution_history_20261028.txt`).
5. **The risk gate has final authority.** No setup, score or regime can
   override it, and no code path loosens a limit at runtime.
6. **NO TRADE is a valid outcome** and is journaled with a reason code.

## 2. How a decision is made

| Layer | Question |
|---|---|
| A | Are the quotes and the series trustworthy? (stale, crossed, gaps, duplicates, bad OHLC, future bars, warm-up) |
| B | What regime is this? compression / expansion / trend / range / illiquid / unknown |
| C | What does the M15 context say? EMA location plus slope, with a strength |
| D | Where is confirmed structure? look-ahead-free swings, trend, range |
| E/F | Is there a named setup, and is the entry still reachable? |
| G | Can the edge pay for the round trip? spread + 2×slippage + commission, in price units |
| G2 | Is this a blocked session, rollover window, or news window? |
| H | Does the independent risk manager allow it, and what size? |
| I | Decision + reason bitmask + costs → journal |

Full definitions: [`docs/SIGNAL_CONTRACT.md`](docs/SIGNAL_CONTRACT.md).
Layer map and file layout: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## 3. Install

1. Copy the whole folder to `<terminal data>\MQL5\Experts\XAUv2\` — the EA
   `#include`s `XAU\*.mqh` from its own directory, so the folder must stay
   together.
2. Compile `XAUUSD_Cent_Breakout.mq5` (F7). Expected: **0 errors, 0 warnings**.
3. Open an XAUUSD chart and attach the EA, allow algo trading. M5 is the
   natural display choice; the chart timeframe changes nothing (verified in
   `docs/AUDIT.md` §3.9).
4. Inputs → Load → `Headway_Cent_Demo.set`. Confirm the chart is really running
   that preset rather than inputs inherited from an earlier attach —
   `docs/AUDIT.md` §8.3 has the two commands.
5. Read the Experts log. It prints the *actual* contract facts the decisions
   will use. The block below is **captured verbatim from the live demo on
   2026-10-28**, not illustrative — every number is read from the broker at
   runtime, and the GMT offset is measured, not assumed:

```
  XAU_DecisionEngine v2.01
  Symbol              : XAUUSD
  Account             : 6158875 (Jarocel (Pty) Ltd, USD)
  Account mode        : DEMO
  Contract size       : 100.00
  Tick size / value   : 0.0100 / 1.0000
  Volume min/step/max : 0.01 / 0.01 / 100.00
  Stops / freeze      : 0 / 0 points
  Spread now          : 36.0 points (variable)
  Equity / balance    : 33.17 / 33.17
  Peak equity         : 33.17
  Broker GMT offset   : +2
  Risk per trade      : 0.50% (hard cap 0.50%)
  Min lot risk check  : 0.01 lots x stop -> veto if > 0.50%
  Kill switch         : armed
  [INIT] XAU_DecisionEngine v2.01 ready on XAUUSD (contract 100.00, tick 0.01/1.0000, min lot 0.01)
```

If the banner prints `Broker GMT offset : +0` together with `Equity / balance :
0.00 / 0.00`, the terminal was still reaching the trade server when `OnInit()`
ran — `TimeTradeServer()` returns the local PC clock in that window, which is
indistinguishable from a real answer. v2.01 refuses to latch on it: it prints
`[TIME] not connected: GMT offset unresolved, holding +0`, re-reads from both
`OnTick` and `OnTimer`, and declines to spend a decision until the offset
resolves. See `docs/AUDIT.md` §3.7.

If `Contract size`, `Tick value` or `Volume min` look wrong for your symbol,
stop. Those three numbers decide whether the account can hold a position at
all, and they come from the broker, not from this code.

### 3.1 The dashboard and the manual buttons (v2.02)

With `InpEnableDashboard = true` the EA draws a panel in the top-left of the
chart (position/size via `InpPanelX/Y/Width`). It shows the emblem, the live
engine verdict, a trend gauge, price/regime/reason/risk/safety rows, and — when
`InpEnableManualButtons = true` — BUY / SELL / FLAT.

The **trend gauge is advisory only**. It is the engine's own regime, M15 context
and long/short evidence collapsed to a direction so a human can read it at a
glance; it is not a forecast and not a probability, and it never overrides
`NO TRADE`. The disclaimer is printed on the panel itself.

The buttons are a **manual override, not the automatic strategy**:

- BUY / SELL send one market order of `InpManualLots` (clamped to the symbol's
  min/step/max) with a **mandatory** stop of `InpManualSLPoints` points and an
  optional target `InpManualTPPoints` (defaults 80/160 pts = 0.80 risk on
  0.01 lots, sized to pass the caps on a ~$30 account). Since v2.03 a manual
  click must pass
  the **same account gate the engine obeys** (`AccountRiskAllowed`: kill
  switch, cooldown, daily loss incl. unrealised, peak drawdown, trades today,
  max open positions, margin level), plus a manual-specific budget: the loss
  at SL may not exceed the **smaller** of `InpManualMaxRiskMoney` (default
  1.00) and `InpManualMaxRiskPercent` of equity (default 3.0%), and free margin
  is checked before submission. Any refusal is flashed on the panel and
  printed to the Experts log with the measured numbers.
- **Breach enforcement** (v2.03, `InpCloseOnRiskBreach = true`): if the kill
  switch latches or the daily-loss limit is breached while a position is open,
  the EA force-closes its own positions. The limit is a limit, not a
  suggestion.
- FLAT closes only this EA's own positions on this symbol (magic `240822`).
- Manual fills are registered through the same path as engine trades, so they
  are journalled and managed identically. Management (break-even, time stop,
  force-close window, breach enforcement) runs from both `OnTick` and the 1 s
  timer since v2.03, so a quiet chart cannot stall it.
- Everything above is demo-gated: on a live account `OnInit()` fails before any
  of it can run. Manual sizing deliberately bypasses the engine's per-bar risk
  budget, which is why the manual caps exist and bind by default — on a $30
  account a 0.01-lot trade with a 500-point stop risks ~15% and is refused.

## 4. Where the records are

| File | Location | Content |
|---|---|---|
| Decisions | `%APPDATA%\MetaQuotes\Terminal\Common\Files\XAU2_Decisions_240822_<symbol>.csv` | every bar's verdict, including NO TRADE, with reason codes, regime, both scores, net RR and costs |
| Trades | `...\Common\Files\XAU2_Trades_240822_<symbol>.csv` | closed deals with the initial stop, planned target, risk at entry and R |
| Position state | `<data>\MQL5\Files\XAU2_PosState_240822_<symbol>.csv` | internal, survives restarts |

`research/journal_stats.py` summarises a decisions file by reason code, so
"why did it not trade" is a query, not a guess.

One caveat that only shows up in a real file: the `id` column restarts at 1
each time the EA initialises, so a day containing three restarts contains three
rows with `id=1`. `time_server` is the unique key.

## 5. The $33 account question

This is the binding constraint on the whole system, and it is arithmetic, not
opinion. Reproduce with `python research/sizing_check.py` (the sizing
arithmetic) and `python research/stop_floor_check.py` (what stop the strategy
actually demands). The captured output of both is in
`research/results/stop_floor_20261028.txt`.

On `XAUUSD` the contract is **100 oz**, so the smallest lot (0.01) is a 1 oz
position and every 0.01 of adverse move costs **$0.01**. Against a 0.50 % cap on
$33.17 — an allowance of **$0.16585** — the widest stop this account can afford
at minimum lot is **16.6 points**. The strategy will not accept a stop that
narrow: `Setups.mqh` rejects any proposal whose stop is below
`InpMinStopAtr (0.50) × ATR(14)`, so half an ATR is the floor under *every* stop
the engine will ever suggest.

That floor has now been measured across the whole snapshot — 59,986 stop-floor
samples, every bar with a complete 14-bar window, server stamps 2025-12-22 to
2026-10-28 — instead of quoted:

| `0.50 × ATR(14)` | as % of equity at 0.01 lots | vs the 0.50 % cap |
|---|---|---|
| **16.6 points — the most the account can afford** | 0.50 % | 1.0× |
| 57 points — the **smallest** floor in 10 months | 1.71 % | 3.4× |
| 98 points — 1st percentile | 2.94 % | 5.9× |
| 127 points — 5th percentile | 3.84 % | 7.7× |
| 246 points — **median** | 7.43 % | 14.9× |
| 306 points — mean | 9.22 % | 18.4× |
| 4,151 points — worst bar | 125.15 % | 250.3× |
| 184–211 points — the floor at the ATR the **live** journal reports (3.68–4.22) | 5.55–6.36 % | 11.1–12.7× |

**The floor was affordable on 0 of 59,986 samples.** Not "rarely", not "in
turbulent conditions" — never, in the entire ~10-month window, on any bar.

An earlier draft of this section, and several other documents, justified the
shortfall with a single figure: "`0.50 × ATR` ≈ 76 points ≈ 2.29 % ≈ 4.6× the
cap". **That 76 was never measured.** It is `sizing_check.py`'s hardcoded
`--stop-points` default, which then propagated into prose as though it were data.
It is not representative of anything: only 90 of 59,986 samples (0.15 %) had a floor
at or below 76 points, so 76 sits in the extreme quiet tail, and quoting it
*understated* how far outside the account the strategy is. The measured median is
246 points. The conclusion is unchanged and the evidence is now stronger.

So the engine refuses with `RISK_MIN_LOT`. That refusal is the system working,
and the test suite asserts it at `equity = 33.17`:

```
[E2E:small] approved=false decision=NO_TRADE reasons=RISK_MIN_LOT data=OK
setup=RANGE_BREAKOUT regime=EXPANSION ... lots=0.00 rr=1.952
note=sizing refused: stop=0.62 equity=33.17
```

On this account and this symbol, expect `NO_TRADE` **essentially always** — not
"long stretches". Nothing in the strategy is broken; the account is too small
for a 100 oz contract at a 0.50 % risk cap. The honest options are a
smaller-contract symbol, a larger deposit, or accepting no trades.

The smaller-contract route has been investigated and is **closed on this
account**, not merely untried: `XAUUSDc` is a 1 oz contract that would make the
same trade fit at 0.22 lots, but it still reports `bid = ask = 0` *after being
subscribed in Market Watch*, returns 0 ticks over a 3-day window, and its newest
bar is 2026-10-14 — two weeks stale (`research/data/data_manifest.json`). **Do
not raise the risk cap to make it fit.**

### Micro / cent accounts

v2.08 makes the *same* engine work when a smaller-contract gold symbol actually
quotes. On a Headway **CENT** account the platform lists gold as a micro contract
(1 oz, or a 0.001 volume step); `research/micro_account_scan.py` shows a 1 oz
symbol is `VIABLE` from **$10**, and a 100 oz symbol with a 0.001 step from $50,
both at the unchanged 0.50 % cap. To operate there:

1. **Open / attach a Headway cent account** (USD-cent denominated), not this
   standard USD demo. The contract must be 1 oz *or* allow 0.001 lots.
2. Put the EA on the gold chart. v2.08's `MicroFallbackSelect()` runs at init:
   if the chart symbol's minimum lot breaches the cap it scans
   `InpMicroSymbolList` and switches to the first variant that **quotes a live
   bid/ask and is tradable**. Read the startup banner — the `Symbol`,
   `Micro feasibility` and `[MICRO] ...` lines name the symbol it chose and why.
3. **Leave the risk inputs as shipped** (`InpRiskPercent = 0.25`, hard cap 0.50,
   all loss limits unchanged). Sizing floors to the broker's 0.001 step
   automatically. If the banner still says `BREACHES`, that cent symbol does not
   fit — fund it or pick one that quotes; the engine keeps refusing honestly.
4. Only after SHADOW logs look right, flip `InpTradingMode` to
   `TM_DEMO_AUTONOMOUS` to let it act. Cent accounts stay demo; live is locked
   by design (`InpRequireDemoAccount = true`).

If Headway will not quote a micro gold symbol on your account type, set
`InpSymbolOverride` to the exact symbol name they give you; the fallback will not
override an explicit choice.

## 6. Verification

```powershell
# compile the suite
& "C:\Program Files\Headway MT5 Terminal\metaeditor64.exe" `
  /compile:"$PWD\Tests\XauEngineTests.mq5" /log:"$PWD\tests_compile.log"

# close the terminal first: MT5 runs one instance per data folder
& "C:\Program Files\Headway MT5 Terminal\terminal64.exe" `
  /config:"$PWD\research\tester_tests_headway.ini"

# then read the tester log for the suite's own verdict
Get-Content "<data>\Tester\logs\<today>.log" | Select-String "RESULT:"
```

The v2.01 state, captured in `research/results/live_attach_20261028.txt`:

```
RESULT: 128 passed, 0 failed
```

The detailed pass-by-pass log on disk
(`Tests/logs/mql5_suite_run_20261028_0916.log`) is the earlier **125**-check
v2.00 run, preserved deliberately. The three extra checks test the broker's
daily session break (§3.8 of `docs/AUDIT.md`); the full log for the 128-check
run has not been re-captured because that needs the terminal closed.

These are **logic checks** executed inside the tester's `OnInit` on a fixed
fixture, not a backtest. The tester reports `some error after pass finished`
because the suite stops the tester itself after the last check.

## 7. What has not been established

- No backtest of any kind has been run. `research/tester_baseline.ini` is
  prepared and has not been run; no walk-forward, no parameter stability study.
  A short **real-tick** run is now possible (~64 h of tick history is reachable,
  see `research/results/tick_availability_20261028.txt`) but too small to support
  a statistic; a multi-year every-tick run is still impossible because a 1-year
  tick request returns 0.
- The 0.50 % risk figure is a **policy choice**, not an optimum.
- Still unmeasured: which filling mode a live order actually *accepts* — the
  symbol advertises `SYMBOL_FILLING_MODE = 3` (**FOK|IOC**, no RETURN), which
  already narrows the choice `SetTypeFillingBySymbol()` can make — and real
  slippage versus the 5-point model. Both need a **v2** order, and none has been
  sent. Also unmeasured: the spread tail *inside the rollover window*,
  specifically, since the data is not partitioned by session.
- **The account is not a clean sheet, and an earlier sentence said it was.**
  `Assumptions_and_Verification.md` §3 justified the unmeasured slippage with
  "Nothing has been executed live". The *engine* has executed nothing; the
  *account* has 1,340 fills between 2026-10-12 and 2026-10-26 (server stamps) —
  under v1's magics, magic 0 (manual), and three date-stamped magics belonging to
  other EAs — totalling profit +2,395.91,
  commission −1,974.00 and swap −388.74, which sums to **exactly the 33.17
  balance**, so the 33.17 is a realised result resting on a 2,825.00 demo bonus
  against −2,791.83 of trading loss. None of that is evidence about v2: v1
  entered on pending stop orders under a different risk budget. Measured by
  `python research/execution_history_check.py`.
- Now measured, previously assumed: the broker GMT offset (**+2**, confirmed by
  two independent routes), the contract facts, `stops_level`, the daily session
  break (22:55 → 00:05 server), the live spread distribution, and the stop the
  strategy actually demands (`0.50 × ATR(14)`: min 57 points, median 246, never
  affordable). `Assumptions_and_Verification.md` lists which is which.
- **A published "measured" figure that was not measured.** Four documents in this
  repository stated the strategy's minimum stop was "`0.50 × ATR` ≈ 76 points,
  2.29 % of equity, 4.6× the cap". 76 was `sizing_check.py`'s hardcoded
  `--stop-points` default; nothing had computed the ATR distribution. It has now
  been computed (`research/stop_floor_check.py`), and the real median is 246
  points — so the old figure flattered the account by roughly 3×. The verdict
  never depended on it: the floor was affordable on **0 of 59,986** samples.
  Retracted in place in §5 above, `Assumptions_and_Verification.md` §1.1,
  `docs/AUDIT.md` §6 item 3 and `research/README.md` §2.
- The recovered v1 source in `legacy/` may differ from what was running before
  the rebuild (the original file was overwritten).

Do not promote this to live money on the strength of a passing test suite. The
suite proves the gates do what they say; it proves nothing about profitability.

## 8. Changelog

**v2.11** — journal-namespace hygiene. Under `MQL_TESTER` (single run or
optimisation) the EA now writes to filenames suffixed `_BT` (`XAU2_Decisions_<
magic>_<sym>_BT.csv`, and the Trades / PosState equivalents); live filenames
are unchanged. Motivation: the 2026-11-02 6-month backtest (§15) ran with
`DEMO_AUTONOMOUS` and `FILE_COMMON`, so ~35k backtest decisions were appended
into the *same* `Common\Files` CSV as the live journal (§14) - which made a
future `journal_stats.py` read misleading unless the analyst date-filtered it.
No risk caps, mode gating or the live lock were touched. Build 0 errors / 0
warnings, deployed, hash-verified (mq5 `9209867A4BAF`, ex5 `0E7A4FDEFCCD`).
`docs/AUDIT.md` §17.

**v2.10** — Phase Nine: the rejection-reason histogram now lives **in the
terminal**, not only in `journal_stats.py`. Every decision is tallied by reason
bit (`RC_BIT(0..39)`) as it is journaled, and the end-of-day `[DAY REPORT]` is
followed by a `[REASONS]` block: decisions evaluated, how many were rejected,
and the 8 most frequent reasons with counts and % of decisions. Because a
decision can set several bits, the report labels them "bit counts, may overlap"
and never implies they sum to the total. This closes the loop the brief asks
for - a NO TRADE day must explain *why* on its own, so the operator can tell a
quiet market from a broken gate without running a script. Build 0 errors / 0
warnings, deployed, hash-verified (mq5 `275EC925FE4E`, ex5 `8702CEEAD156`).
`docs/AUDIT.md` §13.

**Phase Eight (research, no EA change)** — `research/stress_battery.py` runs a
spread-stress + walk-forward **cost/liquidity** robustness scan on the real
60,000-bar M5 snapshot, mirroring the EA's actual cost inputs. Honest by
construction: `xau_engine.py` ports only the analysis + cost primitives (not the
setups/score/sizing), so this measures the *necessary* cost gate and reports no
P&L and no win rate. Result (saved to `research/results/stress_battery_20261102.txt`):
at 1.0x spread **91.1 %** of sampled bars clear the gate, degrading to 80 % /
70 % at 1.25x / 1.5x and collapsing to **27 % at 2x** and **6 % at 3x** - the
tape's fragility to widening spreads, quantified. Walk-forward cost-feasibility
is stable-but-not-flat (69–100 % across 10 windows). The *strategy P&L*
walk-forward itself belongs to the MQL5 Strategy Tester (`Tests/XauEngineTests`
+ `research/tester_*.ini`) and still needs a logged-in terminal to run.

**Live verification (2026-11-02, running terminal)** — the terminal was brought
up and auto-reconnected to demo 6158875; v2.10 was freshly re-attached in SHADOW
(Expert dialog read `XAUUSD_Cent_Breakout 2.10`, `InpTradingMode = SHADOW`, no
input changed, no order path exercised - balance = equity = 113.55, 0 positions).
Its live output confirms every new runtime path for real: `[MICRO] no quoting
gold variant ... will honestly refuse`, `Micro feasibility ... BREACHES (need >=
500.00)`, `Risk per trade 0.25% (hard cap 0.50%)`, `Trading mode SHADOW`,
`Daily trade target 10`, `[DAY REPORT] ... TARGET_NOT_MET`, and `[REASONS]`. The
EA journalled **265 live decisions**; `journal_stats.py` over them gives the real
rejection histogram (`SETUP_NONE 70.6%`, `REGIME_UNCERTAIN 18.9%`, `SPREAD_WIDE
3.4%`, `REGIME_ILLIQUID 3.0%`, `RISK_MIN_LOT 1.9%`, ...), 100% NO_TRADE - correct
for SHADOW on an undersized account. `[RECONCILE]` is correctly absent on a flat
account (nothing to adopt/drop). The **strategy-P&L walk-forward was configured
and started in the tester but aborted at 0% with `tester agent authorization
error`** while the agent reported `0 / 7 Gb` free memory - a local runtime/RAM
blocker, not a code issue; no numbers were produced, so none are reported. Fix
the agent (free RAM / restart terminal / allow `127.0.0.1:3000` in AV) to finish
it. `docs/AUDIT.md` §14.

**Strategy-P&L backtest (2026-11-02, completed)** — the tester failure was
root-caused: it was **not** memory but a Next.js dev server squatting on
`127.0.0.1:3000`, the socket the MetaTester agent binds. Freeing the port and
restarting `terminal64.exe` let the agent authorize immediately, and a single
6-month backtest (XAUUSD M5, 2026.05.01-2026.10.28, `1 minute OHLC`, deposit
10000, `DEMO_AUTONOMOUS` in the tester only, live chart still SHADOW) ran to
100%: **Net profit 1002.33, Profit factor 1.21, 82 trades, 45.1% wins, max equity
drawdown 10.39%** (report `research/results/walk_forward_20261102.txt`). Honest
caveats, all stated in that file: this is one **in-sample** window (not a true
out-of-sample walk-forward), the OHLC + ideal-execution model is **optimistic for
a scalper** (no slippage), the 10000 deposit is only there because 113.55 cannot
fit the risk cap, and the 7.84 Sharpe is an execution artifact, not a real
risk-adjusted return. No win rate is promised. `docs/AUDIT.md` §15.

**v2.09** — Phase Six hardening: idempotent order submission and restart
reconciliation. `OrderWithRetry` used to treat `TRADE_RETCODE_TIMEOUT` as a
*retryable* rejection - but a timeout is **ambiguous** (the request may have
reached the server and filled), so a blind retry could open a duplicate position
on a single-slot account. It now classifies outcomes: definite safe retries
(REQUOTE / PRICE_CHANGED / PRICE_OFF / TOO_MANY_REQUESTS), and ambiguous ones
(TIMEOUT / ERROR / no-reply) which **never resend** - instead the EA reconciles
against the terminal (`FindFreshPosition`) and adopts the fill if it exists. A
new pre-send guard refuses to duplicate an existing owned position when only one
is allowed. `ReconcileOpenPositions()` runs at init and syncs the persisted
registry two ways: it drops records whose position is gone and adopts live
orphan positions missing from the registry (a crash between `OrderSend` and the
save). This pass also exposed a real latent defect: `LoadPosRecords()` ran
*before* `g_pos_file` was assigned, so the restart-surviving position registry
**never actually reloaded** - the file names are now resolved first. No risk cap
changed. Build 0 errors / 0 warnings, deployed, hash-verified (mq5
`5C1AC8942B55`, ex5 `850635BBFD9C`); sizing selftest still 14/14. `docs/AUDIT.md` §12.

**v2.08** — made the engine work on **micro / cent accounts** instead of only
refusing them. The sizing core was already broker-spec-driven (it reads
`SYMBOL_TRADE_TICK_VALUE` / `_CONTRACT_SIZE` / `_VOLUME_MIN` / `_VOLUME_STEP`
live, floors to the step, handles `step < 0.01`, and derives tick value for cent
symbols that report 0), so nothing was hardcoded to 0.01 / 100 oz. Two gaps were
closed: (1) a new `MicroFallbackSelect()` runs at init — when the chart
symbol's minimum lot would breach the 0.50% hard cap at a reference stop, it
scans a configurable candidate list (`InpMicroSymbolList`) and switches to the
first smaller-contract / cent gold symbol that **actually quotes and is
tradable**; if none qualifies it keeps the symbol and lets the gate refuse
truthfully. It never fabricates a price, never overrides an explicit
`InpSymbolOverride`, and never touches a risk cap. (2) The startup banner now
prints an exact `Micro feasibility` line (min-lot risk, cap headroom, and the
minimum equity this symbol needs). New inputs: `InpMicroSymbolFallback`
(default on), `InpMicroSymbolList`, `InpFeasibilityStopPoints` (reference stop
for the check only - live sizing still uses the real ATR/structure stop).
`research/micro_account_scan.py` reproduces the verdict table: standard 100 oz
is `NO TRADE` below ~$500 even at the cap, but a 1 oz micro/cent symbol is
`VIABLE` from **$10** - so the target becomes reachable on a real cent account.
Build 0 errors / 0 warnings, deployed, hash-verified (mq5 `7D1F25331A11`, ex5
`1C3B7D95498D`); sizing selftest green 14/14. `docs/AUDIT.md` §11.

**v2.07** — first increment of the expanded autonomous-trading brief, done as
an *upgrade in place* of the validated MQL5 engine (the brief itself permits
keeping "a sound alternative" to a Python re-write). Added an explicit
operating-mode gate (`RESEARCH` / `SHADOW` / `DEMO_AUTONOMOUS` / `LIVE_LOCKED`)
wired in front of order submission; the safe default is **SHADOW** so nothing
is sent until the risk/execution tests pass - autonomy is a deliberate config
choice, never a default. Set per-trade risk to the brief's **0.25%** (a
tightening; the 0.50% hard cap and every loss limit are unchanged). Added a
10-completed-trade **daily target** and raised the frequency ceiling
`InpMaxTradesPerDay` 2->10, plus an honest end-of-day `[DAY REPORT]` that
prints `TARGET_MET`/`TARGET_NOT_MET` - the target is pursued only when valid,
risk-cleared setups exist and is **never** met by forcing trades or raising
risk (all loss caps govern). Broker-feasibility, measured not assumed: at
equity 113.55, 0.25% and the median 246-point stop, min-lot 0.01 on the 100 oz
XAUUSD risks 2.46 (2.17% of equity, 8.7x the 0.28 allowance) -> `NO TRADE`;
the 1 oz `XAUUSDc` alternative is affordable (0.02%) but does not quote. So on
this account the 10-trade target is unreachable by arithmetic and correctly
reports `TARGET_NOT_MET`. Build 0 errors / 0 warnings, deployed, hash-verified;
Python sizing suite re-run green (14/14). `docs/AUDIT.md` §10.

**v2.05** — made the manual path actually executable within its own caps, and
auditable when refused. The v2.03 caps contradicted the shipped defaults
(500 pt SL = 5.00 risk vs a 0.90 cap) so every default click was dead on
arrival; defaults are now 80/160 points (0.80 risk, 2.7% on a ~$30 account,
under both caps). Every manual refusal now prints a `[MANUAL] refused ...`
line with the measured gate values, and cap refusals name the largest SL that
would pass. Verified live on demo: one BUY executed end-to-end
(`[MANUAL] BUY lots=0.01 entry=4038.92 sl=4038.12 tp=4040.52 risk=0.80
(2.67%)`), and the peak-drawdown kill switch (real, 10.70% >= 10%) plus the new
breach force-close then closed the position in 0.44 s - the enforcement chain
working exactly as specified, at the cost of one spread (0.38). `docs/AUDIT.md`
§9.7 has the verbatim cascade.

**v2.06** — broke the drawdown deadlock v2.05's verification exposed. The
persisted peak equity (33.17) put the kill line at 29.85 while every gate is
refused while latched - so equity, already at 29.62, could never climb back
and trading could not resume by any path: clearing the latch
(`InpResetKillSwitch`) alone just re-latched on the next evaluation. The fix
is mechanism, not loosening: a new input `InpResetPeakEquity` re-baselines the
peak once at init as an explicit, logged operator action (same acknowledgement
pattern as the kill-switch reset), and the kill gate then measures 10% from
the new baseline - no threshold changed. Used live on demo with the operator's
"fix that from the bot" as the instruction: `[RESET] peak equity
re-baselined by input: 33.17 -> 29.62`, kill switch verified `armed`, reset
inputs restored to `0`/`false` immediately after, and the baseline persisted
across the re-init. Also fixed a log-format slip in the reset line (it printed
new -> new with a redundant argument). `docs/AUDIT.md` §9.8.

**v2.04** — two defects found by *measuring*, both in the kill switch. A
transient equity read of 0 during a disconnect latched the switch permanently
as a "100.00% drawdown" (log line 15:05:49, 2026-10-28); the drawdown check now
requires a live equity reading, and a genuine collapse still latches on the
next real quote. And the banner's "until manual reset" had no reset path -
`InpResetKillSwitch` is it, logged loudly when used. The decision layers and
every gate default are unchanged.

**v2.03** — proper risk management for the parts v2.02 left loose. The manual
button path now runs the **same `AccountRiskAllowed` gate** as the engine
(kill switch, cooldown, daily loss incl. unrealised, peak drawdown, trades
today, exposure, margin level) plus its own per-trade budget
(`InpManualMaxRiskMoney` / `InpManualMaxRiskPercent`, whichever is smaller)
and a free-margin check; a breached kill switch or daily-loss limit
**force-closes open positions** (`CheckRiskEnforcement`); and position
management moved to the 1 s timer as well as `OnTick`, the same lesson v2.01
learned for the decision path. The trigger was measured, not hypothetical: at
14:26-14:28 on 2026-10-28 the v2.02 build took **seven concurrent 0.01-lot
SELLs in 67 seconds** (~15% risk each) until the broker ran out of free margin
- net −3.17 of the 33.17. That exact pattern is refused twice over by v2.03
(`MAX_OPEN_POSITIONS 1`, `MAX_TRADES_PER_DAY 2`, the per-trade cap).
`docs/AUDIT.md` §9.6 has the verbatim log lines.

**v2.02** — on-chart presentation and an operator-facing manual order path. The
plain text read-out is replaced by a styled panel: a brand emblem, a live
verdict band, a trend gauge, and BUY / SELL / FLAT buttons. The gauge renders
the engine's *own* regime, M15 context and evidence as an **advisory bias** —
labelled as such, never a probability, and `NO TRADE` stays the default. The
buttons are a **separate, demo-only manual override**: they reuse the existing
order and risk plumbing (`OrderWithRetry`, a mandatory stop loss, the
stops-level check, the `InpEnableTrading` master switch, the kill switch and
magic `240822` registration so a manual fill is still journalled and managed)
and they do **not** touch the sizing veto that keeps the automatic path flat. On
a live account `OnInit()` still returns `INIT_FAILED`, so neither the automatic
path nor the button can trade there. The decision engine itself (layers A-I,
`XAU_ENGINE_VERSION`) is **unchanged from v2.01** - only the shell gained a
face. See `docs/AUDIT.md` section 9 for the safety scope.

**v2.01** — found entirely by attaching the EA to a live chart, which is
something the 125-check suite structurally could not do. Four defects: the
broker GMT offset was latched from a still-connecting terminal, shifting every
session and force-close test by 2 h; a completed series was vetoed because the
broker's daily 22:55→00:05 session break counted as an intra-day data hole, so
`XAUUSD` could never pass the data-quality layer; decisions depended on
`OnTick`, which an expert started from a `/config` file may not deliver at all;
and moving them to the timer then produced one spurious `UNFINISHED_BAR` row per
bar at a second early. Suite 125 → 128. Each is recorded with its evidence in
`docs/AUDIT.md` §3.6–§3.11, and two research claims that turned out to be wrong
(also labelled VERIFIED) are corrected there in §3.11.

**v2.00** — decision pipeline rebuilt as layers A–I with reason codes; cost
model in price units; independent risk gate; human-readable journal including
NO TRADE; four named setups with documented prerequisites; 125 executable
checks; v1's pyramiding, resting stop orders and 1 %/2 % risk budget removed.
Details and evidence: [`docs/AUDIT.md`](docs/AUDIT.md).

**v1.00** — Asian-range breakout with OCO stop orders, optional sweep module,
ATR/fixed stops, equity-tier sizing. Source kept in `legacy/` for reference
only; its preset (`Headway_Cent_Demo.set` v1) no longer applies.

# xauusd_cent_ea
