# opencode-translation

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | **日本語** | [한국어](README.ko.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Español](README.es.md) | [Português](README.pt.md) | [Русский](README.ru.md)

ローカルモデルで**コマンド、スキル、エージェント（サブエージェント）の説明**を翻訳する OpenCode V2 プラグインです——**TUI** と **GUI（デスクトップアプリ）** の両方に対応します。TUI ローカルのコマンドパレット項目（組み込み TUI コマンドや他のプラグインの項目）も試験的に翻訳されます。

- スラッシュ補完、コマンドパレット、スキル一覧、エージェント選択画面に表示される説明を置き換えます。説明の**追加**も可能です（手動説明、または説明がない項目に対してモデルが生成）。
- **空の説明は編集可能**：TUI または GUI から任意のコマンド、スキル、エージェント、TUI コマンドに手動説明を設定できます。これは永続化され、元の説明より優先され、他のテキストと同様に翻訳されます。
- 対象言語は**環境**（`LC_ALL` / `LC_MESSAGES` / `LANG` / `LANGUAGE`、続いてランタイムのロケール）または明示的な設定に従います。
- 翻訳は**内容ごとにキャッシュ**される（言語 + 正確なソーステキスト）ため、同じ説明は一度だけ翻訳され、プロジェクトや再起動をまたいで再利用されます。
- 翻訳は OpenCode 自身のモデル呼び出し（`experimental.generate.text`）を通じて実行されます。既定では **OpenCode の無料モデル**（`opencode/deepseek-v4.1-flash-free`、OpenCode 内ではアカウント不要）を使用します。オフライン翻訳のために任意のローカルプロバイダー（Ollama、LM Studio、llama.cpp、vLLM など）を指定することもできます。
- **失敗時は常に元のテキストが保持されます。**タイムアウト、モデルに到達できない、出力の形式が不正——何も壊れず、何も失われません。

## 仕組み

TUI と GUI はどちらも**サーバーレジストリ**から説明を描画するため、1 つのサーバー側トランスフォームで両方のインターフェースがローカライズされます：

- **スキルとエージェント**は `skill.transform` / `agent.transform` → `editor.update` を通じてその場で編集されます。非表示のエージェント（タイトル/サマリーなどの内部ヘルパー）はスキップされます。
- **コマンド**は `editor.add` のみを公開しており、これは定義全体（`execute` を含む）を置き換えます。動作を変えずにコマンドを翻訳するため、プラグインはトランスフォーム中にレジストリのマップを特定し（短命なプローブ、`src/server/capture.ts` を参照）、元の定義をスナップショットし、各コマンドを翻訳済みの説明**と元の `execute`** を付けて再追加します。レジストリを特定できない場合（例：将来のホストが内部実装を変更した場合）、コマンドの翻訳は穏やかにスキップされます——スキルとその他すべては引き続き動作します。
- **TUI ローカルのコマンド**はサーバーレジストリを一切通りません。TUI 側はキーマップ内でそれらをシャドウします：高優先度のレイヤーが各コマンドを同じ id で再登録し、翻訳済みのタイトル/説明、`bind: false`（元のキーバインドはそのまま）、そして元のコマンドにフォールスルーする実行を設定します——パレットには翻訳が表示され、動作は変わりません（`src/tui/shadow.ts` を参照）。試験的機能です。`tuiCommands: false` で無効化できます。
- TUI と GUI の部分は制御サーフェス（更新、言語、モデル、有効/無効、キャッシュ、ステータス、説明の編集）であり、プラグイン RPC を介してサーバー側の部分と通信します。

## インストール

OpenCode V2 が必要です（2.3.2 で検証済み）。npm パッケージにはビルド済みの GUI バンドルが含まれているため、ビルド手順は不要です。いずれかの方法を選んでください：

### 1. ワンライン CLI（推奨）

```sh
opencode plugin add opencode-translation
```

npm から**グローバル**設定にインストールされるため、TUI とデスクトップアプリの両方で動作します。クライアントを再起動する（または新しいセッションを開く）と、`opencode plugin list` で確認できます。

