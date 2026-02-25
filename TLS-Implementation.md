lwIP comes with a constrained TLS 1.3 implementation designed specifically for the TI-84+ CE. It implements the minimal set of primitives required for interoperable TLS 1.3 connections:

* x25519 Ephemeral Elliptic Curve Diffie-Hellman.
* Signed SPKI-pinned trust model
* AES-128-GCM_SHA-256
* ECDHE and PSK connection paths with PSK-based session resumption.
* A hardware entropy-collection mechanism that samples the most statistically volatile SRAM region and compresses it via SHA-256 and XOR into rand_u32 output.

Users may also access individual cryptographic primitives and modules directly without invoking the entire TLS stack. Available components include:

* Random number generator
* x25519
* AES-GCM and AES-CBC (128-, 192-, and 256- bit keys)
* RSA (1024-2048 bit keys), including RSA-PSS and RSA-OAEP
* SHA-256 and HMAC-SHA-256.
* Password-based Key Derivation (PBKDF2) for AES/RSA key derivation and password hashing
* Cursor-based DER parser, Base64 encode/decode
* PKCS#8 key import/decode, X.509 certificate import/decode

The implementation was developed with careful attention to RFC compliance within the constraints of a 15 MHz embedded platform. Certain performance-drive tradeoffs were required (ex: SPKI pinning for trust anchoring rather than full on-device certificate chain signature verification). 

**This TLS stack is engineered for the constrained platform listed and should not be assumed to provide the same security margins, attack surface hardening, or validation depth as a full desktop-class TLS implementation. Some limitations arise directly from the hardware architecture and operational mechanics of the device itself and cannot be mitigated purely through software. Further elaboration follows.** 

This implementation prioritizes deterministic performance and practical interoperability within platform constraints.

# API Usage

Placeholder

# HWRNG Technical Descriptor

Placeholder

# Signed SPKI-Pinned Trust Store Descriptor

The trust model espoused by this TLS implementation requires that we validate signature once upon stack initialization and then perform Certificate chain validation upon TLS connect using less computationally heavy logic. There are three stages to this model that are worth note.

## Trust Store Generation

The trust store is a TI-84+ CE Application Variable (AppVar, 8xv) generated via a GitHub workflow every 3 months. The workflow pulls in every Certificate in the runner's trust store (usually `/etc/certs`) and extracts the following metadata:

* Owner
* Issuer
* Expiry not-before/not-after timestamps
* A SHA-256 of the `SubjectPublicKeyInfo` field

Those fields are placed, per certificate, into the AppVar, formatted like so:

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
```

Once the AppVar is complete, according to the format shown above, the entirety of the AppVar from _Store Version_ to the end is hashed with SHA-256, and then RSA signed using a 2048-bit private key stored within the GitHub repository secret vault. The corresponding public key is distributed within lwIP-CE's truststore module. The truststore is distributed as a release artifact within the project, labeled `truststore-latest`, which users can transfer to their calculator.

## TLS Init - Truststore Validation

When TLS initializes (`tls_init()`), initialization of the truststore occurs automatically. First, the Version is checked to confirm that the truststore version you have will be readable by this lwIP release. Secondly, the signature field present in the AppVar is verified using the public key in your version of lwIP. _Unless the signing secret for the truststore is compromised, this should never change._ Should signature verification fail, the truststore module will be in fail-state and you will be unable to open any TLS connections until that is resolved. A proper signature verification sets the module into success-state and you will be able to open connections normally.

## TLS Connect - Chain SPKI Validation

When you attempt to TLS connect to a remote and the Certificate record is received, the calculator will perform a quote-unquote "full chain verification", but based on the pinned hashes, not signature verification. The calculator steps backwards through the chain, starting at the leaf certificate, following the following logic:

* Extract the `SubjectPublicKeyInfo` field from the current certificate and SHA-256 hash it.
* Call `tls_truststore_lookup()` for the SPKI hash. If no match found, step to the next certificate in the chain and start over. If a match is found, the `result` parameter of that function becomes a pointer to the matching entry in the truststore.
* The matched entry is then checked for sane CA constraints consistent with a certifying authority (CA=true, Usage=keyCertSign). If these are not present or do not match CA expectations, the matched entry is rejected. If they do match, we proceed.
* If matching for OwnerId/IssuerId/lifespan is enabled (user has some control over how strict the checking is), then these fields are matched as well. If they do not match, the certificate is rejected. If they match, we accept the certificate.
* If at any point a match check fails, the Certificate is rejected and we step to the next Certificate and process it the same way. If a Certificate in the chain does pass all checks, we mark the Certificate chain as verified and proceed with the handshake.
* If we hit the end of the chain with no matching Certificate, the connection is closed.

# Stack Limitations

Placeholder