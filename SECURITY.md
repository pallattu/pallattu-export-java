# Security Policy

## Scope

This policy covers:

- `pallattu-export-core`, `pallattu-pptx`, and `pallattu-pdf` (`dev.pallattu`)
- `ExportDocumentValidator` and `PptxTemplateFiller`

Support status: This project is maintained as a personal, noncommercial open-source initiative under the Pallattu name on a best-effort basis with no formal SLA.

## Reporting a Vulnerability

Do **not** open a public GitHub issue for suspected security vulnerabilities.

- **Preferred:** Use **Security -> Report a vulnerability** on GitHub (`https://github.com/pallattu/pallattu-export-java/security/advisories/new`).
- **Include:** Affected package, version, or commit, minimal reproduction steps using synthetic data, expected vs. actual behavior, and potential impact.
- **Do not include:** Credentials, API keys, tokens, session cookies, or real user data.

## Safe Testing Rules

- Only test against local instances or systems you own.
- When processing untrusted `.pptx`, XML, or ZIP inputs, enforce strict size/entry limits and disable external entity resolution (XXE) and path traversal (zip-slip) in caller environments.
- The built-in credential scanner in `ExportDocumentValidator` is defense-in-depth only and is not a complete DLP guarantee.
