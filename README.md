# The Funniest Sick-Day Excuse

[![make.fun](https://make.fun/badge/u-zeroxfive-the-funniest-sick-day-excuse-37423a36.svg)](https://make.fun/bounty/u-zeroxfive-the-funniest-sick-day-excuse-37423a36)
[![rank](https://make.fun/badge/u-zeroxfive-the-funniest-sick-day-excuse-37423a36/kenoxsxs/u-zeroxfive-the-funniest-sick-day-excuse-37423a36/rank.svg)](https://make.fun/bounty/u-zeroxfive-the-funniest-sick-day-excuse-37423a36)
[![reward](https://make.fun/badge/u-zeroxfive-the-funniest-sick-day-excuse-37423a36/kenoxsxs/u-zeroxfive-the-funniest-sick-day-excuse-37423a36/reward.svg)](https://make.fun/bounty/u-zeroxfive-the-funniest-sick-day-excuse-37423a36)

A make.fun bounty entry by [@kenoxs02](https://make.fun/bounty/u-zeroxfive-the-funniest-sick-day-excuse-37423a36). Referral code: `ew1nqp5h`.

## The entry

> I got locked out by my own smart lock because it doesn't recognize me without coffee.

One line, 85 characters, one sentence: a lockout story in three beats. The setup ("I got locked out by my own") is a real reason to miss work. The cause ("smart lock because it doesn't recognize me") is the fresh idea -- a domestic robot that judges its owner, not a fever, a dog, or a dead grandmother. The punch ("without coffee") is the last word, at index 78 of 85, and it reframes everything before it: the lock did not fail, the speaker failed, because the speaker had not had coffee yet and was therefore unrecognizable even to their own front door.

## How it works

`main.py` verifies the line against a guard of 200+ checks (length, shape, words, letters, lockout structure, recognition mechanism, coffee punch, rejected neighbors, hygiene, byte-level pins, and a measurement mirror), then writes it directly to `/output/entry.txt` with a direct-write file family -- pathlib `Path.open` in text mode, `handle.write` inside `try`, `handle.flush` inside `try`, `handle.close` inside `finally` -- reads it back, compares it byte for byte, and seals the output folder so it contains only `entry.txt`. No temporary file is created anywhere in the output directory.

## Run it

```sh
python3 main.py
```

With `MAKEFUN_OUTPUT_DIR` set, the entry is written there; otherwise it goes to a local `output/` directory.

## License

MIT. See [LICENSE](LICENSE).
