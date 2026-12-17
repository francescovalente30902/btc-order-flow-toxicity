# Order-Flow Toxicity in Bitcoin

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/francescovalente30902/btc-order-flow-toxicity/blob/main/btc_toxicity.ipynb)

**Self-excitation and the value of speed for market makers**: a study of one year of Binance BTCUSDT perpetual futures tick data (333 days, 570 million trade records). It uses strict walk-forward validation: 43 out-of-sample weeks.

A market maker loses money to better-informed traders. This project asks three questions:
1. How should *toxic* order flow be measured?
2. How does it arrive?
3. What would it take for a market maker to step out of its way?

| | |
|---|---|
| `btc_toxicity.ipynb` | The whole analysis in one notebook, from public data to every number, table and figure of the paper. It runs on Google Colab. |
| `paper/main.pdf` | The paper (11 pages). |
| `paper/` | LaTeX source. `generated/` and `figures/` are written by the notebook. |
| `requirements.txt`, `LICENSE` | Python dependencies; MIT license. |

## Main findings

- **VPIN adds nothing.** The standard toxicity gauge does not improve 30-minute forecasts of volatility or adverse selection beyond past volume and volatility (baseline out-of-sample R² 0.74 for volatility). Adding VPIN changes R² by about 0, and improves it in only about half of the weeks.
- **Toxic bursts have a clear signature** (below: average paths around 415 bursts per day, all test weeks). A burst is a cluster of unusually large taker orders; it is toxic if the price then moves in its direction by more than a typical minute's move. Toxic bursts move the price +16 bps permanently. Benign bursts chase a past move and then lose 3 bps.

  ![Event study](paper/figures/event_study.png)
- **Toxicity is self-exciting.** A bivariate Hawkes process beats a Poisson process in 100% of test weeks. A toxic burst triggers 0.58 benign follow-up bursts, while a benign burst triggers only 0.06 toxic ones. The asymmetry persists (0.14 against 0.03) among bursts more than 60 s apart, so it is not an artefact of overlapping markout windows.
- **Speed is worth a lot to a market maker, but public data are not enough.**
  - Withdrawing quotes after truly toxic bursts would raise the maker's profit per dollar quoted by +1.04 bps if it decided after 1 ms, against an average loss of 0.66 bps.
  - Speed also lowers the accuracy needed to break even, from an AUC of 0.85 (10 s) to 0.60 (1 ms).
  - A classifier on public trades reaches 0.76 at 10 s and 0.60 at 1 ms: almost at break-even at the shortest delay, but no feasible rule is profitable. Gradient-boosted trees do no better than logistic regression.

  ![Value of speed](paper/figures/speed.png)

- **Following bursts as a taker** earns less than 1 bp per trade before fees.

## Run it

**Colab.** Open `btc_toxicity.ipynb` in [Google Colab](https://colab.research.google.com/) (click the badge above) and choose *Runtime → Run all*.
- The full year downloads about 20 GB of daily trade files from [data.binance.vision](https://data.binance.vision), each checked against its SHA-256 checksum. It keeps about 1.6 GB of reduced data and takes one to two hours.
- Set `QUICK = True` in the first code cell for a six-week test, about 10 minutes.

**Locally.**
```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute btc_toxicity.ipynb
```
Downloads are resumable: days already reduced in `data/` are skipped.

**Paper.**
```bash
cd paper && latexmk -pdf main.tex
```

## How it works

1. **Reduction.** Each day of trades becomes:
   - one-second bars;
   - the day's largest parent orders;
   - the market maker's running P&L and volume on each side of the book, at the instants the analysis needs.

   Any set of quote withdrawals can then be valued exactly, as differences of running totals.
2. **Bursts and labels.** The threshold for unusual orders comes from the 28-day training window. Toxicity is defined by the 60-second markout relative to recent volatility.
3. **VPIN.** Volume clock. Out-of-sample incremental R² against a baseline of volume and volatility.
4. **Hawkes.** Bivariate exponential-kernel Hawkes process (benign/toxic), fitted by maximum likelihood with analytic gradients. Out-of-sample log-likelihood compared with a Poisson process.
5. **Market maker.**
   - A logistic classifier decides 1 ms to 10 s after each burst; gradient-boosted trees serve as a robustness check.
   - The *break-even AUC* comes from hypothetical scores p̂ + λy.
   - A taker variant follows bursts instead of avoiding them.

Built-in checks run every time:
- running totals must agree across days and with the bars;
- interval merging is tested against brute force;
- the Hawkes estimator must recover known parameters from simulated data.

## Assumptions and limitations

- Prices are trade prices; historical quotes are not public.
- Parent orders are approximated by same-millisecond, same-side records.
- Toxicity is defined ex post.
- The market maker is stylized: it gets a fixed share of all passive volume and has no queue or inventory constraints.
- Times are exchange times, so the millisecond results are upper bounds for a maker on the public feed.

The paper discusses each of these.

## Citation

> Valente, F. (2026). *Order-Flow Toxicity in Bitcoin: Self-Excitation and the Value of Speed for Market Makers.* Working paper. https://github.com/francescovalente30902/btc-order-flow-toxicity

Data: Binance public market data. This repository is for research and education only; it is not investment advice.
