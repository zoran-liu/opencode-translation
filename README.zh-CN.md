# opencode-translation

[English](README.md) | **简体中文** | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Español](README.es.md) | [Português](README.pt.md) | [Русский](README.ru.md)

OpenCode V2 插件，使用本地模型翻译**命令、技能和智能体（子智能体）描述**——同时支持 **TUI** 和 **GUI（桌面应用）**。TUI 本地的命令面板命令（内置 TUI 命令和其他插件的条目）也会以实验性方式翻译。

- 替换斜杠补全、命令面板、技能列表和智能体选择器中显示的描述；也可以**添加**描述（手动描述，或为没有描述的条目由模型生成）。
- **空描述可编辑**：可从 TUI 或 GUI 为任意命令、技能、智能体或 TUI 命令设置手动描述；该描述会被持久化，优先于原文，并和其他文本一样被翻译。
- 目标语言跟随**环境**（`LC_ALL` / `LC_MESSAGES` / `LANG` / `LANGUAGE`，然后是运行时 locale），或使用显式设置。
- 翻译按**内容缓存**（语言 + 精确的源文本），因此同一描述只翻译一次，并可跨项目和重启复用。
- 翻译通过 OpenCode 自带的模型调用（`experimental.generate.text`）执行。默认使用 **OpenCode 的免费模型**（`opencode/deepseek-v4.1-flash-free`，在 OpenCode 内无需账号）；也可以将其指向任意本地提供方（Ollama、LM Studio、llama.cpp、vLLM 等）进行离线翻译。
- **任何失败都会保留原文。**超时、模型不可达、输出格式错误——都不会出错，也不会丢失内容。

## 工作原理

TUI 和 GUI 都从**服务器注册表**渲染描述，因此一个服务端变换即可同时本地化两个界面：

- **技能和智能体**通过 `skill.transform` / `agent.transform` → `editor.update` 原地编辑。隐藏的智能体（标题/摘要等内部辅助）会被跳过。
- **命令**只暴露 `editor.add`，它会替换整个定义（包括 `execute`）。为了在不改变命令行为的前提下翻译命令，插件在变换期间识别注册表映射（一个短时探针，见 `src/server/capture.ts`），对原始定义做快照，然后重新添加每个命令，带上翻译后的描述**和原始的 `execute`**。如果无法识别注册表（例如未来的宿主更改了内部实现），命令翻译会被平滑跳过——技能和其他一切仍可正常工作。
- **TUI 本地命令**从不经过服务器注册表。TUI 部分在键位映射中为它们建立影子层：一个高优先级层以相同的 id 重新注册每个命令，使用翻译后的标题/描述，`bind: false`（原始按键绑定不变），其运行会回落到原命令——命令面板显示翻译，行为保持不变（见 `src/tui/shadow.ts`）。实验性功能；可用 `tuiCommands: false` 禁用。
- TUI 和 GUI 部分是控制界面（刷新、语言、模型、启用/禁用、缓存、状态、描述编辑），通过插件 RPC 与服务端部分通信。

## 安装

需要 OpenCode V2（已在 2.3.2 上测试）。npm 包自带预构建的 GUI bundle——无需构建步骤。任选一种方式：

### 1. 一行 CLI（推荐）

```sh
opencode plugin add opencode-translation
```

从 npm 安装到**全局**配置，因此在 TUI 和桌面应用中都能使用。重启客户端（或打开新会话），然后用 `opencode plugin list` 验证。

- 自动跟随发布版本：`opencode plugin add opencode-translation@latest`（启动时以及每 24 小时检查一次）。
- 固定版本：`opencode plugin add opencode-translation@0.1.0`。

### 2. 从 GitHub 安装

```sh
opencode plugin add github:zoran-liu/opencode-translation
# or follow a branch:
opencode plugin add github:zoran-liu/opencode-translation#main
```

Git HTTPS/SSH URL 同样可用（私有仓库使用你现有的 Git 凭据）。

### 3. 手动配置

将其添加到项目的 `opencode.json`（服务端 + TUI），或添加到**全局**配置 `~/.config/opencode/opencode.json`——桌面 GUI **要求**使用全局配置：

```jsonc
{
  "plugins": ["opencode-translation"]
}
```

带选项时：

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

### 4. 本地开发检出

```sh
git clone https://github.com/zoran-liu/opencode-translation.git
cd opencode-translation
bun install
bun run build   # writes dist/gui-experimental.cjs (GUI bundle)
```

然后将 `package` 指向检出路径，或把该目录放入 `.opencode/plugins/`（项目）/ `~/.config/opencode/plugins/`（全局）：

```jsonc
{
  "plugins": ["/absolute/path/to/opencode-translation"]
}
```

### 5. 让智能体替你安装

