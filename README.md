# Wavelet Coherence Crypto Risk

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Tests](https://img.shields.io/badge/tests-6%20py%20%2F%205%20node-brightgreen)

A research pipeline for multi-scale analysis of correlation risk in a crypto
portfolio: we collect market data, build a panel of log-returns, then move to
wavelet coherence, lead-lag phases, and stress VaR/ES.

In short. I wanted to understand how the connectedness of assets in a crypto
portfolio changes simultaneously across time and across investment horizon. It
turns out that in a crisis diversification breaks down across all horizons at
once. From this I build a stress correlation matrix for risk metrics: the rise
in average correlation from 0.59 to 0.89 by itself adds about +16% to the
portfolio's daily VaR even without any increase in volatility.

![BTC-ETH wavelet coherence](figures/02_wtc_BTC_ETH.png)

*The main map: coherence BTC↔ETH across time (X) and across horizons (Y, days).
Black contour - 95% significance against AR(1) noise; hatching - cone of
influence; red markers - stress episodes (COVID, Terra, 3AC, FTX, USDC/SVB). In
crises, significant connectedness covers all horizons at once.*

Reproduce in a single command (Phases 0-4, from cache - seconds):

```bash
python3 -m src.run_all              # TradingView cache; --live for fresh data
```

Fast scientific regression tests (phase sign, SWT Parseval and iswt):

```bash
python3 -m unittest discover -s tests
```

## Status

Done so far:

- Phase 0: data loading, preprocessing and sanity statistics.
- Phase 1: benchmark - rolling correlation (30/90/250 windows), two-step
  DCC(1,1)-GARCH (Engle 2002), average pairwise portfolio correlation and a
  summary by episode (`src/benchmark.py`, `notebooks/01_benchmark.ipynb`,
  `results/phase1_corr_by_episode.csv`, `figures/01_*.png`).
- Phase 2 (core): Morlet wavelet coherence (ω₀=6) with cone of influence and
  Monte Carlo significance against AR(1) surrogates (500 pairs; pointwise
  95% contour), maps for BTC↔ETH/SOL/NASDAQ/GOLD with phase arrows,
  summaries of significant connectedness by pair and by episode
  (`src/wavelet.py`, `src/plots.py`, `src/run_phase2.py`,
  `notebooks/02_wavelet_core.ipynb`, `figures/02_wtc_*.png`,
  `results/phase2_sig_share.csv`, `results/phase2_episode_sig_share.csv`).
  Computation cache - `data/processed/wavelet/`.
- Phase 3: lead-lag via phases - circular aggregation of phases in significant
  zones by band (2-8d / 8-32d / 32-128d), converted to lead days; the sign
  convention is verified by a unit test on synthetic data with a known lag
  (+45° → +4.3d for a true +4d). Storylines: BTC↔alts (in-phase, lags are
  fractions of a day), BTC↔NASDAQ (common macro driver, no persistent leader),
  USDC→DAI during the depeg
  (`notebooks/03_phase_leadlag.ipynb`, `figures/03_wtc_USDC_DAI.png`).
- Phase 4 (bridge to risk): scale-dependent VaR/ES via SWT decomposition (db4,
  6 levels; Parseval = 1.000, iswt invertibility verified), a stress
  correlation matrix by episode vs calm windows, a "calm vols ×
  stress correlations" hybrid, an early connectedness indicator
  (`src/risk.py`, `notebooks/04_risk_bridge.ipynb`,
  `results/var_es_table.csv`, `results/phase4_scale_var.csv`,
  `results/phase4_indicator_check.csv`, `figures/04_*.png`).
- TradingView collector on `@mathieuc/tradingview`.
- Ticker search, TradingView technical-analysis snapshot, historical OHLCV,
  realtime JSONL stream, spread monitoring, alert hooks, indicator export,
  fake/real replay, private indicators and drawings.
- Synthetic fallback for offline development.

## Key results

**Phase 2 - connectedness gradient** (share of significant cells inside the COI):
BTC-ETH **83%** > BTC-SOL **60%** > BTC-NASDAQ **14%** > BTC-GOLD **7%**;
in stress episodes within crypto the share moves toward ~100% across all
horizons (in the FTX window BTC-ETH is 1.00) - a formal confirmation that
diversification evaporates in a crisis. For comparability with macro pairs these
headline estimates, including BTC-ETH, use a single calendar of traditional
trading days; the crypto-only analysis on the full 24/7 calendar starts with
`python3 -m src.run_phase0 --mode crypto`.

**Phase 4 - the price of evaporated diversification** (daily VaR95 of a
BTC 35 / ETH 25 / SOL 15 / BNB 15 / XRP 10 portfolio):

| Regime | vol/day | VaR95 | ES95 |
|---|---|---|---|
| Calm | 4.2% | 6.9% | 8.7% |
| Hybrid: calm vols × stress correlations | 4.9% | **8.0%** | 10.1% |
| Stress (vols + correlations) | 7.8% | 12.8% | 16.0% |

Average pairwise correlation 0.59 → 0.89; the pure correlation effect is
**+16% to VaR at unchanged volatilities**. 53% of the portfolio's variance lives
in the 2-4 day band. Empirical quantiles under stress are heavier than normal
(empVaR95 18.1% vs 12.8%) - the normal approximation understates risk in a
crisis. Early indicator (average coherence 8-32d, a single pre-specified
configuration): P(drawdown | signal) = 26% vs a base rate of 11%, lift 2.36.

**Stretch - full portfolio coherence matrix** (`src/coherence_matrix.py`,
`figures/05_coherence_matrix.png`): average R² inside the COI for all 55 pairs,
calm vs stress. Crypto block 0.53 → 0.68, macro block (SP500-NASDAQ) is stable,
USDC-DAI flares only during the depeg - a network view of contagion.

## Method (brief)

Continuous wavelet transform with a complex Morlet (ω₀ = 6):
`W_x(s,τ)` decomposes the series across time and scale. Cross-wavelet
`W_xy = W_x · W_y*`; **coherence** - local correlation in the
time×frequency plane, normalized to [0, 1]:

```
R²(s,τ) = |S(s⁻¹ W_xy)|² / ( S(s⁻¹|W_x|²) · S(s⁻¹|W_y|²) )
```

The phase difference `φ = atan2(Im W_xy, Re W_xy)` gives lead-lag (φ > 0 ⇒ X
leads Y; conversion to days: `lag = φ/(2π)·period`). Two mandatory elements:
the **cone of influence** (we do not interpret beyond the edges of the series)
and **Monte Carlo significance** against AR(1) surrogates (500 pairs, pointwise
95% contour, pooling of the null distribution inside the COI). Bridge to risk:
SWT decomposition of the portfolio return by band (scale-dependent VaR/ES) +
covariance over stress windows vs calm ones.

## Methodological caveats

- The significance contour is a *pointwise* (per-pixel) test at the 95% level;
  under the null, false positives cluster into blobs, so we do not interpret
  isolated small islands outside episodes (area-wise correction - Maraun &
  Kurths, 2004 - is on the improvement list). Calibration checked: on clean
  AR(1) pairs the share of significant cells is ≈ 5.7% against a nominal 5%.
- Phase ≠ causality: lead-lag is consistent with a common driver of different
  speed.
- The stress covariance is estimated on ~60-70 days for 5 assets - noisy; this
  is the price of an event-based definition of stress.
- Because SOL was listed late, the Phase 4 portfolio calculations start from
  Aug-2021 (the COVID episode is not included in them, but is included in the
  Phase 2 maps).
- The main pipeline uses `mode="trading_days"` for a single time axis for crypto
  and macro: weekend crypto bars are excluded even for BTC-ETH. For a separate
  crypto-only study, rebuild Phase 0 with `--mode crypto`; that mode cannot be
  used for conclusions about crypto↔macro due to weekend forward-fill.
- Parametric VaR/ES deliberately use a normal distribution - the table compares
  *correlation regimes* at a fixed distribution; the empirical figures are shown
  alongside.

## Installation

Python:

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements-lock.txt
```

The reference environment is pinned for Python 3.14: direct dependencies are in
`requirements.txt` and `environment.yml`, the full transitive lock is in
`requirements-lock.txt`. After a deliberate dependency update, run
`python3 -m unittest discover -s tests`.

Node.js:

```bash
npm install
```

Optional TradingView authentication:

```bash
install -m 600 .env.example .env
```

Fill in `TV_SESSION` and `TV_SIGNATURE` from your own TradingView account
cookies if you need account-only features: invite-only/private indicators, real
replay, private layouts or premium/custom timeframes. These cookies are
equivalent to a password: do not add a filled-in `.env` to archives, and revoke
active TradingView sessions after any possible disclosure.

## Phase 0

Fresh pull from TradingView and rebuild of returns:

```bash
python3 -m src.run_phase0 --live
```

Use an already downloaded TradingView CSV:

```bash
python3 -m src.run_phase0 --source tradingview
```

Force synthetic data:

```bash
python3 -m src.run_phase0 --synthetic
```

Artifacts:

- `data/raw/tradingview/prices.csv`
- `data/raw/tradingview/<ALIAS>.csv`
- `data/raw/tradingview/metadata.json`
- `data/processed/prices.parquet`
- `data/processed/returns.parquet`
- `results/phase0_sanity.csv`

By default `--dropna all` keeps the full panel and leaves `NaN` where an asset
was not yet trading. `--dropna any` is only needed for complete-case
experiments.

## TradingView CLI

The whole research universe:

```bash
npm run tv -- history-all --start 2019-01-01
```

A single market:

```bash
npm run tv -- history --symbol BTC --start 2019-01-01 --output data/raw/tradingview/BTC.csv
```

Search for markets and indicators:

```bash
npm run tv -- search --market BTCUSDT --type crypto
npm run tv -- search --indicator RSI
```

TradingView technical-analysis aggregator:

```bash
npm run tv -- ta --symbol BTC
```

Realtime stream:

```bash
npm run tv -- live --symbols BTC,ETH --duration 10
```

Spreads for arbitrage diagnostics:

```bash
npm run tv -- spread --symbols BINANCE:BTCUSDT,COINBASE:BTCUSD --duration 10
```

Export of Pine/built-in indicators. Some indicators require account cookies
because TradingView applies study/subscription limits:

```bash
npm run tv -- indicator --id "STD;RSI" --symbol BTC --range 500
npm run tv -- indicator --id "Volume@tv-basicstudies-241" --builtin --symbol BTC
```

Fake replay:

```bash
npm run tv -- replay --symbol BTC --timeframe 60 --start 2026-06-01 --count 24
```

Real TradingView replay requires account cookies:

```bash
npm run tv -- replay --real --symbol BTC --timeframe 60 --start 2026-06-01 --count 24
```

Private indicators and drawings require account cookies:

```bash
npm run tv -- private
npm run tv -- drawings --layout <layout-id>
```

Telegram/Discord threshold alert:

```bash
npm run tv -- alert --symbol BTC --above 100000
```

## Data Universe

Aliases are defined in `tradingview/config.js` and `src/config.py`:

| Alias | TradingView symbol |
|---|---|
| BTC | `BINANCE:BTCUSDT` |
| ETH | `BINANCE:ETHUSDT` |
| SOL | `BINANCE:SOLUSDT` |
| BNB | `BINANCE:BNBUSDT` |
| XRP | `BINANCE:XRPUSDT` |
| USDC | `BINANCE:USDCUSDT` |
| DAI | `KRAKEN:DAIUSDT` |
| SP500 | `SP:SPX` |
| NASDAQ | `NASDAQ:IXIC` |
| GOLD | `AMEX:GLD` |
| DXY | `TVC:DXY` |

## Important

`@mathieuc/tradingview` is an unofficial client: it talks to TradingView like a
browser client over WebSocket. Public quotes work without authentication, but
account-only and premium-only features still depend on your account's access and
TradingView's current limits.

## Repository structure

```
src/
├── config.py            # assets, episode windows, wavelet and risk parameters
├── data_loader.py       # TradingView / legacy / synthetic + cache
├── preprocess.py        # log-returns, 24/7 calendar, cleaning
├── benchmark.py         # Phase 1: rolling corr, DCC-GARCH
├── wavelet.py           # Phase 2-3: WTC, MC significance, COI, phases
├── plots.py             # coherence maps (Grinsted style)
├── risk.py              # Phase 4: scale VaR, stress matrix, indicator
├── coherence_matrix.py  # stretch: full connectedness matrix
├── run_phase0.py / run_phase2.py / run_all.py
notebooks/               # 00_data, 01_benchmark, 02_wavelet_core,
                         # 03_phase_leadlag, 04_risk_bridge (all executed)
figures/  results/  data/{raw,processed}/  tradingview/
```

## References

- Grinsted, A., Moore, J. C., Jevrejeva, S. (2004). *Application of the cross
  wavelet transform and wavelet coherence to geophysical time series.*
  Nonlinear Processes in Geophysics 11, 561-566.
- Torrence, C., Compo, G. P. (1998). *A Practical Guide to Wavelet Analysis.*
  Bull. Amer. Meteor. Soc. 79, 61-78.
- Engle, R. (2002). *Dynamic Conditional Correlation.* JBES 20(3), 339-350.
- Maraun, D., Kurths, J. (2004). *Cross wavelet analysis: significance testing
  and pitfalls.* Nonlinear Processes in Geophysics 11, 505-514.

## Disclaimer

This is research code written for myself. Nothing in the repository constitutes
investment advice. The numbers in the README are obtained on historical data
from a specific window and depend on the choice of episodes, windows and wavelet
parameters; reproducibility is guaranteed, but nothing extrapolates beyond the
sample.

## How to cite

If the code or results were useful:

```bibtex
@misc{povarov2026wavelet,
  author = {Povarov, Fedor},
  title  = {Wavelet Coherence Crypto Risk},
  year   = {2026},
  url    = {https://github.com/povarovf-star/wavelet-coherence-crypto-risk}
}
```

## License

MIT, see [LICENSE](LICENSE).
