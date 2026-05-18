# Post-Quantum Cryptography (PQC) Posture

This document records Apicurio Registry's organizational target runtime and its
post-quantum cryptography readiness posture. It is the human-readable counterpart
to the crypto-agility hooks added to the codebase, and is intended to be updated
as the JDK baseline and the PQC ecosystem evolve.

## Threat Model

There is no cryptographically relevant quantum computer (CRQC) today. The motivating
threat is **harvest-now-decrypt-later (HNDL)**: an adversary recording classical TLS
handshakes now to decrypt them once a CRQC exists. Apicurio Registry's own direct
cryptographic footprint is small — all content/identity hashing uses SHA-256 (only
marginally affected by Grover, and adequate). The exposure is in transport security
(TLS key exchange) and externally issued OIDC/JWT token signatures.

## Target Runtime

| Aspect | Current | Target | Rationale |
|--------|---------|--------|-----------|
| Application/runtime JDK | 21 (UBI10 OpenJDK 21) | **JDK 25+** | JEP 496/497 (ML-KEM/ML-DSA, JDK 24) and JEP 527 (hybrid PQC TLS 1.3, JDK 25) |
| SDK source baseline | Java 17 | Java 17 (unchanged) | Forward-compatible reflective hooks keep the SDK buildable on 17 while activating PQC at runtime |
| Go SDK toolchain | go 1.24.1 | follow upstream | SDK performs no direct crypto; not on the critical path |
| Python SDK | Python ^3.9 | follow upstream | SDK performs no direct crypto; not on the critical path |

**Plan:** move the application/runtime baseline to JDK 25 once it is an LTS-supported,
production-viable target for the project. This is a runtime/infrastructure change
(base image + CI matrix) tracked separately from code changes; the code is already
crypto-agile and requires no further modification to benefit from the upgrade.

## Crypto-Agility Hooks (already in code)

The Java SDK's JDK TLS adapter (`JdkSslContextFactory`) exposes PQC negotiation
hooks driven by system properties. The PQC-forward defaults are **inert on
JDK < 25** (unsupported named groups are filtered out during the handshake) and
**activate automatically** on a PQC-capable runtime — no code change or
recompilation required.

| System property | Default | Purpose |
|-----------------|---------|---------|
| `jdk.tls.namedGroups` | `X25519MLKEM768,X25519,secp256r1,secp384r1` | Prioritized TLS key-exchange named groups. Default prefers the hybrid PQC group `X25519MLKEM768` (JEP 527), falling back to classical groups for interoperability. |
| `apicurio.registry.client.tls.signatureSchemes` | _(unset — JDK defaults)_ | Prioritized TLS signature schemes; set to add a PQC scheme (e.g. an ML-DSA scheme) once available. |
| `apicurio.registry.client.tls.keyAlgorithms` | `RSA,EC,DSA` | `KeyFactory` algorithms tried when parsing a PKCS#8 mTLS client key. Add a PQC key type (e.g. `ML-DSA`) here once the JCA provider supports it — no SDK recompilation needed. |

Example (activating hybrid PQC key exchange on a JDK 25+ runtime, or overriding the
named-group ordering on any JDK):

```
java -Djdk.tls.namedGroups=X25519MLKEM768,X25519,secp256r1 -jar your-app.jar
```

## Known Blockers (not yet actionable)

These items are intentionally **not** implemented yet because they depend on
external standards or runtime/library updates outside this codebase:

- **PQC TLS key exchange at runtime** — requires the application/runtime on JDK 25+
  (JEP 527). The hooks above are in place and inert until then.
- **PQC mTLS X.509 certificates** — blocked on the PKI ecosystem (CA/Browser Forum,
  IETF LAMPS) and PQC-capable CA issuance.
- **PQC JWT/JWS for OIDC bearer tokens** — blocked on JWA standardization of ML-DSA
  signatures plus identity-provider (e.g. Keycloak) and SmallRye JWT support. The
  signing algorithm is controlled by the external IdP, not this codebase.
- **BouncyCastle interim PQC provider** — optional bridge; not added to keep the
  dependency surface minimal until the JDK baseline moves.

## References

- [NIST PQC Standards](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [JEP 496: ML-KEM](https://openjdk.org/jeps/496) (JDK 24+)
- [JEP 497: ML-DSA](https://openjdk.org/jeps/497) (JDK 24+)
- [JEP 527: PQC TLS 1.3](https://openjdk.org/jeps/527) (JDK 25+)
