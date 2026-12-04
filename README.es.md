# opencode-translation

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Français](README.fr.md) | [Deutsch](README.de.md) | **Español** | [Português](README.pt.md) | [Русский](README.ru.md)

Plugin de OpenCode V2 que traduce las **descripciones de comandos, skills (habilidades) y agentes (subagentes)** con un modelo local — tanto en la **TUI** como en la **GUI (aplicación de escritorio)**. Los comandos de la paleta locales a la TUI (comandos integrados de la TUI y entradas de otros plugins) también se traducen, de forma experimental.

- Reemplaza las descripciones mostradas en el autocompletado con barra, la paleta de comandos, las listas de skills y el selector de agentes; también puede **añadir** descripciones (descripciones manuales, o generadas por el modelo para elementos que no tienen ninguna).
- **Las descripciones vacías son editables**: establece una descripción manual desde la TUI o la GUI para cualquier comando, skill, agente o comando de la TUI; se persiste, prevalece sobre la original y se traduce como cualquier otro texto.
- El idioma de destino sigue el **entorno** (`LC_ALL` / `LC_MESSAGES` / `LANG` / `LANGUAGE`, luego la configuración regional en tiempo de ejecución) o un ajuste explícito.
- Las traducciones se **almacenan en caché por contenido** (idioma + texto de origen exacto), de modo que la misma descripción se traduce una vez y se reutiliza entre proyectos y reinicios.
- La traducción se ejecuta a través de la propia llamada al modelo de OpenCode (`experimental.generate.text`). Por defecto usa el **modelo gratuito de OpenCode** (`opencode/deepseek-v4.1-flash-free`, no se necesita cuenta dentro de OpenCode); también puedes apuntarlo a cualquier proveedor local (Ollama, LM Studio, llama.cpp, vLLM, …) para traducción sin conexión.
- **Ante cualquier fallo se conserva el texto original.** Tiempos de espera, modelos inaccesibles, salida mal formada: nada se rompe, nada se pierde.

## Cómo funciona

Tanto la TUI como la GUI renderizan las descripciones desde el **registro del servidor**, por lo que una sola transformación del lado del servidor localiza ambas interfaces:

- **Skills y agentes** se editan en su lugar mediante `skill.transform` / `agent.transform` → `editor.update`. Los agentes ocultos (ayudantes internos como título/resumen) se omiten.
- **Los comandos** solo exponen `editor.add`, que reemplaza una definición completa (incluido `execute`). Para traducir un comando sin cambiar su comportamiento, el plugin identifica el mapa del registro durante su transformación (una sonda efímera, ver `src/server/capture.ts`), toma instantáneas de las definiciones originales y vuelve a añadir cada comando con la descripción traducida **y el `execute` original**. Si no se puede identificar el registro (p. ej., si un host futuro cambia sus internals), la traducción de comandos se omite de forma controlada: las skills y todo lo demás siguen funcionando.
- **Los comandos locales a la TUI** nunca pasan por los registros del servidor. La parte de la TUI los superpone en el mapa de teclas: una capa de alta prioridad vuelve a registrar cada comando con el mismo id, con título/descripción traducidos, `bind: false` (las combinaciones de teclas originales intactas) y una ejecución que delega en el comando original: la paleta muestra la traducción, el comportamiento no cambia (ver `src/tui/shadow.ts`). Experimental; desactívalo con `tuiCommands: false`.
- Las partes de TUI y GUI son superficies de control (actualizar, idioma, modelo, activar/desactivar, caché, estado, edición de descripciones) que se comunican con la parte del servidor mediante RPC del plugin.

## Instalación

Requiere OpenCode V2 (probado con 2.3.2). El paquete npm incluye el bundle precompilado de la GUI: no hace falta paso de compilación. Elige cualquier método:

### 1. CLI de una línea (recomendado)

```sh
opencode plugin add opencode-translation
```

Instala desde npm en la configuración **global**, por lo que funciona tanto en la TUI como en la aplicación de escritorio. Reinicia el cliente (o abre una nueva sesión) y luego verifica con `opencode plugin list`.

- Seguir las versiones automáticamente: `opencode plugin add opencode-translation@latest` (comprueba al iniciar y cada 24 horas).
- Fijar una versión: `opencode plugin add opencode-translation@0.1.0`.

### 2. Desde GitHub

```sh
opencode plugin add github:zoran-liu/opencode-translation
# or follow a branch:
opencode plugin add github:zoran-liu/opencode-translation#main
```

Las URL HTTPS/SSH de Git también funcionan (los repositorios privados usan tus credenciales de Git existentes).

### 3. Configuración manual

Añádelo a un `opencode.json` del proyecto (servidor + TUI), o a la configuración **global** `~/.config/opencode/opencode.json` — la configuración global es **obligatoria para la GUI de escritorio**:

```jsonc
{
  "plugins": ["opencode-translation"]
}
```

Con opciones:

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

### 4. Checkout local de desarrollo

```sh
git clone https://github.com/zoran-liu/opencode-translation.git
cd opencode-translation
bun install
bun run build   # writes dist/gui-experimental.cjs (GUI bundle)
```

Luego apunta `package` a la ruta del checkout, o coloca el directorio en `.opencode/plugins/` (proyecto) / `~/.config/opencode/plugins/` (global):

```jsonc
{
  "plugins": ["/absolute/path/to/opencode-translation"]
}
```

