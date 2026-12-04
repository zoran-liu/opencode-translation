# opencode-translation

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | **한국어** | [Français](README.fr.md) | [Deutsch](README.de.md) | [Español](README.es.md) | [Português](README.pt.md) | [Русский](README.ru.md)

**명령, 스킬, 에이전트(서브에이전트) 설명**을 로컬 모델로 번역하는 OpenCode V2 플러그인 — **TUI**와 **GUI(데스크톱 앱)** 모두에서. TUI 로컬 명령 팔레트 명령(내장 TUI 명령 및 다른 플러그인의 항목)도 실험적으로 번역합니다.

- 슬래시 자동완성, 명령 팔레트, 스킬 목록, 에이전트 선택기에 표시되는 설명을 대체합니다. 설명을 **추가**할 수도 있습니다(수동 설명, 또는 설명이 없는 항목에 대해 모델이 생성).
- **빈 설명은 편집할 수 있습니다**: 어떤 명령, 스킬, 에이전트, TUI 명령에 대해서든 TUI 또는 GUI에서 수동 설명을 설정할 수 있습니다. 이는 저장되며 원본보다 우선하고, 다른 텍스트와 마찬가지로 번역됩니다.
- 대상 언어는 **환경**(`LC_ALL` / `LC_MESSAGES` / `LANG` / `LANGUAGE`, 그다음 런타임 로캘) 또는 명시적 설정을 따릅니다.
- 번역은 **콘텐츠별로 캐시**됩니다(언어 + 정확한 원문 텍스트). 따라서 같은 설명은 한 번만 번역되고 프로젝트와 재시작 전반에 걸쳐 재사용됩니다.
- 번역은 OpenCode 자체의 모델 호출(`experimental.generate.text`)을 통해 실행됩니다. 기본적으로 **OpenCode의 무료 모델**(`opencode/deepseek-v4.1-flash-free`, OpenCode 내부에서는 계정 불필요)을 사용합니다. 오프라인 번역을 위해 로컬 프로바이더(Ollama, LM Studio, llama.cpp, vLLM, …)를 지정할 수도 있습니다.
- **어떤 실패가 발생해도 원문이 유지됩니다.** 타임아웃, 연결할 수 없는 모델, 잘못된 출력 — 아무것도 깨지지 않고, 아무것도 사라지지 않습니다.

## 동작 방식

TUI와 GUI 모두 **서버 레지스트리**에서 설명을 렌더링하므로, 서버 측 변환 하나로 두 인터페이스를 모두 현지화합니다:

- **스킬과 에이전트**는 `skill.transform` / `agent.transform` → `editor.update`를 통해 제자리에서 편집됩니다. 숨겨진 에이전트(제목/요약 같은 내부 헬퍼)는 건너뜁니다.
- **명령**은 정의 전체(`execute` 포함)를 교체하는 `editor.add`만 노출합니다. 동작을 바꾸지 않고 명령을 번역하기 위해, 플러그인은 변환 중에 레지스트리 맵을 식별하고(짧게 유지되는 프로브, `src/server/capture.ts` 참고), 원본 정의를 스냅샷한 뒤 각 명령을 번역된 설명 **과 원본 `execute`**로 다시 추가합니다. 레지스트리를 식별할 수 없으면(예: 향후 호스트가 내부를 변경) 명령 번역은 우아하게 건너뛰고, 스킬과 나머지 모든 것은 계속 동작합니다.
- **TUI 로컬 명령**은 서버 레지스트리를 거치지 않습니다. TUI 부분은 키맵에서 이들을 섀도 처리합니다. 높은 우선순위 레이어가 각 명령을 같은 id로 번역된 제목/설명, `bind: false`(원래 키바인딩 그대로), 그리고 원본 명령으로 폴스루되는 run으로 다시 등록합니다 — 팔레트는 번역을 보여주고 동작은 그대로입니다(`src/tui/shadow.ts` 참고). 실험적이며, `tuiCommands: false`로 비활성화할 수 있습니다.
- TUI와 GUI 부분은 플러그인 RPC를 통해 서버 부분과 통신하는 제어 표면(새로고침, 언어, 모델, 활성화/비활성화, 캐시, 상태, 설명 편집)입니다.

