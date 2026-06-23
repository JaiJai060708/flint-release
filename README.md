# flint-release

Public distribution channel for the **Flint** macOS desktop app.

This repo holds **only built artifacts** — it has no source code. The app and
backend live in the private `JaiJai060708/flint` repo; its release CI builds a
universal macOS `.dmg` and publishes it here as a GitHub Release.

## Download

Latest build (always resolves to the newest published release):

> https://github.com/JaiJai060708/flint-release/releases/latest/download/flint.dmg

A specific version:

> https://github.com/JaiJai060708/flint-release/releases/download/vX.Y.Z/flint.dmg

The landing page's Download button points at the `/latest/` URL above.

## Maintainer setup — one-time (JaiJai)

The release CI lives in the private `flint` repo, but publishes **here**. That's
a cross-repo write, and GitHub Actions' built-in `GITHUB_TOKEN` is scoped to the
repo it runs in — it **cannot** write to `flint-release`. So a Personal Access
Token must be created and stored as a secret on `flint`. Do these once; after
that every `vX.Y.Z` tag on `flint` publishes here automatically.

**1. Create a fine-grained PAT** (GitHub → Settings → Developer settings →
Fine-grained tokens → Generate new token):
- Resource owner: `JaiJai060708`
- Repository access: **Only select repositories → `flint-release`**
- Permissions: **Contents → Read and write**
- Generate, then copy the token.

**2. Store it as a secret on the private `flint` repo** (needs admin on `flint`):

```bash
gh secret set RELEASES_TOKEN -R JaiJai060708/flint
# paste the PAT at the prompt
```

**3. Seed this repo's default branch** so electron-builder has a branch to
anchor release tags to. This README commit does it — just push it:

```bash
# from the flint-release checkout
git push -u origin main
```

(Or grant write access to whoever is driving the setup and let them push.)

**4. Cut the first release** from the `flint` repo:

```bash
# in the flint repo, with desktop/package.json version matching the tag
git tag v0.1.0 && git push origin v0.1.0
```

CI builds the universal `.dmg` and publishes it here. Verify:

```bash
curl -sIL https://github.com/JaiJai060708/flint-release/releases/latest/download/flint.dmg | head -1
```

## How releases get here

Tagging `vX.Y.Z` in the private `flint` repo triggers its
`Build & publish desktop app` workflow, which builds the universal `.dmg` and
publishes it to this repo via electron-builder's GitHub provider.

To roll back, re-flag an older release as latest:

```bash
gh release edit vX.Y.Z -R JaiJai060708/flint-release --latest
```
