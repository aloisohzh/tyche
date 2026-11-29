# tyche

A strategy-agnostic paper-trading desk for the **Moomoo x Qoder AI Agent Paper Trading Challenge**.

tyche splits trading into two layers. The strategy layer turns market data into target weights and
order intents for ETF rotation, tactical stocks, long options, and intraday scalps. The platform layer
is strategy-independent: a deterministic Python core owns data, order construction, risk, and local
execution. Qoder Cloud Agents synthesize research, critique plans, and carry the executor's exact
kernel-approved order list to the paper broker. They do not size orders or change their terms.

> Paper trading only. The agent refuses live accounts by policy and is not investment advice.

> **Current state (29 Nov 2026):** Tyche is an operator-supervised paper-trading desk. Four Managed
> cloud agents support research, critique, and exact-list paper execution. The desk supports standing
> approvals, Telegram proposal approval, direct approved exits, manual-order receipt repair, and
> pre-armed sell-only exit notes. A local dashboard and a private hosted site show positions, orders,
> runs, strategy scores, and schedule state. Both cloud cards are **paused**, so no scheduled cloud
> trading is live.
>
> The latest verified close is 27 Nov: **$99,740.83** total assets, **$89,977.83** cash, and **100 KO
> shares** still open under their swing plan. The test suite collects **923 tests**; on 29 Nov, 921
> passed and two failed. The failures and other open limits are listed under [Known limits](#known-limits).
> Status history and detailed open work are recorded in the [product changelog](documentation/CHANGELOG.md),
> [PRD](documentation/PRD.md), [playbook roster](playbook/INDEX.yaml), and
> [risk card](docs/risk-card.md).

## Why this design

Judging weights risk-adjusted return (25%), Qoder usage (30%), strategy and
risk design (30%), and reusability/documentation (15%). The architecture is
built for those weights:

- **Risk-adjusted return**: the reference strategy is low-turnover,
  volatility-targeted rotation with regime sleeves, and every strategy trades
  through the same hard risk kernel.
- **Qoder usage**: scheduled Cloud Agent runs produce a daily brief, a
  pre-trade critique, and an end-of-day report, all journaled.
- **Strategy and risk design**: every rule is explicit, configurable, tested,
  and documented in [DESIGN.md](DESIGN.md) and the ADRs; strategies inherit
  the shared risk policy instead of reimplementing it.
- **Reusability**: typed interfaces, a broker adapter, config-driven universe
  and policy, and synthetic demo data so anyone can run it without
  credentials. A new strategy reuses the entire pipeline.

## Strategies

tyche is built around a strategy layer rather than a single trading idea. A strategy reads market data
plus YAML configuration and emits target weights and order intents; everything downstream is shared.
The current roster is in [playbook/README.md](playbook/README.md) and [playbook/INDEX.yaml](playbook/INDEX.yaml).

| Lane | What it does | Current state |
| --- | --- | --- |
| **PB-001** | Regime-aware, volatility-targeted rotation across 11 ETFs | Live ballast lane, capped at 25% |
| **PB-002** | Long tactical stocks with swing holds, stops, targets, and resting entries | Live, unvalidated; 25% lane cap and 20% per-name cap |
| **PB-003** | One standard long call or put on a tactical name | Experimental paper test; one round-trip completed, authorized entry window ended 27 Nov |
| **PB-004** | Intraday momentum scalps on AMD, AVGO, MU, and SMH | Enabled through 30 Nov; 15-minute checks, no overnight holds |
| **PB-005** | Defined-risk option vertical | Parked; spreads conflict with the single-leg-only policy |
| **PB-006** | Sector rotation heat | Planned; no code, config, or backtest yet |
| **PB-007** | Fibonacci pullback | Disabled after a failed backtest |

No strategy is validated. The rotation is low-volatility ballast, not a claim of edge. The first option
trade proves the plumbing, not profitability.

- **Adding a strategy**: one playbook md, one `config/strategies/pb-xxx.yaml`
  (id, enabled, parameters - the thesis link goes in `playbook/INDEX.yaml`, never in the frozen
  file), and one module registered in `src/tyche/strategies/` keeping `OrderIntent` as the output, so
  the risk kernel, turnover budget, order construction, broker adapter, journal, and
  LLM perimeter apply unchanged (ADR 0014). Each lane's rules hash is frozen independently from the
  file named in `PLAYBOOK_LANES` (`src/tyche/config.py`); an id that resolves to no file is a build
  failure, not a silent block. Generalizing the strategy contract is tracked in
  [DESIGN.md §12](DESIGN.md#12-open-work).

## Quick start (no Moomoo account needed)

Use Python 3.13 (see `.python-version`). `.venv` is the only supported kernel
environment; the optional research venv is regenerable and never used by the kernel.

```bash
python -m venv .venv
source .venv/Scripts/activate        # Windows Git Bash
pip install -e ".[dev]" -c constraints.txt

python scripts/make_demo_data.py
tyche doctor
tyche plan --prices data/demo_prices.csv --as-of 2026-11-16 \
  --account data/demo_account.json
tyche journal-verify
```

The plan command writes `plans/<date>-plan.json` and `.md`, prints approved and
blocked orders, and appends a hash-chained event to `journal/events.jsonl`.

## Commands

| Command | Purpose |
| --- | --- |
| `tyche doctor` | Validate config, Moomoo CLI, skills, and journal |
| `tyche fetch [symbols...]` | Fetch daily closes through `moomoo kline` |
| `tyche plan --prices ... [--as-of ...] [--account ...]` | Compute targets, build orders, run risk kernel |
| `tyche execute --plan ... --account-id SIM-... [--yes]` | Re-validate and submit approved paper orders |
| `tyche cycle --dir ... [--record]` | Run the whole paper cycle from saved broker reads; dry-run unless `--record` |
| `tyche exit-now ...` | Submit an operator-approved same-day exit under the kernel's checks |
| `tyche record-order <event-json>` | Journal a hand-entered broker order with its setup fingerprint |
| `tyche sync-receipts --orders ... [--record]` | Repair the journal from the broker's order list; dry-run by default |
| `tyche propose-envelope --account ...` | Draft a same-day, sell-only exit note for the operator to arm |
| `tyche approve-telegram <proposals.json>` | Journal numbered Telegram approvals with their exact order blocks |
| `tyche accounts` | List simulated Moomoo accounts |
| `tyche quote US.SPY US.QQQ` | Read-only quotes through the Moomoo CLI |
| `tyche journal-verify` | Verify the audit journal hash chain |
| `tyche halt-status --json` | Report the effective kill-switch state across both flags |
| `tyche strategies [--json]` | Show which playbook lanes are live, what decides each one, and its frozen rules hash |
| `tyche rules-freeze [--record --reason "..."]` | Freeze provenance: compare each lane's rules bytes, the hash its playbook declares and the hash the journal last holds. Check-only without `--record`; a lane whose document disagrees blocks the whole run; exit `1` is drift, `2` could not judge ([ADR 0014](docs/adr/0014-per-strategy-isolation.md)) |
| `tyche calendar-check` | Compare the pinned NYSE calendar with the exchange page and alert on drift |
| `tyche monitor tick --quotes ... --journal ... [--record]` | Level 0 protection check: read a book, a quote file and the journal, then journal `monitor.breach` / `.clear` / `.heartbeat`. Writes nothing without `--record` and never submits anything ([runbook](docs/runbooks/intraday-protection-monitor.md)) |
| `tyche expectancy` | Report fee-net trade expectancy and unattributed fills from the journal |
| `tyche performance report [--journal ...] [--feed ...] [--prices ...] [--out ...]` | Fee-net performance pack from the record: daily marks against a SPY buy-and-hold baseline, vol, Sharpe (with n), max drawdown, orders vs the 200 cap, rejection log, modelled fees vs cash. Deterministic; verifies the chain first ([docs/performance](docs/performance/README.md)) |
| `python dashboard/server.py` | Local operator desk on <http://127.0.0.1:8765> (loopback only, no auth) |

## Layout

```text
documentation/   the product description: PRD (status per capability), architecture, changelog
config/          universe, risk policy and the tactical/scalp lanes (YAML);
                 strategies/ holds one frozen yaml per playbook id
playbook/        one thesis file per setup + INDEX.yaml roster; agent-loadable
src/tyche/
  config.py      typed, validated configuration
  models.py      domain models and enums
  strategies/    registry + one module per algorithm (rotation.py is the reference)
  risk.py        deterministic pre-trade risk kernel
  journal.py     SHA-256 hash-chained JSONL audit log
  broker/        broker protocol, in-memory paper broker, Moomoo CLI + MCP adapters
  cli.py         Typer entry point
dashboard/       local desk server + static UI (the authored copy)
desk-site/       the hosted site: web/ is exported from dashboard/ by scripts/export_dashboard.py,
                 functions/ is authored here, and web/data/*.json is the feed the site serves (L-039)
scripts/         cloud agent deploys, price/feed fetches, dashboard and site exports
tests/           unit and end-to-end tests
docs/            ADRs, lessons, runbooks, validation, performance, competition, reviews
                 (index: docs/README.md)
archive/         superseded artifacts, one MANIFEST.md row each
runs/  journal/  plans/  reports/    runtime evidence and scratch, gitignored
```

## Safety model

- Only paper accounts are accepted. The guard is an **allowlist** conjunction: `env == paper`,
  id in `account_allowlist` (real ids injected from vault/env, never committed), and for non-demo
  sources `account_type ∈ {1,2}` ∧ `market_id == 100` verified against the sim account list.
- Long only. Shorting, oversells, and option spreads are rejected.
- Hard caps: 95% gross, 40% per position (target ≤38%), 100 positions, 5% minimum cash, 30% per order,
  $1.00 minimum price. Internal order budget is 120/day (competition ceiling 200).
- Strategy caps: PB-001 25%; PB-002 25% per lane and 20% per name; PB-004 5% notional per trade;
  PB-003 1.5% of NAV in premium per trade and 5% aggregate premium.
- Freshness: quotes and account snapshots must be at most 15 minutes old, a reserved order must be
  submitted within 10 minutes, and NAV must reconcile within 0.5%.
- Drawdown control: 4% soft (buy quantities halved), 6% hard (buys blocked).
- Daily loss limit 2.5%; daily turnover 300% of NAV on the buy side.
- Every verdict, plan, and execution is appended to the audit journal.
- The paper broker supports Limit and Market DAY orders only. Protective stops are synthetic, and a
  swing exit must be re-armed at the first run of each session.

Product scope, per-capability status and the open defect list are in [documentation/PRD.md](documentation/PRD.md); how the system is wired is in [documentation/architecture.md](documentation/architecture.md).

See [config/risk.yaml](config/risk.yaml), [config/universe.yaml](config/universe.yaml), and the
[ADRs](docs/adr/) for the current policy, and [docs/runbooks/operations.md](docs/runbooks/operations.md)
for setup and the daily runbook. [DESIGN.md](DESIGN.md) is the v0.1 baseline.

## Status

- [x] Config-driven universe, strategy switches, and risk policy
- [x] Four paper-trading lanes: ETF rotation, tactical stocks, long options, and intraday scalps
- [x] Signals, regime detection, volatility targeting, sleeve allocation, and swing holds
- [x] Risk kernel with tests for every invariant
- [x] Moomoo CLI adapter, MCP execution path, and in-memory paper broker
- [x] Trade plans (JSON + Markdown) and hash-chained journal
- [x] Synthetic demo data and end-to-end test
- [x] Order execution with pre-flight revalidation and receipts
- [x] Four Managed cloud agents and two deployed cloud cards (currently paused)
- [x] Standing approvals, Telegram proposal approval, direct exits, and manual receipt repair
- [x] Pre-armed sell-only exit notes and a Level 0 protection tick (not scheduled)
- [x] Local operator dashboard and private hosted site
- [x] Fee-net performance, expectancy, strategy scores, and broker reconciliation reports
- [ ] Scheduled protection monitoring and broker-native stops or GTC orders
- [ ] Backtest harness with costs and walk-forward validation
- [ ] General strategy protocol, plug-in registry, and strategy-agnostic plan schema
- [ ] PB-006 sector rotation implementation

## Known limits

- **No strategy is validated.** PB-003 completed one option round-trip as a plumbing check. PB-004's
  authorized window ends 30 Nov. PB-007 is disabled after a failed backtest.
- **No scheduled cloud trading is live.** Both cloud cards are paused. Their last scheduled runs were
  on 24 Nov, and the final desk attempt failed because no cloud credit was available.
- **Protection is synthetic.** The broker has no stop or GTC order. A resting take-profit locks its lot,
  PB-001's computed stop is not journaled, and PB-004's 15-minute checks can overshoot a stop between runs.
  See [docs/risk-card.md](docs/risk-card.md) and the
  [protection runbook](docs/runbooks/intraday-protection-monitor.md).
- **One cash and fee gap remains.** The 25 Nov reconciliation has an unresolved **2.105** residual.
  Exact broker fees are unavailable, so the report does not call that day reconciled. Evidence is in
  [docs/performance/2026-11-25-eod/reconcile.json](docs/performance/2026-11-25-eod/reconcile.json).
- **Hosted verification is incomplete.** The private site is published, but signed-in runtime controls
  still need an operator browser check, and its fallback feed can be stale.
- **Two tests fail.** The full suite collected 923 tests on 29 Nov: 921 passed and two failed. The open
  failures are a Windows path-separator assertion in
  [tests/test_cycle.py](tests/test_cycle.py) and a legacy option-fill attribution assertion in
  [tests/test_tactical.py](tests/test_tactical.py).
- **Some detailed docs lag the code.** The [PRD](documentation/PRD.md) still has known roster and version
  drift. The [changelog](documentation/CHANGELOG.md) and current config files record the newer state.
