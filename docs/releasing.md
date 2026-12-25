# Release process

The project uses four GitHub Actions workflows: CI, Release, Release Gate, and an upstream version checker.

## CI

Triggered on every pull request and push to `main`. Builds all 4 variants natively (Debian amd64, Debian arm64, Alpine amd64, Alpine arm64) and runs integration tests against a real PostgreSQL container.

Does not require any credentials. Safe for public forks.

## Upstream version check

Scheduled every Monday 06:23 UTC. Resolves `https://github.com/pgbouncer/pgbouncer/releases/latest`, which redirects to the newest stable tag and skips drafts and prereleases. It does not call the GitHub REST API: `GITHUB_TOKEN` cannot read another repository, and the unauthenticated API returns HTTP 403 from shared runners. That 403 failed the check on 23 November 2026 (run 45237163769).

If the tag is newer than `VERSION`, the workflow opens a PR updating `VERSION`, `Dockerfile`, and `Dockerfile.alpine`, then dispatches the full CI pipeline (`workflow_dispatch` on `ci.yml`) against the update branch and waits for it. The result is posted as a PR comment, and the update workflow fails if CI fails.

> CI cannot trigger on the PR itself (created by `GITHUB_TOKEN`, to prevent recursion), so the workflow dispatches it explicitly and gates on the result.