- リリースを自動的に追従：`opencode plugin add opencode-translation@latest`（起動時および 24 時間ごとに確認）。
- バージョンを固定：`opencode plugin add opencode-translation@0.1.1`。

### 2. GitHub から

```sh
opencode plugin add github:zoran-liu/opencode-translation
# or follow a branch:
opencode plugin add github:zoran-liu/opencode-translation#main
```

Git の HTTPS/SSH URL も使用できます（プライベートリポジトリは既存の Git 認証情報を使用します）。

### 3. 手動設定

プロジェクトの `opencode.json`（サーバー + TUI）に追加するか、**グローバル**設定 `~/.config/opencode/opencode.json` に追加します——デスクトップ GUI には**グローバル設定が必須**です：

```jsonc
{
  "plugins": ["opencode-translation"]
}
```

オプション付きの場合：

```jsonc
{
  "plugins": [
    {
      "package": "opencode-translation",
      "options": { "model": "opencode/deepseek-v4.1-flash-free" }
    }
  ]
}
```

### 4. ローカル開発チェックアウト

```sh
git clone https://github.com/zoran-liu/opencode-translation.git
cd opencode-translation
bun install
bun run build   # writes dist/gui-experimental.cjs (GUI bundle)
```

次に `package` をチェックアウトのパスに向けるか、ディレクトリを `.opencode/plugins/`（プロジェクト）/ `~/.config/opencode/plugins/`（グローバル）に置きます：

```jsonc
{
  "plugins": ["/absolute/path/to/opencode-translation"]
}
```

### 5. エージェントにインストールさせる

すぐに使えるプロンプトを OpenCode Desktop のチャットまたは TUI の入力欄に貼り付けてください——コピー＆ペースト可能なインストール用プロンプトを含むバイリンガル（中文/English）ガイド：[docs/i18n.md](docs/i18n.md)。

### 更新 / 削除

```sh
opencode plugin update opencode-translation
opencode plugin remove opencode-translation
```

### はじめに

デスクトップアプリで Settings → **Translation** を開くか、「Translation settings」コマンドパレットコマンドを実行します。TUI では **Ctrl+P** を押し、パレット項目 **Translation: menu**、**Translation: refresh**、**Translation: edit description** を使用します。

### 説明の編集

- **TUI**：パレット → *Translation: edit description*（またはメニュー → *Edit description*）→ コマンド/スキル/エージェント/TUI コマンドを選択 → 説明を入力。空のままにすると手動説明がクリアされます。
- **GUI**：Settings → Translation → 各行の **Edit** → 入力 → **Save**。
- 手動説明はサーバー側で永続化され、説明が空の項目に適用され、それ自体も翻訳されます。優先順位：手動説明 > `descriptions` オプション > レジストリの元の説明。

## オプション

| オプション | 既定値 | 意味 |
| --- | --- | --- |
| `enabled` | `true` | マスタースイッチ。 |
| `language` | auto | 対象言語タグ（`zh-cn`、`ja` など）。指定しない場合は環境から検出されます。 |
| `model` | `opencode/deepseek-v4.1-flash-free` | `provider/model`（または `{providerID, id, variant?}`）。既定は OpenCode の無料モデル。無料モデルのラインナップは入れ替わるため、確実な/オフラインの翻訳には別の無料モデルまたはローカルプロバイダーを固定してください。 |
| `targets` | `["command","skill","agent"]` | 翻訳する対象の領域。 |
| `generateMissing` | `false` | 説明がない項目に対してモデルに説明を書かせます（種類/名前/内容ごとにキャッシュ）。 |
| `descriptions` | `{}` | コマンド名、スキル id/名前、エージェント名をキーとする手動説明。翻訳前に適用されます（そのため、これらも翻訳されます）。 |
| `tuiCommands` | `true` | TUI ローカルのコマンドパレット項目をシャドウして翻訳します（試験的、穏やかに劣化）。 |
| `concurrency` | `3` | 並列翻訳呼び出し数（1–8）。 |
| `timeoutMs` | `30000` | 呼び出しごとのタイムアウト（1000–120000）。 |
| `refreshOnEvents` | `true` | コマンド/スキル/エージェント/設定が変更されたときに再翻訳します。 |

