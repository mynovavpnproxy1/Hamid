# NovaVPN / Nova Engine — Project Status

Last updated: 2026-11-24
Canonical tracking file: this document. Update it after every verified milestone; never mark work complete without evidence.

## Current objective
Build Nova's own Android VPN engine with real packet forwarding, low latency, high throughput, stable reconnects, and measurable performance. Do not treat a UI state, successful JNI invocation, or TUN creation as proof of working internet traffic.

## Current phase
**Phase 05 — Connector input trace (partially complete).**

Confirmed on the Jump reference source:
- Android `VpnService` creates the TUN interface.
- TUN file descriptor is handed to the native `hev-socks5-tunnel` bridge.
- A local SOCKS5 endpoint is configured in the bridge path; default observed port was 55412, but runtime value may vary.
- A separate Go/JNI SDK exposes proxy-service and proxy-connector lifecycle APIs.
- Android persists `connectReqID`, `socksPort`, `connectorStartOptions`, and `connectorStartId` from the Flutter method-channel map.
- The VPN manager passes `connectorStartId` and `connectorStartOptions` to `proxyConnectorStart(...)`.
- Socket-protection callback delegates to Android `VpnService.protect(int)`; Nova must fail closed if protection cannot be applied.

Not established:
- The Dart/Flutter producer of connector ID/options.
- The exact server/profile configuration schema.
- The exact relationship between API config-loader output and connector options.
- The precise native proxy core/protocol implementation.
- Any real traffic or performance result.

## Verified milestones and commits
1. Research log created — `03b10cee7a5eb2b103a9ebb1438b0fd9e0740fdd`.
2. TUN/data-path map — `efa636b4800549a4878efa40b3917375b921717f`.
3. Proxy connector lifecycle — `6e415193d58227d40fc2f5b77a52261424536135`.
4. Profile-to-connector boundary — `6c3c8fc08a551013098fb887c1469694ebd97968`.
5. API config-loader boundary — `8bf1b05b55f8f1c49fde9abb0d0675e5da524966`.
6. Engine stack/license candidate survey — `01fe1ba23df6e4cd53ab51ae2c80e5f1e0e22cfd`.
7. Phase 05 connector input trace — `6813a37722be42530630d9bfba4f7f4930cacb1f`.

## Next actions — in order
1. Trace the Flutter/Dart call sites that create the `connect` method-channel map.
2. Trace selected server/node model into `connectorStartId` and `connectorStartOptions`; identify whether the options are inline config or a lookup token.
3. Trace whether API config-loader results feed the selected-node/profile data.
4. Finish the architecture decision for Nova after the exact requirements and license implications are clear.
5. Implement a minimal Nova TUN-to-local-proxy proof of concept using independently written code and vetted dependencies.
6. Verify TCP, DNS, UDP, reconnect, and failure handling with packet-level evidence.
7. Benchmark latency (median/p95), throughput, loss/jitter, CPU, memory, battery, and thermal behavior.
8. Integrate into the Android app, then build and test the APK.
9. Before release, revisit the deferred open-source versus closed-source decision and remind the user to decide. Do not make that decision during engine development.

## Repository privacy
- `mynovavpnproxy1/Jump` was verified as **private** on 2026-11-24.
- `mynovavpnproxy1/Hamid` was verified as **public** on 2026-11-24. The available GitHub connector can read/write files but does not expose a repository-visibility change action. Do not claim this repository is private until its GitHub Settings visibility change is completed and re-verified.
- User's requested target: keep project/source repositories private until the app is finished and ready for release.

## Deferred decision
Open-source versus closed-source distribution is deliberately postponed until the engine and app are complete and release preparation begins. At that point, remind the user and review dependency licenses before publishing.

## Non-negotiable evidence rules
- GitHub work: only report committed after a real commit SHA and fetch verification.
- APK: only report built after a successful build output.
- VPN: only report connected after real traffic passes through the tunnel.
- Preserve working versions; do not overwrite user assets without permission.
- Do not copy proprietary Jump code or binaries into Nova.
