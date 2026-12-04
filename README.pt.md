# opencode-translation

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | [Español](README.es.md) | **Português** | [Русский](README.ru.md)

Plugin do OpenCode V2 que traduz **descrições de comandos, skills (habilidades) e agentes (subagentes)** com um modelo local — tanto na **TUI** quanto na **GUI (aplicativo de desktop)**. Os comandos de paleta locais da TUI (comandos integrados da TUI e entradas de outros plugins) também são traduzidos, de forma experimental.

- Substitui as descrições exibidas no autocompletar com barra, na paleta de comandos, nas listas de skills e no seletor de agentes; também pode **adicionar** descrições (descrições manuais, ou geradas pelo modelo para itens que não têm nenhuma).
- **Descrições vazias são editáveis**: defina uma descrição manual pela TUI ou pela GUI para qualquer comando, skill, agente ou comando da TUI; ela é persistida, tem prioridade sobre a original e é traduzida como qualquer outro texto.
- O idioma de destino segue o **ambiente** (`LC_ALL` / `LC_MESSAGES` / `LANG` / `LANGUAGE`, depois o locale de execução) ou uma configuração explícita.
- As traduções são **armazenadas em cache por conteúdo** (idioma + texto de origem exato), então a mesma descrição é traduzida uma vez e reutilizada entre projetos e reinicializações.
- A tradução é executada pela própria chamada de modelo do OpenCode (`experimental.generate.text`). Por padrão usa o **modelo gratuito do OpenCode** (`opencode/deepseek-v4.1-flash-free`, sem necessidade de conta dentro do OpenCode); você também pode apontá-la para qualquer provedor local (Ollama, LM Studio, llama.cpp, vLLM, …) para tradução offline.
- **Em qualquer falha, o texto original é mantido.** Tempos limite, modelos inacessíveis, saída malformada — nada quebra, nada se perde.

## Como funciona

Tanto a TUI quanto a GUI renderizam as descrições a partir do **registro do servidor**, então uma única transformação no lado do servidor localiza ambas as interfaces:

- **Skills e agentes** são editados no local por meio de `skill.transform` / `agent.transform` → `editor.update`. Agentes ocultos (auxiliares internos como título/resumo) são ignorados.
- **Comandos** expõem apenas `editor.add`, que substitui uma definição inteira (incluindo `execute`). Para traduzir um comando sem alterar seu comportamento, o plugin identifica o mapa do registro durante sua transformação (uma sonda efêmera, veja `src/server/capture.ts`), tira snapshots das definições originais e adiciona novamente cada comando com a descrição traduzida **e o `execute` original**. Se o registro não puder ser identificado (por exemplo, se um host futuro mudar os internals), a tradução de comandos é ignorada de forma controlada — skills e todo o resto continuam funcionando.
- **Comandos locais da TUI** nunca passam pelos registros do servidor. A parte da TUI os sobrepõe no mapa de teclas: uma camada de alta prioridade registra novamente cada comando sob o mesmo id com título/descrição traduzidos, `bind: false` (atalhos originais intactos) e uma execução que recorre ao comando original — a paleta mostra a tradução, o comportamento não muda (veja `src/tui/shadow.ts`). Experimental; desative com `tuiCommands: false`.
- As partes da TUI e da GUI são superfícies de controle (atualizar, idioma, modelo, ativar/desativar, cache, status, edição de descrições) que se comunicam com a parte do servidor via RPC do plugin.

## Instalação

Requer OpenCode V2 (testado com 2.3.2). O pacote npm inclui o bundle pré-compilado da GUI — nenhuma etapa de build é necessária. Escolha qualquer método:

### 1. CLI de uma linha (recomendado)

```sh
opencode plugin add opencode-translation
```

Instala a partir do npm na configuração **global**, então funciona tanto na TUI quanto no aplicativo de desktop. Reinicie o cliente (ou abra uma nova sessão) e verifique com `opencode plugin list`.

- Acompanhar releases automaticamente: `opencode plugin add opencode-translation@latest` (verifica na inicialização e a cada 24 horas).
- Fixar uma versão: `opencode plugin add opencode-translation@0.1.1`.

### 2. Do GitHub

```sh
opencode plugin add github:zoran-liu/opencode-translation
# or follow a branch:
opencode plugin add github:zoran-liu/opencode-translation#main
```

URLs HTTPS/SSH do Git também funcionam (repositórios privados usam suas credenciais Git existentes).

### 3. Configuração manual

Adicione-o a um `opencode.json` do projeto (servidor + TUI), ou à configuração **global** `~/.config/opencode/opencode.json` — a configuração global é **obrigatória para a GUI de desktop**:

```jsonc
{
  "plugins": ["opencode-translation"]
}
```

Com opções:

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

### 4. Checkout local para desenvolvimento

```sh
git clone https://github.com/zoran-liu/opencode-translation.git
cd opencode-translation
bun install
bun run build   # writes dist/gui-experimental.cjs (GUI bundle)
```

Em seguida, aponte `package` para o caminho do checkout, ou coloque o diretório em `.opencode/plugins/` (projeto) / `~/.config/opencode/plugins/` (global):

```jsonc
{
  "plugins": ["/absolute/path/to/opencode-translation"]
}
```

