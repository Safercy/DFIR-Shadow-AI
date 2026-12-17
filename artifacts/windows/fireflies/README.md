# Fireflies Desktop sur Windows

Cinq artefacts issus de la campagne finale Fireflies, observée en version
**0.1.44**. Fireflies Desktop est un wrapper Electron autour du produit cloud ;
l'audio/vidéo/transcription intégrale restent traités côté serveur, mais des
métadonnées de réunion, des notes manuelles et des échanges **AskFred** (le
chat IA intégré) sont récupérables localement, sans décryptage ni accès
compte.

| Fichier | Fonction |
|---|---|
| `Custom.Windows.Detection.FirefliesDesktopPresence.yaml` | Présence, processus et versions Electron/Chrome/Node/OS rapportées par Sentry |
| `Custom.Windows.Applications.FirefliesDesktop.LocalContent.yaml` | Extraction **VQL native** (pas de parseur externe) des notes manuelles courantes, métadonnées d'enregistrement et cycle de vie depuis Chromium Local Storage |
| `Custom.Windows.Applications.FirefliesDesktop.AskFredMessages.yaml` | Extraction **entièrement côté client** des threads/messages AskFred depuis le cache HTTP Chromium block-file : repérage YARA de la clé, parsing d'adresse/longueur avec `parse_binary`, `gunzip()` puis `parse_json()`, le tout en VQL |
| `Custom.Windows.Applications.FirefliesDesktop.Collection.yaml` | Inventaire et collecte brute bornée du profil pour analyse hors ligne (`CollectContent` à activer explicitement ; stockages d'authentification exclus sauf `IncludeAuthenticationStores`) |
| `Custom.Generic.Applications.FirefliesDesktop.ImportExtractedContent.yaml` | Réimporte dans Velociraptor le JSONL produit par un parseur hors ligne (ex. le script `extract_askfred.py` du dossier de recherche) ; pas de précondition d'OS, à exécuter sur la machine d'analyse |

## Ordre conseillé

Commencer par `Presence` pour confirmer version et exécution. `LocalContent`
et `AskFredMessages` sont les deux extracteurs de contenu prioritaires et
fonctionnent **sans dépendance externe** — c'est le résultat le plus notable
de cette recherche : le format de cache observé en 0.1.44 ne nécessite plus
`ccl_chromium_reader` côté Python pour ces données. `Collection` sert à
préserver les fichiers bruts (LevelDB, cache, logs, Sentry) avant purge ou
désinstallation, et à couvrir tout format non encore extrait nativement.

## Ce qui n'est pas démontré

La **transcription complète d'une réunion n'a pas été retrouvée sur disque**.
Les réponses AskFred montrent qu'AskFred a consulté le transcript et en
révèlent des extraits ou synthèses (avec horodatages internes), mais ne
constituent pas une copie exhaustive de la transcription. La résolution de
l'URI applicative `fireflies://recordings/<id>.webm` vers un fichier disque
réel reste également non tranchée : le bundle *renderer* de l'app n'a pas été
acquis, seul le processus principal Electron l'a été.

## Garde-fous

- `IncludeAuthenticationStores=false` par défaut dans `Collection` : les
  stockages `Network`/`Local State` (cookies, clé os_crypt) sont exclus tant
  qu'il n'est pas activé explicitement.
- `AskFredMessages` ne décode que le format observé : entrée active, corps
  gzip dans un bloc Chromium de 1 Kio (`AddressFlags` 0xB0–0xB3). Les corps
  externes, clairsemés, Brotli ou non compressés restent hors décodage.
- Aucun déchiffrement de cookies ni de `Local State`, aucun dump mémoire
  n'a été effectué par ces artefacts.

## Validation et limites

Les 5 artefacts ont été chargés côté serveur et exécutés réellement sur la
cible Windows (Velociraptor 0.77.2). `LocalContent` reproduit exactement les
métadonnées déjà connues (2 enregistrements, 1 note manuelle, version 0.1.44)
en VQL pur. `AskFredMessages` a restitué un thread complet — 4 échanges, 8
messages — en 609 ms sans upload ; comparaison ligne à ligne avec le parseur
hors ligne Python : correspondance exacte après normalisation. Le cas
d'absence (`NoCacheEntryFileMatched`) a été testé sans plantage.
`ImportExtractedContent` a été testé avec des données réelles, un motif sans
correspondance et une fixture Unicode/multiligne + une ligne JSON invalide
(erreur explicitement journalisée par `parse_jsonl`, pas de succès silencieux).

Le format Fireflies est récent (produit sur un train de version 0.1.x) et
n'est pas documenté comme un contrat stable ; les motifs de `AskFredMessages`
sont à recontrôler sur toute nouvelle version avant collecte à l'échelle. Une
réunion connue comme enregistrée et transcrite par l'utilisateur testé
n'apparaissait, sur cet hôte, dans aucune version de la clé `local-record` —
recouper systématiquement avec `LocalContent`/`AskFredMessages` plutôt que de
ne s'appuyer que sur les métadonnées d'enregistrement.

Voir [la validation transversale](../../../docs/VALIDATION.md) et
[la provenance](../../../docs/SOURCES.md).
