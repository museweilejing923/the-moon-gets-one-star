# the-moon-gets-one-star

[![make.fun · u-eager-stork-81-9647-the-moon-gets-one-star-768236e5](https://make.fun/badge/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-the-moon-gets-one-star-768236e5)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5/museweilejing923/the-moon-gets-one-star/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-the-moon-gets-one-star-768236e5)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5/museweilejing923/the-moon-gets-one-star/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-moon-gets-one-star-768236e5?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-the-moon-gets-one-star-768236e5)

The entry:

> One star. No Wi-Fi, no parking, and the Moon keeps changing shape without telling anyone. Would not orbit again.

112 characters, limit 120.

The gag is a category error: the Moon gets reviewed the way a motel gets reviewed. No Wi-Fi, no parking — the reviewer starts with the facilities, then moves on to the management, which keeps changing shape without telling anyone, as if the phases were a refurbishment done behind the guest's back. The last line is pure review-site muscle memory, "Would not orbit again," the verdict of someone who has already picked a different Moon for next time. There is no different Moon, which is exactly why the complaint is funny.

## Run

```sh
python3 main.py
```

## How it works

`main.py` stores the entry as one constant and validates it before writing anything. Each rule is its own guard function with a plain name, and the `RULES` table lists them in the order they run. `first_failure` walks the table and returns the first rule that fails; the runner prints that rule's reason to stderr and stops with exit code 1, so a rejected line never creates an output file. A passing entry is written to `/output/entry.txt`, then read back and compared byte for byte against the expected bytes, so a bad write is caught instead of silently kept. The script is deterministic — no network, no randomness, no clock — and every run writes identical output.

## Checks

- `not_empty` — the line is not blank
- `is_review` — reads as a one-star review ("one star")
- `mentions_moon` — complains about the Moon itself
- `has_letters` — contains at least one letter
- `short_enough` — at most 120 characters
- `no_control` — no control characters
- `no_edge_space` — no leading or trailing space
- `even_spacing` — no doubled spaces, no newlines
- `ends_stop` — ends with a full stop
- `enough_sentences` — at least three sentences
- `enough_words` — at least twelve words
- `has_comma` — at least one comma
- `has_negation` — a pushback word: not, no, or without
- `ends_again` — closes on "again."
