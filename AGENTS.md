# Agent notes

## Releases

- Merging a PR that changes `VERSION` is **not** a release. Images on GHCR are
  built only for a tag `vX.Y.Z`; until it exists, users keep pulling the
  previous version, including for security fixes.
- After such a merge, the Release Gate workflow waits for the owner's approval
  to create the tag and run the release. When you report a merged version bump,
  say that the release is still pending and which of these is needed: approving
  that run, or pushing `vX.Y.Z` from an up-to-date main. Create or push a tag
  only when the user asks.
- Do not report the work as done until the tag exists and the `Release`
  workflow passed. Details: [docs/releasing.md](docs/releasing.md).
