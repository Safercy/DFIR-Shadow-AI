# Claude Code CLI sur Linux

Quatre artefacts pour détecter et extraire l'activité de Claude Code (le CLI)
sur un hôte Linux, à partir des transcriptions JSONL sous `~/.claude/` et de
l'historique/config sous `~/.claude.json`.

| Fichier | Fonction |
|---|---|
| `Custom.Linux.Detection.ClaudeCodeActivity.yaml` | Détecte les processus Claude Code actifs et les fichiers de session récents ; signale les modes dangereux/headless |
| `Custom.Linux.Applications.ClaudeCode.Presence.yaml` | Profils, installation et permissions de `.credentials.json` — le fichier est `stat()`, jamais lu |
| `Custom.Linux.Applications.ClaudeCode.Configuration.yaml` | Identité de compte, configurations, définitions MCP et commandes de hooks ; valeurs d'environnement masquées par défaut |
| `Custom.Linux.Applications.ClaudeCode.SessionExtraction.yaml` | Streame les JSONL de session et d'historique de prompts, une ligne = une entrée de transcript ; résultats d'outils exclus par défaut |

## Ordre conseillé

Commencer par `Detection` puis `Presence` pour confirmer l'installation et le
profil sans jamais lire les tokens. `SessionExtraction` est l'extracteur
principal : il traite chaque fichier JSONL en streaming (jamais chargé
intégralement en mémoire) et projette une ligne par entrée de transcript
(prompt, réponse, bloc `thinking`, appel d'outil, résultat masqué, historique,
snapshot/delta de fichier). `Configuration` complète avec l'attribution de
compte, les MCP et les hooks.

Les homes sont énumérés via `Linux.Sys.Users` (artefact natif Velociraptor).
Le paramètre `PasswordFile` de chaque artefact permet de cibler une image
montée ou un fichier `passwd` alternatif plutôt que celui de l'hôte live.

## Garde-fous

- `.credentials.json` n'est **jamais lu** par aucun de ces artefacts, seulement
  `stat()` (taille, mode, horodatages) par `Presence`.
- `IncludeToolResults=false` par défaut dans `SessionExtraction` : le contenu
  des résultats d'outils reste masqué tant qu'il n'est pas activé explicitement.
- `IncludeSensitiveValues=false` par défaut dans `Configuration` : les valeurs
  d'environnement sont masquées.
- `UploadRaw=false` par défaut : aucun fichier brut n'est téléversé sauf
  activation explicite.
- Limite dure de 10 000 lignes par fichier JSONL dans `SessionExtraction` ;
  les fichiers plus longs sont tronqués, pas silencieusement ignorés.

## Validation et limites

Les 4 artefacts ont été validés statiquement (Velociraptor 0.77.2), sur une
fixture synthétique (prompt Unicode/multiligne, réponse, blocs
`thinking`/`text`, appel Bash, résultat d'outil masqué, historique,
attribution de compte, MCP, hook, valeurs d'environnement masquées), puis
exécutés réellement sur un hôte Debian 12 amd64. Un premier essai cible a
échoué (`ERROR` après 6 636 lignes) car certains types récents de la
transcription (`attachment`, `atis-latch`, `bridge-session`,
`permission-mode`, etc.) n'exposent pas tous un champ `uuid` ; la version
livrée traite ces champs comme optionnels (`get(scope(), ...)`) — l'échec
initial reste documenté comme preuve négative plutôt qu'effacé.

Le retest final a traité six fichiers JSONL (14 831 534 octets) en 4,30 s :
6 573 entrées et 3 244 blocs normalisés (727 `thinking`, 274 `text`, 1 121
`tool_result` masqués, 1 122 `tool_use` dont 852 Bash/106 Read/104 Edit/49
Write), 48 entrées d'historique, 1 201 lignes `user` et 2 123 `assistant`.
Aucun `tool_result` n'exposait de contenu avec `IncludeToolResults=false`.

Les traces supprimées par rétention, `/clear` ou `claude project purge` ne
sont pas reconstituées par une lecture logique des JSONL restants. Les
fixtures synthétiques utilisées pour la validation ne sont pas incluses dans
ce dépôt (voir [la provenance](../../../docs/SOURCES.md)) ; seules des données
factices sous `example.invalid` y figuraient.

Voir [la validation transversale](../../../docs/VALIDATION.md).
