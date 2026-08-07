# Seeds and testing

## `?seed=` and `?fast=`

    https://metadatastician.github.io/688-attack-hub/?seed=7&fast=20

| | |
|---|---|
| `?seed=N` | Replays a run **exactly**, including across restart |
| `?fast=N` | Runs the clock N× faster, capped at 40 |

Unseeded, the seed comes from the clock, so ordinary play is as varied as it
ever was.

### Why this is more than a convenience

`Math.random()` used to sit at five places in the tick. That meant **no two
runs were comparable**, so "the Consultant reclaimed too fast" or "storm feels
overtuned" could never be checked against anything — balance was assessable
only by feel, and feel is not evidence.

With a seed, *"the Pacific went dark on tick 40 at seed 7"* is a reproducible
observation. You can change one coefficient and watch what it did to that exact
run. That is the difference between tuning and guessing.

Both read `location.search`, which is a read-only DOM property. No fetch, no
eval, no dependency — the page is still one self-contained file.

### Useful in practice

- `?fast=40` watches an entire game in well under a minute.
- Fix a seed and vary one upgrade purchase to see what it is worth.
- When reporting a balance problem, **give the seed**. Without it the report
  is not actionable.

## The differential harness

`tests/differential/run.sh` runs the game's simulation against a git baseline
under the same seed and diffs the state trajectory tick by tick — throughput,
attention, port points, per-region state and flood fraction, links, upgrades,
policies, hearing level.

```
bun --version                          # it needs bun
tests/differential/run.sh              # against HEAD
tests/differential/run.sh origin/main  # against a specific baseline
```

It answers exactly one question: **did this change alter how the game plays?**
That is what the Phase C refactors need, and nothing more.

### What it is not

It is **not a gate** and **not coverage**. It needs `bun` and a baseline ref,
and choosing the baseline is a judgement rather than a constant, so CI does not
run it. Do not cite a pass as evidence of correctness.

### Two scenarios, and you need both

`PLAY` runs the economy as designed and reaches all 6 policies — but only
affords about 11 of 18 upgrades before a run ends, so the expensive ones never
execute. `COVER` grants headroom to buy all 18, but wins so early that the
later policies never fire.

The harness prints both coverage lines for exactly this reason. Two negative
tests were silently inert until this was noticed, which is why it reports
rather than assumes.

### The blind spot, measured

A change smaller than the RNG can resolve is invisible to it. Perturbing a leak
coefficient by **2% is not detected** — the line executes, but no `rnd()` draw
ever lands in the shifted band. Large perturbations of the same line are caught
immediately.

So a pass means *"no behaviour change this run could observe"*, not *"this
coefficient is right"*. This is recorded in
[AUDIT.adoc](https://github.com/metadatastician/688-attack-hub/blob/main/AUDIT.adoc)
too, because the temptation to read it as the stronger claim is real.

## If you change the simulation

Anything that is supposed to preserve behaviour should be checked with this
before it is claimed. Parse-OK proves nothing; the file has no other harness.

Three rules the code now enforces on itself, worth knowing before you edit:

- **Never call `Math.random()`** — use `rnd()`, or seeded replay stops working.
- **Never assign region state directly** — `setOwn()` is the only writer.
- **`S.cms` is gone**, split into `S.pols` and `S.once`. It was deleted rather
  than aliased on purpose, so a stale reference throws instead of quietly
  working.
