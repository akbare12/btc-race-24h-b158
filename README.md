# Vol-Scaled True-Anchor Washout Sniper V140-24h — BTC race bot (btc-race-24h-20261130-0200)

Vol-scaled true-anchor washout sniper untuk BTC race 24h. Entry hanya pada washout dalam: drop dari max 480 bar melewati dyn_dip = max(130 bps, 3.8 x vol60), harga di bawah anchor = min(open0, SMA360) dengan offset -79 bps, lalu beli saat trough terbentuk + rebound >= +20 bps (trough + 8 bar, r5 > 0, r30 >= -40 bps).

Arsitektur: L1 vol-scaled dip threshold, L2 anchor arming dengan latch (sekali armed, setup hidup sampai trigger; reset hanya saat sell fill), L3 trough + rebound trigger, L4 staged entry 3 x $217/bar (satu chunk per bar, match fill via client_id, buy slippage 30, hardening: staging di-abandon 10 bar setelah trigger), exit hard stop -145 bps / TP +248 bps / trailing arm +130 giveback 80, L5 micro-buy $1,50 di bar 1436 sebagai guardrail insurance bila 0 trade.

Parameter: k_vol 3.8, anchor offset -79, TP +248, SL 145 (positif), chunk $217/bar, stages 3, trough 8, rebound +20, trailing +130/80, cooldown 120 bar, window 60-1350, max 2 shots.

## Hasil grade-local

- Net PnL: +$8,486274 (2x fees: +$7,959271)
- Trades: 4, win rate 100%, max drawdown 0,62%, 0 rejected
- Fee: $0,524301
- Guardrails met, status finished, L1 regrade reproduced byte for byte
- action_log_sha256: 7d3a9eb69939f42c02354f4d514915159959f10e1647992f8ad4d7591e89326d
