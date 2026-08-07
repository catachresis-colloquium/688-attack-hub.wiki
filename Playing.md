# Playing

Numbers here are read out of `688-attack-hub.html` rather than remembered. If
they ever disagree with the file, the file is right — say so in an issue.

## The loop

A tick is 500 ms. Each tick you earn throughput from every segment that speaks
through you, that throughput becomes port points, and the NOC's attention goes
up a little because you exist.

**Install** by clicking a city. That first click is the only free one.

**Link** to a neighbouring city by clicking it. The link runs from your nearest
held segment, costs headroom (Gb) up front, and puts the target into
**flooding**. Flooding fills toward 100%, and at 100% the segment falls silent
and thereafter speaks only through you.

**You win** by holding all twenty. **You lose** when attention reaches 100% and
the Great Deswitching takes everything back — or if you are ever reduced to
nothing with nothing flooding.

## The four states of a segment

| | |
|---|---|
| **heard, not held** | adjacent or rumoured; a candidate |
| **flooding** | you have linked it; it is filling toward 100% |
| **speaks through you** | held. It pays you every tick |
| **gone quiet — switched** | reclaimed. Re-linking costs **double** |

## Flood speed favours small exchanges

    rate = 3.1 × (12 / (6 + capacity)) × tunnel? × efficiency

Capacity is in the denominator, so **big exchanges fall slowly and pay well;
small ones fall fast and pay little**. Early on you want tempo, so cheap small
segments compound better than one prestigious slow one. `6in4 tunnel broker`
multiplies this by 1.45 and is the single biggest tempo purchase.

## The hop budget is the real constraint

You get **4** repeater hops. `Extended slot time` adds 3, `Repeater cascade`
adds 5, `Full-duplex denial` adds 8.

Every link past the budget costs you **15% efficiency, compounding** —

    efficiency = 1 / (1 + hops_over × 0.15)

`Jumbo frames` halves that to 0.075. Efficiency multiplies **both** income and
flood speed, so going over budget slows your whole game, not just your income.
Two hops over is a 23% tax on everything.

This is the 5-4-3 rule, and it is the thing most likely to quietly ruin a run.

## Attention

    per tick: (0.028 × segments_held + 0.055 × links) × stealth × 0.34

Links cost roughly **twice** as much attention as holdings do. A sprawling
lattice is far louder than a compact domain of the same size.

Three stealth upgrades multiply it down: `No management plane` (×0.85),
`Unlabelled patch panel` (×0.80), `Above-ceiling install` (×0.75). Stacked,
that is ×0.51.

`Labelled "DO NOT REMOVE"` is different in kind — it makes attention *decay* by
0.09 every tick. It is the only thing in the game that reverses the clock.

## The six thresholds

| At | What lands |
|---|---|
| 20% | Port security — passive leakage halved |
| 35% | Vendor switch refresh — **reclamation begins** |
| 50% | BCP38 — throughput ×0.8 |
| 65% | RPKI ROA — link cost ×1.5 |
| 80% | MANRS audit — reclamation ×2 |
| 100% | **THE GREAT DESWITCHING** |

35% is the one that changes how you play. Before it, nothing you hold can be
taken. After it, holdings decay and standing still is losing.

## Your two verbs

**Whisper** — slip a lie into the mail you carry. Costs `40 + 18 × previous`
Gb, removes 12 attention, and fails with probability `0.08 + 0.12 × previous`.
A backfire *adds* 22 instead:

| Whisper | 1st | 2nd | 3rd | 4th | 5th |
|---|---|---|---|---|---|
| Chance it backfires | 8% | 20% | 32% | 44% | **56%** |

The fifth is more likely to fail than succeed, and it costs 112 Gb for the
privilege. Two or three whispers is a plan; five is a confession.

**Storm** — once per run, needs 60% of the map. Floods every segment adjacent
to your domain to 62% instantly, and adds 30 attention. It is a closing move,
not an opening one: use it when the remaining attention budget is worth less to
you than the segments it converts.

## What actually kills runs

1. **Over-linking early.** The hop budget punishes reach before you can pay
   for it, and efficiency taxes income and flood speed together.
2. **Whispering too often.** The escalating failure chance turns a stealth tool
   into an attention pump.
3. **Standing still after 35%.** Reclamation scales with attention. A stable
   position is not stable.

## Seeing more of the map

You only hear what your frames carry. Segments two hops away are *rumoured*;
further is dark. `RFC 1149 avian carriers` lifts the floor so nothing stays
dark — the pigeons report back.
