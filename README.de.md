# opencode-translation

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Français](README.fr.md) | **Deutsch** | [Español](README.es.md) | [Português](README.pt.md) | [Русский](README.ru.md)

OpenCode-V2-Plugin, das **Beschreibungen von Befehlen, Skills und Agents (Subagents)** mit einem lokalen Modell übersetzt — sowohl in der **TUI** als auch in der **GUI (Desktop-App)**. TUI-lokale Palettenbefehle (integrierte TUI-Befehle und Einträge anderer Plugins) werden ebenfalls experimentell übersetzt.

- Ersetzt die in der Slash-Vervollständigung, der Befehlspalette, den Skill-Listen und der Agent-Auswahl angezeigten Beschreibungen; kann auch Beschreibungen **hinzufügen** (manuelle Beschreibungen oder vom Modell generierte für Einträge ohne solche).
- **Leere Beschreibungen sind bearbeitbar**: Legen Sie aus der TUI oder GUI eine manuelle Beschreibung für jeden Befehl, Skill, Agent oder TUI-Befehl fest; sie wird persistiert, gewinnt gegenüber dem Original und wird wie jeder andere Text übersetzt.
- Die Zielsprache folgt der **Umgebung** (`LC_ALL` / `LC_MESSAGES` / `LANG` / `LANGUAGE`, dann der Laufzeit-Locale) oder einer expliziten Einstellung.
- Übersetzungen werden **nach Inhalt zwischengespeichert** (Sprache + exakter Quelltext), sodass dieselbe Beschreibung einmal übersetzt und über Projekte und Neustarts hinweg wiederverwendet wird.
- Die Übersetzung läuft über OpenCodes eigenen Modellaufruf (`experimental.generate.text`). Standardmäßig verwendet sie **OpenCodes kostenloses Modell** (`opencode/deepseek-v4.1-flash-free`, kein Konto innerhalb von OpenCode nötig); Sie können sie auch auf einen lokalen Anbieter (Ollama, LM Studio, llama.cpp, vLLM, …) für Offline-Übersetzung richten.
- **Bei jedem Fehler bleibt der Originaltext erhalten.** Timeouts, nicht erreichbare Modelle, fehlerhafte Ausgabe — nichts bricht, nichts geht verloren.

## Funktionsweise

Sowohl die TUI als auch die GUI rendern Beschreibungen aus der **Server-Registry**, daher lokalisiert eine einzige serverseitige Transformation beide Oberflächen:

- **Skills und Agents** werden über `skill.transform` / `agent.transform` → `editor.update` direkt bearbeitet. Versteckte Agents (interne Helfer wie Titel/Zusammenfassung) werden übersprungen.
- **Befehle** stellen nur `editor.add` bereit, das eine ganze Definition (einschließlich `execute`) ersetzt. Um einen Befehl zu übersetzen, ohne sein Verhalten zu ändern, identifiziert das Plugin die Registry-Map während seiner Transformation (eine kurzlebige Probe, siehe `src/server/capture.ts`), erstellt einen Snapshot der unveränderten Definitionen und fügt jeden Befehl mit der übersetzten Beschreibung **und dem ursprünglichen `execute`** erneut hinzu. Lässt sich die Registry nicht identifizieren (z. B. ändert ein zukünftiger Host Interna), wird die Befehlsübersetzung elegant übersprungen — Skills und alles andere funktionieren weiter.
- **TUI-lokale Befehle** durchlaufen nie die Server-Registries. Der TUI-Teil überlagert sie in der Tastenbelegung: Eine Ebene hoher Priorität registriert jeden Befehl unter derselben id mit übersetztem Titel/Beschreibung, `bind: false` (ursprüngliche Tastenbelegungen unangetastet) und einem Lauf, der auf den ursprünglichen Befehl durchfällt — die Palette zeigt die Übersetzung, das Verhalten bleibt unverändert (siehe `src/tui/shadow.ts`). Experimentell; deaktivierbar mit `tuiCommands: false`.
- Die TUI- und GUI-Teile sind Steuerflächen (Aktualisieren, Sprache, Modell, Aktivieren/Deaktivieren, Cache, Status, Beschreibungsbearbeitung), die über Plugin-RPC mit dem Serverteil kommunizieren.

