lwIP comes with a constrained TLS 1.3 implementation designed specifically for the TI-84+ CE. It implements the minimal set of primitives required for interoperable TLS 1.3 connections:

* x25519 Ephemeral Elliptic Curve Diffie-Hellman.
* Signed SPKI-pinned trust model
* AES-128-GCM_SHA-256
* ECDHE and PSK connection paths with PSK-based session resumption.
* A hardware entropy-collection mechanism that samples the most statistically volatile SRAM region and compresses it via SHA-256 and XOR into rand_u32 output.

Users can also access specific primitives/modules in their own code without firing up the TLS stack in its entirety. This includes:

* The random generator
* x25519
* AES-GCM and AES-CBC for 128, 192, and 256 bit key lengths
* RSA for 1024-2048 bit keys, with RSA-PSS and RSA-OAEP
* SHA-256, or HMAC-SHA-256.
* Password-based Key Derivation (for deriving AES/RSA keys from password or for just password encryption)
* Cursor-based DER parser, Base64 encode/decode
* PKCS#8 key import/decode, X.509 certificate import/decode

The implementation was developed with careful attention to RFC compliance within the constraints of a 15 MHz embedded platform. Certain performance-drive tradeoffs were required (ex: SPKI pinning for trust anchoring rather than full on-device certificate chain signature verification). 

**This TLS stack is engineered for the constrained platform listed and should not be assumed to provide the same security margins, attack surface hardening, or validation depth as a full desktop-class TLS implementation. Some limitations arise directly from the hardware architecture and operational mechanics of the device itself and cannot be mitigated purely through code. Further elaboration follows.** 

# API Usage

Placeholder

# HWRNG Technical Descriptor

Placeholder

# Signed SPKI-Pinned Trust Store Descriptor

Placeholder

# Stack Limitations