# Nova Engine — Engineering Log

## Project objective
Build an independent Android VPN engine for NovaVPN. The primary acceptance criteria are real packet forwarding, high throughput, low latency, stable reconnects, and measurable performance. A UI "Connected" state alone is not evidence of a working tunnel.

## Working rules
- Implement independently; do not copy proprietary JumpJumpVPN code or native binaries.
- Reuse third-party components only after checking their licenses and Android/ABI compatibility.
- Do not claim a build, commit, connection, or performance result without direct evidence.
- Keep each phase documented with source references, decisions, tests, and commit identifiers.
- Do not overwrite or delete existing user files without explicit approval.

## Phase 1 — JumpJumpVPN architecture reconnaissance

Reference repository: https://github.com/mynovavpnproxy1/Jump
Observed source revision: `953de72c84a6605844795b49233bd6b7cc35715c`

### Confirmed observations
1. Android VPN service class:
   `JumpJumpVPN_v3.5.2(352)_src (1)/smali/app/jumpjumpvpn/jumpjumpvpn/vpn/service/V2RayVpnService.smali`
   - Extends Android `VpnService`.
   - Loads native library `hev-socks5-tunnel`.
   - Declares native start/stop entry points `TProxyStartService(String, int)` and `TProxyStopService()`.
   - Builds an Android VPN interface and stores a `ParcelFileDescriptor`.
   - Calls `Xvpnmobilesdk.initProxyService()`, `initProxyConnector()`, and `initNetDetectService()`.
   - Implements Android VPN socket protection through `VpnService.protect(int)`.

2. Go/JNI SDK bridge:
   `JumpJumpVPN_v3.5.2(352)_src (1)/smali_classes5/xvpnmobilesdk/Xvpnmobilesdk.smali`
   - Loads its native implementation through `go.Seq.touch()` and native `_init()`.
   - Exposes native proxy service, proxy connector, proxy prober, API config, network detection, traffic statistics, and logging methods.
   - This confirms a Go/JNI boundary, but does not reveal the complete Go implementation or prove which protocol cores are embedded.

3. Tunnel architecture hypothesis (not yet fully proven):
   Android `VpnService` / TUN ↔ native tunnel bridge ↔ local SOCKS5 endpoint ↔ proxy core.
   The presence of `hev-socks5-tunnel` and TProxy native entry points supports this direction. Exact socket handoff, port, routing details, and protocol implementation still require tracing.

### Important unknowns
- Exact SOCKS5 bind address and port.
- Exact TUN file-descriptor handoff and native TProxy configuration.
- Embedded protocol implementations and supported configuration formats.
- Native library ABI coverage and licensing.
- Whether the observed MTU and routing choices are adaptive or hard-coded.
- Measured throughput, latency, packet loss, battery use, and reconnect behavior.

### Engineering decisions
- Treat Jump as a behavioral/architectural reference only.
- Do not copy `libgojni.so`, `libhev-socks5-tunnel.so`, SDK classes, or other proprietary assets into Nova.
- Evaluate clean, licensed components for Nova's own TUN-to-proxy data path.
- Optimize based on repeatable benchmarks, not guessed MTU values or marketing claims.

## Phase 2 — Next tasks
1. Trace all call sites and arguments around `TProxyStartService`, VPN builder setup, and file-descriptor lifecycle.
2. Identify the exact local SOCKS5 endpoint and native configuration format.
3. Inspect native libraries and bundled metadata only to map interfaces/dependencies; do not reuse binaries without license clearance.
4. Inspect the Nova Android repository and map its existing `VpnService`, native/JNI, and configuration layers.
5. Select a license-compatible engine architecture and define an end-to-end traffic test before implementation.

## Evidence
- Jump service source: https://github.com/mynovavpnproxy1/Jump/blob/953de72c84a6605844795b49233bd6b7cc35715c/JumpJumpVPN_v3.5.2(352)_src%20(1)/smali/app/jumpjumpvpn/jumpjumpvpn/vpn/service/V2RayVpnService.smali
- Jump Go/JNI API surface: https://github.com/mynovavpnproxy1/Jump/blob/953de72c84a6605844795b49233bd6b7cc35715c/JumpJumpVPN_v3.5.2(352)_src%20(1)/smali_classes5/xvpnmobilesdk/Xvpnmobilesdk.smali

## Status
Phase 1 reconnaissance: partial; key service and JNI boundary identified.
No Nova engine code has been implemented yet. No APK build or real traffic test has been performed.


## Latest verified progress — 2026-11-24

- Phase 05 traced the Android/Flutter connector argument handoff through SharedPreferences into the Go/JNI `proxyConnectorStart` call.
- The original Flutter/Dart producer and exact connector-options schema remain unknown.
- Detailed evidence: [PHASE-05-CONNECTOR-INPUT-TRACE.md](PHASE-05-CONNECTOR-INPUT-TRACE.md).
- Ongoing milestone register and next-action queue: [PROJECT_STATUS.md](PROJECT_STATUS.md).
- Open-source versus closed-source distribution remains deferred until the engine and app are complete and release preparation begins.


## Phase 06 — Xray native TUN candidate found (2026-11-24)

Reviewed the account-accessible `mynovavpnproxy1/flutter_v2ray_client` repository. Its Android VPN service establishes a `VpnService` TUN interface and passes the TUN FD directly to Xray's `CoreController.startLoop(config, tunFd)`, using an Xray `tun` inbound. This is a potentially simpler data path than the Jump TUN-to-SOCKS bridge.

Source review also found risks that Nova must avoid:
- Native socket protection is fail-open when the callback listener is missing.
- The manager marks the state CONNECTED after core startup, without independently proving user traffic.
- The plugin's MIT license does not by itself establish redistribution rights for the bundled `libv2ray.aar` and all native dependencies.

This candidate is documented but not approved or integrated. The AAR's exact provenance/license must be checked, and the active Nova app repository must be located before implementation.

Detailed report: [PHASE-06-XRAY-TUN-CANDIDATE.md](PHASE-06-XRAY-TUN-CANDIDATE.md)
