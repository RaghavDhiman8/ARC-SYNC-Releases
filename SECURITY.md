# Security Policy

## Status of preview builds

The current pre-release packages (v0.1.0-preview.2) are **unsigned development
builds**.

- They do not have Windows Authenticode signatures.
- They are not signed with an Apple Developer ID and are not notarized.
- The public preview does not provide automatic updates with signature
  verification.

Do not disable Gatekeeper, SmartScreen or other operating-system protections
to run these packages. If your system blocks an unsigned package, wait for a
signed release.

## Reporting a security issue

Report security issues privately to the maintainers. Do not open a public
issue for a vulnerability.

Please include:

- The version and package name.
- The operating system.
- Steps to reproduce.
- Impact.

Do not include tokens, passwords, private keys or personal data.

## Secrets

- Never share device tokens or server credentials in a public issue.
- The ARC-SYNC source repository and production signing keys are private.

## Downloads

- Verify every download with `SHA256SUMS.txt` before running it.
- Only download packages from this Releases page.
