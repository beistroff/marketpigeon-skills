# The user's real portfolio

These are the user's REAL trades and money. `pigeon` keeps them in `~/sentinel/real-portfolio.json` on the user's computer; change that file only through the commands below. `pigeon paper` books are simulated money and live elsewhere.

Without the CLI, ask for cash and holdings when a size depends on them, and use the answer for this conversation.

## First time

`pigeon portfolio summary --format telegram` says no starting cash is set. Ask for the cash in USDT and, for each coin, how many and the average buy price. Then:

1. Add it up: starting cash = cash now + what the coins cost. Example: 100 USDT and 50 SOL bought at 80 is 100 + 4,000 = 4,100.
2. Show the sums and wait for a yes.
3. `pigeon portfolio baseline --usdt 4100`
4. For each coin: `pigeon trade add --side buy --symbol SOL --qty 50 --price 80 --note "opening position"`
5. Run the summary again. Done when it shows the user's own cash and every coin.

## "I bought / sold ..."

`pigeon trade add --side sell --symbol SOL --qty 10 --price 95 --format telegram`, and reply with the line it prints.

- Save only a trade the user says they made. An idea or a plan is not a trade.
- Ask for a missing quantity or price. When a price is far from the market, repeat it and wait for a yes.
- A deposit or withdrawal changes the starting cash: confirm the new total, then `pigeon portfolio baseline --usdt N --replace`.
- After `{"error": ...}` nothing was saved: tell the user what it says.

## Lessons

`~/sentinel/lessons_learned.md`, real trades only.

When a sell closes a position, first compare the result with the two easy choices over the same days: holding cash (0 %) and holding BTC (`pigeon market candles BTC --tf 1d --limit 60`). Then offer the user one line:

```text
2026-05-06 SOL +4.8 % in 6 days, BTC +6.1 %: a win, but holding BTC paid more.
```

One trade is an observation. Call it a lesson when three trades show the same thing.
