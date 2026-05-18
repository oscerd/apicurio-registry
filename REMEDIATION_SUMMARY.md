# PQC Remediation Summary

_Applied on 2026-05-18, based on `PQC_READINESS_REPORT.md` (Migration Roadmap →
Phase 1: Can Do Now, and Priority: High recommended changes with no external blocker)._

Scope was deliberately limited to crypto-agility refactors and the deprecated-protocol
modernization. No quantum-vulnerable algorithm is removed by force; instead the
hardcoded choices are made configurable with PQC-forward defaults that are **inert on
the current JDK 21 runtime** and activate automatically on a PQC-capable runtime
(JDK 25+) with no further code change. All edits are minimal and focused; no unrelated
code was refactored or reformatted.

## Changes Made

### 1. `java-sdk/adapter-jdk/.../client/common/ssl/JdkSslContextFactory.java`

Implements **Phase 1** "Refactor `JdkSslContextFactory` to expose configurable named
groups, signature schemes, and key algorithms" and the **Priority: High** items #1
(PQC negotiation hooks) and #2 (configurable `KEY_ALGORITHMS`). Addresses report
findings #1, #3, #5 and the inflexibility gaps at lines 49 and 96–103.

| What changed | Why |
|--------------|-----|
| Replaced the hardcoded `private static final String[] KEY_ALGORITHMS = {"RSA","EC","DSA"}` with a configurable list driven by the `apicurio.registry.client.tls.keyAlgorithms` system property (default `RSA,EC,DSA`), read via a new `keyAlgorithms()` helper used in `parsePemPrivateKey()`. | Lets PQC key types (e.g. `ML-DSA`) be added for PKCS#8 mTLS client-key parsing without recompiling the SDK, once a JCA provider supports them. The hardcoded `String[]` was not extensible. |
| `createSslParameters()` now calls new `applyNamedGroups()` and `applySignatureSchemes()` hooks. Named groups default to `X25519MLKEM768,X25519,secp256r1,secp384r1` (overridable via the `jdk.tls.namedGroups` system property — the requested passthrough). Signature schemes are applied only when `apicurio.registry.client.tls.signatureSchemes` is explicitly set. | Adds the prerequisite hybrid-PQC TLS negotiation hook. The default lists the hybrid PQC group ahead of classical ones; unsupported groups are filtered during the handshake so the change is inert on JDK < 25 and activates automatically on JDK 25+ (JEP 527). |
| `setNamedGroups` / `setSignatureSchemes` are invoked **reflectively** via a new `invokeStringArraySetter()` helper; a missing method logs at `FINE` and is a no-op. | These `SSLParameters` setters post-date the SDK's Java 17 source baseline (`maven.compiler.release=17`). Reflection keeps the SDK buildable on Java 17 while the hook activates at runtime on newer JDKs — no runtime/library upgrade required to land the code. |
| Improved the PKCS#8 parse-failure message to list the actually-configured algorithms instead of the hardcoded literal `(RSA, EC, DSA)`. | Keeps the error message truthful once the algorithm list is customized. |
| Added `import java.lang.reflect.Method;`. | Required by the reflective setter helper. |

Verification: `./mvnw -o checkstyle:check test -pl java-sdk/adapter-jdk -am` —
build SUCCESS, checkstyle clean, `JdkSslContextFactoryTest` 19/19 passing.

### 2. `utils/exportConfluent/.../export/Export.java`

Implements **Phase 1** "Modernize the deprecated `Export.java` `"SSL"` context and
tighten its trust-all gate" (also **Priority: Low** #6). Addresses report finding #7 /
the inflexibility gap at line 485.

| What changed | Why |
|--------------|-----|
| `SSLContext.getInstance("SSL")` → `SSLContext.getInstance("TLS")`. | `"SSL"` pins an obsolete protocol family; `"TLS"` lets the JDK negotiate the highest supported version (TLS 1.3) and follows the JDK's crypto agility. |
| Added a prominent `log.warn(...)` at the top of `getInsecureSSLSocketFactory()` and expanded its Javadoc to state it is dev-only and reachable only via `--insecure`. | "Tighten the trust-all `FakeTrustManager` strictly behind the documented `--insecure` flag." The structural gate (call site at `run()`) was already present; this makes any insecure use loud and explicit without changing behavior of the deprecated utility. |

