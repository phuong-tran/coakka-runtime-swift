# CoAkka Runtime Swift 3.3.1

![CoAkka](https://raw.githubusercontent.com/phuong-tran/coakka-samples/main/docs/common/assets/brand/coakka-logo.png)

CoAkka Runtime embeds a native runtime in a Swift application. Register
handlers under target names to exchange requests, replies and deadletters.
The package includes File Lane, Stream Lane and TCP with TLS or mutual TLS.

For HTTP servers and clients in Swift, see the separate
[CoAkka HTTP Runtime for Swift](https://github.com/phuong-tran/coakka-publish/tree/main/coakka-http-runtime/swift).

## Install or upgrade with Swift Package Manager

Add or update the dependency in your application's `Package.swift`.

```swift
.package(url: "https://github.com/phuong-tran/coakka-runtime-swift.git", exact: "3.3.1")
```

Use the existing product in your application target.

```swift
.product(name: "CoAkkaRuntime", package: "coakka-runtime-swift")
```

Import `CoAkkaRuntime` in Swift source. Run `swift package resolve` and
check that `Package.resolved` selects version `3.3.1`. For a dependency
already declared with a compatible version range, use
`swift package update coakka-runtime-swift`. Xcode projects use the same
Git URL and version requirement.

In `3.3.1`, `3.3` identifies the bundled Core generation and the final
`1` is the Swift connector's first revision on it. The package includes
Core build `16bdd692faf918d1a959c073ad20318392659f4b` (ABI 1) and retains
the Swift API and product used by 3.2.1.

## Build requirements

The manifest requires Swift 6.0 or later. Tested toolchains use Apple Swift
6.2 on macOS ARM64 and Swift 6.0.3 on Linux ARM64/x64 and Windows x64/ARM64.
Linux requires glibc 2.36 or newer. The macOS minimum is 13. Windows ARM64
remains a preview and passed correctness checks on Windows 11 ARM64.
[Platform evidence](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/reference/runtime-package-platform-evidence.md)

SwiftPM builds the library and copies the bundled Core resources.

## First run

Open the [SwiftPM sample](https://github.com/phuong-tran/coakka-samples/tree/main/coakka-runtime/swift/registry-basic),
set the dependency to `exact: "3.3.1"` and run `swift run CoAkkaFirstRun`.
It sends a local request, prints `accepted-hello` and closes the host.

## Application ownership

Import CoAkkaRuntime, start a host with application identity/routes, register a
bounded handler and make typed requests. Follow the complete
[Swift sample](https://github.com/phuong-tran/coakka-samples/tree/main/coakka-runtime/swift/registry-basic)
for ordinary SwiftPM integration and throwing scoped cleanup.

Core owns configuration defaults, effective settings, capability probes,
request delivery, deadlines, cancellation, terminal causes and native shutdown.
Omission selects AUTO execution and MULTIPLEXED connections through Core.
Omitted queue intent forwards zero for Core normalization. Inspect accepted
Core facts rather than reporting input preferences as observed behavior.

Swift owns ARC, Swift task/callback scheduling and representation safety across
the C boundary. Borrowed native spans do not outlive their Core lease.
Callbacks retain their required owners until retirement. A failed throwing
close preserves owners for explicit retry; application cleanup must preserve
both the operation failure and a close failure.

The engine uses Core-owned delivery and doorbell wakeup intent. Legacy output
FD/pipe payload parsing is not the normal reader path. File and Stream share
the same typed status/ownership law; unknown numeric Core values remain unknown.

## Deployment

Deploy the app, dynamic CoAkkaRuntime module, its resource bundle and the
matching ordinary Swift language runtime closure together. The package resource
loader selects an owned OS/CPU image and uses application-relative bundle roots;
it does not rely on an absolute SwiftPM build-tree path. Native-path overrides
are development fixtures and are absent from installed-consumer qualification.

## Migration from 2.x

Recompile against 3.3.1. Host close can throw. Replace nonthrowing defer
cleanup with a scope that records both causal failures. Runtime values and
metadata now project the current typed Core contracts. Update names from the
current API/sample rather than copying another language's identifiers.

Browse [CoAkka Samples](https://github.com/phuong-tran/coakka-samples) for
examples across languages. The [Runtime benchmark page](https://github.com/phuong-tran/coakka-publish/blob/main/coakka-runtime/benchmark/README.md)
is the home for public benchmark results.

See [transport configuration](TRANSPORT_CONFIGURATION.md),
[release verification](RELEASE.md), [release notes](RELEASE_NOTES.md) and the
[shared documentation](https://github.com/phuong-tran/coakka-samples/blob/main/docs/README.md).

## License

Connector source uses [Apache License 2.0](LICENSE). The bundled Core uses
the [CoAkka Native Artifact License 1.2](NATIVE-LICENSE.md). See the
[package license map](PACKAGE-LICENSE.md) and [NOTICE](NOTICE).
