# TrustPadel · Audit chain

This repository is the **public, externally-verifiable receipt log** for the
TrustPadel rating system.

Every result that moves a player's Crest writes one row to an append-only
table called `rating_event` in our Supabase Postgres instance. Once a day,
a cron rolls every new row into a Merkle tree, chains the root against the
previous anchor, and publishes the result here as a tagged GitHub release.

Each release contains:

- `chained_hash` — `SHA-256( prior_chain ‖ merkle_root ‖ anchored_at )`
- `merkle_root` — the Merkle root of every new `rating_event` row in the window
- `prior_chain` — the previous anchor's `chained_hash` (null on the genesis anchor)
- `event_count`, `first_event_at`, `last_event_at` — the window covered
- An attached `chained_hash.ots` — an [OpenTimestamps](https://opentimestamps.org)
  proof that pins the chained hash to a specific point on the **Bitcoin
  blockchain**, so the timestamp can't be backdated even by us

The platform-side log lives at
[`/integrity/anchors`](https://trustpadel.com/integrity/anchors). The release
list here mirrors it.

---

## Why this exists

Anyone can claim "we don't fudge ratings." Cryptographic anchoring is the
version of that claim you don't have to take our word for:

- The Merkle root depends on every row in the window. Change any cell of any
  past `rating_event` and the root for that anchor no longer matches.
- The chained hash depends on every prior anchor's chained hash. Change any
  past anchor and every later one falls out of line.
- The OpenTimestamps proof pins the chained hash to a real Bitcoin
  transaction. Even if every server we run got rolled back to last Tuesday,
  the chained-hash sitting on Bitcoin's ledger says otherwise.

Buyers of any future data feed see the same anchors that players see. There
is no "private version of the rating that's slightly different from what we
sold you."

---

## Verifying an anchor

You'll need:

- A copy of the `rating_event` rows in the window. The same rows are visible
  to any authenticated TrustPadel user with a row-level claim, and exposed
  to commercial buyers via the data feed (Phase 7).
- `sha256` (any standard impl)
- The [`ots`](https://github.com/opentimestamps/opentimestamps-client) CLI
  (`pip install opentimestamps-client`) for the Bitcoin attestation step

### 1 · Rebuild the Merkle root

Sort the rows by `(occurred_at ASC, id ASC)` and canonicalise each row with
pipe-separated fields **in this order**:

```
id | player_id | discipline_id | match_id | occurred_at (ISO) |
mu_before | sigma_before | mu_after | sigma_after |
crest_before | crest_after | source | version
```

Null fields encode as the single character `∅` (U+2205). `match_id` of `null`
is `∅`.

SHA-256 each canonical row → 256-bit leaf.

Build the Merkle tree bottom-up by pairing leaves. **Odd leaves duplicate
themselves** (i.e. `parent = sha256(leaf || leaf)` for an unpaired leaf).
Continue until one root remains. Compare to `merkle_root`.

Reference implementation:
[`apps/trustpadel/lib/audit-anchor.ts`](https://github.com/BuiltByGo/rally-os/blob/main/apps/trustpadel/lib/audit-anchor.ts).

### 2 · Verify the chain

```
chained_hash = sha256( prior_chain ‖ '|' ‖ merkle_root ‖ '|' ‖ anchored_at )
```

The separator is the ASCII pipe `|`. On the **genesis** anchor `prior_chain`
is the empty string (still pipe-separated). Compare to the `chained_hash`
recorded in the release notes.

### 3 · Verify the Bitcoin timestamp

```sh
gh release download anchor-YYYY-MM-DD --repo BuiltByGo/trustpadel-audit-chain \
  -p chained_hash.ots -p chained_hash.txt
ots verify chained_hash.ots
```

`ots verify` walks the OpenTimestamps proof from your local file, hits the
calendar servers, and confirms the embedded Bitcoin transaction (and
therefore the block timestamp) commits to the bytes of `chained_hash`.

If you have any of the rows in the anchor, you've now proved:

- They produce the recorded Merkle root (step 1).
- That root produces the recorded chained hash (step 2).
- That chained hash was committed to Bitcoin no later than the proof's
  block timestamp (step 3).

If any of those steps fail, the anchor has been tampered with.

---

## Format details

- **Tag** — `anchor-YYYY-MM-DD` (UTC). One per day.
- **Release notes** — Markdown summary of the anchor (counts, hashes, prior).
- **Assets** — `chained_hash.txt` (the hex), `chained_hash.ots` (the proof).
- **License** — public domain (CC0). The hashes describe events that are
  already published; we don't claim any new IP over them.

## License

Releases and proofs are released under [CC0 1.0](LICENSE). The README is
under the same.
