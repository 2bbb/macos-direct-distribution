# macOS Direct Distribution Skill

[English](./README.md)

Mac App Store 外でネイティブ macOS ソフトウェアを安全に準備、署名、公証、ステープル、検証、パッケージ化、公開するためのエージェント skill です。

`.app`、VST3、Audio Unit `.component`、ヘルパーツール、フレームワーク、ZIP、DMG、PKG、Gatekeeper の診断、信頼済み GitHub Actions から GitHub Releases への公開を扱います。

## 謝辞

この skill は [Apple の Developer ID と公証に関するドキュメント](https://developer.apple.com/support/developer-id/) に基づいています。インストール例ではオープンソースの [Vercel Labs `skills` CLI](https://github.com/vercel-labs/skills) を使用しています。公開仕様とツールを提供する両プロジェクトに感謝します。

## 機能

- 失敗時に公開しない Developer ID リリースフローを定義します。
- 署名、公証、ステープル、Gatekeeper、実行時検証を独立したゲートとして扱います。
- ZIP、DMG、PKG、app、VST3、Audio Unit の配布を扱います。
- ローカル環境と CI で署名・公証資格情報を保護します。
- Pull Request に秘密情報を公開しない、信頼済み GitHub Actions リリース手順を提供します。
- 問題診断と資格情報ローテーションの参照資料を含みます。

## 要件

skill のインストール:

- `npx` を利用できる Node.js/npm。
- Codex、または `skills` CLI が対応するエージェント。

macOS リリース操作の実行:

- 適切な現行 Xcode コマンドラインツールを備えた macOS。
- 必要な Developer ID identity を持つ Apple Developer Program 環境。
- 製品固有のビルド・検証ツール。

## インストール

このリポジトリで検出される skill を一覧表示します:

```bash
npx skills add 2bbb/macos-direct-distribution --list
```

Codex のユーザーグローバル領域へインストールします:

```bash
npx skills add 2bbb/macos-direct-distribution -g -a codex -y
```

`-g` を外すと現在のプロジェクトへインストールできます:

```bash
npx skills add 2bbb/macos-direct-distribution -a codex -y
```

第三者の skill は使用前に内容を確認してください。Skill はエージェントに与えられた権限で動作します。

## 使用方法

Codex で skill を明示的に呼び出します:

```text
Use $macos-direct-distribution to audit this app's signing and notarization release workflow.
```

```text
Use $macos-direct-distribution to prepare a trusted GitHub Actions release for this VST3 and Audio Unit project.
```

skill の主なエントリーポイントは [SKILL.md](./skills/macos-direct-distribution/SKILL.md) です。詳細なコマンドパターンと問題診断フローは `references/` ディレクトリから必要時に読み込まれます。

## 公開インターフェース

このリポジトリはライブラリ API を提供しません。公開インターフェースは `macos-direct-distribution` エージェント skill と `$macos-direct-distribution` 呼び出し名です。

## 依存関係とライセンス

インストールされる skill は指示文のみで、同梱ランタイム依存関係はありません。

| ツール | 用途 | ライセンス |
| --- | --- | --- |
| [`skills`](https://github.com/vercel-labs/skills) | 任意のインストール CLI | MIT |

Apple のコマンドラインツールと Developer Program サービスは外部プラットフォーム要件であり、このリポジトリには含まれません。

## ライセンス

このプロジェクトは [MIT License](./LICENSE) で提供されます。
