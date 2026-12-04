# opencode-translation

[English](README.md) | [简体中文](README.zh-CN.md) | **繁體中文** | [日本語](README.ja.md) | [한국어](README.ko.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Español](README.es.md) | [Português](README.pt.md) | [Русский](README.ru.md)

OpenCode V2 外掛，使用本機模型翻譯**命令、技能與智慧體（子智慧體）描述**——同時支援 **TUI** 與 **GUI（桌面應用程式）**。TUI 本機的命令面板命令（內建 TUI 命令與其他外掛的項目）也會以實驗性方式翻譯。

- 取代斜線補全、命令面板、技能清單與智慧體選擇器中顯示的描述；也可以**新增**描述（手動描述，或為沒有描述的項目由模型產生）。
- **空描述可編輯**：可從 TUI 或 GUI 為任意命令、技能、智慧體或 TUI 命令設定手動描述；該描述會被持久化，優先於原文，並和其他文字一樣被翻譯。
- 目標語言跟隨**環境**（`LC_ALL` / `LC_MESSAGES` / `LANG` / `LANGUAGE`，然後是執行階段 locale），或使用明確設定。
- 翻譯依**內容快取**（語言 + 精確的來源文字），因此同一描述只翻譯一次，並可跨專案與重新啟動重複使用。
- 翻譯透過 OpenCode 自帶的模型呼叫（`experimental.generate.text`）執行。預設使用 **OpenCode 的免費模型**（`opencode/deepseek-v4.1-flash-free`，在 OpenCode 內無需帳號）；也可以將其指向任意本機提供者（Ollama、LM Studio、llama.cpp、vLLM 等）進行離線翻譯。
- **任何失敗都會保留原文。**逾時、模型無法連線、輸出格式錯誤——都不會出錯，也不會遺失內容。

## 運作原理

TUI 與 GUI 都從**伺服器註冊表**呈現描述，因此一個伺服器端變換即可同時在地化兩個介面：

- **技能與智慧體**透過 `skill.transform` / `agent.transform` → `editor.update` 就地編輯。隱藏的智慧體（標題/摘要等內部輔助）會被略過。
- **命令**只暴露 `editor.add`，它會取代整個定義（包括 `execute`）。為了在不改變命令行為的前提下翻譯命令，外掛在變換期間辨識註冊表映射（一個短時探測，見 `src/server/capture.ts`），對原始定義做快照，然後重新加入每個命令，帶上翻譯後的描述**與原始的 `execute`**。如果無法辨識註冊表（例如未來的宿主變更了內部實作），命令翻譯會被平順略過——技能與其他一切仍可正常運作。
- **TUI 本機命令**從不經過伺服器註冊表。TUI 部分在鍵位映射中為它們建立影子層：一個高優先順序層以相同的 id 重新註冊每個命令，使用翻譯後的標題/描述，`bind: false`（原始按鍵綁定不變），其執行會回落至原命令——命令面板顯示翻譯，行為維持不變（見 `src/tui/shadow.ts`）。實驗性功能；可用 `tuiCommands: false` 停用。
- TUI 與 GUI 部分是控制介面（重新整理、語言、模型、啟用/停用、快取、狀態、描述編輯），透過外掛 RPC 與伺服器端部分通訊。

## 安裝

需要 OpenCode V2（已在 2.3.2 上測試）。npm 套件自帶預先建置的 GUI bundle——無需建置步驟。任選一種方式：

### 1. 一行 CLI（建議）

```sh
opencode plugin add opencode-translation
```

從 npm 安裝到**全域**設定，因此在 TUI 與桌面應用程式中都能使用。重新啟動用戶端（或開啟新工作階段），然後用 `opencode plugin list` 驗證。

- 自動跟隨發行版本：`opencode plugin add opencode-translation@latest`（啟動時以及每 24 小時檢查一次）。
- 固定版本：`opencode plugin add opencode-translation@0.1.1`。

### 2. 從 GitHub 安裝

```sh
opencode plugin add github:zoran-liu/opencode-translation
# or follow a branch:
opencode plugin add github:zoran-liu/opencode-translation#main
```

Git HTTPS/SSH URL 同樣可用（私有儲存庫使用你現有的 Git 憑證）。

### 3. 手動設定

將其加入專案的 `opencode.json`（伺服器 + TUI），或加入**全域**設定 `~/.config/opencode/opencode.json`——桌面 GUI **要求**使用全域設定：

```jsonc
{
  "plugins": ["opencode-translation"]
}
```

帶選項時：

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

### 4. 本機開發檢出

```sh
git clone https://github.com/zoran-liu/opencode-translation.git
cd opencode-translation
bun install
bun run build   # writes dist/gui-experimental.cjs (GUI bundle)
```

然後將 `package` 指向檢出路徑，或把該目錄放入 `.opencode/plugins/`（專案）/ `~/.config/opencode/plugins/`（全域）：

```jsonc
{
  "plugins": ["/absolute/path/to/opencode-translation"]
}
```

### 5. 讓智慧體替你安裝

