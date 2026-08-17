# Packaging and plug-in distribution

Use this reference to select a distribution container and qualify VST3 or Audio Unit releases.

## Choose ZIP, DMG, or PKG

Use ZIP when:

- shipping one app or a small number of bundles;
- drag/copy installation is acceptable;
- installation paths are simple enough to explain.

Use DMG when:

- a familiar drag-and-drop presentation improves the user experience;
- a polished container is useful without a full installer.

Use PKG when:

- files must enter multiple fixed locations;
- privileged or system-wide installation is required;
- the product contains several coordinated components;
- installation scripts or structured install behavior are genuinely necessary.

Do not introduce PKG merely for appearance. It adds signing, testing, install, and uninstall complexity.

Sign code bundles with `Developer ID Application`. Sign the final installer package with the distinct `Developer ID Installer` identity. Preserve current Apple requirements for notarizing and stapling the chosen container.

## Treat plug-ins as ordinary native code bundles

VST3 and Audio Unit do not use a separate Apple security model. Their `.vst3` and `.component` bundles participate in Developer ID signing, notarization, quarantine, and Gatekeeper behavior like other directly distributed native software.

Typical user install locations are:

```text
VST3:
~/Library/Audio/Plug-Ins/VST3/
/Library/Audio/Plug-Ins/VST3/

Audio Unit:
~/Library/Audio/Plug-Ins/Components/
/Library/Audio/Plug-Ins/Components/
```

A typical plug-in release path is:

```text
Product.vst3 + Product.component
-> Developer ID Application signatures
-> signature and product validation
-> notarization
-> staple each supported bundle
-> final ZIP or signed installer
-> realistic download/install/host test
```

Use ZIP for a technically oriented audience and one or two bundles when manual copying is acceptable. Consider a signed/notarized PKG for a consumer product that installs VST3, AU, presets, resources, or other files into several locations.

Do not make quarantine removal part of normal customer instructions.

## Qualify the actual plug-in workflow

Continue beyond signature and Gatekeeper checks:

```text
download over HTTPS
-> extract or install
-> place bundles in their real plug-in directories
-> start or rescan in the host
-> instantiate the plug-in
-> exercise audio, MIDI, state, and UI smoke paths as applicable
```

For Audio Units, run `auval` where applicable. For VST3, scan and load in representative hosts. Test every shipped architecture and the minimum supported macOS version when feasible.

Treat successful scanning and successful instantiation as different gates. A notarized plug-in can still fail because of architecture, deployment target, missing resources, invalid factory metadata, runtime dependencies, or host-specific behavior.

## Publish explicit release metadata

Include at least:

```text
Product 1.2.0

macOS
- minimum supported macOS version
- Apple silicon / Intel / Universal architecture
- included formats
- Developer ID signed and Apple-notarized

SHA-256
<checksum>
```

Publish the exact artifact that passed final verification. Serve downloads over HTTPS and repeat a release-path test from the real public URL.
