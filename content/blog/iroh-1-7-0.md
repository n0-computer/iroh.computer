+++
title = "iroh 1.7.0 - Post-Quantum Key Exchange by Default"
description = "Release of iroh v1.7.0, alongside noq v1.7.0: protecting connections against store-now-decrypt-later by default"
date = "2026-12-10"
author = "ramfox"
social_image = ""
+++

Welcome to a new release of `iroh`, a modular networking stack in Rust, for building direct connections between devices.

The NSA said "jump" and here we are, speeding up our move to post-quantum cryptography. While it's unclear what the actual issues are (what is affected? how affected is it?), it's clear that switching to hybrid keys for key exchange is a sensible move at this point.

1.7.0 is the first step outlined by our previous [post-quantum keys post][pqc-post]: `iroh` now prefers a post-quantum key exchange by default, in every build, including `iroh-relay` and `iroh-dns-server`.

This post covers what changed, how to enforce it in your app, how we recommend building your relays and DNS servers, and 2.0 plan updates.

## Post-Quantum Key Exchange by Default

Until now, `iroh` used `X25519` as its preferred TLS key exchange. You could opt in to the hybrid `X25519MLKEM768` exchange, as we [described earlier][pq-handshakes], but only by switching to the `aws-lc-rs` crypto backend, which needs a C toolchain and doesn't build for the browser.

In 1.7.0, `iroh` prefers `X25519MLKEM768` out of the box. It's a hybrid of `X25519` and ML-KEM-768 ([RFC 10024][rfc10024]), so it's at least as secure as what `iroh` offered before. This is the part that protects against "harvest now, decrypt later": traffic recorded today can't be decrypted later by someone with a quantum computer, or by a future weakness in `X25519`.

To make this work without `aws-lc-rs`, `noq` gained a pure Rust `X25519MLKEM768` key exchange for the `ring` backend, using the RustCrypto `ml-kem` crate. `iroh` turns it on with a new `tls-ring-ml-kem` feature, which replaces `tls-ring` in the default features.

This is backwards compatible. A 1.7.0 endpoint offers both the hybrid and the plain `X25519` key shares, so it can still connect to older endpoints, relays, and DNS servers without an extra round trip. Older endpoints connecting to a 1.7.0 endpoint keep using `X25519`.

There is a cost. The post-quantum key share adds around 1KiB to the handshake, so the `ClientHello` no longer fits in a single QUIC packet. On a path with 100ms round trip time, our simulations put the handshake at around 134ms, up from 107ms. However, there are no extra round trips.