TUI/GUI から変更されたランタイム設定（言語、モデル、有効状態）はプラグインのストレージに永続化され、クリアされるまで `options` より優先されます（言語ピッカーの「Auto」）。

手動説明付きの例：

```jsonc
{
  "plugins": [
    {
      "package": "opencode-translation",
      "options": {
        "language": "zh-cn",
        "model": "opencode/deepseek-v4.1-flash-free",
        "generateMissing": true,
        "descriptions": {
          "deploy": "Deploy the current branch to production",
          "my-skill": "Run the release checklist"
        }
      }
    }
  ]
}
```

## RPC

サーバー側の部分は `opencode-translation` を登録し、メソッド `status`、`refresh`、`setLanguage`、`setModel`、`setEnabled`、`clearCache`、`list`、`setDescription`、`getOverrides`、`translate`、および `updated` イベントを提供します。

- `list` の項目は安定した `key`（コマンド名、スキル id、エージェント名）と、任意の手動 `override` を持ちます。
- `setDescription({kind, key, description})` は手動説明を設定します（`kind`：`command`/`skill`/`agent`/`tui`）。`null` または空にするとクリアされます。
- `translate({text})` は共有のエンジン/キャッシュで任意のテキストを翻訳します（TUI ローカルコマンドのために TUI 側が使用）；`{text, changed}` を返し、失敗時は入力にフォールバックします。

どのクライアントからでも呼び出せます：

```ts
import { TranslationRpc } from "opencode-translation/rpc"
const status = await client.rpc(TranslationRpc).status({})
```

## 開発

```sh
bun install
bun test          # unit tests (language, cache, sanitization, prompts, capture)
bun run typecheck # tsc --noEmit
bun run build     # GUI bundle (vite + @opencode/plugin/gui/vite preset)
```

レイアウト：

```
src/core/      pure logic: language, cache keys, sanitization, prompts, options, overrides
src/server/    command-registry probe (capture.ts)
src/tui/       keymap shadow helpers for TUI-local commands (shadow.ts)
src/index.ts   server part (transforms, translation engine, RPC, storage)
src/tui.ts     TUI part (palette commands, dialogs, editing, shadow translation)
src/gui.tsx    GUI part (settings page, per-row editing, palette command)
src/rpc.ts     shared RPC contract
test/          bun unit tests
```

## 注意事項と制限

- コマンドの動作は、キャプチャした元の `execute` に委譲することで保持されます。プラグインがコマンド実行を再実装することはありません。
- すでに対象言語で書かれた説明はスキップされます（スクリプトのヒューリスティック）。そのため、ローカライズ済みの説明が往復翻訳されることはありません。
- 翻訳出力はサニタイズされます（フェンス/ラベル/引用符を除去し、暴走した出力や謝罪的な出力は拒否）。信頼できないものはすべて元のテキストにフォールバックします。
- `src/gui.tsx` または `src/rpc.ts` を変更した後は、GUI バンドルを再ビルドする必要があります。
- 既定の無料モデルは OpenCode 内ではアカウント不要ですが、無料利用には**1日あたりの上限**があり、無料モデルのラインナップは**入れ替わります**（モデルは予告なく提供終了することがあります）。上限に達した場合やモデルが提供終了した場合、翻訳は元のテキストにフォールバックします。確実な/オフラインの翻訳には、`model` を別の無料モデルまたはローカルプロバイダーに設定してください。
- TUI ローカルのシャドウは試験的です：真のコマンド一覧を観察するためにシャドウレイヤーを一時的に無効化し（起動時、ルート変更時、サーバー更新時、定期的なスイープ時）、その後翻訳を再適用します。キーマップの内部実装に何か変更があった場合は、`tuiCommands: false` を設定してください——サーバー側の翻訳には影響しません。