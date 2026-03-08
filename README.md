# WTI Options Portfolio: Full Greek P&L Attribution

This project looks at a portfolio of WTI crude oil options on NYMEX CL futures.

The main goal is to break down the portfolio’s daily profit and loss using the main option Greeks. In simple words, I wanted to show **why** the portfolio made or lost money, not just how much it made or lost.

## What this project does

This project:

- prices a portfolio of WTI futures options
- computes the main Greeks for each position
- builds a full Greek P&L attribution framework
- shows how portfolio risk changes as WTI moves across different price levels
- compares actual P&L to Greek-attributed P&L under a shock scenario
- explains where the Greek approximation works well and where it starts to break

## Greeks covered

The P&L attribution uses:

- **Delta** – price direction exposure
- **Gamma** – curvature / how delta changes
- **Vega** – sensitivity to implied volatility
- **Vanna** – interaction between spot and volatility
- **Theta** – time decay

## Portfolio setup

The portfolio has 3 option positions on WTI futures:

- a long put
- a short put
- a short call

The analysis is built around a current WTI futures price of **$73/bbl** and looks at how the book behaves across a wider futures range of **$50 to $100/bbl**.

## Model and approach

I used **R** and the **RTL** package to price the futures options.

Greeks are computed **numerically** using finite differences instead of just plugging in closed-form values. That makes the project more useful from a real risk desk point of view, because it shows how sensitivities can be built and checked step by step.

I also scale the Greeks into **dollar terms** so the output is easier to interpret from a portfolio management perspective.

## What’s included

This repo includes work on:

- individual position Greeks
- portfolio Greeks
- mark-to-market profile
- portfolio gamma profile
- Greek ladders across the futures price strip
- shock scenario P&L attribution
- discussion of where the approximation breaks down for large moves

## Key takeaway

One of the big ideas in this project is that local Greek approximations are useful for small moves, but they can start to miss a lot when the market jumps hard.

That matters a lot in energy markets. In a geopolitical shock, both price and implied volatility can move fast at the same time, so terms like **Vanna** become much more important than people sometimes expect.

## Why this matters

This is the kind of risk work a real trading desk would care about.

It is not just about pricing options. It is about understanding:

- where the book is exposed
- which position is driving the risk
- how often hedges may need to be rebalanced
- why the desk made or lost money on a given move

## Tools used

- **R**
- **RTL**
- **ggplot2**
- **dplyr**
- **gt**

## Files

You can update this part to match your repo exactly, but something like this works:

- `project.qmd` – main Quarto file with the full analysis
- `README.md` – project overview
- `mental_models.txt` – notes, logic, and pseudocode
- `figures/` – plots used in the project output

## How to run

1. Open the project in RStudio
2. Make sure the required packages are installed
3. Render the Quarto file
4. Review the tables, plots, and written discussion

## Final note

This project is basically a full walkthrough of how to explain option portfolio P&L in a more realistic way. It goes beyond basic delta-gamma thinking and shows why higher-order effects matter when the market move is large.

---

**Author:** Shuja Ali
