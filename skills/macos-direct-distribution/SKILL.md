---
name: macos-direct-distribution
description: Prepare, sign, notarize, staple, verify, package, and publish native macOS software distributed outside the Mac App Store. Use for Developer ID releases of .app, .vst3, Audio Unit .component, helper tools, frameworks, ZIP, DMG, or PKG artifacts; Gatekeeper or notarization failures; release automation; and trusted GitHub Actions-to-GitHub Releases pipelines.
---

# macOS Direct Distribution

Ship the exact artifact users download through this release chain:

```text
Release build
-> Developer ID signing
-> local signature verification
-> notarization
-> stapling
-> final packaging
-> Gatekeeper and runtime verification
-> checksum
-> publication
```

Treat code-signing correctness, notarization acceptance, Gatekeeper acceptance, and runtime compatibility as separate gates. Require evidence for each applicable gate.

## Protect credentials and release integrity

- Never request or print a private signing key, certificate password, Apple ID password, app-specific password, API private key, or other secret.
- Never commit `.p12`, `.p8`, signing certificates, keychains, passwords, or notarization credentials.
- Store local notarization credentials in Keychain and CI credentials in the provider's protected secret store.
- Use `Developer ID Application` for code bundles and `Developer ID Installer` for signed installer packages.
- Do not substitute ad-hoc, self-signed, development, or Mac App Store identities for public direct distribution.
- Use `notarytool`; do not introduce the obsolete `altool` workflow.
- Do not recommend removing `com.apple.quarantine` as the normal customer installation path.
- Do not modify a signed bundle after its final signature. Re-sign and repeat downstream gates after any modification.
- Do not sign untrusted pull-request code with release credentials.
- Fail closed: never publish after a failed build, signature check, notarization, staple validation, package verification, or required smoke test.

## Start with a release contract

Before editing scripts or signing anything, determine:

1. The product bundle(s) and all nested executable code.
2. The exact downloadable container: ZIP, DMG, or PKG.
3. Supported macOS versions and architectures.
4. The expected Team ID and Developer ID identity.
5. Required entitlements and Hardened Runtime exceptions.
6. Product-specific tests, such as `auval`, VST3 scanning, host loading, or app launch.
7. The publication endpoint and immutable release filename.

If multiple suitable Developer ID identities exist, stop and obtain the intended team/product choice. Do not guess. Missing credentials may block signing or publication, but should not block read-only inspection or preparation of release automation.

## Inspect before changing the release

List valid code-signing identities:

```bash
security find-identity -v -p codesigning
```

For PKG work, also inspect all identities so `Developer ID Installer` identities are visible:

```bash
security find-identity -v
```

Inspect an existing signed bundle:

```bash
codesign -dv --verbose=4 "/path/to/Product.app"
codesign -d --entitlements :- "/path/to/Product.app"
```

Record only non-secret facts: identity name, Team ID, validity, architectures, nested-code layout, and entitlements. Never infer Team ID from a product name.

## Execute the release in order

1. Build the final Release configuration with all code and resources present.
2. Confirm architectures with `file` and `lipo -archs` where applicable.
3. Sign nested executable code from the inside out.
4. Sign the top-level code bundle with secure timestamp and Hardened Runtime as required.
5. Verify signatures locally and inspect the resulting identity and entitlements.
6. Run product-specific validation before uploading.
7. Create a temporary notarization submission container.
8. Submit with `notarytool`, wait, and require `Accepted`.
9. Retrieve the notarization log and fix the underlying issue after rejection; never bypass it.
10. Staple and validate each supported artifact.
11. Build a new final downloadable artifact from the stapled bundle(s).
12. Extract, mount, or install the exact final artifact and repeat signature, staple, Gatekeeper, and runtime checks.
13. Generate SHA-256 from the immutable final artifact.
14. Publish only that verified artifact and checksum.

Read [local-release-workflow.md](references/local-release-workflow.md) before executing local signing, notarization, stapling, or final verification. It contains the command patterns and required evidence for each gate.

## Choose the container deliberately

- Use ZIP for one app or a small set of bundles when copy installation is acceptable.
- Use DMG for a conventional drag-and-drop presentation without installer complexity.
- Use PKG only when fixed/multiple locations, privileged installation, scripts, or structured installation genuinely require it.
- Use a `Developer ID Installer` identity for the final PKG; continue using `Developer ID Application` for code inside it.

For VST3 and Audio Unit releases, apply the same Developer ID, notarization, quarantine, and Gatekeeper model as other native macOS code. Continue validation through the real host scan/instantiate workflow. Read [packaging-and-plugins.md](references/packaging-and-plugins.md) for container selection, plug-in paths, and final-user-path checks.

## Automate trusted releases safely

Separate unprivileged validation from privileged publication:

```text
pull request -> build and test only, without release secrets
trusted tag or approved manual trigger -> rebuild, sign, notarize, verify, publish
```

Use a temporary keychain on GitHub-hosted runners, select the expected identity explicitly, grant only `contents: write` when creating a GitHub Release, and use `GITHUB_TOKEN` unless another credential is demonstrably required. Never upload the temporary notarization ZIP as the public release asset.

Read [github-actions-release.md](references/github-actions-release.md) before creating or reviewing GitHub Actions release automation.

## Diagnose without weakening security

When a gate fails, preserve the gate and find the exact failing layer. Common layers are certificate import, keychain ACLs, identity selection, nested-code signing, entitlements, architecture, submission contents, notarization authentication, stale pre-staple archives, quarantine, and product runtime behavior.

Read [troubleshooting.md](references/troubleshooting.md) for common mistakes, CI failure trees, and credential-rotation steps.

## Verify current platform requirements

Apple platform and notarization requirements can change. Before introducing or materially changing release automation, verify current behavior against the official links in [official-references.md](references/official-references.md). Prefer the installed Xcode toolchain's `xcrun notarytool help` output for exact local CLI flags. When current Apple documentation conflicts with this skill, follow Apple documentation and update the skill.

## Completion evidence

Do not claim a release is ready until the applicable evidence exists:

- expected Developer ID identity and Team ID confirmed;
- nested code and entitlements inspected;
- Release artifact and architectures confirmed;
- `codesign --verify --deep --strict` succeeds on signed bundles;
- notarization result is `Accepted`;
- `stapler validate` succeeds on supported artifacts;
- the exact final archive is unpacked and re-verified;
- Gatekeeper is exercised through a representative quarantined download path where applicable;
- the app or plug-in passes its real launch/load smoke test;
- SHA-256 matches the exact published artifact.

If a required gate cannot run, report the release as unverified at that gate rather than ready.
