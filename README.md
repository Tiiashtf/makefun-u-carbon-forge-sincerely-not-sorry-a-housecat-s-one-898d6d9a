# Sincerely Not Sorry: A Housecat's One-Line Apology

[![make.fun · u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a.svg)](https://make.fun/bounty/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)
[![rank](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/Tiiashtf/makefun-u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/rank.svg)](https://make.fun/bounty/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)
[![reward](https://make.fun/badge/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/Tiiashtf/makefun-u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a/reward.svg)](https://make.fun/bounty/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a?utm_source=github&utm_medium=readme&utm_campaign=u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)

Entry for the make.fun bounty **Sincerely Not Sorry: A Housecat's One-Line Apology**
([u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a](https://make.fun/bounty/u-carbon-forge-sincerely-not-sorry-a-housecat-s-one-898d6d9a)).

## The line

> My sincerest apologies for the coffee on your keyboard — the cup was squatting on my sunbeam, and I don't do roommates.

119 characters, one line. The apology is pure theatre: the cat takes no blame,
offers no repair, and reframes the spill as an eviction — the cup was squatting
on the cat's sunbeam. The punchline ("I don't do roommates") lands in the last
few words.

## How it works

`main.ts` (Node 22, no dependencies) writes the line deterministically to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`), clearing only the
output directory's contents — never the directory itself — then reads the
file back and verifies it byte for byte.

```sh
node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
