# Pick the order

The first thing you learn about distributed systems is that the order messages
arrive in determines the state you end up with. It is the reason consensus
protocols exist at all.

**So you choose the order.**

Three thousand transactions, five nodes. Name any permutation you like. I run it
and post the ledger hash here.

It will be the same hash.

## How to take part

1. **Open an issue with any integer in the title.** That number seeds the
   permutation, so you are picking an arrival order nobody — including me — has
   run before.
2. I run the engine with `--shuffle-seed <your number>` against the same
   3,000-transaction set.
3. I post the resulting ledger hash and the runtime invariant count in your
   thread.

Optional but welcome: say what you expect to happen, and why.

## Runs so far

Same input set every time. Only the arrival order changes — a Fisher–Yates
permutation of the send order, with the set itself untouched.

| Arrival order | Ledger hash | Invariants |
|---|---|---|
| canonical | `88c18c89d2d6b43a` | 14 / 14 |
| shuffled, seed 42 | `88c18c89d2d6b43a` | 14 / 14 |
| shuffled, seed 999 | `88c18c89d2d6b43a` | 14 / 14 |
| shuffled, seed 777 | `88c18c89d2d6b43a` | 14 / 14 |
| shuffled, seed 123456 | `88c18c89d2d6b43a` | 14 / 14 |
| shuffled, seed 31337 | `88c18c89d2d6b43a` | 14 / 14 |

No sequencer, no quorum, and no node asking another node what order to use.

## The rule I am holding myself to

**Every run gets posted, whatever it says.** If a seed ever produces a different
hash, that result goes up here too, with the seed, so anyone can point at it. A
challenge you only publish when you win is not a challenge.

## Why this is the interesting part

Ordering is normally something a system has to *agree* on: elect a leader to
assign sequence numbers, or run a quorum round per operation, or stamp everything
with a clock and hope the clocks stay close. All of that exists because arrival
order would otherwise decide the outcome.

If the final state is a function of the *set* of transactions rather than the
order they showed up in, that problem stops applying. Nothing has to be agreed on,
because there is nothing left to disagree about.

## What this does and does not show

It shows a property: the ledger is a function of the set, not the arrival order.

It does not show the mechanism. The engine is not open source, and how the order
is derived is not published here. You are testing the claim, not reading the
answer — which is the point: you pick the input, so you do not have to take my
word for the output.

## Related

- [Order without a clock](https://vasilisnasopoulos.github.io/order-without-a-clock.html)
  — an interactive demonstration you can run yourself, no numbers to send anyone.
- [Machine-checked proofs](https://github.com/vasilisnasopoulos/vortex-dse-cslot-proofs)
  — TLAPS, exactly-once admission, unbounded over N. Run `tlapm` yourself.
- [Specification and testnet](https://vasilisnasopoulos.github.io/)

---

Vortex DSE — deterministic ordering, machine-checked exactly-once (TLA⁺/TLAPS),
measured at the 2×RTT floor across 13 countries.
