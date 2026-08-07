# 688 Attack Hub

You are **AS688**: an unmanaged 20-port 10BASE-T repeater in a rack nobody has
opened since 1998. Everything that enters you leaves by every other port. That
is not a flaw. That is the plan.

**[Play it](https://metadatastician.github.io/688-attack-hub/)** — one file, no
install, no account, no network calls.

---

## This wiki does not duplicate the repository

That is deliberate. Eleven documents already live in the repo and are versioned
with the code; a wiki copy of any of them would drift within a month and there
would be no way to tell which was right.

So this wiki holds only what the repo docs *don't*: how to actually play, and
how to drive the seeded/replay tooling. Everything else is a pointer.

### Where the answers live

| Question | Document |
|---|---|
| What is this and how do I run it? | [README.md](https://github.com/metadatastician/688-attack-hub/blob/main/README.md) |
| How is the single file structured? | [ARCHITECTURE.md](https://github.com/metadatastician/688-attack-hub/blob/main/ARCHITECTURE.md) |
| What is actually *verified* vs merely asserted? | [AUDIT.adoc](https://github.com/metadatastician/688-attack-hub/blob/main/AUDIT.adoc) |
| What is *owed* — licence, docs, code, tests, CI? | [DEBT.adoc](https://github.com/metadatastician/688-attack-hub/blob/main/DEBT.adoc) |
| What was checkably true at a stamped commit? | [AFFIRMATION.adoc](https://github.com/metadatastician/688-attack-hub/blob/main/AFFIRMATION.adoc) |
| How do I work on it? | [CONTRIBUTING.md](https://github.com/metadatastician/688-attack-hub/blob/main/CONTRIBUTING.md) |
| What won't this project trade away? | [GOVERNANCE.md](https://github.com/metadatastician/688-attack-hub/blob/main/GOVERNANCE.md) |
| Threat model, reporting | [SECURITY.md](https://github.com/metadatastician/688-attack-hub/blob/main/SECURITY.md) |

`AUDIT.adoc` and `DEBT.adoc` are complementary and neither substitutes for the
other: one is authoritative on what is *verified*, the other on what is *owed*.

### Wiki pages

- **[Playing](Playing)** — the actual mechanics: how a segment falls, what the
  hop budget is doing to you, when to whisper, when to storm.
- **[Seeds and testing](Seeds-and-testing)** — `?seed=`, `?fast=`, and the
  differential harness.

---

## One thing worth saying up front

Everything is flavour. There is no real target, no real exploit, and no network
call of any kind — the page never talks to anything. The countermeasures are
named after real practices (port security, BCP38, RPKI ROA, MANRS) because the
joke only works if the vocabulary is right, not because anything is being
simulated faithfully.

The name is coincidental wordplay on the in-game AS number. This is not related
to the 1997 submarine simulator.
