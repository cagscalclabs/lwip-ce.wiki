lwIP comes with a constrained TLS 1.3 implementation designed specifically for the TI-84+ CE. It implements the minimal set of primitives required for interoperable TLS 1.3 connections:

* x25519 Ephemeral Elliptic Curve Diffie-Hellman
* Signed SPKI-pinned trust model
* AES-128-GCM_SHA-256
* ECDHE and PSK connection paths with PSK-based session resumption.
* A hardware entropy-collection mechanism that samples the most statistically volatile SRAM region and compresses it via SHA-256 and XOR into rand_u32 output.

Users may also access individual cryptographic primitives and modules directly without invoking the entire TLS stack. Available components include:

* Random number generator
* x25519
* AES-GCM, AES-CBC, and AES-CCM (128-, 192-, and 256-bit keys)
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

The hardware random number generator (HWRNG) used by this TLS implementation is derived from the CryptX project, with self-modifying code (SMC) removed due to Flash execution constraints in application context. The underlying entropy model and collection strategy remain unchanged.

For a full technical description of the original design, see [this link](https://cagscalclabs.github.io/cryptx/modules/csrand.html).

At a high level, the RNG operates in two phases:
* Entropy source identification (initialization)
* Entropy collection and compression

## Entropy Sourcing and Collection

During initialization, the system attempts to identify a statistically-volatile memory bit suitable for entropy extraction.

The process is as follows:
* A 512-byte region of unmapped SRAM is sampled.
* Each bit in this region is read 1024 times in rapid succession.
* For each bit position, the ratio of set vs. unset readings is calculated.
* The address containing the bit whose distribution is closest to a 50/50 split is selected as the entropy source.
* Any candidate exhibiting excessive bias (greater than a 75/25 split in either direction) is rejected.

The selected bit position is then used as the entropy tap for subsequent random number generation. If no statistically acceptable source is identified during initialization, the RNG reports failure and no random output should be relied upon (in fact, it will return all zero).

To collect entropy we:
1. Reserve a 119-byte entropy pool.
2. For each byte of the pool, the selected entropy tap is sampled 7 times. Each successive sample is XORed into the byte accumulator. The purpose of the consecutive XORing will be elaborated on in the next section.
3. Once the pool is populated, a SHA-256 hash is computed over the entire 119-byte buffer.
4. The resulting 32-byte digest is further reduced by XOR-combining eight 4-byte blocks per output byte.
5. The final 32-bit value (u32) is returned as the random output.

SHA-256 serves as a cryptographic conditioning function, diffusing residual bias and inter-bit dependency across the output space.

## Bias and Correlation

Due to the electrical characteristics of the TI-84+ CE hardware, measurable correlation exists in the values of floating SRAM bits. This behavior is a property of the underlying sense amplifier circuitry and varies based on:
* The number of consecutive reads (more reads typically weakens correlation/bias)
* The time interval between reads (higher intervals typically weaken correlation/bias)
* The physical SRAM location sampled (some regions more biased/correlated than others)
* The specific hardware revision (behavior differs subtly across revisions)

While constructing the generator, Cemetech user _Zeroko_ was instrumental in statistically mapping SRAM to the best extent possible. Extensive output dumping, bias measurement, correlation analysis, and mitigation testing were performed. 

Zeroko also provided the following explanations of SRAM, the mechanism driving correlation, and the best possible fix:
> The circuit involved [in generating entropy] is an SRAM sense amplifier connected to bit lines with no SRAM memory cells at the relevant addresses. So [the circuit] tries to equalize the voltage on the lines (but not quite due to thermal & noise fluctuations) & then uses a comparator to decide which is higher (also subject to noise near the decision boundary).

> There is also an overall bias due to how (im)balanced the equalizing circuit for each pair is. Some bits are sufficiently biased that they are not useful. For this reason taking one closer to 50% is better (gives more entropy per sample).

> Another source of non-randomness distinct from the bias is that the bitlines act like capacitors, so precharging only moves their voltage toward the desired level rather than reaching it. This results in a correlation between reads, with the correlation getting weaker with a longer time interval between them and with more intervening reads performed. This is why we cannot just use a von Neumann extractor (which only de-biases) and instead have to do something like XORing many consecutive bits together (which does not fully remove the bias and correlation but can lower it to an undetectable level).

Rather than hardcoding specific source addresses per hardware model and risking ignoring context-specific deviations in behavior, the implementation performs a live statistical scan of the entire region during initialization to select the best entropy source under current operating conditions.

The initialization routine may be rerun periodically if desired in order to maintain the current best source of entropy. However, doing so will introduce a noticeable delay (approximately one to two seconds) during execution.

Based on statistical modeling and empirical testing, sampling each byte 7 times and XOR-combining the results was determined to significantly reduce observable bias and short-range correlation under tested conditions.

Empirical Shannon entropy measurements of collected output exceed the 32-bit output width under tested hardware conditions (measured at approximately 96.4 bits of Shannon entropy per 32 bits of generator output; see the link above for the proof). While Shannon entropy does not constitute a formal entropy rate proof or min-entropy bound, these measurements provide confidence that the conditioned output meets the practical unpredictability requirements of the platform’s threat model.

NOTE: **The entropy behavior described here applies only to physical TI-84+ CE hardware. Emulators such as CEmu simulate SRAM behavior using deterministic pseudo-random sources and therefore do not provide equivalent entropy guarantees. Cryptographic safety assumptions made for hardware execution do not apply when running under emulation. Bear this in mind when using this TLS stack from an emulator.**


## Runtime Sanity Checking

Every 30 seconds from the time the TLS module is started (assuming close-to-asyncronous callback interval), a sanity check on the output of the RNG is run. A 32 byte random output is requested and the following checks are performed:
* Stuck-output: Is this run of 32 bytes the same as the last run?
* Monobit testing: Is the total count of set bits in this run between 88 and 168?
* Max equal byte run: Does a single byte repeat more than 4 times in a row?

If any of these checks fail three (3) times in a row, `tls_random_init_entropy()` is called. This allows the generator to seek out another entropy tap, under the assumption that the previous one has become stale. This happens invisibly to the user.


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

The TI-84+ CE is an extremely constrained platform for implementing modern cryptographic and networking systems. The TLS and networking stack described herein operates under the following hardware and architectural limitations:
* No user-accessible interrupt system
* No built-in logging or diagnostic infrastructure
* No hardware cryptographic acceleration
* ~15 MHz effective CPU speed
* ~60 KB RAM, ~4 KB stack, ~2 MB archive storage
* Limited memory protection and no reliable write protection for program execution memory
* Limited public documentation and minimal tooling support

These constraints materially affect implementation strategy, debugging methodology, performance characteristics, and achievable security properties. 

On this platform:
* Runtime failures typically result in a system crash and RAM reset rather than a recoverable exception or stack trace.
* There is no native logging facility.
* Existing emulators do not yet fully replicate USB hardware behavior, limiting the ability to debug networking interactions under emulation.

As a result, development and validation require careful instrumentation, defensive coding practices, and extensive real-device testing, `printf` to a very small screen (320x240).

* Architectural Constraints: The lack of user interrupts necessitates a single-threaded, event-callback-driven model. All networking and cryptographic operations are performed synchronously within this constrained model. Timing-sensitive aspects of TLS and TCP must therefore be carefully managed to avoid protocol timeouts.
* Computational Constraints: Public-key operations such as RSA and elliptic curve computations execute in seconds rather than milliseconds. Excessive cryptographic workload during handshake may cause remote peers to timeout before completion. The current TLS design is therefore structured to minimize on-device signature verification and reduce repeated expensive operations.
* Memory Constraints: Available RAM and stack space are extremely limited relative to typical networking environments. Buffer management, handshake state, certificate parsing, and cryptographic workspaces must be carefully sized and reused to prevent exhaustion.

The TI-84+ CE is not a device designed with modern cryptographic side-channel resistance or strong execution isolation in mind. It lacks hardware support for:
* Side-channel mitigation
* Process isolation
* Memory permission enforcement
* Secure enclaves or privileged execution domains (other than the protected sectors the OS uses)

Within the TLS implementation, additional defensive measures were introduced to mitigate risk within platform limits. Specifically:
* A cryptographic guard mechanism temporarily disables USB activity during sensitive cryptographic operations to reduce the risk of memory observation during active computation.
* Stack memory is explicitly wiped following completion of cryptographic routines to reduce residual data exposure.

These measures reduce risk but do not provide formal side-channel resistance guarantees.

The platform does not provide strong protections against arbitrary code execution. There is no permissioned directory structure or process isolation model. While Flash write protection exists, it is not sufficient to prevent modification by a determined attacker. Consequently, a malicious program executing on the device could potentially alter or bypass security controls within lwIP/TLS.

This project therefore assumes (as should all end users) a threat model in which:
* The device owner maintains control over what code is executed.
* The firmware and installed applications are trusted.
* The attack surface is limited primarily to network interactions initiated by the user.

If malware were ever identified that specifically targets lwIP/TLS functionality in order to bypass or weaken its security controls, the incident would be handled similarly to a truststore signing key compromise. Disclosure would occur via GitHub Security Advisories, the project Discord, and relevant TI-84+ CE community forums. Identified malicious software would be publicly reported.

The security guarantees of this implementation are therefore bounded by the physical and architectural limitations of the TI-84+ CE platform.


# Testing

This implementation undergoes comprehensive unit testing and timing consistency profiling for all cryptographic primitives and full modules. A commit does not advance to release unless all unit tests and timing consistency checks pass.

### Unit Tests

Unit tests are structured as follows:
* Where an applicable RFC provides official test vectors, all relevant vectors are utilized.
* Where the RFC provides validation procedures rather than fixed vectors (e.g., X.509 or PKCS#8 parsing), we follow those procedures using independently generated reference artifacts (e.g., OpenSSL-generated entities).

### Timing Consistency Tests

Timing consistency validation is performed for all primitives and modules expected to operate in constant time, including:
* AES (CBC, GCM, CCM)
* RNG
* SHA-256 / HMAC-SHA-256
* PBKDF2
* x25519
* Secure byte comparison

Timing results are evaluated under two categories:
* Stability: Identical inputs are executed repeatedly under controlled conditions. The primitive passes if the standard deviation of CPU cycle counts remains below 1% of the mean runtime. Any primitive exceeding this threshold fails.
* Differential: Inputs are grouped into the following structural classes: best-case, worst-case, random, edge-case. Each class is executed multiple times. If a single class exhibits a statistically consistent runtime deviation from the others (>=75% of runs trending higher or lower beyond configured cycle thresholds), the primitive fails.

The most recent results of unit testing, timing consistency validation, and differential benchmarks are publicly available for audit in the [GitHub Actions tab](https://github.com/cagscalclabs/lwip-ce/actions) under the **Unit Tests + Profiling** workflow.

These automated tests execute via an emulated autotester environment. While emulator-based cycle measurements are suitable for detecting structural timing divergence, hardware validation is encouraged for additional assurance. End users may download and run the `tls_timing` test directly on a physical TI-84+ CE device. Note that full timing runs may require several hours to complete.

For deeper analysis, compiling with the `-DTLS_TIMING_VERBOSE` flag enables verbose per-run timing output. This allows inspection of raw cycle metrics and aids in evaluating whether differential thresholds are appropriately calibrated for specific modules.


# Conclusion

This project operates under a constrained embedded threat model. The primary security objective is to protect network communications initiated by a device owner against remote attackers over untrusted networks. The following assumptions apply:
* The device owner is responsible for physical control of the device
* Installed software and firmware is trusted
* ACE is outside the defensive scope and capability of this implementation
* The primary adversary is a remote network participant

This implementation focuses on securing remote communications under the assumption of trusted local execution.

To sum this up in a more...tongue-in-cheek...way: Don't let your friends run viruses on your calculator; arbitrary code execution targeting this won't be as benign as a funny OFFBY1 prank. 