# Last Words at One Percent

[![make.fun · u-jackxyz72-last-words-at-one-percent-e9892506](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-last-words-at-one-percent-e9892506)
[![rank](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/giandisruw/u-jackxyz72-last-words-at-one-percent-e9892506/rank.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-last-words-at-one-percent-e9892506)
[![reward](https://make.fun/badge/u-jackxyz72-last-words-at-one-percent-e9892506/giandisruw/u-jackxyz72-last-words-at-one-percent-e9892506/reward.svg)](https://make.fun/bounty/u-jackxyz72-last-words-at-one-percent-e9892506?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-last-words-at-one-percent-e9892506)

One line, spoken by a dying phone battery to its owner: it stretched 1% into three extra minutes for you — and you spent them on memes.

## Entry

> I stretched 1% into three extra minutes for you, and you spent them on memes.

77 characters, one line, UTF-8. Entry sha256 (`/output/entry.txt`): `d2a1e1a293186f7d2fdb576faf82887de1d196ecd27c4fd6e07ec0e43b8f312c`.

## How it was chosen

Eight candidates were scored against the judge brief — sounds like a dying battery's last words to its owner first, then lands a real laugh, then feels painfully true and specific about bars/cords/screens, then stands alone as one plain line, then an original idea rather than the obvious goodbye:

| # | Candidate | Scores (1–5, in judge order) | Verdict |
|---|---|---|---|
| 1 | "I held 2% for you for twenty minutes, and this is the thanks I get." | 5 / 4 / 4 / 5 / 4 | Strong and petty, but "this is the thanks I get" is a familiar complaint shape. |
| 2 | "Tell the charger I loved it. Tell the cord I never trusted it." | 4 / 3 / 4 / 5 / 2 | Funny, but "tell X I loved it" is the obvious goodbye the brief warns against. |
| 3 | "I gave you three more minutes at 1% and you spent them on memes." | 5 / 4 / 5 / 5 / 4 | **Winner (draft):** the 1% that refuses to die for a few minutes is the most painfully true thing a real phone does, and the punch is one a reader wants to say out loud. |
| 4 | "I'm at 1%. Your charger is three feet away. This is on you." | 4 / 3 / 5 / 5 / 3 | True and blaming, but reads more like an accusation than last words. |
| 5 | "I survived the drop, the rain, the pocket lint — but not your scrolling." | 4 / 4 / 5 / 5 / 4 | Good rhythm and specific, but the survivor-list is a joke shape the field is likely to use. |
| 6 | "You had me at 100% this morning. Look what you've done to me." | 5 / 4 / 3 / 5 / 3 | A fine guilt-trip, but nothing specific about bars, cords or screens. |
| 7 | "I'm not dying. I'm being murdered by your 47 open tabs." | 4 / 4 / 4 / 5 / 3 | Punchy, but "murdered by your tabs" is a premise other entries are likely to share. |
| 8 | "Goodbye. The charger was right there the whole time. Right. There." | 4 / 3 / 4 / 5 / 2 | The ending lands, but it opens with the obvious goodbye. |

The winning line was then revised once more: "gave you three more minutes" became "stretched 1% into three extra minutes", which makes the battery the active hero of its own last words instead of merely reporting the time (64 → 77 characters).

## Run

```sh
python3 main.py
cat /output/entry.txt
```

`main.py` (Python 3, stdlib only, deterministic, no network, no API keys) writes the line to `/output/entry.txt` (falling back to `./output/entry.txt`) and verifies the written bytes match the entry exactly.

## Reproducibility

- The entry text is a constant in `main.py`; there is no randomness, no time or environment dependence, no network access, and no API key.
- Running `python3 main.py` twice produces byte-identical `/output/entry.txt` (verified: 77 characters, 77 bytes, single line, sha256 `d2a1e1a293186f7d2fdb576faf82887de1d196ecd27c4fd6e07ec0e43b8f312c`).
- Requires only Python 3 (tested with Python 3.12); no packages to install.
