# AGENTS.md

Architectural boundaries, dependency constraints, and workflow rules for `pallattu-export-java`.

## Module Boundaries & Dependency Policy

- **Zero third-party runtime dependencies across every module:** All modules (`pallattu-export-core`, `pallattu-pptx`, `pallattu-pdf`, and any future module) must keep zero third-party runtime dependencies (standard JDK 17+ APIs only: `java.util.zip`, `java.nio.charset`, `java.time`, `javax.xml` / pure builders). JUnit 5 is permitted in `<scope>test</scope>` only.
- **One-way internal dependencies:**
  - `pallattu-export-core`: zero internal dependencies.
  - `pallattu-pptx`: depends only on `pallattu-export-core`.
  - `pallattu-pdf`: depends only on `pallattu-export-core`.
- **Schema parity with `@pallattu/export`:** Keep `ExportDocument` v1 Java records, validation codes, and `pallattu-export-core/src/main/resources/schemas/export-document.v1.schema.json` synchronized with `@pallattu/export`.
- **No framework runtime coupling:** Keep all published modules pure JDK 17+ without any third-party runtime dependencies.

## Java Standards

- Target Java 17 (`maven.compiler.release = 17`). Prefer immutable Java records, sealed interfaces, and defensive unmodifiable list/map copies.
- Never silently swallow exceptions. Surface validation errors via `ExportValidationException` with explicit field paths (`sections[0].blocks[1]`), and protect binary readers/writers against credential leakage and oversized inputs.

## Verification

Run `./mvnw -B verify` before committing changes and update `BACKLOG.md` and `README.md` as milestones ship. Keep all prose, comments, and commit messages plain and concise without em dashes.

## Legal, Privacy, Security, and Release Governance

Cross-reference central governance standards in `pallattu/pallattu-governance` (private repository).

- **Assess impact on feature changes:** Whenever introducing or modifying features that affect data collection, logs, cookies, OAuth/auth, AI or external APIs, third-party dependencies, bundled fonts/icons/assets, hosted endpoints, UI legal copy, or network/system privileges, assess the privacy, security, licensing, and legal implications before merging.
- **Brand and operator accuracy:** Keep brand separation between **Pallattu** (`pallattu.dev`, open-source software and technology projects) and **Kootayma** (`kootayma.com`, Christian community applications). Both are personal, noncommercial initiatives operated by Jacob George, not registered legal entities (never describe either as an LLC, corporation, or registered nonprofit).
- **Strict constraints:** Preserve existing licenses and copyright notices verbatim. Do not introduce monetization, advertisements, or donations. Do not introduce inaccurate privacy claims. Verify legal and privacy documentation for accuracy against runtime behavior before publishing.
- **Pre-release verification:** Before cutting a release or deploying user-facing changes, verify legal, privacy, security, and licensing documentation against `RELEASE-CHECKLIST.md` in `pallattu/pallattu-governance`.
- **Repository note:** Preserve MIT licensing and zero runtime dependency guarantees across all Maven modules.
