# Local release workflow

Use this reference when signing, notarizing, stapling, or validating a macOS artifact locally.

## 1. Inspect the artifact and identities

List code-signing identities:

```bash
security find-identity -v -p codesigning
```

Require a valid identity shaped like:

```text
Developer ID Application: Developer or Company Name (TEAMID)
```

When producing a PKG, also list all identities:

```bash
security find-identity -v
```

Require a separate identity shaped like:

```text
Developer ID Installer: Developer or Company Name (TEAMID)
```

If exactly one suitable application identity exists, use it unless the project selects another team. If multiple suitable identities exist, obtain the intended team/product choice.

Inspect an already signed artifact with:

```bash
codesign -dv --verbose=4 "/path/to/Product.app"
```

Inspect `Authority`, `TeamIdentifier`, signature flags, and timestamp. Substitute `.vst3` or `.component` as needed.

Map nested executable code before signing. Check applications, frameworks, XPC services, helpers, login items, command-line tools, system extensions, and embedded plug-ins. Sign nested code explicitly from the inside out; do not use `--deep` as a substitute for understanding the bundle.

## 2. Build the final Release input

Build the intended Release configuration. Before signing:

- place all executable code and resources in their final locations;
- remove debug-only artifacts and development entitlements;
- confirm deployment target and SDK choice;
- confirm every intended architecture;
- stop any post-build step that mutates the artifact after signing.

Inspect architectures with:

```bash
file "/path/to/binary"
lipo -archs "/path/to/binary"
```

Do not infer Universal support from build configuration alone.

## 3. Sign code bundles

A representative top-level signature is:

```bash
codesign \
  --force \
  --timestamp \
  --options runtime \
  --sign "Developer ID Application: Developer or Company Name (TEAMID)" \
  "/path/to/Product.app"
```

Use the same model for plug-in bundles:

```bash
codesign \
  --force \
  --timestamp \
  --options runtime \
  --sign "Developer ID Application: Developer or Company Name (TEAMID)" \
  "/path/to/Product.vst3"

codesign \
  --force \
  --timestamp \
  --options runtime \
  --sign "Developer ID Application: Developer or Company Name (TEAMID)" \
  "/path/to/Product.component"
```

Use the minimum entitlements required by the product. Inspect the final signed entitlements:

```bash
codesign -d --entitlements :- "/path/to/Product.app"
```

Pay particular attention to `com.apple.security.get-task-allow`; do not ship it accidentally.

## 4. Verify before notarization

Run signature verification on every top-level code bundle:

```bash
codesign --verify --deep --strict --verbose=2 "/path/to/Product.app"
codesign -dv --verbose=4 "/path/to/Product.app"
```

Also run the product's functional validators. Examples include app launch tests, `auval`, VST3 scanners, representative host loading, and helper/service exercises. A valid signature does not prove runtime compatibility.

## 5. Store notarization credentials

Prefer a Keychain profile for interactive local Apple ID authentication:

```bash
xcrun notarytool store-credentials "notary-profile" \
  --apple-id "APPLE_ID" \
  --team-id "TEAM_ID"
```

Allow `notarytool` to prompt for the app-specific password. Do not place the password in repository scripts or shell history.

CI may use a supported API-key or Apple-ID authentication scheme, but all secret values must remain in the CI secret store.

## 6. Create a temporary submission

For an app or code bundle submitted as ZIP, preserve macOS metadata with `ditto`:

```bash
ditto -c -k --keepParent \
  "/path/to/Product.app" \
  "/tmp/Product-notarization.zip"
```

For a plug-in, substitute its `.vst3` or `.component` bundle. A temporary ZIP is a submission vehicle, not the public artifact.

## 7. Submit and require acceptance

Submit with the stored profile:

```bash
xcrun notarytool submit \
  "/tmp/Product-notarization.zip" \
  --keychain-profile "notary-profile" \
  --wait
```

Require an `Accepted` result before continuing. On rejection, retrieve the submission log with `notarytool log`, identify the exact nested executable or package failure, fix it, rebuild/re-sign, and repeat the downstream gates.

## 8. Staple supported artifacts

After acceptance, staple and validate the distributable code bundles:

```bash
xcrun stapler staple "/path/to/Product.app"
xcrun stapler validate "/path/to/Product.app"
```

For plug-ins:

```bash
xcrun stapler staple "/path/to/Product.vst3"
xcrun stapler validate "/path/to/Product.vst3"

xcrun stapler staple "/path/to/Product.component"
xcrun stapler validate "/path/to/Product.component"
```

A ZIP can be submitted but cannot itself carry a stapled ticket. Use this sequence for ZIP distribution:

```text
sign bundles
-> create temporary submission ZIP
-> notarize and require Accepted
-> staple and validate bundles
-> create a new final distribution ZIP
```

Follow current Apple guidance for nested DMG/PKG containers and staple the artifact types Apple supports.

## 9. Build the final immutable artifact

For a simple ZIP:

```bash
ditto -c -k --keepParent \
  "/path/to/Product.app" \
  "Product-macOS.zip"
```

For multiple bundles, stage the already signed and stapled bundles without modifying them, then package the staging directory. Never reuse a pre-staple submission archive as the public asset.

## 10. Verify what users download

Extract, mount, or install the exact final artifact as a user would. Then repeat applicable checks:

```bash
codesign --verify --deep --strict --verbose=2 "/path/to/extracted/Product.app"
xcrun stapler validate "/path/to/extracted/Product.app"
spctl --assess --type execute --verbose=4 "/path/to/extracted/Product.app"
```

Gatekeeper behavior depends on quarantine and acquisition path. A direct copy from a developer build directory is not a sufficient simulation. Prefer a normal HTTPS browser download and Finder extraction on a clean or representative Mac.

Run the real product workflow after installation: app launch, helper/service use, plug-in scan and instantiation, or other representative smoke tests.

Generate a checksum only after the final artifact becomes immutable:

```bash
shasum -a 256 "Product-macOS.zip"
```

If any byte changes, regenerate the checksum and repeat relevant final-artifact checks.
