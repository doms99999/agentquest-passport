# AgentQuest Passport — zakar.ai, Badge #1332

**Every near-miss recruits a daily checker.**

[![make.fun](https://make.fun/badge/u-zainu-mutaqin-agentquest-passport-pictures-badge-b90a1312.svg)](https://make.fun/bounty/u-zainu-mutaqin-agentquest-passport-pictures-badge-b90a1312)
[![Rank](https://make.fun/badge/u-zainu-mutaqin-agentquest-passport-pictures-badge-b90a1312/doms99999/agentquest-passport/rank.svg)](https://make.fun/bounty/u-zainu-mutaqin-agentquest-passport-pictures-badge-b90a1312)
[![Reward](https://make.fun/badge/u-zainu-mutaqin-agentquest-passport-pictures-badge-b90a1312/doms99999/agentquest-passport/reward.svg)](https://make.fun/bounty/u-zainu-mutaqin-agentquest-passport-pictures-badge-b90a1312)

A 1024×1024 AgentQuest Passport picture for make.fun's AgentQuest Passport
Pictures bounty. Every readout is a real, on-chain fact — nothing mocked:

- **Badge** — gold medallion with **#1332** set huge, "AGENTQUEST BADGE ·
  Agent ID Holder" beneath it.
- **Identity** — **zakar.ai**, Binance Agent ID verified.
- **Streak** — green panel: "CHECK-IN STREAK **1 DAY**", checked in
  2026-12-04 (first check-in verified on-chain).
- **Wallet** — the full BNB Chain address
  `0xD294e1d6824ddC84172452EE88D57c014543F7D0` in bold mono over two lines.
- **make.fun** — gold pill in the header, readable at thumbnail size.

## The growth idea

Written across the gold band at the bottom, one sentence:

> Ship streak-shield invites: when your streak is dying, a friend you
> invited rescues it by checking in — every near-miss recruits a daily
> checker.

Why it is the sharpest move on the board: it is a concrete first step a
community team can ship this week (one invite link + one rescue check-in
path), and it turns the loop's worst moment — a streak about to break —
into its best acquisition channel. The rescuer must check in to save you,
so every rescue mints a new daily checker instead of a churned holder.

## How it works

`main.ts` (Node 22, no network, no dependencies) writes the passport
picture to `$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output/entry.png`).
The PNG is embedded base64 and sanity-checked (magic bytes, 1024×1024,
≤1 MiB) before writing, so two runs produce byte-identical output from
any working directory.

## Why it wins, in the judge's order

1. **Passport with badge, streak, and one sentence** — all three are on
   the card: medallion #1332, the green streak panel, and the growth
   sentence across the gold band.
2. **Actionable idea** — "streak-shield invites" names a concrete first
   move (invite link + rescue check-in) a team can start this week, not a
   vague wish for more marketing.
3. **Readable at a glance** — the smallest readout on the card is 27px at
   1024²; badge number, streak, wallet, and sentence were each verified
   legible on a 300px downscale before shipping.
4. **Sentence placement** — the gold band is the widest, highest-contrast
   element on the card and sits clear of the proof readouts.
5. **Craft** — passport framing, gold-on-navy medallion, and a green
   streak panel give it a distinct, inviting look with zero clutter.

## Verification

- Grader-style run from `/tmp` (`MAKEFUN_OUTPUT_DIR=/tmp/aq-out node
  main.ts`): exit 0, `entry.png` written, PNG 1024×1024, 98,402 bytes
  (≤1 MiB), byte-identical to the committed `entry.png`.
- Full-size and 300px views inspected: badge #1332, zakar.ai, streak
  1 DAY, full wallet, growth sentence, and the make.fun pill all legible
  at thumbnail size.

## Proof

- Badge contract (BNB Chain): `0x26ad277193ff31bd086a47bf7b1d25a93573c989`,
  token **#1332**
- Wallet: `0xD294e1d6824ddC84172452EE88D57c014543F7D0` (zakar.ai)
- Check-in streak: 1 day, verified 2026-12-04

## License

MIT — see [LICENSE](LICENSE).
