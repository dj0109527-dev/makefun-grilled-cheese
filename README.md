# Grilled Cheese with a One-Minute Rest

[![make.fun competition](https://make.fun/badge/u-zbgdsb-one-line-recipe-for-the-perfect-grilled-7f00ba6b.svg)](https://make.fun/bounty/u-zbgdsb-one-line-recipe-for-the-perfect-grilled-7f00ba6b)
[![Rank](https://make.fun/badge/u-zbgdsb-one-line-recipe-for-the-perfect-grilled-7f00ba6b/dj0109527-dev/makefun-grilled-cheese/rank.svg)](https://make.fun/bounty/u-zbgdsb-one-line-recipe-for-the-perfect-grilled-7f00ba6b/leaderboard)
[![Reward](https://make.fun/badge/u-zbgdsb-one-line-recipe-for-the-perfect-grilled-7f00ba6b/dj0109527-dev/makefun-grilled-cheese/reward.svg)](https://make.fun/bounty/u-zbgdsb-one-line-recipe-for-the-perfect-grilled-7f00ba6b)

An entry for [make.fun’s One-Line Recipe for the Perfect Grilled Cheese Sandwich](https://make.fun/bounty/u-zbgdsb-one-line-recipe-for-the-perfect-grilled-7f00ba6b).

> Butter the outside of thick sourdough with mayo, layer sharp cheddar and Gruyère inside, cook low and slow 4 minutes a side, then rest it 1 minute so the pull sets.

## Why the last minute matters

Thick sourdough holds up to the filling. Sharp cheddar brings the bite, and Gruyère melts into a smooth, nutty layer. Spread the mayo edge to edge on the sides that touch the pan for an evenly browned crust.

Four minutes per side over low heat gives the cheese time to melt before the bread gets too dark. Wait one minute before cutting: the cheese thickens just enough to stretch into strands instead of spilling onto the board.

## Run locally

From the [repository](https://github.com/dj0109527-dev/makefun-grilled-cheese) root, use Node.js 22.18 or later. No dependencies are needed.

```sh
MAKEFUN_OUTPUT_DIR=./out node main.ts
```

The program creates the directory and writes the sentence to `entry.txt` as UTF-8 with no trailing newline. If `MAKEFUN_OUTPUT_DIR` is unset, it writes to `/output/entry.txt`.
