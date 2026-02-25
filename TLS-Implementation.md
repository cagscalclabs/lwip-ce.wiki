lwIP comes with a constrained TLS 1.3 implementation designed specifically for the TI-84+ CE. It implements the minimal set of primitives required for interoperable TLS 1.3 connections:

* x25519 Ephemeral Elliptic Curve Diffie-Hellman
* Signed SPKI-pinned trust model
* AES-128-GCM_SHA-256
* ECDHE and PSK connection paths with PSK-based session resumption.
* A hardware entropy-collection mechanism that samples the most statistically volatile SRAM region and compresses it via SHA-256 and XOR into rand_u32 output.

Users may also access individual cryptographic primitives and modules directly without invoking the entire TLS stack. Available components include:

* Random number generator
* x25519
* AES-GCM and AES-CBC (128-, 192-, and 256-bit keys)
* RSA (1024-2048 bit keys), including RSA-PSS and RSA-OAEP
* SHA-256 and HMAC-SHA-256
* Password-based Key Derivation (PBKDF2) for AES/RSA key derivation and password hashing
* Cursor-based DER parser, Base64 encode/decode
* PKCS#8 key import/decode, X.509 certificate import/decode

The implementation was developed with careful attention to RFC compliance within the constraints of a 15 MHz embedded platform. Certain performance-driven tradeoffs were required (eg: SPKI pinning for trust anchoring rather than full on-device certificate chain signature verification). 

**This TLS stack is engineered for the constrained platform listed and should not be assumed to provide the same security margins, attack surface hardening, or validation depth as a full desktop-class TLS implementation. Some limitations arise directly from the hardware architecture and operational mechanics of the device itself and cannot be mitigated purely through software. Further elaboration follows.** 

This implementation prioritizes deterministic performance and practical interoperability within platform constraints.

# API Usage

Placeholder

# HWRNG Technical Descriptor

Placeholder

# Signed SPKI-Pinned Trust Store Descriptor

The TLS implementation uses a signed, SPKI-pinned trust model designed to minimize on-device computational cost while maintaining deterministic trust validation. Trust validation occurs in two stages:

1. Trust store authenticity validation (once at TLS initialization)
2. SPKI-based certificate chain validation (at connection time)

This separation allows us to perform only one computationally-intensive signature verification while connection-time validation relies on significantly faster hash computations and metadata checks. Full on-device certificate signature verification may be introduced in future revisions if sufficient performance optimizations (e.g., accelerated RSA or P-256 support) become feasible. At present, SPKI-based trust anchoring is the sole validation mechanism.

## Trust Store Generation

The trust store is a TI-84+ CE Application Variable (AppVar, 8xv) generated via a GitHub workflow every 3 months. 

The workflow:
* Enumerates certificates in the runner's trust store (typically `/etc/certs`).
* Extracts the following metadata per certificate: 
> * Owner
> * Issuer
> * Not-Before / Not-After timestamps
> * SHA-256 of the `SubjectPublicKeyInfo` (SPKI) field

Each certificate entry is encoded into the AppVar using the following structure:
```
Signature Field    256 bytes
Store Version      2 bytes
Created Timestamp  4 bytes
Cert Entry Count   2 bytes
// Repeat per certificate
Owner Id           32 bytes (truncated if over)
Issuer Id          32 bytes (truncated if over)
Not-Before         4 bytes
Not-After          4 bytes
SHA-256 SPKI       32 bytes
EOF
```

After construction:
* All bytes from `Store Version` to `EOF` are hashed with SHA-256.
* The resulting hash is signed using a 2048-bit RSA private key stored in the Github repository secret vault and the resulting signature is written to `Signature Field`.
* The corresponding public key is embedded in the lwIP-CE truststore module.

The truststore is released as a project artifact labeled `truststore-latest` which users may transfer to their calculator.

## TLS Init - Truststore Validation

When TLS initializes (`tls_init()` is invoked):

* The truststore module initializes automatically.
* The truststore version is validated to ensure compatibility with the current lwIP release.
* The signature field is verified using the embedded public key.

If signature verification fails:

* The truststore module enters a fail state.
* TLS connections are disallowed.

If signature verification succeeds:

* The truststore enters a success state.
* TLS connections may proceed normally.

The security model assumes the integrity of the CI runner’s operating system trust store (currently Ubuntu-based) and the cryptographic strength of RSA-2048. The truststore authenticity is therefore anchored to:

* The integrity of the CI environment
* The confidentiality of the RSA-2048 signing key

IMPORTANT: **If the signing key is ever compromised, the keypair will be revoked immediately. A new keypair and truststore will be generated, and an updated lwIP-CE release will embed the new public key. The incident will be disclosed via GitHub Security Advisories, the project Discord, and relevant TI-84+ CE community forums.**

## TLS Connect - SPKI-Based Chain Validation

Upon receiving a Certificate message during the TLS handshake, the calculator performs Certificate chain traversal using SPKI hash and metadata matching rather than on-device signature verification.

Validation proceeds as follows for each certificate in the chain (starting at leaf):

1. Extract the `SubjectPublicKeyInfo` (SPKI) field.
2. Compute the SHA-256 hash over the SPKI.
3. Call `tls_truststore_lookup() with the SPKI hash.
> * FALSE if no match found or truststore in fail state
> * TRUE if match found with `result` parameter set to a pointer to the matching certificate entry.
> * If no match found, reject and continue to the next certificate in the chain.
4. Validate CA constraints: 
> * `CA = true`
> * `keyUsage` includes `keyCertSign`
> * If constraints are inconsistent with CA expectations, reject and continue to the next certificate in the chain.
5. If enabled by user configuration, also validate:
> * Owner ID
> * Issuer ID
> * Certificate validity period (requires clock's current setting to be sane, or NTP service active, or auto-skip).
6. If all required and enabled checks pass:
> * The chain is marked verified.
> * The handshake proceeds.
7. If no certificate in the chain passes these checks, the connection is terminated.

This model shifts certificate authenticity verification off-device and replaces dynamic PKI validation with a signed, curated trust anchor optimized for constrained hardware that cannot feasibly perform repeated computationally-intensive signature validation during connection establishment.

## Threat Surface

This truststore implementation is designed for:
* Intentional outbound connections initiated by the user.
* Environments where trust anchors are curated and distributed via signed release artifacts.
* Platforms where computational constraints prohibit repeated on-device PKI signature validation.

It does not provide:
* OCSP or CRL revocation checking.
* On-device certificate signature validation.
* Protection against compromise of the CI truststore generation environment.

# Limitations

Placeholder