## Installation

Erfordert OpenCode V2 (getestet mit 2.3.2). Das npm-Paket enthält das vorgebaute GUI-Bundle — kein Build-Schritt nötig. Wählen Sie eine Methode:

### 1. Einzeilige CLI (empfohlen)

```sh
opencode plugin add opencode-translation
```

Installiert aus npm in die **globale** Konfiguration, sodass es sowohl in der TUI als auch in der Desktop-App funktioniert. Starten Sie den Client neu (oder öffnen Sie eine neue Sitzung) und prüfen Sie dann mit `opencode plugin list`.

- Releases automatisch folgen: `opencode plugin add opencode-translation@latest`
  (prüft beim Start und alle 24 Stunden).
- Version pinnen: `opencode plugin add opencode-translation@0.1.1`.

### 2. Von GitHub

```sh
opencode plugin add github:zoran-liu/opencode-translation
# or follow a branch:
opencode plugin add github:zoran-liu/opencode-translation#main
```

Git-HTTPS/SSH-URLs funktionieren ebenfalls (private Repositories verwenden Ihre vorhandenen Git-Anmeldedaten).

### 3. Manuelle Konfiguration

Fügen Sie es einer Projekt-`opencode.json` (Server + TUI) oder der **globalen** Konfiguration `~/.config/opencode/opencode.json` hinzu — die globale Konfiguration ist **für die Desktop-GUI erforderlich**:

```jsonc
{
  "plugins": ["opencode-translation"]
}
```

Mit Optionen:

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

### 4. Lokaler Entwicklungs-Checkout

```sh
git clone https://github.com/zoran-liu/opencode-translation.git
cd opencode-translation
bun install
bun run build   # writes dist/gui-experimental.cjs (GUI bundle)
```

Richten Sie dann `package` auf den Checkout-Pfad, oder legen Sie das Verzeichnis in `.opencode/plugins/` (Projekt) / `~/.config/opencode/plugins/` (global) ab:

```jsonc
{
  "plugins": ["/absolute/path/to/opencode-translation"]
}
```

### 5. Den Agenten die Installation übernehmen lassen

Fügen Sie einen fertigen Prompt in den OpenCode-Desktop-Chat oder die TUI-Eingabe ein — zweisprachige (中文/English) Anleitung mit Copy-Paste-Installationsprompts: [docs/i18n.md](docs/i18n.md).

### Aktualisieren / Entfernen

```sh
opencode plugin update opencode-translation
opencode plugin remove opencode-translation
```

### Erste Schritte

Öffnen Sie in der Desktop-App Settings → **Translation**, oder führen Sie den Palettenbefehl „Translation settings“ aus. Drücken Sie in der TUI **Ctrl+P** und verwenden Sie die Paletteneinträge **Translation: menu**, **Translation: refresh** und **Translation: edit description**.

### Beschreibungen bearbeiten

- **TUI**: Palette → *Translation: edit description* (oder Menü → *Edit description*) → Befehl/Skill/Agent/TUI-Befehl auswählen → Beschreibung eingeben. Leer lassen, um eine manuelle Beschreibung zu löschen.
- **GUI**: Settings → Translation → **Edit** pro Zeile → eingeben → **Save**.
- Manuelle Beschreibungen werden serverseitig persistiert, gelten für Einträge mit leerer Beschreibung und werden selbst übersetzt. Priorität: manuelle Beschreibung > Option `descriptions` > Registry-Original.

## Optionen