### 5. Deixe o agente instalar para você

Cole um prompt pronto no chat do OpenCode Desktop ou na entrada da TUI — guia bilíngue (中文/English) com prompts de instalação para copiar e colar: [docs/i18n.md](docs/i18n.md).

### Atualizar / remover

```sh
opencode plugin update opencode-translation
opencode plugin remove opencode-translation
```

### Primeiros passos

Abra Settings → **Translation** no aplicativo de desktop, ou execute o comando de paleta “Translation settings”. Na TUI, pressione **Ctrl+P** e use as entradas da paleta **Translation: menu**, **Translation: refresh** e **Translation: edit description**.

### Editar descrições

- **TUI**: paleta → *Translation: edit description* (ou menu → *Edit description*) → escolha um comando/skill/agente/comando da TUI → digite a descrição. Deixe-a vazia para limpar uma descrição manual.
- **GUI**: Settings → Translation → **Edit** por linha → digite → **Save**.
- Descrições manuais são persistidas no servidor, aplicam-se a itens com descrição vazia e são elas mesmas traduzidas. Prioridade: descrição manual > opção `descriptions` > original do registro.

## Opções

| Opção | Padrão | Significado |
| --- | --- | --- |
| `enabled` | `true` | Interruptor mestre. |
| `language` | auto | Tag do idioma de destino (`zh-cn`, `ja`, …). Caso contrário, é detectado a partir do ambiente. |
| `model` | `opencode/deepseek-v4.1-flash-free` | `provider/model` (ou `{providerID, id, variant?}`). Usa por padrão o modelo gratuito do OpenCode; a linha gratuita rotaciona, então fixe outro modelo gratuito ou um provedor local para tradução offline. |
| `targets` | `["command","skill","agent"]` | Quais domínios traduzir. |
| `generateMissing` | `false` | Pedir ao modelo que escreva uma descrição para itens que não têm nenhuma (em cache por tipo/nome/conteúdo). |
| `descriptions` | `{}` | Descrições manuais indexadas por nome de comando, id/nome de skill ou nome de agente. Aplicadas antes da tradução (para que também sejam traduzidas). |
| `tuiCommands` | `true` | Também traduzir comandos de paleta locais da TUI sobrepondo-os (experimental, degrada de forma controlada). |
| `concurrency` | `3` | Chamadas de tradução paralelas (1–8). |
| `timeoutMs` | `30000` | Tempo limite por chamada (1000–120000). |
| `refreshOnEvents` | `true` | Retraduzir quando comandos/skills/agentes/configuração mudarem. |

Configurações de execução alteradas pela TUI/GUI (idioma, modelo, enabled) são persistidas no armazenamento do plugin e têm prioridade sobre `options` até serem limpas (“Auto” no seletor de idioma).

Exemplo com descrições manuais:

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

A parte do servidor registra `opencode-translation` com os métodos `status`, `refresh`, `setLanguage`, `setModel`, `setEnabled`, `clearCache`, `list`, `setDescription`, `getOverrides`, `translate` e um evento `updated`.

- Itens de `list` carregam uma `key` estável (nome de comando, id de skill, nome de agente) e o `override` manual opcional.
- `setDescription({kind, key, description})` define uma descrição manual (`kind`: `command`/`skill`/`agent`/`tui`); `null` ou vazio a limpa.
- `translate({text})` traduz um texto arbitrário com o motor/cache compartilhado (usado pela parte da TUI para comandos locais da TUI); retorna `{text, changed}` e recorre à entrada em caso de falha.

Qualquer cliente pode chamá-lo:

```ts
import { TranslationRpc } from "opencode-translation/rpc"
const status = await client.rpc(TranslationRpc).status({})
```

## Desenvolvimento

```sh
bun install
bun test          # unit tests (language, cache, sanitization, prompts, capture)
bun run typecheck # tsc --noEmit
bun run build     # GUI bundle (vite + @opencode/plugin/gui/vite preset)
```

Estrutura:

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

## Notas e limites

- O comportamento dos comandos é preservado delegando ao `execute` original capturado; o plugin nunca reimplementa a execução de comandos.
- Descrições já escritas no idioma de destino são ignoradas (heurística de escrita), então descrições localizadas não passam por ida e volta.
- A saída da tradução é sanitizada (cercas/rótulos/aspas removidos, saída descontrolada ou de desculpas rejeitada); qualquer coisa não confiável recorre ao original.
- O bundle da GUI deve ser reconstruído após alterar `src/gui.tsx` ou `src/rpc.ts`.
- O modelo gratuito padrão não precisa de conta dentro do OpenCode, mas o uso gratuito tem um **limite diário** e a linha gratuita **rotaciona** (modelos se aposentam sem aviso). Quando o limite é atingido ou um modelo se aposenta, a tradução recorre ao texto original; defina `model` como outro modelo gratuito ou um provedor local para tradução garantida/offline.
- A sobreposição local da TUI é experimental: ela desativa brevemente sua camada sombra para observar a lista real de comandos (na inicialização, mudanças de rota, atualizações do servidor e uma varredura periódica), depois reaplica as traduções. Se algo nos internals do mapa de teclas mudar, defina `tuiCommands: false` — a tradução do lado do servidor não é afetada.