When CI passes and the repository secret `LLM_API_KEY` is set, the same workflow runs [Cururu](https://github.com/lucaswilliameufrasio/cururu) `v6.4.0` on that pull request (`cururu_profile: balanced`, `cururu_fail_on: high`, language `pt-BR`). Cururu reads the diff through the GitHub API. It does not check out or execute the pull request. A high finding fails the workflow. The review comment is not an approval.

Without `LLM_API_KEY`, Cururu is skipped, the workflow stays green when CI passed, and the PR comment says the review did not run.

### Update pull requests are not auto-merged

Status: accepted, 28 November 2026.

Context: a PgBouncer bump rebuilds the proxy from upstream source. The useful gates are the checksum, the image smoke tests, and a reading of the upstream release notes. Cururu only sees `VERSION` and the two Dockerfiles.

Decision: do not auto-merge update pull requests. A person merges them after CI is green and, when the secret exists, after Cururu has published its review.

Alternatives rejected:

- Copy the blocklist updater's merge step. That step merges one data file after path limits, dedicated safety checks, a Cururu quality gate, and a GitHub App token. A proxy version bump does not have those properties. Cururu `review_status=completed` means the review was published, not that upstream PgBouncer was approved.
- GitHub native auto-merge. It merges after required checks and an approval. It does not replace reading a security release, and this repository's update PR does not get a normal `pull_request` check (the CI run is `workflow_dispatch`).

Revisit this when an update is limited to the three version files, CI is a required check on that exact head, and the maintainer still wants a person to read upstream release notes before the tag is pushed. Until then, merge stays manual.

Merging the PR does **not** publish the images. See the next section.

## Merging a version bump is not a release

Images on GHCR are built only for a tag `vX.Y.Z`. After a PR that changes
`VERSION` is merged, the published images (`latest`, `X.Y`, `alpine`, …) stay
on the previous version until that tag exists. For a security release this
means the fix has not reached anyone yet.

The **Release Gate** workflow (`.github/workflows/release-gate.yml`) runs on
every push to main that changes `VERSION`:

1. `check` compares `VERSION` with the existing tags. When the tag is missing it
   adds a "Release pending" warning to the run and a summary with the steps.
2. `publish` waits for approval in the `release` environment (required
   reviewer: the repository owner; GitHub notifies the reviewer). Once
   approved, it:
   - refuses to continue if `VERSION` on main has moved past this version
     (publishing it would move `latest` backwards);
   - creates `vX.Y.Z` at the commit that changed `VERSION`, or reuses the
     existing tag (with a warning if it points to another commit);
   - dispatches `release.yml` on that tag, unless a Release run on it already
     succeeded or is running. The release runs on `refs/tags/vX.Y.Z`, so its
     signature identity matches the verification commands below.

`check` treats a tag without a successful or running Release run as pending,
so a tag whose release never ran or failed keeps showing up. If you push the
tag yourself first, its Release run starts on the push and a later approval
does not dispatch a second one.

The `release` environment must keep its required reviewer and its `main`
branch policy. Without the environment, GitHub would create an unprotected one
on the first run and `publish` would tag and release without waiting.

A release is complete only when the tag exists, the `Release` workflow passed,
and the services that pull the image were updated.

## Creating a release

Only the repository owner should create release tags. The tag must match `VERSION` exactly.
Prefer approving the pending Release Gate run; pushing the tag manually also works:

```bash
# verify current version
cat VERSION

# create and push tag
git tag v$(cat VERSION)
git push origin v$(cat VERSION)
```

The `Release` workflow then runs.

## Release workflow

Validates the tag, then builds and publishes multi-architecture images.

### Validation

1. Tag format: `vMAJOR.MINOR.PATCH`
2. Tag version matches `VERSION` file
3. Tag commit is an ancestor of `origin/main`

### Build

Four parallel native builds, no emulation:

| Job | Runner | Target |
|-----|--------|--------|
| Debian amd64 | `ubuntu-24.04` | `linux/amd64` |
| Debian arm64 | `ubuntu-24.04-arm` | `linux/arm64` |
| Alpine amd64 | `ubuntu-24.04` | `linux/amd64` |
| Alpine arm64 | `ubuntu-24.04-arm` | `linux/arm64` |

Each job pushes its single-arch image to GHCR with a unique tag.

### Manifest merge

After all builds succeed, two manifest jobs run:

```
Debian:  amd64 digest + arm64 digest  →  X.Y.Z, X.Y, X, latest
Alpine:  amd64 digest + arm64 digest  →  X.Y.Z-alpine, X.Y-alpine, X-alpine, alpine
```

### Provenance, SBOM, and signing

Every released image ships with supply-chain metadata:

| Artifact | Attached by | Content |
|----------|-------------|---------|
| SLSA provenance v1.0 (`mode=max`) | BuildKit (`provenance`) | Build definition, source commit, builder identity |
| SPDX SBOM (in-toto attestation) | BuildKit (`sbom`) | Package inventory per architecture |
| SBOM SPDX attestation | `cosign attest` (`spdxjson`) | Syft-generated SBOM of the final multi-arch index |
| Keyless signature | `cosign sign` | Sigstore signature on the multi-arch index digest |

The signing job runs last, after both manifest merges. It resolves the multi-arch index digest, signs it keyless with the GitHub Actions OIDC identity, attests the SBOM, and then verifies everything back — a failed verification fails the release.

Signatures and attestations are stored as referrers in GHCR. SLSA provenance and BuildKit SBOMs live on the per-architecture indexes (tagged `X.Y.Z-linux-amd64`, etc.); the `cosign` signature and SBOM attestation cover the final index digest that the public tags point to.

#### Verifying an image

Consumers can verify before pulling (requires [cosign](https://github.com/sigstore/cosign)):

```bash
IMAGE=ghcr.io/lucaswilliameufrasio/pgbouncer-docker
DIGEST=$(docker buildx imagetools inspect $IMAGE:latest --format '{{.Manifest.Digest}}')

# signature
cosign verify \
  --certificate-identity-regexp '^https://github.com/lucaswilliameufrasio/pgbouncer-docker/\.github/workflows/release\.yml@refs/tags/v[0-9]+\.[0-9]+\.[0-9]+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  $IMAGE@$DIGEST

# SBOM attestation
cosign verify-attestation --type spdxjson \
  --certificate-identity-regexp '^https://github.com/lucaswilliameufrasio/pgbouncer-docker/\.github/workflows/release\.yml@refs/tags/v[0-9]+\.[0-9]+\.[0-9]+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  $IMAGE@$DIGEST
```

Keyless verification means no key management on the maintainer side: the trust anchor is the GitHub OIDC issuer and the workflow path, and tampering with the workflow changes the identity.

> Releases published via manual `workflow_dispatch` run on `main`, so their signatures carry identity `@refs/heads/main` instead of `@refs/tags/v…`. Broaden the regexp to `(tags/v[0-9.]+|heads/main)` if you need to verify those.

### GHCR visibility

Since the source repository is **private**, the GHCR package inherits private visibility. To make images publicly accessible:

1. Go to package settings at `https://github.com/users/<owner>/packages/container/<package>/settings`
2. Change visibility to **Public**
3. Disable **"Inherit access from repository"** if you want granular control

> GitHub Free accounts cannot use environment required reviewers on private repositories. The tag creation itself acts as the approval gate — only users with write access can push tags.

## Out-of-cycle releases

For emergency releases (e.g., a new PgBouncer patch before the weekly check runs):

1. Update `VERSION` manually with the new version
2. Update `Dockerfile` and `Dockerfile.alpine`: `PGBOUNCER_VERSION` and `PGBOUNCER_SHA256`
3. Commit and push to `main`
4. Create and push the tag