See [PR #4757], [PR #4760], and [noq PR #937] for more details.

### Rejected Handshakes No Longer Hang

A `ClientHello` that spans two packets exposed a bug in `noq`. When a server rejected it, for example because the two sides had no ALPN in common, it never sent a close. Instead of an error, the client waited until its idle timeout. You could already hit this with a long list of ALPNs, but with the post-quantum key share every `ClientHello` spans two packets.

`noq` 1.7.0 now sends the close, so the client gets the error right away. Thanks to contributor [shubham-kaushal][sk] for reporting it with a test and a fix. See [noq#892] and [noq PR #943] for more details.

### Requiring Post-Quantum

To require `X25519MLKEM768`, give the endpoint a crypto provider that only offers that group. With the default `ring` backend, the group comes from `noq`, so add `noq` as a dependency with the `ring-ml-kem` feature:

```toml
noq = { version = "1.7", features = ["ring-ml-kem"] }
```

```rust
use std::sync::Arc;

use iroh::{Endpoint, endpoint::presets};
use rustls::crypto::{CryptoProvider, ring};

let provider = CryptoProvider {
    kx_groups: vec![noq::crypto::rustls::X25519MLKEM768],
    ..ring::default_provider()
};
let endpoint = Endpoint::builder(presets::N0)
    .crypto_provider(Arc::new(provider))
    .bind()
    .await?;
```

With `aws-lc-rs`, use `aws_lc_rs::kx_group::X25519MLKEM768` and `aws_lc_rs::default_provider()` instead.

This applies to every TLS connection the endpoint makes: to other endpoints, but also to relays and DNS servers. Any that don't support the group will fail the handshake. So, only do this once all the endpoints and servers you talk to are on 1.7.0.

### Feature Flag Changes

- `tls-ring-ml-kem` is new, on by default, and implies `tls-ring`. If you build with `default-features = false` and `tls-ring`, you keep the classical `X25519` exchange. Add `tls-ring-ml-kem` to get the hybrid one.
- `tls-aws-lc-rs` now prefers the post-quantum exchange as well.
- If both `tls-ring` and `tls-aws-lc-rs` are enabled, `iroh`, `iroh-relay`, and `iroh-dns-server` now use `aws-lc-rs`. Before, `ring` won.

## Building Your Relays and DNS Servers

If you run your own servers, upgrade them to 1.7.0 so they can offer the hybrid exchange to your endpoints.

### `iroh-relay`

The relay binary used to hard-code `ring`, so it could only ever use `X25519`, no matter which features you built it with. It now uses the same default provider as the library, and prefers `X25519MLKEM768` on its HTTPS listener and for its outbound HTTPS calls, such as access control callbacks. Thanks to [w3irdrobot][w3irdrobot] for raising this in [#4747].

The default build works. We recommend building relays with `aws-lc-rs`, which is faster:

```
cargo build \
  --profile optimized-release \
  --package iroh-relay \
  --features server,tls-aws-lc-rs
```

`aws-lc-rs` needs a C toolchain to build.

### `iroh-dns-server`

The DNS server only supported `ring`, so its HTTPS server, which handles pkarr publishing and DNS-over-HTTPS, could only offer `X25519`. It now has the same `tls-ring`, `tls-ring-ml-kem`, and `tls-aws-lc-rs` features as `iroh-relay`, with `tls-ring-ml-kem` on by default. The HTTPS server and its Let's Encrypt client both prefer `X25519MLKEM768`. The old `ring` feature still works, as an alias for `tls-ring`.

As with the relay, the default build works, but we recommend building with `aws-lc-rs`:

```
cargo build \
  --profile optimized-release \
  --package iroh-dns-server \
  --features tls-aws-lc-rs
```

See [PR #4765] for more details.

### n0's Public Servers

n0's public servers have been updated to use `X25519MLKEM768`.

### Hosted Relays

We've applied a security update to the shared relays hosted by number0 through [Iroh Services](https://services.iroh.computer). You don't need to do anything for those.

If you run dedicated relays, you'll need to update them yourself. Go to your project page, click the three-dot menu next to each relay, and select **Update**.

#### What's Changing

Your relays will move to the latest 1.x release (1.7.0). Every 1.x release is backwards compatible, so your applications will keep working as they do now.

#### What to Expect

- If you run more than one dedicated relay, or have shared relays in your relay map: you won't have any downtime as long as you update one relay at a time. For a few seconds while each relay restarts, new connections might take slightly longer to set up.
- If you run a single dedicated relay with no fallback: the relay will restart briefly. This usually takes under 20 seconds and at most about a minute. The relay mainly helps set up new connections and acts as a backup, so most users won't notice.

If you'd like to avoid even that brief restart in the future, you can add our shared relays to your relay map as a fallback.

## Other Fixes

- `IncomingZeroRttConnection::handshake_completed()` could return `Ok` on a resumed session even when the connection was lost before the client finished the handshake. It now returns an error, and `EndpointHooks::after_handshake` no longer runs for those connections. See [PR #4742].

## The Road to 2.0

The key exchange protects the contents of your connections. The other half is identity: an `EndpointId` is an `Ed25519` public key, and a break there would let someone impersonate an endpoint. It doesn't put past traffic at risk the way a broken key exchange does, but it still has to change, and changing it is a breaking change. That's `iroh` 2.0.

This is less urgent than the key exchange. Post-quantum key exchange already covers the most pressing threat (harvest now, decrypt later). And `EndpointId`s tend to be much shorter-lived than, say, the keys behind a crypto wallet, so they're less exposed to an attack that's years away.

Still, we expect 2.0 very soon. It will contain the identity change and nothing else. Anything we had planned for 2.0 before now moves to 3.0.

What we know so far:
- We want to keep `EndpointId`s small and easy to work with, but post-quantum public keys are much larger.
- Likely this means that `EndpointId`s will be the hash of some combination between an `Ed25519` and an ML-DSA key, so they stay 32 bytes.
- We are unsure how much interop `iroh` 1.0 and 2.0 endpoints will have with each other.

## What's Next?

Be on the lookout for a more concrete 2.0 proposal and additional security fixes!

As always, the full set of changes is in the [changelog].

See you at the next release, and keep [filing](https://github.com/n0-computer/iroh/issues) those bugs!

[pqc-post]: /blog/iroh-the-nsa-and-pqc
[pq-handshakes]: /blog/iroh-post-quantum-handshakes
[rfc10024]: https://datatracker.ietf.org/doc/rfc10024/
[PR #4742]: https://github.com/n0-computer/iroh/pull/4742
[PR #4757]: https://github.com/n0-computer/iroh/pull/4757
[PR #4760]: https://github.com/n0-computer/iroh/pull/4760
[PR #4765]: https://github.com/n0-computer/iroh/pull/4765
[noq PR #937]: https://github.com/n0-computer/noq/pull/937
[noq#892]: https://github.com/n0-computer/noq/issues/892
[noq PR #943]: https://github.com/n0-computer/noq/pull/943
[#4747]: https://github.com/n0-computer/iroh/issues/4747
[w3irdrobot]: https://github.com/w3irdrobot
[sk]: https://github.com/shubham-kaushal
[changelog]: https://github.com/n0-computer/iroh/releases/tag/v1.7.0
