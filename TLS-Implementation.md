lwIP comes with a constrained TLS implementation designed specifically for the TI-84+ CE. It implements the bare minimum required primitives for TLS 1.3:

* x25519 Ephemeral Elliptic Curve Diffie-Hellman
* Signed SPKI-pinned trust model
* AES-128-GCM_SHA-256
* ECDHE and PSK connection paths with PSK-based session resumption

It is important to note that while we made a best possible effort at full RFC compliance and implementing everything required in the TLS 1.3 spec, some tradeoffs between security and speed needed to be made. This implementation is best-effort for the hardware and should not be assumed to have a comparable security profile to a desktop TLS implementation. This means I do not recommend you do your online banking or log into anything requiring true security from your calculator.