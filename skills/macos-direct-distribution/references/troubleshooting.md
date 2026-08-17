# Troubleshooting and credential rotation

Preserve release gates while diagnosing failures. Fix the failing layer instead of weakening security.

## Common mistakes

### Wrong identity

Use `Developer ID Application` for applications and code bundles. Use `Developer ID Installer` for installer packages. Do not substitute development, Mac App Store, ad-hoc, or self-signed identities.

### Mutation after signing

Signing covers code and sealed resources. Any later modification can invalidate the signature. Finalize first, sign second, and recreate all downstream notarization and release artifacts after a mutation.

### Treating notarization as App Review or as a replacement for signing

Notarization is an automated security service, not App Review, and it does not replace Developer ID signing. A signed and notarized product can still contain runtime bugs.

### Trusting command exit without inspecting the result

Require explicit `codesign` verification, identity inspection, `Accepted` notarization status, staple validation, final-package extraction, realistic Gatekeeper testing, and a product smoke test.

### Testing only a developer-directory copy

Gatekeeper behavior depends on quarantine and acquisition path. Test a real HTTPS download and normal user extraction/installation workflow on a clean or representative Mac.

### Blind recursive signing

Do not use `--deep` as the signing plan. Map the bundle and sign nested code explicitly from the inside out. Use deep verification as one validation tool.

## CI identity import failures

If `codesign` reports no usable identity:

1. Verify the Base64 secret decodes into the intended `.p12`.
2. Verify the `.p12` contains both the certificate and its private key.
3. Verify the export password.
4. Verify the temporary keychain exists and is unlocked.
5. Run `security find-identity -v -p codesigning` against that keychain.
6. Verify `security set-key-partition-list` succeeded.
7. Compare the actual Team ID with the expected release Team ID.

Do not print the secret or decoded file while diagnosing.

## CI notarization failures

If signing works locally but notarization fails in GitHub Actions:

1. Retrieve and inspect the notarization log.
2. Identify the exact rejected nested executable or container.
3. Verify every nested executable uses the expected Developer ID identity.
4. Verify secure timestamp, Hardened Runtime, and entitlements as applicable.
5. Confirm CI built the intended Release configuration and architecture.
6. Confirm the submission contains the signed artifact, not a pre-sign artifact.
7. Confirm API-key or Apple-ID authentication flags match the installed Xcode toolchain.

## Gatekeeper failures after GitHub Release download

1. Download from the actual GitHub Release page through the normal browser path.
2. Compare SHA-256 with the CI-generated checksum.
3. Inspect the extracted signature and Team ID.
4. Validate the staple on supported artifacts.
5. Confirm the uploaded asset is the post-staple final archive, not the temporary submission archive.
6. Reproduce with normal Finder extraction or installation.
7. Separate Gatekeeper rejection from a later app/plug-in runtime failure.

## Empty GitHub Actions secrets

1. Check whether the trigger came from a fork pull request or Dependabot.
2. Check GitHub Environment approval/protection state.
3. Check repository and organization secret access policies.
4. Check whether a reusable workflow received secrets explicitly.
5. Check environment names and secret names without printing values.

Do not weaken protections merely to make untrusted pull-request code sign successfully.

## Credential rotation and suspected compromise

Document owners and revocation procedures for:

- Developer ID certificates and their private keys;
- exported `.p12` values and passwords;
- App Store Connect API keys;
- Apple app-specific passwords;
- CI keychain passwords.

If a credential may have leaked:

1. Stop release publication.
2. Remove or rotate the affected CI secret.
3. Revoke the affected Apple credential where appropriate.
4. Generate and install replacement credentials through trusted account workflows.
5. Update CI and verify the new identity and Team ID.
6. Run a clean signed and notarized test release.
7. Resume publication only after every gate succeeds.

Renaming a secret does not remediate a leaked credential.
