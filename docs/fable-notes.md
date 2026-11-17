# Fable notes

Explanation and reference for how `Fnode` behaves under Fable. The steps are in [`fable.md`](fable.md).

## Why `Int of int64` stays

`Node.Int of int64` is exact on all three targets. Fable represents `int64` as a 64-bit value (JS: a `Long`
object, Python: a plain `int`), not a JS number, so nothing is lost past 2^53. Keeping `Int of int64` is
therefore safe: it is exact and identical on .NET, Fable JS and Fable Python, and `Int`/`Float` stay distinct.
Switching to `int` plus a `Float` fallback would lose exact values between 2^31 and 2^63 (ids, timestamps in ms)
for no Fable benefit. The only cost is that JS consumers see `Long` objects rather than numbers (convert at the
boundary).

## Differences between targets

- **Float text.** `1E+21` on .NET, `1e+21` on JS and Python. It is spelling, not value; do not compare float text
  across targets.
- **Python strings are code points, not UTF-16 units.** An astral character has `Length` 1, so any column
  or offset an adapter computes counts it as one unit (JS and .NET count two).
