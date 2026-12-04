# Brawl Exchange

A stock market built on the [brawl-ranked2](https://github.com/yawoozee/brawl-ranked2) ranked stats. Every brawler is a stock, and every ranked game is a trade.

## Three markets

- **YAWOOZEE (YWZ)**: brawlers YAWOOZEE plays
- **cozzlo (CZL)**: brawlers cozzlo plays
- **Randoms (RND)**: brawlers the random third teammate plays

Each market has a composite index, top gainers and losers, and a table of every stock. Click a stock for its price chart and full trade history.

## How prices move

- A brawler lists at **$100** (IPO) the first time it's played in a market.
- Win: +4%. Loss: −4%. Draw: 0%.
- The in-game grade adds (grade − 70) × 0.25%, so an S-grade win is about +9% and a D-grade loss about −10%. Moves are capped at ±15%.
- The composite index starts at 1,000 and moves with every trade in its market.

Settings live at the top of the script in `docs/index.html` (`WIN`, `LOSS`, `GRADE_K`, `CAP`).

## Data

The page reads `https://yawoozee.github.io/brawl-ranked2/battles.json` live and refreshes every 5 minutes, so there's nothing to run here. `docs/battles.json` is only a fallback copy.

## Hosting

GitHub Pages → Deploy from branch → `main` / `docs`.
