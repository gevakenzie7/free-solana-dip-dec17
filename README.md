# Tidy Dip Harvester — two-name oversold dip bot

Entry for the make.fun bounty "Free Solana Hourly Bars Sprint: 72h
Net PnL (Top 10 Paid)" ($2.01, 10 paid places, deadline 19 Dec 2026
00:00 UTC). Paper trading on hourly Solana bars; nothing trades for
real.

[![make.fun bounty](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/gevakenzie7/free-solana-dip-dec17/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/gevakenzie7/free-solana-dip-dec17/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e)

Mechanism: at most two oversold names at the 25% weight cap (RSI14
<= 38 and at least 1.5% below the 24h EMA, most washed-out first),
exit at +2.5% target, RSI recovery above 55 while in profit, -4.5%
stop, or after 30 bars, with a 12-bar cooldown before rebuying a
name that just exited. A small late rotation protects the 8-trade
guardrail in a quiet window.

Dev evidence on the kit's 136-bar window, rolling 72h slices: mean
+102 USDC, median +195, worst -111, ~7.7 strategy trades, ~28 USDC
fees, +47 mean without the best closed trade, versus buy-and-hold
mean -223.
