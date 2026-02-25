lwIP comes with a constrained TLS 1.3 implementation designed specifically for the TI-84+ CE. It implements the minimal set of primitives required for interoperable TLS 1.3 connections:

* x25519 Ephemeral Elliptic Curve Diffie-Hellman.
* Signed SPKI-pinned trust model
* AES-128-GCM_SHA-256
* ECDHE and PSK connection paths with PSK-based session resumption.
* A hardware entropy-collection algorithm that hashes samples of the most statistically random address of SRAM and compresses it via XOR to generate rand_u32 output.

The implementation was developed with careful attention to RFC compliance within the constraints of a 15 MHz embedded platform. Certain performance-drive tradeoffs were required (ex: SPKI pinning as validation as opposed to full chain signature verification). **This TLS stack is engineered for the constrained platform listed and should not be assumed to provide the same security margins, attack surface hardening, or validation depth as a full desktop-class TLS implementation.** Some of this is due to the operational mechanics of the device itself and is beyond our ability to just abstract out via software. Elaboration to follow.