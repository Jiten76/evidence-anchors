# VERIFY.md

This repository is an append-only, out-of-band witness. Each file under
`anchors/` records the ledger tip of one evidence pack produced elsewhere,
signed by the owner's key, with a matching signed git tag. Verifying it needs no
prior knowledge of the other projects.

Budget: under 15 minutes. The commands run in seconds; the rest is reading.

## 0. Prerequisites

- `git` and `ssh-keygen` (OpenSSH) on your PATH.

## 1. Clone

```
git clone https://github.com/Jiten76/evidence-anchors.git
cd evidence-anchors
```

## 2. Confirm the trust root

`allowed_signers` holds the single public key that every anchor and tag must be
signed by. Its fingerprint must equal the one the downstream repos (sakshi,
pramana) pin and that their own VERIFY.md prints.

```
ssh-keygen -lf allowed_signers
```

Expected:

```
256 SHA256:H7P0E5VGLTFE3/1sLrzFUiwXZ0q9FZ6Jyklpz0+xv3E 34012423+Jiten76@users.noreply.github.com (ED25519)
```

## 3. Verify every anchor signature

Each `anchors/<name>.sig` is a detached signature over that anchor's tip, in the
namespace `yukti-evidence-tip`. This loop checks every anchor in `anchors/`,
including any added after this file was written, against the trust root:

```
for f in anchors/*.json; do
  n=$(basename "$f" .json)
  tip=$(python3 -c "import json;print(json.load(open('anchors/$n.json'))['tip'],end='')")
  printf '%s' "$tip" | ssh-keygen -Y verify -f allowed_signers \
    -I 34012423+Jiten76@users.noreply.github.com -n yukti-evidence-tip \
    -s "anchors/$n.sig"
done
```

Expected: one Good line per anchor, all under the same key.

```
Good "yukti-evidence-tip" signature for 34012423+Jiten76@users.noreply.github.com with ED25519 key SHA256:H7P0E5VGLTFE3/1sLrzFUiwXZ0q9FZ6Jyklpz0+xv3E
```

## 4. Verify every signed tag

Each anchor commit also carries a signed tag `anchor-<name>`. Verify them against
the same trust root:

```
for f in anchors/*.json; do
  n=$(basename "$f" .json)
  git -c gpg.ssh.allowedSignersFile=allowed_signers verify-tag "anchor-$n"
done
```

Expected: one Good line per tag.

```
Good "git" signature for 34012423+Jiten76@users.noreply.github.com with ED25519 key SHA256:H7P0E5VGLTFE3/1sLrzFUiwXZ0q9FZ6Jyklpz0+xv3E
```

## 5. Timestamps (optional, not present yet)

A future revision may add OpenTimestamps proofs next to each anchor (for example
`anchors/<name>.sig.ots`) that place the signature in the Bitcoin blockchain,
giving an independent "this existed by date T" witness. When one is present you
would verify it with the OpenTimestamps client:

```
# ots verify anchors/<name>.sig.ots
```

No timestamp proofs are committed yet; this section is a placeholder pending that
decision.

## Done

If the fingerprint matched and every anchor signature and tag verified as Good
under that one key, this repository is an authentic out-of-band witness: the
tips it records were signed by the trusted root and have not changed.
