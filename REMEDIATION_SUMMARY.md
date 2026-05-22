# PQC Remediation Summary

_Date: 2026-05-22_
_Source: `PQC_READINESS_REPORT.md` — applied "Migration Roadmap → Phase 1: Can Do Now"
plus the "Priority: High" recommendations that have no external blocker._

Scope was deliberately limited to changes that are safe with the project's **current**
language/library/runtime versions (build JVM: JDK 21, `--release 17`; Go toolchain `go1.24.1`).
No runtime upgrade, no new dependency, and no public-API-breaking change was made. All edits were
verified to compile offline with the existing toolchain (`./mvnw -o ... compile`, exit 0 for the
affected reactors).

---

## Applied Changes

### 1. F013 (PQC-CFG-002) — Replace deprecated `"SSL"` protocol literal with `"TLS"`

- **File:** `utils/exportConfluent/src/main/java/io/apicurio/registry/utils/export/Export.java`
  (method `getInsecureSSLSocketFactory()`, report line 485)
- **Change:** `SSLContext.getInstance("SSL")` → `SSLContext.getInstance("TLS")`
- **Why:** `"SSL"` is an SSLv3-era protocol token; `"TLS"` selects the JSSE provider's highest
  supported TLS version, so the negotiated protocol tracks the JDK and gains PQC-capable TLS 1.3
  automatically once the runtime supports it (crypto-agility). The literal swap is behavior-neutral
  on current JDKs (both resolve to the default `SSLContext`) and does not touch the surrounding
  accept-all trust manager, which the report flags as out-of-PQC-scope dev tooling.

### 2. F014 (PQC-CFG-003) — Configuration-driven TLS named-group crypto-agility hook

This is the linchpin Phase 1 item: it puts the named-group seam in place ahead of the JDK 25
runtime upgrade, so hybrid PQC key exchange becomes a configuration change later rather than a code
change. It is **opt-in** and defaults to current behavior.

- **File:** `java-sdk/common/src/main/java/io/apicurio/registry/client/common/RegistryClientOptions.java`
  - **Change:** Added an optional `String[] tlsNamedGroups` field (default `null`), its
    getter `getTlsNamedGroups()`, and a builder method `tlsNamedGroups(String... namedGroups)`
    with Javadoc documenting the recommended hybrid value
    (`"X25519MLKEM768", "x25519", "secp256r1"`).
  - **Why:** Makes the previously-absent named-group configuration a first-class, documented
    option on the existing client-options builder. Purely additive and backward compatible
    (new optional field defaulting to `null` = JVM default groups).

- **File:** `java-sdk/adapter-jdk/src/main/java/io/apicurio/registry/client/common/ssl/JdkSslContextFactory.java`
  - **Change:** `createSslParameters(...)` now calls a new private `applyNamedGroups(...)` helper
    (report line 96). When `tlsNamedGroups` is configured, the helper applies it via
    `SSLParameters.setNamedGroups(String[])`; otherwise it is a no-op. Added one import
    (`java.lang.reflect.Method`).
  - **Why / how it stays safe today:** `SSLParameters.setNamedGroups(String[])` was only added in
    **JDK 20**, but this module compiles against the **JDK 17** API (`maven.compiler.release=17`),
    so a direct call would not compile. The setter is therefore invoked **reflectively**, which:
    - compiles at `--release 17`;
    - is a **no-op on JDK < 20** (no such method → logged warning, handshake proceeds with JVM defaults);
    - **degrades gracefully on JDK 20–24** — the hybrid group name `X25519MLKEM768` is unknown to
      the provider and is simply skipped during negotiation (classical `x25519`/`secp256r1` are used);
    - **activates hybrid PQC key exchange on JDK 25+** (JEP 527) once a caller configures it.
  - The default (no groups configured) preserves the JVM's full default key-exchange group list, so
    no existing connection behavior changes. Restricting the default group set was deliberately
    avoided because it could break handshakes with servers that require other groups.

### 3. F006 — Go SDK hybrid ML-KEM toolchain (verified, no change required)

- **File:** `go-sdk/go.mod`
- **Finding:** Already declares `toolchain go1.24.1`. Go 1.24's `crypto/tls` enables the
  `X25519MLKEM768` hybrid key exchange by default for clients, so the Go SDK's outbound TLS already
  offers PQC-hybrid key exchange.
- **Action:** None. Phase 1 only requires keeping the toolchain at `go1.24.1+`; confirmed present.
  (End-to-end PQC still falls back to classical until the server side supports it — a Phase 2 item.)

---

## Skipped Items (with reasons)

| Finding | Item | Reason for skipping |
|---------|------|---------------------|
| F001 / F002 | Upgrade `app/` runtime to JDK 25 to unlock native ML-KEM / PQC TLS 1.3 | Report **Phase 2 — "Requires Library/Runtime Updates"**. The task explicitly forbids changes marked as requiring library/runtime updates. A runtime bump from JDK 21→25 is a build/infra decision with broad blast radius, not a minimal source edit. |
| F003 | Enable hybrid groups on the KafkaSQL TLS channel | Report states this can be done **"once the JVM supports them"** (JDK 25). Blocked on the same runtime upgrade as F001/F002 (Phase 2). The F014 hook above is the prerequisite plumbing for this; enabling it server-side is a follow-up after the runtime upgrade. |
| F004 | PQC certificate authentication (ML-DSA / hybrid RSA+ML-DSA certs) | Report **Phase 3 — "Blocked on External Standards"**. Gated on the CA/PKI issuing PQC certificates, not on Apicurio code. No safe code change available. |
| F005 | ML-DSA JWS for OIDC/JWT signature verification | Report **Phase 3 — "Blocked on External Standards"**. PQC algorithms for JOSE/JWT are still IETF drafts and depend on the external IdP (e.g. Keycloak); not under this repo's control. |
| F015 (PQC-CFG-001) | De-hardcode the `{"RSA","EC","DSA"}` PEM key-type allowlist in `JdkSslContextFactory` | Report classifies this as **Priority: Low (Internal / Hygiene)** and it is **not listed in Phase 1**. The task scope is limited to Phase 1 + Priority High with no blocker, so this is out of scope. It is also effectively inert until PQC private-key types (e.g. ML-DSA) are loadable by the JDK `KeyFactory`, which is itself runtime-gated. |

---

## Verification

- `./mvnw -o -pl java-sdk/common,java-sdk/adapter-jdk -am compile -DskipTests` → success (exit 0).
- `./mvnw -o -P full -pl :apicurio-registry-utils-exportConfluent -am compile -DskipTests` → success (exit 0).
- No public API signatures changed; all additions are optional and backward compatible.
- `PQC_READINESS_REPORT.md` and `pqc-findings.json` were not modified.
