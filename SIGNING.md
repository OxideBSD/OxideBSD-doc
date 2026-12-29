# OxideBSD release signing

Status: **current** (2026-12-29).

Each release candidate and release publishes a `SHA256SUMS` file, signed with the project's
release key, next to the install ISO. The same key signs the release tags. This page says which
key it is and how to check a download.

## 1. The key

| | |
|---|---|
| Type | Ed25519 (OpenSSH) |
| Fingerprint | `SHA256:mDwN1pSgqvTeZa2zOrECPRITmkBzqWaSjf41TFSgrfk` |
| Public key | `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFmkOpN/2Qf130/lvPpRvvX3nv2MgHhq37p8fqNEZovd` |
| Principal | `oxidebsd-release` |
| Namespaces | `file` (the sums), `git` (the tags) |
| Created | 2026-12-29 |

The private key is passphrase-protected and kept off any synced folder. Every release carries the
public key as `oxidebsd-release.pub` and an `allowed_signers` file; trust the fingerprint above,
which is also in this repository, not the copy that came with a download.

## 2. Checking a download

Put the ISO, `SHA256SUMS`, `SHA256SUMS.sig` and `allowed_signers` in one directory, then:

```
ssh-keygen -Y verify -f allowed_signers -I oxidebsd-release -n file -s SHA256SUMS.sig < SHA256SUMS
sha256sum -c SHA256SUMS
```

The first line must say `Good "file" signature for oxidebsd-release`, and its key fingerprint must
match section 1. The second must say `OK` for the ISO. To check a tag:

```
git -c gpg.ssh.allowedSignersFile=allowed_signers tag -v v0.3.0-rc1
```

## 3. What it does and does not show

A good signature shows that whoever holds the key made `SHA256SUMS`, and so that the ISO is the
one that was signed. It does not show that the ISO matches the source: builds are not yet
reproducible byte for byte (`ROADMAP.md` section 5.1), so there is nothing to rebuild and compare.

## 4. Changing the key

A new key is announced in a release signed by the old one, if the old one is still safe; otherwise
the announcement is on this page and in the release notes, and says so. A key that may have been
copied by someone else is revoked here the same day.
