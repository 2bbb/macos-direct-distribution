# GitHub Actions to GitHub Releases

Use this reference when a trusted GitHub-hosted macOS runner signs, notarizes, packages, and publishes a GitHub Release.

## Separate untrusted validation from privileged release

Use this trust model:

```text
pull_request
-> build and test only
-> no signing or notarization secrets
-> no publication

trusted tag or approved workflow_dispatch
-> rebuild from the trusted commit
-> sign, notarize, staple, verify
-> publish
```

Do not use `pull_request_target` to check out and execute untrusted contributor code while release secrets are available. Preserve GitHub's protection that withholds normal Actions secrets from forks and Dependabot where applicable.

For higher-value credentials, use a protected GitHub Environment such as `release` and configure approval/protection rules when available.

## Store only protected secrets

A typical Developer ID setup uses:

```text
MACOS_CERTIFICATE_P12_BASE64
MACOS_CERTIFICATE_PASSWORD
MACOS_KEYCHAIN_PASSWORD
APPLE_TEAM_ID
```

For notarization, use one supported authentication scheme.

App Store Connect Team API key:

```text
APPLE_API_KEY_ID
APPLE_API_ISSUER_ID
APPLE_API_PRIVATE_KEY_P8
```

Or Apple ID authentication:

```text
APPLE_ID
APPLE_APP_SPECIFIC_PASSWORD
APPLE_TEAM_ID
```

Never use the primary Apple ID password. Base64 is encoding, not encryption. Never commit a `.p12`, `.p8`, decoded credential, or secret value.

Do not use an App Store Connect Individual API key with `notarytool`; Apple documents Individual keys as unsupported for this workflow. Use a Team API key and supply the current `notarytool` key, key-ID, and issuer options required by the installed Xcode toolchain.

## Export and import the signing identity

Export the correct certificate and private key from a trusted Mac as a password-protected PKCS#12 file. Confirm the local identity first:

```bash
security find-identity -v -p codesigning
```

Encode the exported file for a GitHub Secret:

```bash
base64 -i DeveloperIDApplication.p12 | pbcopy
```

Delete temporary exported files from insecure locations after secrets are configured.

On a GitHub-hosted runner, create a temporary keychain:

```yaml
- name: Install Developer ID certificate
  shell: bash
  env:
    CERTIFICATE_BASE64: ${{ secrets.MACOS_CERTIFICATE_P12_BASE64 }}
    CERTIFICATE_PASSWORD: ${{ secrets.MACOS_CERTIFICATE_PASSWORD }}
    KEYCHAIN_PASSWORD: ${{ secrets.MACOS_KEYCHAIN_PASSWORD }}
  run: |
    set -euo pipefail

    CERTIFICATE_PATH="$RUNNER_TEMP/developer-id.p12"
    KEYCHAIN_PATH="$RUNNER_TEMP/release-signing.keychain-db"

    printf '%s' "$CERTIFICATE_BASE64" | base64 --decode > "$CERTIFICATE_PATH"
    security create-keychain -p "$KEYCHAIN_PASSWORD" "$KEYCHAIN_PATH"
    security set-keychain-settings -lut 21600 "$KEYCHAIN_PATH"
    security unlock-keychain -p "$KEYCHAIN_PASSWORD" "$KEYCHAIN_PATH"
    security import "$CERTIFICATE_PATH" \
      -P "$CERTIFICATE_PASSWORD" \
      -A -t cert -f pkcs12 -k "$KEYCHAIN_PATH"
    security set-key-partition-list \
      -S apple-tool:,apple: \
      -k "$KEYCHAIN_PASSWORD" \
      "$KEYCHAIN_PATH"
    security list-keychains -d user -s "$KEYCHAIN_PATH"
    security find-identity -v -p codesigning "$KEYCHAIN_PATH"
    rm -f "$CERTIFICATE_PATH"
```

Fail if the expected Developer ID identity is absent. When several identities exist, match the configured full identity or Team ID explicitly.

## Build, sign, and verify in the trusted job

Build the exact Release configuration from the trusted commit. Prefer building and signing in the same release workflow. If artifacts cross jobs, preserve provenance and verify that the artifact came from the exact trusted commit.

Confirm binary architecture:

```bash
file "/path/to/Product.app/Contents/MacOS/Product"
lipo -archs "/path/to/Product.app/Contents/MacOS/Product"
```

Select the signing identity explicitly:

