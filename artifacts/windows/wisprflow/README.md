# Wispr Flow sur Windows

Quatre artefacts issus de la campagne finale Wispr Flow, un outil de dictée qui
persiste ses données dans une base SQLite non chiffrée, `flow.sqlite`, sous
`%APPDATA%\Wispr Flow`.

| Fichier | Fonction |
|---|---|
| `Inventory.yaml` | Présence, racines de données, schéma SQLite, logs, processus et preuve de consentement microphone (`ConsentStore`) |
| `Extraction.yaml` | Extraction structurée de `History` (ASR, texte formaté, texte édité, métadonnées de correction), Scratchpad, Notetaker et Dictionary ; taille des BLOBs audio/capture d'écran sans les exfiltrer en clair |
| `Registry.yaml` | Triage ciblé du registre : consentement microphone, métadonnées de désinstallation, autostart, policy, App Paths et références d'activité utilisateur |
| `Collection.yaml` | Acquisition NTFS en lecture seule de `flow.sqlite` et compagnons, `session.json`, préférences et stockages Chromium ciblés |

## Ordre conseillé

Commencer par `Inventory` pour confirmer version et chemins. `Extraction` est
l'extracteur principal : il expose `asrText`, `formattedText`, `editedText`,
`serverFinalizedText`, `pastedText`, `userEditMetaData`, `numWordsCorrected` et
`editDistanceToDictated` quand le schéma les fournit. `Collection` préserve les
fichiers bruts (base + WAL/SHM) avant purge ou désinstallation.

## Garde-fous et précisions de vocabulaire

- « Keystrokes » dans `Extraction` désigne des **preuves persistées de
  correction/édition** (diff entre texte ASR et texte édité), pas un flux brut
  de frappes façon keylogger système : aucune capture keycode-par-keycode n'est
  démontrée par cette base.
- Les BLOBs audio et capture d'écran sont représentés par leur taille, jamais
  extraits en clair par défaut.
- `userEditMetaData` contient des codes de diff (`M`, `Z`, `I` observés) qui ne
  sont pas interprétés comme des keycodes documentés faute de source probante.

## Pièges de timestamps

Sur la version testée, Velociraptor 0.77.2 convertit mal certaines colonnes
SQLite déclarées `DATETIME` en `0001-01-01T00:00:00Z`. `Extraction` lit
explicitement `History.timestamp` en texte (`printf('%s', timestamp)`) plutôt
que de faire confiance au typage automatique. Les timestamps affichés dans un
export brut des tables Notes/Meetings ne doivent pas être réutilisés tels
quels ; préférer les champs epoch millisecondes ou ISO explicites quand ils
existent.

## Validation et limites

Les 4 artefacts ont été chargés et exécutés sur `LOICCASTEL4922` (Windows 11
Pro 25H2, Velociraptor 0.77.2), Wispr Flow `1.6.827`. `History` a restitué 13
lignes (neuf ASR non vides, neuf textes édités, aucune capture d'écran non
vide). Un meeting Notetaker finalisé a été observé sur cette version Windows —
cela réfute une hypothèse initiale de recherche selon laquelle Notetaker serait
nécessairement absent de Windows.

`Registry` a produit des lignes utiles mais aussi une pile interne (erreur VQL)
lors du filtrage de certaines valeurs sur cet hôte ; sa couverture n'est pas
déclarée exhaustive et le filtrage doit être fiabilisé avant une collecte à
l'échelle. Le dossier `logs` de l'application était vide au moment de la
collecte — ce constat ne vaut que pour l'état observé, pas pour toute version
ou installation.

Voir [la validation transversale](../../../docs/VALIDATION.md) et
[la provenance](../../../docs/SOURCES.md).
