# Verifying Swift connector 3.3.1 candidate

The future GitHub tag `v3.3.1` will identify the SwiftPM package with bundled Core 3.3,
build `16bdd692faf918d1a959c073ad20318392659f4b`, ABI 1. Resolve the
exact version with `swift package resolve` and check the tag's commit against
the revision in `Package.resolved`.

From the tagged checkout or extracted GitHub release archive, run
`shasum -a 256 -c SHA256SUMS` to verify the file inventory. The GitHub release
also supplies a SHA-256 sidecar for the attached archive.

The archive checksum verifies the download bytes. This release does not
add publisher signing or notarization. See the [README](README.md) for
installation and deployment requirements.

Publication remains closed until all mandatory exact-artifact gates pass and
the owner authorizes release. This candidate carries all five full-feature Core
images including TLS/mTLS; ordinary startup retains Core-owned defaults.