Verification: `./mvnw -o -Pfull checkstyle:check compile -pl utils/exportConfluent -am`
— build SUCCESS, checkstyle clean.

### 3. `docs/pqc-posture.md` (new file)

Implements **Phase 1** "Document an organizational target JDK and PQC posture" and the
documentation/planning part of **Priority: High** #3 ("Plan a JDK 25 baseline"). Records
the threat model (harvest-now-decrypt-later), the current vs. target runtime (JDK 21 →
JDK 25+), the new crypto-agility system properties and their defaults, and the known
external blockers. The actual JDK upgrade is intentionally **not** performed (see
skipped items).

## Skipped Items (with reasons)

| Report item | Reason for skipping |
|-------------|---------------------|
| **Priority: High #3 — actually move the runtime to a JDK 25 baseline** | The *planning/documentation* was done (`docs/pqc-posture.md`). The actual JDK upgrade is **Phase 2: Requires Library/Runtime Updates** (base image + CI matrix change), which the task rules explicitly exclude. Code is already crypto-agile and needs no change to benefit later. |
| **Priority: Medium #4 — PQC JWS for OIDC/JWT bearer tokens** (finding #6) | Phase 3, **blocked on external standards**: needs JWA standardization of ML-DSA signatures plus identity-provider (Keycloak) and SmallRye JWT support. The signing algorithm is controlled by the external IdP, not this codebase. No safe code change possible. |
| **Priority: Medium #5 — PQC-capable X.509/mTLS certificates** | Phase 3, blocked on the PKI ecosystem (CA/Browser Forum, IETF LAMPS) and PQC CA issuance. No code change is actionable; the key-parsing list (#2 above) was already made configurable to absorb PQC key types when they exist. |
| **Priority: Low #7 — externalize the `"SHA-256"` literals behind a digest constant** | Out of the requested scope (Priority: Low, marked "Optionally"; not in Phase 1 nor Priority: High). SHA-256 is already quantum-safe (only Grover applies; collision resistance remains adequate), so there is no security urgency. |
| **Phase 2 — JDK 24/25 upgrade, UBI base image bump, optional BouncyCastle provider, Python `cryptography` pin** | Explicitly "Requires Library/Runtime Updates"; excluded by the task rules. Documented as the forward plan in `docs/pqc-posture.md` instead. |
| **Phase 3 — Go SDK PQC** | No PQC in the Go stdlib (1.24 toolchain) and the Kiota-generated SDK performs no direct crypto. Not on the critical path; blocked on the Go runtime regardless. |
| **Finding #2 — `SSLContext.getInstance("TLS")` (now line ~109)** | Already uses the generic `"TLS"` string, which is the crypto-agile choice (JDK negotiates the best protocol). The actionable part (named-group negotiation) was delivered via the new `applyNamedGroups()` hook in change #1. No further edit needed. |
| **Finding #4 — `CertificateFactory.getInstance("X.509")` (line ~224)** | `"X.509"` is the certificate *container format*, not a quantum-vulnerable algorithm choice. A PQC certificate is still an X.509 document (with a PQC signature inside), so this call is already forward-compatible and requires no change. |
| **Findings #8–#12 — SHA-256 hashing, `SecureRandom`** | Already quantum-safe per the report ("Already Quantum-Safe"). No action required. |

## Build / Test Status

- `java-sdk/adapter-jdk`: compile + checkstyle + unit tests — **PASS** (19/19 in `JdkSslContextFactoryTest`; existing SSL parameter tests unaffected since they assert only endpoint-identification behavior).
- `utils/exportConfluent`: compile + checkstyle — **PASS**.
- No public API signatures changed; configuration is via system properties only (no `RegistryClientOptions` / cross-SDK API churn), keeping the change minimal and focused.