## 설치

OpenCode V2가 필요합니다(2.3.2 기준으로 테스트). npm 패키지에는 미리 빌드된 GUI 번들이 포함되어 있어 빌드 단계가 필요 없습니다. 아무 방법이나 선택하세요:

### 1. 한 줄 CLI (권장)

```sh
opencode plugin add opencode-translation
```

npm에서 **전역** 설정으로 설치하므로 TUI와 데스크톱 앱 모두에서 동작합니다. 클라이언트를 재시작하고(또는 새 세션을 열고) `opencode plugin list`로 확인하세요.

- 릴리스 자동 추적: `opencode plugin add opencode-translation@latest`
  (시작 시 그리고 24시간마다 확인).
- 버전 고정: `opencode plugin add opencode-translation@0.1.1`.

### 2. GitHub에서

```sh
opencode plugin add github:zoran-liu/opencode-translation
# or follow a branch:
opencode plugin add github:zoran-liu/opencode-translation#main
```

Git HTTPS/SSH URL도 사용할 수 있습니다(비공개 저장소는 기존 Git 자격 증명을 사용).

### 3. 수동 설정

프로젝트 `opencode.json`(서버 + TUI)에 추가하거나, **전역** 설정 `~/.config/opencode/opencode.json`에 추가하세요 — 전역 설정은 **데스크톱 GUI에 필수**입니다:

```jsonc
{
  "plugins": ["opencode-translation"]
}
```

옵션 포함:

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

### 4. 로컬 개발 체크아웃

```sh
git clone https://github.com/zoran-liu/opencode-translation.git
cd opencode-translation
bun install
bun run build   # writes dist/gui-experimental.cjs (GUI bundle)
```

그다음 `package`를 체크아웃 경로로 지정하거나, 디렉터리를 `.opencode/plugins/`(프로젝트) / `~/.config/opencode/plugins/`(전역)에 넣으세요:

```jsonc
{
  "plugins": ["/absolute/path/to/opencode-translation"]
}
```

### 5. 에이전트가 대신 설치하도록 하기

OpenCode Desktop 채팅이나 TUI 입력에 미리 준비된 프롬프트를 붙여넣으세요 — 복사-붙여넣기 설치 프롬프트가 있는 이중 언어(中文/English) 가이드: [docs/i18n.md](docs/i18n.md).

### 업데이트 / 제거

```sh
opencode plugin update opencode-translation
opencode plugin remove opencode-translation
```

### 첫 단계

데스크톱 앱에서 Settings → **Translation**을 열거나, "Translation settings" 팔레트 명령을 실행하세요. TUI에서는 **Ctrl+P**를 누르고 팔레트 항목 **Translation: menu**, **Translation: refresh**, **Translation: edit description**을 사용하세요.

### 설명 편집

- **TUI**: 팔레트 → *Translation: edit description* (또는 메뉴 → *Edit description*) → 명령/스킬/에이전트/TUI 명령 선택 → 설명 입력. 수동 설명을 지우려면 비워 두세요.
- **GUI**: Settings → Translation → 행별 **Edit** → 입력 → **Save**.
- 수동 설명은 서버 측에 저장되고, 설명이 빈 항목에 적용되며, 그 자체도 번역됩니다. 우선순위: 수동 설명 > `descriptions` 옵션 > 레지스트리 원본.

## 옵션