| Option | Standard | Bedeutung |
| --- | --- | --- |
| `enabled` | `true` | Hauptschalter. |
| `language` | auto | Tag der Zielsprache (`zh-cn`, `ja`, …). Andernfalls aus der Umgebung erkannt. |
| `model` | `opencode/deepseek-v4.1-flash-free` | `provider/model` (oder `{providerID, id, variant?}`). Standardmäßig OpenCodes kostenloses Modell; die kostenlose Auswahl rotiert, also pinnen Sie ein anderes kostenloses Modell oder einen lokalen Anbieter für Offline-Übersetzung. |
| `targets` | `["command","skill","agent"]` | Welche Domänen übersetzt werden. |
| `generateMissing` | `false` | Bittet das Modell, eine Beschreibung für Einträge ohne solche zu schreiben (nach Art/Name/Inhalt zwischengespeichert). |
| `descriptions` | `{}` | Manuelle Beschreibungen, verschlüsselt nach Befehlsname, Skill-id/-Name oder Agent-Name. Vor der Übersetzung angewendet (sie werden also ebenfalls übersetzt). |
| `tuiCommands` | `true` | Übersetzt auch TUI-lokale Palettenbefehle durch Überlagerung (experimentell, degradiert elegant). |
| `concurrency` | `3` | Parallele Übersetzungsaufrufe (1–8). |
| `timeoutMs` | `30000` | Timeout pro Aufruf (1000–120000). |
| `refreshOnEvents` | `true` | Erneut übersetzen, wenn sich Befehle/Skills/Agents/Konfiguration ändern. |

Zur Laufzeit über TUI/GUI geänderte Einstellungen (Sprache, Modell, Aktivierung) werden im Plugin-Speicher persistiert und gewinnen gegenüber `options`, bis sie gelöscht werden („Auto“ in der Sprachauswahl).

Beispiel mit manuellen Beschreibungen:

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

Der Serverteil registriert `opencode-translation` mit den Methoden `status`, `refresh`, `setLanguage`, `setModel`, `setEnabled`, `clearCache`, `list`, `setDescription`, `getOverrides`, `translate` und einem `updated`-Event.

- `list`-Einträge tragen eine stabile `key` (Befehlsname, Skill-id, Agent-Name) und die optionale manuelle `override`.
- `setDescription({kind, key, description})` setzt eine manuelle Beschreibung (`kind`: `command`/`skill`/`agent`/`tui`); `null` oder leer löscht sie.
- `translate({text})` übersetzt einen beliebigen Text mit der gemeinsamen Engine/dem Cache (vom TUI-Teil für TUI-lokale Befehle verwendet); gibt `{text, changed}` zurück und fällt bei Fehlern auf die Eingabe zurück.

Jeder Client kann ihn aufrufen:

```ts
import { TranslationRpc } from "opencode-translation/rpc"
const status = await client.rpc(TranslationRpc).status({})
```

## Entwicklung

```sh
bun install
bun test          # unit tests (language, cache, sanitization, prompts, capture)
bun run typecheck # tsc --noEmit
bun run build     # GUI bundle (vite + @opencode/plugin/gui/vite preset)
```

Aufbau:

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

## Hinweise und Grenzen

- Das Befehlsverhalten bleibt erhalten, indem an das erfasste ursprüngliche `execute` delegiert wird; das Plugin implementiert die Befehlsausführung nie neu.
- Beschreibungen, die bereits in der Zielsprache verfasst sind, werden übersprungen (Schrift-Heuristik), sodass lokalisierte Beschreibungen nicht im Kreis übersetzt werden.
- Die Übersetzungsausgabe wird bereinigt (Fences/Labels/Anführungszeichen entfernt, ausufernde oder entschuldigende Ausgabe verworfen); alles Nicht-Vertrauenswürdige fällt auf das Original zurück.
- Das GUI-Bundle muss nach Änderungen an `src/gui.tsx` oder `src/rpc.ts` neu gebaut werden.
- Das standardmäßige kostenlose Modell benötigt innerhalb von OpenCode kein Konto, aber die kostenlose Nutzung hat ein **Tageslimit**, und die kostenlose Auswahl **rotiert** (Modelle werden ohne Vorankündigung eingestellt). Wenn das Limit erreicht ist oder ein Modell eingestellt wird, fällt die Übersetzung auf den Originaltext zurück; setzen Sie `model` auf ein anderes kostenloses Modell oder einen lokalen Anbieter für garantierte/Offline-Übersetzung.
- Das TUI-lokale Shadowing ist experimentell: Es deaktiviert kurz seine Shadow-Ebene, um die wahre Befehlsliste zu beobachten (beim Start, bei Routenwechseln, Server-Updates und einem periodischen Sweep), und wendet dann die Übersetzungen erneut an. Wenn sich etwas an den Interna der Tastenbelegung ändert, setzen Sie `tuiCommands: false` — die serverseitige Übersetzung ist nicht betroffen.