+++
title = "iroh 1.1.0 - Security fixes"
description = "Release of iroh v1.1.0"
date = "2026-09-01"
author = "Floris Bruynooghe"
social_image = ""
+++

Welcome to a new release of `iroh`, a modular networking stack in Rust, for building direct connections between devices.

Our first minor release contains small additions to the relay API and some bug fixes, a few of which fix security issues. These are especially important for folks who are running their own relays.

# Security issues {#security-issues}

This release includes a few fixes for security issues reported to us by users!

## A specially-crafted malicious relay packet could pin a cpu core to 100 {#a-specially-crafted-malicious-relay-packet-could-pin-a-cpu-core-to-100}

The relay server sends user datagrams between two connected endpoints. As an optimisation, the relay has a message type that allows a batch of datagrams to be delivered at once. Previously, it was possible to craft such a batch of messages that would trigger a bug in the receiver, which would then get stuck in a tight loop, consume 100% cpu and no longer read any datagrams from that relay.

See the [security advisory](https://github.com/n0-computer/iroh/security/advisories/GHSA-7cq4-mhxw-xw78) for details.

## Deserialising a `CustomAddr`'s `EndpointAddr` could trigger a panic {#deserialising-a-customaddr-s-endpointaddr-could-trigger-a-panic}

The `EndpointAddr` struct supports deserialising with `serde`. It also supports an experimental `CustomAddr` variant. It turns out it was possible to craft an `EndpointAddr` that contained a `CustomAddr` that would trigger an out-of-bounds index operation.

See the [security advisory](https://github.com/n0-computer/iroh/security/advisories/GHSA-jx4g-cg2x-jc35) for details.

## UDP datagrams could be directed to unrelated peers {#udp-datagrams-could-be-directed-to-unrelated-peers}

As part of NAT traversal a malicious endpoint can ask the peer to send NAT probes, small UDP datagrams, to an IP address that does not belong to itself. This is entirely normal: the NAT probes are small, are entirely encrypted QUIC packets that only the designated endpoint can decrypt, and are sent at a really low interval to avoid abuse. Receivers of such misdirected datagrams see this as general "internet noise" and ignore them.

While entirely harmless, it is also relatively easy for iroh to avoid these useless "noise" packets from flowing over the relay transport.

See the [security advisory](https://github.com/n0-computer/iroh/security/advisories/GHSA-vwh7-9883-83xj) for details.

## Relay Rate-Limiting warning {#relay-rate-limiting-warning}

The relay protocol has a new message: `Status::RateLimited`. It will send this message to an endpoint if it is being rate-limited. `Iroh` surfaces this message as a warning.

## What's next? {#what-s-next}

We expect the next few releases to keep this rhythm: happy maintenance releases every few weeks, with small fixes for corner cases and invisible improvements. As always, the full details are in the changelogs for [iroh](https://github.com/n0-computer/iroh/releases/tag/v1.1.0) and [noq](https://github.com/n0-computer/noq/releases/tag/noq-v1.1.0).

See you at the next release, and keep [filing](https://github.com/n0-computer/iroh/issues) those bugs!