### 5. Deja que el agente lo instale por ti

Pega un prompt ya preparado en el chat de OpenCode Desktop o en la entrada de la TUI: guía bilingüe (中文/English) con prompts de instalación para copiar y pegar: [docs/i18n.md](docs/i18n.md).

### Actualizar / eliminar

```sh
opencode plugin update opencode-translation
opencode plugin remove opencode-translation
```

### Primeros pasos

Abre Settings → **Translation** en la aplicación de escritorio, o ejecuta el comando de paleta “Translation settings”. En la TUI, pulsa **Ctrl+P** y usa las entradas de la paleta **Translation: menu**, **Translation: refresh** y **Translation: edit description**.

### Editar descripciones

- **TUI**: paleta → *Translation: edit description* (o menú → *Edit description*) → elige un comando/skill/agente/comando de la TUI → escribe la descripción. Déjala vacía para borrar una descripción manual.
- **GUI**: Settings → Translation → **Edit** por fila → escribe → **Save**.
- Las descripciones manuales se persisten en el servidor, se aplican a elementos con descripción vacía y ellas mismas se traducen. Prioridad: descripción manual > opción `descriptions` > original del registro.

## Opciones

| Opción | Predeterminado | Significado |
| --- | --- | --- |
| `enabled` | `true` | Interruptor maestro. |
| `language` | auto | Etiqueta del idioma de destino (`zh-cn`, `ja`, …). De lo contrario, se detecta desde el entorno. |
| `model` | `opencode/deepseek-v4.1-flash-free` | `provider/model` (o `{providerID, id, variant?}`). Por defecto usa el modelo gratuito de OpenCode; la lista gratuita rota, así que fija otro modelo gratuito o un proveedor local para traducción sin conexión. |
| `targets` | `["command","skill","agent"]` | Qué dominios traducir. |
| `generateMissing` | `false` | Pedir al modelo que escriba una descripción para los elementos que no tienen ninguna (en caché por tipo/nombre/contenido). |
| `descriptions` | `{}` | Descripciones manuales indexadas por nombre de comando, id/nombre de skill o nombre de agente. Se aplican antes de la traducción (para que también se traduzcan). |
| `tuiCommands` | `true` | Traducir también los comandos de paleta locales a la TUI superponiéndolos (experimental, degradación controlada). |
| `concurrency` | `3` | Llamadas de traducción en paralelo (1–8). |
| `timeoutMs` | `30000` | Tiempo de espera por llamada (1000–120000). |
| `refreshOnEvents` | `true` | Volver a traducir cuando cambian comandos/skills/agentes/configuración. |

Los ajustes en tiempo de ejecución cambiados desde la TUI/GUI (idioma, modelo, enabled) se persisten en el almacenamiento del plugin y prevalecen sobre `options` hasta que se borren (“Auto” en el selector de idioma).

Ejemplo con descripciones manuales:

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

La parte del servidor registra `opencode-translation` con los métodos `status`, `refresh`, `setLanguage`, `setModel`, `setEnabled`, `clearCache`, `list`, `setDescription`, `getOverrides`, `translate` y un evento `updated`.

- Los elementos de `list` llevan una `key` estable (nombre de comando, id de skill, nombre de agente) y el `override` manual opcional.
- `setDescription({kind, key, description})` establece una descripción manual (`kind`: `command`/`skill`/`agent`/`tui`); `null` o vacío la borra.
- `translate({text})` traduce un texto arbitrario con el motor/caché compartido (usado por la parte de la TUI para comandos locales a la TUI); devuelve `{text, changed}` y recurre a la entrada en caso de fallo.

Cualquier cliente puede llamarlo:

```ts
import { TranslationRpc } from "opencode-translation/rpc"
const status = await client.rpc(TranslationRpc).status({})
```

## Desarrollo

```sh
bun install
bun test          # unit tests (language, cache, sanitization, prompts, capture)
bun run typecheck # tsc --noEmit
bun run build     # GUI bundle (vite + @opencode/plugin/gui/vite preset)
```

Estructura:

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

## Notas y límites

- El comportamiento de los comandos se conserva delegando en el `execute` original capturado; el plugin nunca reimplementa la ejecución de comandos.
- Las descripciones ya escritas en el idioma de destino se omiten (heurística de escritura), por lo que las descripciones localizadas no se traducen de ida y vuelta.
- La salida de la traducción se sanea (se eliminan vallas/etiquetas/comillas, se rechaza la salida desbocada o de disculpa); cualquier cosa no confiable recurre al original.
- El bundle de la GUI debe recompilarse después de cambiar `src/gui.tsx` o `src/rpc.ts`.
- El modelo gratuito predeterminado no necesita cuenta dentro de OpenCode, pero el uso gratuito tiene un **límite diario** y la lista gratuita **rota** (los modelos se retiran sin aviso). Cuando se alcanza el límite o un modelo se retira, la traducción recurre al texto original; establece `model` en otro modelo gratuito o un proveedor local para una traducción garantizada/sin conexión.
- La superposición local a la TUI es experimental: desactiva brevemente su capa sombra para observar la lista real de comandos (al arrancar, en cambios de ruta, actualizaciones del servidor y un barrido periódico), y luego vuelve a aplicar las traducciones. Si algo de los internals del mapa de teclas cambia, establece `tuiCommands: false`: la traducción del lado del servidor no se ve afectada.