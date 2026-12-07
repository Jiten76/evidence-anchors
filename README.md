# evidence-anchors

Append-only, out-of-band anchors for Yukti evidence-ledger tips.

A Yukti evidence pack carries its own hash-chained ledger and an in-pack tip. That
in-pack tip is only tamper-evident against naive edits: anyone holding the pack can
re-stitch the whole chain and recompute a matching tip. The defense is to sign the
true tip with a key the pack-holder does not have, and publish that signature here,
in a repo the pack-holder cannot rewrite. A re-stitched pack yields a different tip,
and the holder cannot produce a valid signature for it.

Each anchor is two files under `anchors/`:

- `<run-id>.json` — `{tip, identity, signature, anchor_repo, anchor_ref}`
- `<run-id>.sig`  — the detached SSH signature over the raw tip (same bytes as
  the `signature` field), for direct `ssh-keygen -Y verify`.

The signed payload is the 64-char lowercase hex tip with **no trailing newline**,
under SSH signature namespace `yukti-evidence-tip`.

## Trust root

Every anchor in this repo is signed by one key:

- identity: `34012423+Jiten76@users.noreply.github.com`
- key: `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDVBdvVtmxJx07KhoofhHmLBpndnRyOo7M2UPAXCZ/3B`
- fingerprint: `SHA256:H7P0E5VGLTFE3/1sLrzFUiwXZ0q9FZ6Jyklpz0+xv3E`

That key is pinned in `allowed_signers` in this repo. The same key signs Yukti's
release tags and the published commits here, so a verifier can confirm the signer
from public artifacts alone.

## Verify an anchor offline

With this repo checked out:

```sh
name=live-notes-run                       # or any <run-id> under anchors/
tip=$(python3 -c "import json;print(json.load(open('anchors/'+'$name'+'.json'))['tip'],end='')")
printf '%s' "$tip" | ssh-keygen -Y verify \
  -f allowed_signers \
  -I 34012423+Jiten76@users.noreply.github.com \
  -n yukti-evidence-tip \
  -s anchors/$name.sig
```

A good result prints:

```
Good "yukti-evidence-tip" signature for 34012423+Jiten76@users.noreply.github.com ...
```

To bind this to a pack: recompute the pack's tip from its `ledger.jsonl` (see
`docs/anchor-format.md` in the Yukti repo for the byte-level ledger and tip rules),
check it equals the `tip` here, then verify the signature as above. A tip that does
not match, or a signature from any other key, fails closed.