将现成的提示词粘贴到 OpenCode Desktop 聊天或 TUI 输入框——这是一份双语（中文/English）指南，包含可复制粘贴的安装提示词：[docs/i18n.md](docs/i18n.md)。

### 更新 / 移除

```sh
opencode plugin update opencode-translation
opencode plugin remove opencode-translation
```

### 首次使用

在桌面应用中打开 Settings → **Translation**，或运行“Translation settings”命令面板命令。在 TUI 中按 **Ctrl+P**，使用命令面板条目 **Translation: menu**、**Translation: refresh** 和 **Translation: edit description**。

### 编辑描述

- **TUI**：命令面板 → *Translation: edit description*（或菜单 → *Edit description*）→ 选择命令/技能/智能体/TUI 命令 → 输入描述。留空可清除手动描述。
- **GUI**：Settings → Translation → 每行的 **Edit** → 输入 → **Save**。
- 手动描述在服务端持久化，应用于描述为空的条目，并且其本身也会被翻译。优先级：手动描述 > `descriptions` 选项 > 注册表原文。

## 选项

| 选项 | 默认值 | 含义 |
| --- | --- | --- |
| `enabled` | `true` | 总开关。 |
| `language` | auto | 目标语言标签（`zh-cn`、`ja` 等）。否则从环境检测。 |
| `model` | `opencode/deepseek-v4.1-flash-free` | `provider/model`（或 `{providerID, id, variant?}`）。默认为 OpenCode 的免费模型；免费模型阵容会轮换，因此要获得有保障的/离线翻译，请固定另一个免费模型或使用本地提供方。 |
| `targets` | `["command","skill","agent"]` | 要翻译哪些领域。 |
| `generateMissing` | `false` | 让模型为没有描述的条目撰写描述（按类型/名称/内容缓存）。 |
| `descriptions` | `{}` | 以命令名、技能 id/名称或智能体名为键的手动描述。在翻译前应用（因此它们也会被翻译）。 |
| `tuiCommands` | `true` | 通过对 TUI 本地命令建立影子层来翻译它们（实验性，可平滑降级）。 |
| `concurrency` | `3` | 并行翻译调用数（1–8）。 |
| `timeoutMs` | `30000` | 每次调用超时（1000–120000）。 |
| `refreshOnEvents` | `true` | 当命令/技能/智能体/配置变化时重新翻译。 |

从 TUI/GUI 更改的运行时设置（语言、模型、启用状态）会持久化到插件存储中，并在清除前优先于 `options`（语言选择器中的“Auto”）。

带手动描述的示例：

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

服务端部分注册 `opencode-translation`，提供方法 `status`、`refresh`、`setLanguage`、`setModel`、`setEnabled`、`clearCache`、`list`、`setDescription`、`getOverrides`、`translate` 以及一个 `updated` 事件。

- `list` 项带有稳定的 `key`（命令名、技能 id、智能体名）以及可选的手动 `override`。
- `setDescription({kind, key, description})` 设置手动描述（`kind`：`command`/`skill`/`agent`/`tui`）；`null` 或空值会清除它。
- `translate({text})` 使用共享的引擎/缓存翻译任意一段文本（TUI 部分用于 TUI 本地命令）；返回 `{text, changed}`，失败时回退到输入文本。

任何客户端都可以调用它：

```ts
import { TranslationRpc } from "opencode-translation/rpc"
const status = await client.rpc(TranslationRpc).status({})
```

## 开发

```sh
bun install
bun test          # unit tests (language, cache, sanitization, prompts, capture)
bun run typecheck # tsc --noEmit
bun run build     # GUI bundle (vite + @opencode/plugin/gui/vite preset)
```

布局：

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

## 注意事项与限制

- 命令行为通过委托给捕获的原始 `execute` 得以保留；插件从不重新实现命令执行。
- 已经用目标语言书写的描述会被跳过（脚本启发式），因此本地化描述不会被往返翻译。
- 翻译输出会经过清理（去除代码围栏/标签/引号，拒绝失控或道歉式输出）；任何不可信内容都回退到原文。
- 更改 `src/gui.tsx` 或 `src/rpc.ts` 后必须重新构建 GUI bundle。
- 默认免费模型在 OpenCode 内无需账号，但免费使用有**每日额度**，且免费模型阵容会**轮换**（模型可能在没有通知的情况下退役）。当达到额度或模型退役时，翻译会回退到原文；将 `model` 设为另一个免费模型或本地提供方，以获得有保障的/离线翻译。
- TUI 本地影子层是实验性的：它会短暂禁用其影子层以观察真实命令列表（在启动、路由变化、服务器更新以及周期性扫描时），然后重新应用翻译。如果键位映射内部实现有任何变化，请设置 `tuiCommands: false`——服务端翻译不受影响。