# opencode-translation

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | **Français** | [Deutsch](README.de.md) | [Español](README.es.md) | [Português](README.pt.md) | [Русский](README.ru.md)

Plugin OpenCode V2 qui traduit les **descriptions de commandes, de skills et d'agents (sous-agents)** à l'aide d'un modèle local — à la fois dans la **TUI** et la **GUI (application de bureau)**. Les commandes de palette locales à la TUI (commandes TUI intégrées et entrées d'autres plugins) sont également traduites, à titre expérimental.

- Remplace les descriptions affichées dans la complétion par barre oblique, la palette de commandes, les listes de skills et le sélecteur d'agents ; peut aussi **ajouter** des descriptions (descriptions manuelles, ou générées par le modèle pour les éléments qui n'en ont pas).
- **Les descriptions vides sont modifiables** : définissez une description manuelle depuis la TUI ou la GUI pour n'importe quelle commande, skill, agent ou commande TUI ; elle est persistée, prime sur l'originale et est traduite comme n'importe quel autre texte.
- La langue cible suit l'**environnement** (`LC_ALL` / `LC_MESSAGES` / `LANG` / `LANGUAGE`, puis la locale d'exécution) ou un réglage explicite.
- Les traductions sont **mises en cache par contenu** (langue + texte source exact), de sorte qu'une même description n'est traduite qu'une fois puis réutilisée entre projets et redémarrages.
- La traduction passe par l'appel de modèle propre à OpenCode (`experimental.generate.text`). Par défaut, elle utilise le **modèle gratuit d'OpenCode** (`opencode/deepseek-v4.1-flash-free`, aucun compte requis dans OpenCode) ; vous pouvez aussi la pointer vers n'importe quel fournisseur local (Ollama, LM Studio, llama.cpp, vLLM, …) pour une traduction hors ligne.
- **En cas d'échec, le texte original est conservé.** Délais dépassés, modèles inaccessibles, sortie malformée — rien ne casse, rien n'est perdu.

## Fonctionnement

La TUI et la GUI rendent toutes deux les descriptions depuis le **registre du serveur**, de sorte qu'une seule transformation côté serveur localise les deux interfaces :

