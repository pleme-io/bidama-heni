# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## Legacy prefixes

| bidama | prefix | since |
|---|---|---|
| `heni` | `hn_` | 0.1.1 |

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `heni` | 変異 | mutation — mutation testing for a blue package: each literal find/replace (exactly once) runs in its own fresh copy, first on BLUE_PATH, after an unmutated control; caught / survived / refused / blind, non-zero unless every mutation is caught | 2026-09-27 | KEEP_WITH_NOTE | 変異 is the mutation in 突然変異 (mutation testing borrows it). Swept with working controls (repo names by `/bin/ls`, `kaiseki` fires with 23 index hits): `heni`, `henni`, `hen-i` 0 repo names, 0 NAMES rows, 0 index hits across 1,193 repos. Replaces the bash `redrun()` loop hand-written seven times on 2026-09-27; its first run caught all four of that day's tehai mutations. Prefix `hn_`, 0 `^def hn_` before it. `blind` exists because a test run that could not start caught nothing. |
