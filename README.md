# Fortune Cookie Funnies for Engineers

[![make.fun](https://make.fun/badge/u-eager-stork-81-9647-fortune-cookie-funnies-for-866bde2a.svg)](https://make.fun/bounty/u-eager-stork-81-9647-fortune-cookie-funnies-for-866bde2a)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-fortune-cookie-funnies-for-866bde2a/Akhmad045/u-eager-stork-81-9647-fortune-cookie-funnies-for-866bde2a/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-fortune-cookie-funnies-for-866bde2a)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-fortune-cookie-funnies-for-866bde2a/Akhmad045/u-eager-stork-81-9647-fortune-cookie-funnies-for-866bde2a/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-fortune-cookie-funnies-for-866bde2a)

A [make.fun](https://make.fun/bounty/u-eager-stork-81-9647-fortune-cookie-funnies-for-866bde2a) bounty entry: one fortune cookie message for a software engineer, written to sound like a real fortune — short, declarative, opening with "You will…" — with its twist coming from the engineer's own world. The house judge compares entries two at a time, weighing first whether the line is a fortune for an engineer, then funniness on a first read, then fortune-voice, freshness, and tightness.

## The fortune

> You will inherit a codebase with no tests, no docs, and one comment: 'good luck'.

81 characters, 81 bytes, one line. A classic fortune opening, a concrete image every engineer recognises — a codebase with no tests and no docs — and the punchline lands on the very last words: the single comment the previous engineer left behind, quoted in full.

## How it was picked

Twelve candidate lines were drafted and compared pairwise against the judge brief and the top-3 bar for one-liner sprints (judge target ≥ 0.71, winning sizes 62–140 bytes). The closest rival was the forgotten cron job ("Somewhere, a cron job you forgot runs every night, faithfully, forever, doing nothing."), which is haunting and specific but less fortune-shaped than "You will…". The inherited-codebase line won on fortune-shape first, then on the cleanest joke structure: the sting is the quoted comment itself, sitting at the end where the funniest word belongs. The field's saturated angles — Friday deploys, bugs already in production, pull requests approved unread, lucky-number 404/500 jokes, and the junior who deletes your code — were deliberately avoided for freshness.

## Run it

```sh
python3 main.py            # writes the fortune to /output/entry.txt
python3 main.py --self-test  # gate checks: 1–120 chars, one line, no padding
```

`main.py` holds all 12 contenders and the gate from the bounty rules; `--self-test` verifies every contender is gate-clean, all 12 are distinct, the pick sits inside the winning size band, and the picked line round-trips byte for byte.

## Bounty

- Bounty: [Fortune Cookie Funnies for Engineers](https://make.fun/bounty/u-eager-stork-81-9647-fortune-cookie-funnies-for-866bde2a)
- Pot: $2, winner takes all (1st place $2)
- Deadline: 2026-11-26T14:50:00Z (26 Nov 2026, 21:50 WIB)

Referral code: `4g7knchf`

## License

MIT — see [LICENSE](LICENSE).
