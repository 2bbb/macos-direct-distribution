# macOS Direct Distribution Skill

[日本語](./README_ja.md)

An agent skill for safely preparing, signing, notarizing, stapling, verifying, packaging, and publishing native macOS software outside the Mac App Store.

It covers `.app`, VST3, Audio Unit `.component`, helper tools, frameworks, ZIP, DMG, PKG, Gatekeeper diagnosis, and trusted GitHub Actions-to-GitHub Releases pipelines.

## Acknowledgements

This skill is grounded in [Apple's Developer ID and notarization documentation](https://developer.apple.com/support/developer-id/). Installation examples use the open-source [Vercel Labs `skills` CLI](https://github.com/vercel-labs/skills). Thanks to both projects for their public specifications and tooling.

## Features

- Defines a fail-closed Developer ID release workflow.
- Separates signing, notarization, stapling, Gatekeeper, and runtime validation gates.
- Covers ZIP, DMG, PKG, app, VST3, and Audio Unit distribution.
- Protects signing and notarization credentials locally and in CI.
- Provides trusted GitHub Actions release guidance without exposing secrets to pull requests.
- Includes targeted troubleshooting and credential-rotation references.

## Requirements

To install the skill:

- Node.js/npm with `npx` available.
- Codex or another agent supported by the `skills` CLI.

To execute macOS release operations:

- macOS with a suitable current Xcode command-line toolchain.
- An Apple Developer Program setup with the required Developer ID identity.
- Product-specific build and validation tools.

## Installation

List the skills found in this repository:

```bash
npx skills add 2bbb/macos-direct-distribution --list
```

Install globally for Codex:

```bash
npx skills add 2bbb/macos-direct-distribution -g -a codex -y
```

Install into the current project instead by omitting `-g`:

```bash
npx skills add 2bbb/macos-direct-distribution -a codex -y
```

Review third-party skills before use. Skills execute with the permissions granted to the agent.

## Usage

Invoke the skill explicitly in Codex:

```text
Use $macos-direct-distribution to audit this app's signing and notarization release workflow.
```

```text
Use $macos-direct-distribution to prepare a trusted GitHub Actions release for this VST3 and Audio Unit project.
```

The main skill entry point is [SKILL.md](./skills/macos-direct-distribution/SKILL.md). Detailed command patterns and failure trees are loaded progressively from its `references/` directory.

## Public interface

This repository does not expose a library API. Its public interface is the `macos-direct-distribution` agent skill and its `$macos-direct-distribution` invocation name.

## Dependencies and licenses

The installed skill is instruction-only and has no bundled runtime dependencies.

| Tool | Purpose | License |
| --- | --- | --- |
| [`skills`](https://github.com/vercel-labs/skills) | Optional installation CLI | MIT |

Apple command-line tools and Developer Program services are external platform requirements and are not bundled with this repository.

## License

This project is available under the [MIT License](./LICENSE).
