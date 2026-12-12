# Post-Migration Report: `pallattu-export-java`

- **Repository name:** `pallattu-export-java`
- **Previous repository URL:** `https://github.com/jacob-git/pallattu-export-java`
- **Current repository URL:** `https://github.com/pallattu/pallattu-export-java`
- **Organization:** Pallattu (`https://github.com/pallattu`, domain: `https://pallattu.dev`, email: `opensource@pallattu.dev`)
- **Maintainer:** Jacob George
- **Migration status:** **Completed** (all repository-level changes and Maven/Javadoc validations succeeded; external GitHub Packages and governance items documented below)

## Summary of Changes

### Git Remote Changes (**Completed**)
- Updated `origin` remote URL from `git@github.com:jacob-git/pallattu-export-java.git` to `git@github.com:pallattu/pallattu-export-java.git` (preserving SSH protocol).
- Verified connectivity via `git ls-remote origin HEAD` (`8c78a9ad863e2fe8aabd59c832d8f13e55ff7d53	HEAD`) and `git branch -vv` (`main` tracks `origin/main`).
- Confirmed no submodules or `.gitmodules` exist.

### Files Modified and Configuration Changes (**Completed**)
Updated repository URLs, SCM URLs, Maven GitHub Packages URLs, and GitHub Pages Javadoc URLs from `jacob-git` to `pallattu`, while preserving `groupId` (`dev.pallattu`), artifact IDs, version (`0.1.0`), zero third-party runtime dependencies, MIT license, and individual `<developers>` attribution:

1. `README.md`: Updated GitHub Packages/Releases links, Maven/Gradle Kotlin/Gradle Groovy `maven.pkg.github.com/pallattu/pallattu-export-java` repository URLs, and aggregated Javadoc link (`https://pallattu.github.io/pallattu-export-java/`).
2. `pom.xml`: Updated project `<url>`, `<scm>` (`connection`, `developerConnection`, `url`), and `<distributionManagement>` GitHub Packages repository `<url>` (`https://maven.pkg.github.com/pallattu/pallattu-export-java`).

## Remaining Intentional References to `jacob-git`

- `pom.xml` (lines 31, 33): Inside `<developers><developer>`: `<id>jacob-git</id>`, `<name>Jacob George</name>`, `<url>https://github.com/jacob-git</url>`. Preserved intentionally as individual developer profile attribution.

## Validation and Test Results

All validations ran after the final edit:

| Check | Status | Verified Result |
| --- | --- | --- |
| Reference re-scan (`git grep -ni 'jacob-git'`) | **Completed** | Only 2 intentional matches (`pom.xml:31`, `pom.xml:33` in `<developers>`) |
| Remote connectivity (`git ls-remote origin HEAD`) | **Completed** | Resolved `8c78a9ad863e2fe8aabd59c832d8f13e55ff7d53` |
| Maven build & unit tests (`./mvnw -B verify`) | **Completed** | All 4 reactor modules succeeded (`pallattu-export-core`: 11 tests, `pallattu-pptx`: 6 tests, `pallattu-pdf`: 5 tests; 22 total, 0 failures/errors/skipped) |
| Javadoc generation (`./mvnw -B compile javadoc:aggregate`) | **Completed** | `BUILD SUCCESS` across all modules |
| Live URL checks (`curl -sI`) | **Completed** | HTTP `200` for `https://github.com/pallattu/pallattu-export-java` and `https://pallattu.github.io/pallattu-export-java/` |

## Findings by Classification

### Completed
- Git `origin` remote updated to `git@github.com:pallattu/pallattu-export-java.git` and verified.
- `README.md` and `pom.xml` updated cleanly while preserving individual `<developers>` attribution.
- `./mvnw -B verify` (22 tests) and `./mvnw -B compile javadoc:aggregate` passed cleanly.
- GitHub Pages site verified live at `https://pallattu.github.io/pallattu-export-java/` (`https_enforced: true`, `build_type: workflow`, `github-pages` environment present).

### Manual Action Required
- **GitHub Packages verification (`https://maven.pkg.github.com/pallattu/pallattu-export-java`):** `.github/workflows/release.yml` publishes via `GITHUB_TOKEN` with `packages: write`, which will automatically target `pallattu/pallattu-export-java` on future releases. Confirm existing `0.1.0` packages transferred cleanly under `https://github.com/pallattu/pallattu-export-java/packages` and notify downstream Maven/Gradle consumers to update their repository `<url>` from `jacob-git` to `pallattu`.
- **Organization profile & domain (`pallattu` / `https://pallattu.dev`):** `gh api /orgs/pallattu` shows `name`, `blog`, and `email` are `null`, and `https://pallattu.dev` returned HTTP `000`.

### Warning
- **Repository governance (verified via `gh api`):** `pallattu/pallattu-export-java` has no branch protection on `main`, `0` rulesets, and `dependabot_security_updates`, `secret_scanning`, and `secret_scanning_push_protection` are disabled.
- **Organization security (verified via `gh api /orgs/pallattu`):** `two_factor_requirement_enabled` is `false`.
- **Workflow action versions:** `.github/workflows/ci.yml`, `javadoc-pages.yml`, and `release.yml` use `actions/checkout@v4`, `actions/setup-java@v4`, `actions/upload-pages-artifact@v3`, and `actions/deploy-pages@v4` with explicit least-privilege `permissions` on `javadoc-pages.yml` and `release.yml`. No hardcoded owner/repo strings exist in `.github/workflows/`.

### Blocked / Could Not Be Inspected
- **GitHub Packages list via API:** `gh api /orgs/pallattu/packages?package_type=maven` returned HTTP `403` because the local `gh` token lacks `read:packages` scope.
- **Org Actions policies and org rulesets:** `gh api` returned HTTP `403`/`404` because the token lacks `admin:org` scope.

### Not Applicable
- **npm / OIDC Trusted Publishing:** Java/Maven project (no `package.json` or npm workflow).
- **Cloudflare / Vercel / Netlify:** Documentation hosting uses GitHub Pages directly (`pallattu.github.io/pallattu-export-java/`).
- **Git submodules:** None present.

## Recommended Next Steps

1. Review the local diff (`git diff`) and commit with the suggested message:
   ```bash
   git add README.md pom.xml POST_MIGRATION_REPORT.md
   git commit -m "chore: complete post-migration cleanup for pallattu organization"
   ```
2. Push to `origin main` once reviewed (which will also trigger `.github/workflows/javadoc-pages.yml` under `pallattu`).
3. Verify `0.1.0` Maven packages under `https://github.com/pallattu/pallattu-export-java/packages`.
4. Enable branch protection, Dependabot, and secret scanning push protection on `pallattu/pallattu-export-java`, plus 2FA and org metadata on `pallattu`.
