# Mobile Pairing

Plan 17 ships an iOS Share Extension and an Android share-target Activity that forward files to a paired desktop running `seck mcp`. Transport is **WireGuard bound to a LAN/loopback address** — there is no cloud relay. PSK-paired via QR code with a SHA3-256 fingerprint the user confirms on both sides.

## Flow

```
desktop                          mobile
───────                          ──────
seck pair --bind=192.168.1.5:51820
  → generates X25519 keypair + 32-byte PSK
  → displays QR with PairingBundle JSON
  → prints SHA3-256(host_public ‖ psk) for verify
                                 scans QR
                                 parses PairingBundle
                                 computes the same SHA3-256
                                 displays it to user
user compares 8x8 hex on both screens
  ↓
both confirm
  ↓
desktop: WgEndpoint::set_peer(mobile_pub)
                                 mobile: BoringTun tunnel up
                                 sends JSON-RPC "seck.analyze" over WG
desktop: routes request to seck mcp
desktop ─analyze─→ sandboxed reader ─report─→ desktop
                                 receives report, renders
```

## Why LAN, not internet

The mobile can only reach seck if both devices are on the same LAN. The pairing-bundle builder (`crates/seck-pair::pairing::build_bundle_with_ip`) refuses any non-RFC1918/RFC4193/RFC6598/loopback/link-local IP. Public addresses (8.8.8.8, 1.1.1.1, 2606:4700::, …) are explicitly rejected.

This is enforced in code, not by config:

```rust
pub fn is_private_ip(ip: &IpAddr) -> bool {
    match ip {
        IpAddr::V4(v4) => v4.is_loopback() || v4.is_private()
            || v4.is_link_local()
            || matches!(v4.octets(), [100, b, _, _] if (64..=127).contains(&b)),
        IpAddr::V6(v6) => v6.is_loopback() || (v6.segments()[0] & 0xfe00) == 0xfc00,
    }
}
```

12 unit tests + 9 integration tests cover the discriminator.

## Pairing bundle

```rust
pub struct PairingBundle {
    pub host_public_hex: String,         // 32-byte X25519 public key
    pub psk_hex: String,                 // 32-byte PSK
    pub host_endpoint: String,           // ip:port (must be private)
    pub fingerprint_sha3_256: String,    // SHA3-256(host_public || psk)
}
```

The fingerprint is computed from `host_public || psk` so even if both sides have the public key (it goes through the QR), they still need the PSK to derive the same fingerprint. An attacker who can read the QR over-the-shoulder cannot pair as the mobile without the PSK; an attacker who's intercepted the QR cannot impersonate the host without the host's secret key.

The displayed fingerprint is grouped 8×8 for legibility:

```
9a3f8b1c d4e5f607 12345678 90abcdef
fedcba09 87654321 11223344 55667788
```

## CLI

```sh
seck pair                          # bind 127.0.0.1:51820, advertise loopback
SECK_PAIR_LAN_IP=192.168.1.5 seck pair --bind=0.0.0.0:51820
```

The terminal renders the QR via `qrcode` crate's Unicode half-block (`Dense1x2`) — works in any modern terminal with Unicode font support.

## iOS Share Extension

`platform/ios/SeckShare/` — Swift Package + Xcode project.

```
Sources/
  ShareViewController.swift     — SLComposeServiceViewController
                                  loads file from extension context,
                                  hands to WGClient
  WGClient.swift                — loads PairingBundle from App Group,
                                  builds JSON-RPC seck.analyze,
                                  forwards via BoringTun
Info.plist                       — NSExtension, share-services
Package.swift                    — SwiftPM
```

The BoringTun glue (the actual UDP send/receive) is left to the executor build — multiple Swift wrappers exist for BoringTun and pinning one is out of scope for the scaffold. Plug your favorite.

## Android share-target

`platform/android/seckshare/` — AGP project, Kotlin.

```
src/main/
  AndroidManifest.xml            — ACTION_SEND of any MIME
  java/net/seck/share/
    MainActivity.kt              — reads URI bytes, calls WGClient
    WGClient.kt                  — mirrors iOS flow
build.gradle.kts
```

Same BoringTun pluggability story as iOS — the JNI bridge to cloudflare/boringtun is the executor's choice.

## Testing

```sh
cargo test -p seck-pair                  # 12 unit tests
( cd tests/pair && cargo test )           # 9 integration tests
seck pair --bind 127.0.0.1:51820         # smoke: QR + fingerprint
```

The 9 integration tests cover:

- handshake: distinct keypairs, JSON round-trip, 64-hex fingerprint
- unpaired-refused: zero-peer refused, silent re-pair refused, new endpoint starts unpaired
- LAN-only: private IPs accepted (v4 + v6), public IPs refused, ULA accepted

## Threat model

| Attacker | Defense |
|---|---|
| On the open internet | Cannot reach the WG endpoint — it's bound to LAN only. |
| On the same LAN, no QR | Cannot pair — needs the PSK from the QR. |
| Sees the QR over-shoulder | Has host_public + PSK + endpoint. Can send packets, but the mobile's own peer key is already paired; the desktop's `set_peer` rejects re-pairing. Re-pairing requires `seck pair` again on the desktop, which generates a new keypair. |
| Compromised desktop | Has the host's secret key. The mobile would still see the same fingerprint, so the only mitigation is operational (notice the desktop is compromised). |
| Compromised mobile | Can extract the PSK and impersonate the mobile on the LAN. Mitigation: revoke by re-pairing. |

## See also

- [[CLI Reference#seck-pair]]
- [[Architecture]]
