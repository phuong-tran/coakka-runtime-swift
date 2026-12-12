# Verifying Swift connector 3.4.1

> Private 3.4.1 candidate. Use the local candidate archive for verification.
> The registry and Git tag commands illustrate installation after publication.

The GitHub tag `v3.4.1` identifies the SwiftPM package with bundled Core 3.4,
build `2af7d7bbff82400ef7a4193ea74e764c67c8e5e8`, ABI 1. Resolve the
exact version with `swift package resolve` and check the tag's commit against
the revision in `Package.resolved`.

From the tagged checkout or extracted GitHub release archive, run
`shasum -a 256 -c SHA256SUMS` to verify the file inventory. The GitHub release
also supplies a SHA-256 sidecar for the attached archive.

The archive checksum verifies the download bytes. This release does not
add publisher signing or notarization. See the [README](README.md) for
installation and deployment requirements.

Each of the five native images includes TLS/mTLS, File Lane and Stream Lane.