```bash
SIGN_IDENTITY="Developer ID Application: Developer or Company Name (TEAMID)"
```

Sign nested code first, then top-level bundles. Require signature verification and compare `TeamIdentifier`/`Authority` to the expected identity:

```bash
codesign --verify --deep --strict --verbose=2 "/path/to/Product.app"
codesign -dv --verbose=4 "/path/to/Product.app"
```

## Authenticate notarization without logging secrets

For a Team API key, reconstruct the private key only under `$RUNNER_TEMP` and restrict permissions:

```yaml
- name: Prepare notarization API key
  shell: bash
  env:
    APPLE_API_PRIVATE_KEY_P8: ${{ secrets.APPLE_API_PRIVATE_KEY_P8 }}
  run: |
    set -euo pipefail
    KEY_PATH="$RUNNER_TEMP/AuthKey.p8"
    printf '%s' "$APPLE_API_PRIVATE_KEY_P8" > "$KEY_PATH"
    chmod 600 "$KEY_PATH"
```

Use the exact current `notarytool` flags supported by the installed Xcode toolchain for key ID, issuer ID when required, and private-key path. Do not print the private key or secret-bearing authentication arguments.

An Apple-ID setup may use Apple ID, app-specific password, and Team ID from protected secrets. Prefer the authentication scheme that provides the least privilege and simplest rotation for the account.

## Build the public artifact only after stapling

Use this order:

```text
sign final bundles
-> create temporary notarization ZIP
-> submit and require Accepted
-> staple and validate bundles
-> create a new final release ZIP/DMG/PKG
-> unpack and re-verify it
-> generate checksum
-> publish
```

For an app:

```bash
ditto -c -k --keepParent \
  "/path/to/Product.app" \
  "$RUNNER_TEMP/Product-notarization.zip"

# Submit with notarytool and require Accepted.

xcrun stapler staple "/path/to/Product.app"
xcrun stapler validate "/path/to/Product.app"

ditto -c -k --keepParent \
  "/path/to/Product.app" \
  "Product-${VERSION}-macOS.zip"
```

Never upload the temporary submission ZIP under the public filename.

Verify the final ZIP before publication:

```bash
RELEASE_CHECK_DIR="$RUNNER_TEMP/release-check"
mkdir -p "$RELEASE_CHECK_DIR"
ditto -x -k "Product-${VERSION}-macOS.zip" "$RELEASE_CHECK_DIR"

codesign --verify --deep --strict --verbose=2 \
  "$RELEASE_CHECK_DIR/Product.app"
xcrun stapler validate "$RELEASE_CHECK_DIR/Product.app"

shasum -a 256 "Product-${VERSION}-macOS.zip" \
  > "Product-${VERSION}-macOS.zip.sha256"
```

Use a unique empty check directory in real automation so stale files cannot satisfy verification.

## Publish with minimum permissions

Set permissions explicitly:

```yaml
permissions:
  contents: write
```

Use the workflow's `GITHUB_TOKEN` unless another token is required. For a tag-driven release:

```yaml
- name: Publish GitHub Release
  if: startsWith(github.ref, 'refs/tags/')
  shell: bash
  env:
    GH_TOKEN: ${{ github.token }}
  run: |
    set -euo pipefail
    gh release create "${GITHUB_REF_NAME}" \
      "Product-${VERSION}-macOS.zip" \
      "Product-${VERSION}-macOS.zip.sha256" \
      --verify-tag \
      --generate-notes
```

If the release already exists, use an explicit update/upload path. Consider a draft release when an additional controlled release check is required.

## Representative job shape

```yaml
name: Release macOS

on:
  push:
    tags:
      - "v*"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  release-macos:
    runs-on: macos-latest
    environment: release
    steps:
      - uses: actions/checkout@v6
      - name: Build Release
        run: echo "replace with project-specific build"
      - name: Install Developer ID certificate
        run: echo "create temporary keychain and confirm identity"
      - name: Sign and verify
        run: echo "sign nested code, top-level bundles, then verify"
      - name: Notarize and staple
        run: echo "submit, require Accepted, staple, validate"
      - name: Package and verify final artifact
        run: echo "create final artifact, unpack, verify, checksum"
      - name: Publish GitHub Release
        run: echo "publish only the verified final artifact"
```

Treat this as a control-flow template, not copy-paste product automation. Replace every placeholder with product-specific paths, builds, entitlements, tests, and authentication.
