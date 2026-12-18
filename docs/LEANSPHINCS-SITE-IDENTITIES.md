# leanSPHINCS site identities

Status: Draft RFC / implementation plan  
Target: `danimesq/zeronet-rs` and the ZirohNeth content protocol  
Upstream primitive: `symbolicsoft/leansphincs-rs` v0.2.0

## Summary

Introduce a Rust-owned post-quantum site identity implementation based on leanSPHINCS. ZirohNeth's Python runtime must call a narrow, versioned Rust interface instead of implementing key handling or signature operations itself.

This repository owns the reusable cryptographic boundary. The ZirohNeth repository owns the content-manifest schema, canonicalization rules, update-chain semantics and user-facing migration behavior.

This RFC intentionally does not claim that the current prototype is production-ready. The wire format and key lifecycle must be frozen by cross-repository test vectors before either repository enables publishing by default.

## Why this repository

The current Rust tree already contains:
- a versioned JSONL bridge in `bridge.rs`;
- site/address models in `core/address.rs` and `core/site.rs`;
- an Iroh transport sidecar under `iroh-bridge/`.

The Iroh endpoint key is a transport identity. It MUST remain distinct from the publisher/site identity. Reusing `iroh-bridge/endpoint.key` as a content-signing key would conflate transport reachability with publisher authorization.

The existing `core::address::Address` parser accepts legacy Base58 addresses only. A post-quantum site identifier therefore needs a distinct typed representation and an explicit routing/migration policy; it must not be forced through the legacy parser by weakening its validation.

## Cryptographic dependency and fixed primitive sizes

Pin the Rust dependency to `leansphincs = "=0.2.0"` pending an explicit upstream upgrade review.

The crate exposes:
- 32-byte secret seed;
- 40-byte public key;
- 6,772-byte signature;
- exactly 40-byte message;
- `Profile::Standard` with at most 130,687 signing requests.

The Standard limit counts repeated messages and failed signing requests. The crate is stateless and does not enforce this limit. The caller MUST enforce it durably and atomically. Do not use `Profile::Automated` by default: its substantially higher memory and signing cost need a separate product justification.

The seed MUST be generated from an operating-system CSPRNG. A deterministic test seed is permitted only in tests and published test vectors. The signing key implementation zeroizes its in-memory secret material on drop; this does not protect persisted seed material.

## Proposed identity representation

The site identity is derived from the public key, not from a random unrelated address:

```text
fingerprint = BLAKE3(
  "ZirohNeth site identity v1\\0" || public_key_40
)
site_id = Bech32m(hrp = "zrh", data = fingerprint)
```

This is a proposal, not yet a frozen wire rule. Before implementation is enabled, tests must fix:
- exact domain-separation bytes;
- exact Bech32m variant and HRP;
- canonical lowercase display form;
- checksum and invalid-character behavior;
- collision and wrong-key rejection behavior;
- filesystem-safe representation and URL encoding.

Represent this as a new Rust type (for example `SiteIdentity`) rather than changing legacy Base58 parsing semantics. The identity must always be recomputed from the supplied public key and compared with the manifest's declared site ID.

## Proposed manifest signing preimage

leanSPHINCS accepts a 40-byte message. The proposed construction is an 8-byte protocol/version domain followed by the 32-byte BLAKE3 digest of the RFC 8785 canonical protected manifest:

```text
message = domain8 || BLAKE3(RFC8785(protected_manifest))
```

The 8-byte domain MUST encode the product and content version unambiguously. The exact byte strings for content v2 and v3 must be specified in the companion ZirohNeth RFC and locked by golden vectors before implementation. Signature fields and any other explicitly excluded mutable fields must be removed before canonicalization. Duplicate JSON keys and unsupported canonicalization identifiers must be rejected.

Do not hash a pretty-printed JSON representation. Do not sign an implementation-specific serialization.

## Rust API boundary

The implementation should be a dedicated crate/module, with a narrow API for:
- generating a site identity from OS-provided entropy;
- importing an existing seed through an explicitly documented secure path;
- deriving and returning the public key and site ID;
- signing one canonical 40-byte protocol message;
- verifying a message/signature against an expected public key and site ID;
- reporting the durable signature budget without exposing secret material.

The JSONL bridge should expose versioned methods such as:
- `identity.site.create`
- `identity.site.public`
- `identity.site.sign`
- `identity.site.verify`
- `identity.site.status`

Names and request schemas remain provisional until the bridge API review. Requests MUST be bounded; private seeds and private keys MUST NOT be accepted as command-line arguments, written to stdout, or included in logs. Diagnostics go to stderr. The Iroh bridge remains a separate process and key domain.

## Key storage and signature budget

A persistent signer must atomically reserve a signing request before invoking leanSPHINCS. A failed request still consumes budget. Concurrent callers must not reserve the same counter value. A crash after reservation may waste a signing slot; it must never permit reuse.

The persistent record must bind at least:
- format/version;
- site identity and public key;
- profile;
- reserved/consumed request count;
- integrity metadata.

The storage design must document permissions, backup/restore behavior, corruption handling, crash consistency and rollback limitations. Restoring an old backup MUST NOT silently reset the signing counter. If monotonic anti-rollback cannot be guaranteed on the host platform, the implementation must fail closed or require explicit key rotation/recovery. Do not claim that file permissions alone encrypt a key or prevent same-user compromise.

## Security requirements

- Keep the site signing key separate from Iroh endpoint keys, Ethereum wallets and legacy Bitcoin keys.
- Verify the declared site ID against the public key on every manifest verification.
- Reject malformed key/signature lengths before invoking the primitive.
- Enforce the per-key signing budget durably and atomically.
- Never silently downgrade a failed leanSPHINCS verification to ECDSA or Bitcoin verification.
- Do not describe the system as quantum-proof; describe the selected scheme and its assumptions precisely.
- Make first-contact freshness limitations explicit. A valid signature proves authorization by the key, not that the manifest is globally newest.
- Treat key loss, key rotation, compromised keys and recovery as protocol-level operations, not ad hoc file edits.

## Test and interoperability gates

Before merge as a production implementation:
1. Add deterministic Rust test vectors for seed, public key, site ID, message and signature.
2. Verify the same vectors from Python through the bridge.
3. Add invalid-length, malformed-encoding, wrong-key, wrong-site-ID, altered-manifest and cross-version replay tests.
4. Add concurrent signer tests proving unique durable reservations.
5. Add crash/fault-injection tests around counter reservation, signature generation and persistence.
6. Test backup rollback and corrupted state behavior.
7. Confirm v1 Bitcoin signatures and all unrelated legacy cryptography remain unchanged.
8. Run Rust formatting, clippy, unit tests and the Python integration suite in CI.

## Scope of this initial PR

This PR establishes the architecture and security contract only. It deliberately does not add an unreviewed key-file format, a guessed bridge API, or a partially integrated signer. The next implementation PR must follow the companion ZirohNeth RFC and land cross-language golden vectors first.