- **Skills et agents** sont modifiés sur place via `skill.transform` / `agent.transform` → `editor.update`. Les agents masqués (aides internes tels que titre/résumé) sont ignorés.
- **Les commandes** n'exposent que `editor.add`, qui remplace une définition entière (y compris `execute`). Pour traduire une commande sans changer son comportement, le plugin identifie la map du registre pendant sa transformation (une sonde de courte durée, voir `src/server/capture.ts`), prend un instantané des définitions intactes, puis rajoute chaque commande avec la description traduite **et l'`execute` d'origine**. Si le registre ne peut pas être identifié (par ex. un hôte futur modifie les internes), la traduction des commandes est ignorée gracieusement — les skills et tout le reste continuent de fonctionner.
- **Les commandes locales à la TUI** ne passent jamais par les registres du serveur. La partie TUI les masque dans la carte de touches : une couche de haute priorité réenregistre chaque commande sous le même id avec un titre/description traduits, `bind: false` (liaisons de touches d'origine intactes) et un run qui retombe sur la commande d'origine — la palette affiche la traduction, le comportement est inchangé (voir `src/tui/shadow.ts`). Expérimental ; désactivable avec `tuiCommands: false`.
- Les parties TUI et GUI sont des surfaces de contrôle (rafraîchissement, langue, modèle, activation/désactivation, cache, état, édition de description) qui dialoguent avec la partie serveur via RPC du plugin.

## Installation

Nécessite OpenCode V2 (testé avec 2.3.2). Le paquet npm embarque le bundle GUI préconstruit — aucune étape de build nécessaire. Choisissez une méthode :

### 1. CLI en une ligne (recommandé)

```sh
opencode plugin add opencode-translation
```

Installe depuis npm dans la configuration **globale**, ce qui fonctionne à la fois dans la TUI et dans l'application de bureau. Redémarrez le client (ou ouvrez une nouvelle session), puis vérifiez avec `opencode plugin list`.

- Suivre automatiquement les versions : `opencode plugin add opencode-translation@latest`
  (vérifie au démarrage et toutes les 24 heures).
- Épingler une version : `opencode plugin add opencode-translation@0.1.0`.

### 2. Depuis GitHub

```sh
opencode plugin add github:zoran-liu/opencode-translation
# or follow a branch:
opencode plugin add github:zoran-liu/opencode-translation#main
```

Les URL Git HTTPS/SSH fonctionnent aussi (les dépôts privés utilisent vos identifiants Git existants).

### 3. Configuration manuelle

Ajoutez-le à un `opencode.json` de projet (serveur + TUI), ou à la configuration **globale** `~/.config/opencode/opencode.json` — la configuration globale est **requise pour la GUI de bureau** :

```jsonc
{
  "plugins": ["opencode-translation"]
}
```

Avec options :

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

### 4. Checkout de développement local

```sh
git clone https://github.com/zoran-liu/opencode-translation.git
cd opencode-translation
bun install
bun run build   # writes dist/gui-experimental.cjs (GUI bundle)
```

Pointez ensuite `package` vers le chemin du checkout, ou déposez le répertoire dans `.opencode/plugins/` (projet) / `~/.config/opencode/plugins/` (global) :

```jsonc
{
  "plugins": ["/absolute/path/to/opencode-translation"]
}
```

### 5. Laisser l'agent l'installer pour vous

Collez un prompt prêt à l'emploi dans le chat d'OpenCode Desktop ou l'entrée de la TUI — guide bilingue (中文/English) avec prompts d'installation à copier-coller : [docs/i18n.md](docs/i18n.md).

### Mise à jour / suppression

```sh
opencode plugin update opencode-translation
opencode plugin remove opencode-translation
```

### Premiers pas

Ouvrez Settings → **Translation** dans l'application de bureau, ou lancez la commande de palette « Translation settings ». Dans la TUI, appuyez sur **Ctrl+P** et utilisez les entrées de palette **Translation: menu**, **Translation: refresh** et **Translation: edit description**.

### Modifier les descriptions

- **TUI** : palette → *Translation: edit description* (ou menu → *Edit description*) → choisissez une commande/skill/agent/commande TUI → saisissez la description. Laissez vide pour effacer une description manuelle.
- **GUI** : Settings → Translation → **Edit** par ligne → saisissez → **Save**.
- Les descriptions manuelles sont persistées côté serveur, s'appliquent aux éléments dont la description est vide, et sont elles-mêmes traduites. Priorité : description manuelle > option `descriptions` > original du registre.

## Options

| Option | Défaut | Signification |
| --- | --- | --- |
| `enabled` | `true` | Interrupteur principal. |
| `language` | auto | Étiquette de langue cible (`zh-cn`, `ja`, …). Sinon, détectée depuis l'environnement. |
| `model` | `opencode/deepseek-v4.1-flash-free` | `provider/model` (ou `{providerID, id, variant?}`). Par défaut, le modèle gratuit d'OpenCode ; la gamme gratuite tourne, donc épinglez un autre modèle gratuit ou un fournisseur local pour une traduction hors ligne. |
| `targets` | `["command","skill","agent"]` | Domaines à traduire. |
| `generateMissing` | `false` | Demande au modèle d'écrire une description pour les éléments qui n'en ont pas (mise en cache par type/nom/contenu). |
| `descriptions` | `{}` | Descriptions manuelles indexées par nom de commande, id/nom de skill ou nom d'agent. Appliquées avant la traduction (elles sont donc traduites aussi). |
| `tuiCommands` | `true` | Traduit aussi les commandes de palette locales à la TUI en les masquant (expérimental, dégradation gracieuse). |
| `concurrency` | `3` | Appels de traduction parallèles (1–8). |
| `timeoutMs` | `30000` | Délai par appel (1000–120000). |
| `refreshOnEvents` | `true` | Retraduit lorsque les commandes/skills/agents/config changent. |

Les réglages d'exécution modifiés depuis la TUI/GUI (langue, modèle, activation) sont persistés dans le stockage du plugin et priment sur `options` jusqu'à leur effacement (« Auto » dans le sélecteur de langue).

Exemple avec descriptions manuelles :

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

La partie serveur enregistre `opencode-translation` avec les méthodes `status`, `refresh`, `setLanguage`, `setModel`, `setEnabled`, `clearCache`, `list`, `setDescription`, `getOverrides`, `translate` et un événement `updated`.

- Les éléments de `list` portent une `key` stable (nom de commande, id de skill, nom d'agent) et l'éventuel `override` manuel.
- `setDescription({kind, key, description})` définit une description manuelle (`kind` : `command`/`skill`/`agent`/`tui`) ; `null` ou vide l'efface.
- `translate({text})` traduit un texte arbitraire avec le moteur/cache partagé (utilisé par la partie TUI pour les commandes locales à la TUI) ; renvoie `{text, changed}` et retombe sur l'entrée en cas d'échec.

N'importe quel client peut l'appeler :

```ts
import { TranslationRpc } from "opencode-translation/rpc"
const status = await client.rpc(TranslationRpc).status({})
```

## Développement

```sh
bun install
bun test          # unit tests (language, cache, sanitization, prompts, capture)
bun run typecheck # tsc --noEmit
bun run build     # GUI bundle (vite + @opencode/plugin/gui/vite preset)
```

Structure :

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

## Remarques et limites

- Le comportement des commandes est préservé en déléguant à l'`execute` original capturé ; le plugin ne réimplémente jamais l'exécution des commandes.
- Les descriptions déjà écrites dans la langue cible sont ignorées (heuristique d'écriture), de sorte que les descriptions localisées ne font pas d'aller-retour.
- La sortie de traduction est assainie (fences/labels/guillemets retirés, sortie runaway ou apologétique rejetée) ; tout ce qui n'est pas fiable retombe sur l'original.
- Le bundle GUI doit être reconstruit après modification de `src/gui.tsx` ou `src/rpc.ts`.
- Le modèle gratuit par défaut ne nécessite aucun compte dans OpenCode, mais l'usage gratuit a un **plafond quotidien** et la gamme gratuite **tourne** (des modèles sont retirés sans préavis). Lorsque le plafond est atteint ou qu'un modèle est retiré, la traduction retombe sur le texte original ; définissez `model` sur un autre modèle gratuit ou un fournisseur local pour une traduction garantie/hors ligne.
- Le masquage local à la TUI est expérimental : il désactive brièvement sa couche ombre pour observer la vraie liste de commandes (au démarrage, aux changements de route, aux mises à jour serveur et lors d'un balayage périodique), puis réapplique les traductions. Si quelque chose change dans les internes de la carte de touches, définissez `tuiCommands: false` — la traduction côté serveur n'est pas affectée.