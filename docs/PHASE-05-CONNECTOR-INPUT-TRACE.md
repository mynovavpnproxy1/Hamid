# Phase 05 — Connector input and lifecycle trace

## Scope
Trace the Android/Flutter boundary that supplies the proxy connector's start arguments, follow their persistence into the VPN service manager, and identify what is still unknown about the actual server/profile configuration.

Reference source: `mynovavpnproxy1/Jump`
Inspected revision: `953de72c84a6605844795b49233bd6b7cc35715c`

## Confirmed source observations

### 1. Flutter method-channel payload is persisted by the Android plugin
File:
`JumpJumpVPN_v3.5.2(352)_src (1)/smali/app/jumpjumpvpn/jumpjumpvpn/xvpn_core/XvpnCorePlugin.smali`

The plugin's `connect` handler reads these map keys and writes them to SharedPreferences:
- `connectReqID` → integer
- `socksPort` → integer
- `connectorStartOptions` → string
- `connectorStartId` → string

The source explicitly obtains each value from the incoming method-channel map. This establishes the handoff contract at the Android plugin boundary. It does not reveal who originally constructs the values in Dart/Flutter.

### 2. VPN service manager reads the stored values
File:
`JumpJumpVPN_v3.5.2(352)_src (1)/smali/app/jumpjumpvpn/jumpjumpvpn/vpn/service/i.smali`

The manager reads `connectorStartOptions`, `connectorStartId`, and `connectReqID` from SharedPreferences. The values are then used during connector startup.

### 3. Native connector call
The manager constructs a `ProxyConnectorSupportSet` callback and calls:

```java
Xvpnmobilesdk.proxyConnectorStart(
    connectorStartId,
    callback,
    connectorStartOptions
);
```

The SDK declaration is in:
`JumpJumpVPN_v3.5.2(352)_src (1)/smali_classes5/xvpnmobilesdk/Xvpnmobilesdk.smali`

The callback interface declares:
- `connectFinished(String, boolean, String)`
- `fdConnProtect(long)`
- `logOutput(String)`
- `networkStatusChanged(long)`
- `shutdown(long)`

The log string `proxyConnectorStart success` occurs after the JNI call. It is not proof that the remote proxy is reachable or that user packets are forwarded.

### 4. Separate API config-loader input
File:
`JumpJumpVPN_v3.5.2(352)_src (1)/smali/app/jumpjumpvpn/jumpjumpvpn/xvpn_core/XvpnCorePlugin$r2.smali`

The API config loader method receives `startID` and `optionsJson`, then forwards them into the API-config-loader lifecycle. This is a separate method-channel operation. No direct equality or dependency between its arguments and `connectorStartId` / `connectorStartOptions` has been proven.

## What this phase establishes
The Android-side path is now confirmed:

Flutter method-channel map
→ Android plugin persists connector arguments
→ VPN service manager reads them
→ Go/JNI SDK receives connector ID and options string
→ callback reports connector lifecycle events and protects sockets.

## Still unresolved
1. Which Dart/Flutter code creates `connectorStartId` and `connectorStartOptions`.
2. Whether these values encode a selected server, a remote profile ID, a serialized node configuration, or a server-side lookup token.
3. How the selected server/profile is retrieved and validated.
4. Whether API config-loader output feeds connector arguments, and if so through which exact code path.
5. The schema of the native connector options and the protocol/core implementation behind the JNI boundary.

## Next investigation
Trace Flutter/Dart call sites that invoke the `connect` method-channel operation and build the four-key map. Then trace the selected-node/profile model and any config-loader result consumption. Do not infer the native JSON schema from key names or logs.

## Nova Engine implications
Nova must define its own explicit, versioned connection request and profile schema. A connection request must bind a validated profile to a connector instance, keep the TUN/SOCKS port separate from server identity/options, and fail closed if socket protection fails. The UI must not report CONNECTED until independent TCP and DNS/UDP traffic checks pass.

## Evidence files
- `XvpnCorePlugin.smali`
- `XvpnCorePlugin$r2.smali`
- `vpn/service/i.smali`
- `xvpnmobilesdk/Xvpnmobilesdk.smali`
- `xvpnmobilesdk/ProxyConnectorSupportSet.smali`

## Status
Phase 05: Android-to-JNI connector argument handoff confirmed; original producer and payload schema remain unknown.
No Jump binaries or proprietary SDK code were copied into Nova. No Nova engine implementation, APK build, or real traffic test was performed.
