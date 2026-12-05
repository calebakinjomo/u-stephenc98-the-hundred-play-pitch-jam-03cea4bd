# The Hundred-Play Pitch Jam

![Competition](https://make.fun/badge/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd.svg)
![Rank](https://make.fun/badge/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd/calebakinjomo/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd/rank.svg)
![Reward](https://make.fun/badge/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd/calebakinjomo/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd/reward.svg)

Entry for [The Hundred-Play Pitch Jam](https://make.fun/competitions/u-stephenc98-the-hundred-play-pitch-jam-03cea4bd) on make.fun — a four-line pitch for an original, endlessly replayable game.

## What it does

`main.ts` does not hold a finished pitch. It holds three small concept
families, each a set of interchangeable parts (names, hooks, core loops,
replay reasons), enumerates every within-family assembly (48 in total),
scores each one against the judge's published criteria — replayability
first, then originality, clarity, buildability — and writes the
best-scoring valid assembly to `/output/entry.txt`.

The winning pitch, as generated:

> **The House Remembers**
>
> You are a burglar breaking into a house that rearranges itself every night to catch you, and it remembers every trick you used last time.
>
> In the first thirty seconds you slip through the window, pocket a candlestick, and hear the floorboards shift as the hallway behind you becomes a staircase.
>
> Each run the house deals a new floor plan, a new alarm, and a new guard dog, and every trap you trigger stays armed for your next break-in, so no two heists and no two escapes ever play the same.

## Run it

```sh
node main.ts   # Node 22.18+ (or node --experimental-strip-types main.ts on 22.6–22.17)
```

Writes `/output/entry.txt` — exactly four lines, 94 words, 510 characters.

## License

MIT — see [LICENSE](LICENSE).
