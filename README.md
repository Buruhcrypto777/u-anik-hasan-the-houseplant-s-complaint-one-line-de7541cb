# The Houseplant's Complaint, One Line

[![Bounty](https://make.fun/badge/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb.svg)](https://make.fun/bounty/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb)
[![Rank](https://make.fun/badge/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb/Buruhcrypto777/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb/rank.svg)](https://make.fun/bounty/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb)
[![Reward](https://make.fun/badge/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb/Buruhcrypto777/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb/reward.svg)](https://make.fun/bounty/u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb)

My entry for the make.fun bounty **The Houseplant's Complaint, One Line**
(`u-anik-hasan-the-houseplant-s-complaint-one-line-de7541cb`).

## The line

> Day seven. My soil is dust, my leaves are paperwork, and you just walked past me to water the sink.

One text message from a houseplant to its owner, sent after a week
without water. The plant is not begging — it is filing a dry, deadpan
accusation: the owner walked right past it and watered the sink instead.
The soil has gone to dust, the leaves have curled dry into paperwork,
and the whole complaint lands on its last word: the sink.

## How it works

`main.py` is pure Python 3 standard library — no dependencies, no
network, no randomness. It writes the line above, exactly as-is, to
`entry.txt` inside the output directory given by the `MAKEFUN_OUTPUT_DIR`
environment variable (falling back to `/output`). The output is
deterministic: every run produces the same bytes.

Run it yourself:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/houseplant-out python3 main.py
cat /tmp/houseplant-out/entry.txt
```

## License

MIT — see `LICENSE`.