將現成的提示詞貼到 OpenCode Desktop 聊天或 TUI 輸入框——這是一份雙語（中文/English）指南，包含可複製貼上的安裝提示詞：[docs/i18n.md](docs/i18n.md)。

### 更新 / 移除

```sh
opencode plugin update opencode-translation
opencode plugin remove opencode-translation
```

### 初次使用

在桌面應用程式中開啟 Settings → **Translation**，或執行「Translation settings」命令面板命令。在 TUI 中按 **Ctrl+P**，使用命令面板項目 **Translation: menu**、**Translation: refresh** 與 **Translation: edit description**。

### 編輯描述

- **TUI**：命令面板 → *Translation: edit description*（或選單 → *Edit description*）→ 選擇命令/技能/智慧體/TUI 命令 → 輸入描述。留空可清除手動描述。
- **GUI**：Settings → Translation → 每列的 **Edit** → 輸入 → **Save**。
- 手動描述在伺服器端持久化，套用於描述為空的項目，並且其本身也會被翻譯。優先順序：手動描述 > `descriptions` 選項 > 註冊表原文。

## 選項

| 選項 | 預設值 | 意義 |
| --- | --- | --- |
| `enabled` | `true` | 總開關。 |
| `language` | auto | 目標語言標籤（`zh-cn`、`ja` 等）。否則從環境偵測。 |
| `model` | `opencode/deepseek-v4.1-flash-free` | `provider/model`（或 `{providerID, id, variant?}`）。預設為 OpenCode 的免費模型；免費模型陣容會輪換，因此若要獲得有保障的/離線翻譯，請固定另一個免費模型或使用本機提供者。 |
| `targets` | `["command","skill","agent"]` | 要翻譯哪些領域。 |
| `generateMissing` | `false` | 讓模型為沒有描述的項目撰寫描述（依類型/名稱/內容快取）。 |
| `descriptions` | `{}` | 以命令名稱、技能 id/名稱或智慧體名稱為鍵的手動描述。在翻譯前套用（因此它們也會被翻譯）。 |
| `tuiCommands` | `true` | 透過對 TUI 本機命令建立影子層來翻譯它們（實驗性，可平順降級）。 |
| `concurrency` | `3` | 平行翻譯呼叫數（1–8）。 |
| `timeoutMs` | `30000` | 每次呼叫逾時（1000–120000）。 |
| `refreshOnEvents` | `true` | 當命令/技能/智慧體/設定變更時重新翻譯。 |

從 TUI/GUI 變更的執行階段設定（語言、模型、啟用狀態）會持久化到外掛儲存中，並在清除前優先於 `options`（語言選擇器中的「Auto」）。

帶手動描述的範例：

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

伺服器端部分註冊 `opencode-translation`，提供方法 `status`、`refresh`、`setLanguage`、`setModel`、`setEnabled`、`clearCache`、`list`、`setDescription`、`getOverrides`、`translate` 以及一個 `updated` 事件。

- `list` 項目帶有穩定的 `key`（命令名稱、技能 id、智慧體名稱）以及選用的手動 `override`。
- `setDescription({kind, key, description})` 設定手動描述（`kind`：`command`/`skill`/`agent`/`tui`）；`null` 或空值會清除它。
- `translate({text})` 使用共用的引擎/快取翻譯任意一段文字（TUI 部分用於 TUI 本機命令）；傳回 `{text, changed}`，失敗時回退到輸入文字。

任何用戶端都可以呼叫它：

```ts
import { TranslationRpc } from "opencode-translation/rpc"
const status = await client.rpc(TranslationRpc).status({})
```

## 開發

```sh
bun install
bun test          # unit tests (language, cache, sanitization, prompts, capture)
bun run typecheck # tsc --noEmit
bun run build     # GUI bundle (vite + @opencode/plugin/gui/vite preset)
```

配置：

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

## 注意事項與限制

- 命令行為透過委派給擷取的原始 `execute` 得以保留；外掛從不重新實作命令執行。
- 已經用目標語言撰寫的描述會被略過（腳本啟發式），因此在地化描述不會被往返翻譯。
- 翻譯輸出會經過清理（移除程式碼圍欄/標籤/引號，拒絕失控或道歉式輸出）；任何不可信內容都回退到原文。
- 變更 `src/gui.tsx` 或 `src/rpc.ts` 後必須重新建置 GUI bundle。
- 預設免費模型在 OpenCode 內無需帳號，但免費使用有**每日額度**，且免費模型陣容會**輪換**（模型可能在沒有通知的情況下退役）。當達到額度或模型退役時，翻譯會回退到原文；將 `model` 設為另一個免費模型或本機提供者，以獲得有保障的/離線翻譯。
- TUI 本機影子層是實驗性的：它會短暫停用其影子層以觀察真實命令清單（在啟動、路由變更、伺服器更新以及週期性掃描時），然後重新套用翻譯。如果鍵位映射內部實作有任何變更，請設定 `tuiCommands: false`——伺服器端翻譯不受影響。