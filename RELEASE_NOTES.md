# Swift Release Notes

## 3.4.1

Adopts Core 3.4 build `2af7d7bbff82400ef7a4193ea74e764c67c8e5e8`, ABI 1, across
the five native targets. Core keeps the original deadline across eligible
failover and isolates late replies to the expired stream on multiplexed TCP.
The SwiftPM package URL and the `CoAkkaRuntime` product stay compatible.

## 3.3.2

Refreshes the Swift package README and release guidance. The bundled Core 3.3
build remains `16bdd692faf918d1a959c073ad20318392659f4b`, ABI 1. The application-facing API and five native images are unchanged.

## 3.3.1

Adopts full-feature Runtime Core 3.3, build `16bdd692faf918d1a959c073ad20318392659f4b`,
ABI 1. Retains the Swift API, ARC/callback/async ownership, default multiplex
and cache-off configuration. No Core feature is compiled out. The C adapter
projects the SDK transport-provider field under its existing Swift-facing name.
Linux ARM64/x64 require glibc 2.36; macOS ARM64 remains 13.0.
Windows ARM64 passed correctness checks and remains a preview.

## 3.2.1

This version uses Runtime Core 3.2, commit `f9e5a632d2d046a5b4e89d5ce0c9042aee5c7b45`,
and ABI 1. The existing connector API and package coordinate carry
forward from 3.0.0. Core 3.2 retains native address validation and interruptible Windows
shutdown under host-pipe pressure. Windows ARM64 remains an evaluation
preview.

## 3.0.0 — 2026-10-30

Released 2026-10-30 through GitHub and SwiftPM as version 3.0.0. Use product
CoAkkaRuntime and rebuild older applications against the current APIs.
Host close can throw; handle cleanup failures as well as operation failures.
Deploy the application's dynamic library and resource bundle together.

AUTO, MULTIPLEXED and monitoring-off remain the defaults. Application handlers
and business rules remain application-owned.

The package includes macOS ARM64, Linux ARM64/x64 and Windows ARM64/x64.
Swift 6.0 is the minimum; tested profiles use Apple Swift 6.2 on macOS and
Swift 6.0.3 on Linux/Windows x64. Windows ARM64 alone remains an evaluation
preview. Swift itself is a released package.

See the [Runtime 3.0.0 changelog](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/CHANGELOG.md) and
[Swift publication receipt](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/releases/2026-10-30-swift-runtime-3.0.0-github.md)
for migration, deployment guidance and platform scope. This main-branch
documentation correction does not change existing tags or release downloads.
