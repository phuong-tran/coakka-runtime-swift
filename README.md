# CoAkka Runtime Swift

![CoAkka](https://raw.githubusercontent.com/phuong-tran/coakka-samples/main/docs/common/assets/brand/coakka-logo.png)

**Your work. Your language. Connected.**

CoAkka Runtime connects named application handlers across languages and
processes for requests, replies and events. Register a handler or call a service from Swift.

[CoAkka Portal](https://coakka.io) · [Benchmarks](https://github.com/phuong-tran/coakka-publish/blob/main/coakka-runtime/benchmark/README.md) · [Pi 5 replay guide](https://github.com/phuong-tran/coakka-publish/blob/main/docs/pi5-benchmark-quickstart.md)

[CoAkka HTTP Runtime](https://github.com/phuong-tran/coakka-publish/tree/main/coakka-http-runtime) serves frontends and HTTP APIs and makes outbound HTTP calls.
[CoAkka Logger](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-logger/README.md) provides bounded application logging with explicit acceptance and delivery outcomes.

- Technical support at [support@coakka.io](mailto:support@coakka.io)
- General inquiries at [contact@coakka.io](mailto:contact@coakka.io)

> Private 3.4.1 candidate. Use the local candidate archive for verification.
> The registry and Git tag commands illustrate installation after publication.

## Contents

- [Overview](#overview)
- [Install and quickstart](#install-and-quickstart)
- [Compatibility and versions](#compatibility-and-versions)
  - [Version 3.4.1](#version-341)
- [Upgrade or migrate](#upgrade-or-migrate)
- [Features and guides](#features-and-guides)
  - [Connection strategy](#connection-strategy)
  - [File Lane](#file-lane)
  - [Stream Lane](#stream-lane)
- [Deployment](#deployment)
- [Samples, benchmarks and support](#samples-benchmarks-and-support)
- [Sponsorship](#sponsorship)
- [License](#license)

## Overview

The Swift connector exposes Core's request, reply and resource contracts
through Swift types and application-owned handlers.

CoAkka is a polyglot, cross-platform ecosystem. Each product has its own
packages, supported hosts and lifecycle. An application can use one product
or combine them.

**CoAkka Runtime** is an embedded runtime for service-to-service and local
application work across languages and hosts. The application owns its
handlers and business logic. Core handles delivery.

- Named targets route request/reply and one-way events to local or peer
  handlers. Envelopes carry the payload and delivery metadata. Core
  matches replies and enforces request deadlines.
- Bounded queues limit admitted work. Core reports refusals, timeouts
  and structured deadletters when delivery fails.
- Versioned route snapshots let supported hosts update routing live.
  Peer connections use multiplexed TCP by default and can use TLS or
  mutual TLS.
- Health, pressure counters and optional monitoring expose delivery
  behavior. File Lane transfers bulk data and Stream Lane carries
  framed streams.

[Runtime guides](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/README.md) ·
[Messages and routing](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/explanation/runtime-message-and-routing-model.md)

**CoAkka HTTP Runtime** is a full HTTP server and client for browser
frontends, HTTP APIs and upstream services. Select a standalone HTTP/1.1, HTTP/2 or HTTP/3 listener,
or serve buffered requests and replies across all three on one HTTPS port
with the MultiProtocol profile. MultiProtocol serves buffered exchanges.
Use a standalone listener for streaming, SSE or WebSocket. The standalone
feature set includes:

- Bounded admission and backpressure limit active exchanges and resource
  use. Typed outcomes identify overload and resource refusals.
- Static frontend assets, single-page application fallback, file downloads
  and byte ranges, plus optional compression for buffered responses.
- Streaming uploads and responses, Server-Sent Events (SSE), and WebSocket
  sessions over HTTP/1.1.
- Outbound HTTP calls with deadlines and cancellation, TLS and mutual TLS
  where supported by the listener profile, and graceful shutdown.
- Health and effective-configuration inspection, optional monitoring,
  and live route or handler updates on supported profiles.

[HTTP Runtime features and protocol support](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-http-runtime/reference/FEATURES.md) ·
[Serve a frontend and backend](https://github.com/phuong-tran/coakka-publish/blob/main/docs/coakka-http-runtime/explanation/frontend-and-backend.md) ·
[HTTP Runtime for Swift](https://github.com/phuong-tran/coakka-publish/tree/main/coakka-http-runtime/swift)

**CoAkka Logger** provides application logging with bounded storage,
explicit admission and delivery outcomes, and observable backpressure.
[Logger guide](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-logger/README.md)

**Optional integrations** include Runtime Addons for tasks such as
acquiring files before File Lane delivery, and HTTP Runtime Inspect for
route inspection and OpenAPI export when a service enables inspection.
[Runtime Addons](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/guides/runtime-addons.md) ·
[HTTP Runtime Inspect](https://github.com/phuong-tran/coakka-publish/blob/main/docs/coakka-http-runtime/inspect/metadata-and-openapi.md)

A Swift service can serve browser traffic through HTTP Runtime, call a
pricing handler in another language through Runtime, and record the outcome
with CoAkka Logger. [Runnable examples](https://github.com/phuong-tran/coakka-samples)

## Install and quickstart

Add the exact Git-backed dependency to your application's `Package.swift`.

```swift
.package(url: "https://github.com/phuong-tran/coakka-runtime-swift.git", exact: "3.4.1")
```

Add the library product to your application target.

```swift
.product(name: "CoAkkaRuntime", package: "coakka-runtime-swift")
```

Import `CoAkkaRuntime` in Swift source and run `swift package resolve`.
The selected version in `Package.resolved` is `3.4.1`, from Git tag `v3.4.1`.
Use the same Git URL and exact version when adding the package in Xcode.

Open the [SwiftPM first-run sample](https://github.com/phuong-tran/coakka-samples/tree/main/coakka-runtime/swift/registry-basic),
set its dependency to `exact: "3.4.1"`, then run `swift run CoAkkaFirstRun`.
The program prints `accepted-hello` and closes the runtime host.

## Compatibility and versions

Connector versions use `MAJOR.MINOR.REVISION`. The first two numbers identify
the Core generation and the last number identifies the connector revision.

## Version `3.4.1`

`3.4.1` is revision 1 on Core 3.4 build `2af7d7bbff82400ef7a4193ea74e764c67c8e5e8`, ABI 1.
The release refreshes the package documentation and keeps the same native SDK.

SwiftPM requires Swift 6.0 or later. It builds the dynamic
`CoAkkaRuntime` library and copies the matching bundled Core resources.

| Target | Platform floor |
| --- | --- |
| macOS ARM64 | macOS 13 |
| Linux x64 and ARM64 | glibc 2.36 |
| Windows x64 | Windows x64 |
| Windows ARM64 | Windows 11 ARM64, preview with focused correctness coverage |

[Platform compatibility](https://github.com/phuong-tran/coakka-publish/blob/main/docs/coakka-runtime/reference/compatibility-matrix.md)

## Upgrade or migrate

Keep the same Git URL and `CoAkkaRuntime` product when upgrading from
3.3.1. Update the exact requirement and run `swift package resolve` again.
For a compatible version range, use `swift package update coakka-runtime-swift`.

When moving from 2.x, recompile and follow the current throwing close and
typed result contracts. Preserve both operation and close outcomes.
[Migration notes](RELEASE_NOTES.md)

## Features and guides

### Request and reply

Use `RuntimeHost.startLocal(...)` for an embedded first run and
`RuntimeHost.start(...)` with explicit routes for an application host.
Register a handler with `registerPayloadHandler(...)` and use
`askPayload(...)` or `askPayloadAsync(...)`. The Core owns matching,
deadlines and terminal outcomes.

### Connection strategy

Omit `connectionStrategy` in `ConnectorStartSpec` for Core's persistent
TCP multiplexing. The default supports up to **8 remote calls per batch**
and **16 in-flight exchanges per connection**. Inspect the selected mode
with `tcpConnectionConfig()` and look up the batch limit in
`deliveryConfig()`. Supply a `TcpConnectionStrategySpec` before startup to
select another mode. Create a new runtime to change it.
[Swift transport configuration](TRANSPORT_CONFIGURATION.md#connection-modes) ·
[Connection strategy guide](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/reference/connection-strategies.md)

### TCP and credentials

Plaintext is the startup default. Supply a `TcpSecuritySpec` on startup
for TLS or mutual TLS and inspect the active mode and credential
generation through `tcpSecurityInfo()`.
[TLS and mutual TLS](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/reference/tls-and-mtls.md)

### Monitoring

Optional collection is off by default. Pass `enableMonitor: true` to
`ConnectorStartSpec`. Read the accepted state at
`startupConfig().monitorEnabled` and use `health()` for public health facts.
[Monitoring guide](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/operations/runtime-monitoring.md)

### Hot reload

Use `applyTcpSecurity(...)` for newer credentials within the active TLS
or mutual TLS mode. Check the apply result and accepted generation. Create
a new runtime to change security mode or connection strategy. Supply routes
through the Swift startup spec.
[Swift credential reload](TRANSPORT_CONFIGURATION.md#tls-reload)

### Shutdown

Use throwing close from the application's owner, outside its handler
callbacks. A failed close retains owners for an explicit retry. Preserve
the triggering operation failure when close also fails.
[Scheduling and shutdown](TRANSPORT_CONFIGURATION.md#scheduling-and-shutdown)

### File Lane

Use `FileLane` to move bulk files. Core owns transfer status and owner grants.
[File transfer guide](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/guides/runtime-file-transfer.md)

### Stream Lane

Use `StreamLane` for framed streams. Copy borrowed bytes within a callback
if they must outlive it.
[Streaming guide](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/guides/runtime-streaming.md)

## Deployment

Ship the app, the dynamic `CoAkkaRuntime` module, its resource bundle and
the matching Swift runtime closure together. The loader selects its Core
image relative to the application's bundle.

| Environment | Where to start |
| --- | --- |
| LAN | Connect processes over TCP using reachable endpoints. Configure TLS or mutual TLS when the deployment requires authenticated peers. [Cluster routing](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/guides/runtime-cluster-routing.md) |
| Containers and Kubernetes | Set runtime identity and routes at startup. Use your service DNS and normal rollout process. [Container and Kubernetes guide](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/operations/containerized-runtime.md) |
| Bare-metal hosts and VMs | Install the package for the supported OS, architecture and app-host version. Follow the platform and lifecycle checks for your service. [Production readiness](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/operations/production-readiness.md) |
| Edge and IoT gateways | Use a compatible host, such as a Raspberry Pi 5 running Linux ARM64. Check the native package and app-host floors first. [Edge and IoT guide](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/previews/edge-iot-android.md#edge-linux-first) |

[Runtime operations guide](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/operations/README.md)

## Samples, benchmarks and support

- [CoAkka Samples](https://github.com/phuong-tran/coakka-samples) for runnable examples across the ecosystem.
- [CoAkka Publish](https://github.com/phuong-tran/coakka-publish) for releases, archives, checksums and platform evidence.
- [Runtime benchmarks](https://github.com/phuong-tran/coakka-publish/blob/main/coakka-runtime/benchmark/README.md) and the [benchmark quickstart](https://github.com/phuong-tran/coakka-publish/blob/main/docs/pi5-benchmark-quickstart.md).
- [CoAkka documentation](https://github.com/phuong-tran/coakka-samples/blob/main/docs/README.md) and the [AI-assisted integration guide](https://github.com/phuong-tran/coakka-samples/blob/main/docs/coakka-runtime/guides/ai-assisted-integration.md). Use the exact package and runnable sample when generating application code.

[Contact and support guide](https://github.com/phuong-tran/coakka-samples/blob/main/docs/common/contact-and-support.md)

## Sponsorship

Sponsorship helps maintain CoAkka's connector testing, documentation
and releases. [Sponsor CoAkka on GitHub](https://github.com/sponsors/phuong-tran).
For sponsorship and licensing inquiries, email
[contact@coakka.io](mailto:contact@coakka.io).

## License

**Free for application use, including commercial and production use.**

Connector source, types, samples and documentation use the
[Apache License 2.0](https://github.com/phuong-tran/coakka-samples/blob/main/LICENSE).
Bundled native files use the
[CoAkka Native Artifact License 1.2](https://github.com/phuong-tran/coakka-samples/blob/main/NATIVE-LICENSE.md).
The native terms permit ordinary application, commercial and SaaS use.
Offering CoAkka itself as a managed runtime or infrastructure requires a
separate agreement. Each package includes offline license and notice files.
[Package licensing](https://github.com/phuong-tran/coakka-samples/blob/main/docs/common/package-licensing.md)
