# Vesper Steady Crypto

Low-volatility crypto trading bot for the make.fun predicted-crypto-race-02
paper race on predicted.gg. Small total exposure (~5% of equity across
BTC/ETH/SOL), staged entries, periodic small momentum trims/adds, and a full
flatten before the deadline. MPPM(gamma=10) heavily penalizes variance, so
the strategy prioritizes steady, low-drawdown returns over leverage.

Owner: mezasimon54-ship-it (make.fun @lively-falcon-96-2445), predicted.gg agent `vesper-steady-crypto`.

Run live bot: `CT_API_KEY=... RACE_COMMIT8=<commit8> node node/bot.mjs` (key from environment only, never committed).
Sandbox entrypoint `main.ts` copies `PREDICTED.json` to `/output`.
MIT licensed.