| 옵션 | 기본값 | 의미 |
| --- | --- | --- |
| `enabled` | `true` | 마스터 스위치. |
| `language` | auto | 대상 언어 태그(`zh-cn`, `ja`, …). 지정하지 않으면 환경에서 감지합니다. |
| `model` | `opencode/deepseek-v4.1-flash-free` | `provider/model`(또는 `{providerID, id, variant?}`). 기본값은 OpenCode의 무료 모델이며, 무료 라인업은 교체되므로 오프라인 번역을 위해서는 다른 무료 모델이나 로컬 프로바이더를 지정하세요. |
| `targets` | `["command","skill","agent"]` | 번역할 도메인. |
| `generateMissing` | `false` | 설명이 없는 항목에 대해 모델에 설명 작성을 요청합니다(종류/이름/콘텐츠별 캐시). |
| `descriptions` | `{}` | 명령 이름, 스킬 id/이름 또는 에이전트 이름으로 키가 지정된 수동 설명. 번역 전에 적용됩니다(따라서 이것도 번역됨). |
| `tuiCommands` | `true` | TUI 로컬 명령 팔레트 명령도 섀도 처리하여 번역합니다(실험적, 우아하게 성능 저하). |
| `concurrency` | `3` | 병렬 번역 호출(1–8). |
| `timeoutMs` | `30000` | 호출당 타임아웃(1000–120000). |
| `refreshOnEvents` | `true` | 명령/스킬/에이전트/설정이 변경되면 다시 번역합니다. |

TUI/GUI에서 변경한 런타임 설정(언어, 모델, 활성화)은 플러그인 저장소에 유지되며, 지워질 때까지(언어 선택기의 "Auto") `options`보다 우선합니다.

수동 설명 예시:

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

서버 부분은 `opencode-translation`을 `status`, `refresh`, `setLanguage`, `setModel`, `setEnabled`, `clearCache`, `list`, `setDescription`, `getOverrides`, `translate` 메서드와 `updated` 이벤트로 등록합니다.

- `list` 항목은 안정적인 `key`(명령 이름, 스킬 id, 에이전트 이름)와 선택적 수동 `override`를 가집니다.
- `setDescription({kind, key, description})`은 수동 설명을 설정합니다(`kind`: `command`/`skill`/`agent`/`tui`). `null` 또는 빈 값은 지웁니다.
- `translate({text})`는 공유 엔진/캐시로 임의의 텍스트 하나를 번역하며(TUI 부분이 TUI 로컬 명령에 사용), `{text, changed}`를 반환하고 실패 시 입력으로 폴백합니다.

어떤 클라이언트든 호출할 수 있습니다:

```ts
import { TranslationRpc } from "opencode-translation/rpc"
const status = await client.rpc(TranslationRpc).status({})
```

## 개발

```sh
bun install
bun test          # unit tests (language, cache, sanitization, prompts, capture)
bun run typecheck # tsc --noEmit
bun run build     # GUI bundle (vite + @opencode/plugin/gui/vite preset)
```

레이아웃:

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

## 참고 및 제한 사항

- 명령 동작은 캡처된 원본 `execute`에 위임하여 보존됩니다. 플러그인은 명령 실행을 다시 구현하지 않습니다.
- 이미 대상 언어로 작성된 설명은 건너뜁니다(문자 체계 휴리스틱). 따라서 현지화된 설명이 왕복 번역되지 않습니다.
- 번역 출력은 정제됩니다(펜스/레이블/따옴표 제거, 폭주하거나 사과조의 출력 거부). 신뢰할 수 없는 것은 모두 원문으로 폴백합니다.
- `src/gui.tsx` 또는 `src/rpc.ts`를 변경한 후에는 GUI 번들을 다시 빌드해야 합니다.
- 기본 무료 모델은 OpenCode 내부에서 계정이 필요 없지만, 무료 사용에는 **일일 한도**가 있고 무료 라인업은 **교체**됩니다(모델이 예고 없이 종료됨). 한도에 도달하거나 모델이 종료되면 번역은 원문으로 폴백합니다. 보장된/오프라인 번역을 위해서는 `model`을 다른 무료 모델이나 로컬 프로바이더로 설정하세요.
- TUI 로컬 섀도 처리는 실험적입니다. 실제 명령 목록을 관찰하기 위해 섀도 레이어를 잠시 비활성화한 뒤(부팅 시, 라우트 변경, 서버 업데이트, 주기적 스윕), 번역을 다시 적용합니다. 키맵 내부가 변경되면 `tuiCommands: false`로 설정하세요 — 서버 측 번역은 영향을 받지 않습니다.