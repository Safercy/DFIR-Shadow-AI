# Bionic (LM Studio) sur Windows

Six artefacts issus de la campagne finale Bionic. Bionic est l'app desktop
Electron de LM Studio ; ses conversations vivent sous `.lmstudio\apps\bionic`
dans une base SQLite `ng-sessions.sqlite` par projet — un format récent et
différent des anciens fichiers `.conversation.json` de LM Studio.

| Fichier | Fonction |
|---|---|
| `Inventory.yaml` | Détection, registre, processus, index de modèles et métadonnées runtime |
| `ParseSessions.yaml` | Parsing direct de `ng-sessions.sqlite` : projets, sessions, messages, brouillons, références de fichiers et checkpoints filesystem |
| `WALRecovery.yaml` | Acquisition des bases SQLite avec leurs compagnons WAL/SHM, et récupération de contexte par mots-clés depuis les pages WAL actives |
| `ConversationKeywordSearch.yaml` | Recherche paramétrable de mots-clés dans les stores de conversation, les WAL et les caches, avec offsets et contexte |
| `ServerLogs.yaml` | Collecte et parsing des logs du serveur local LM Studio, y compris les fichiers tournés |
| `Collection.yaml` | Acquisition ciblée en lecture seule des sessions, projets, pièces jointes, réglages, index et logs — binaires de modèles exclus |

## Ordre conseillé

Commencer par `Inventory` pour confirmer version, chemin d'installation et
projets présents. `ParseSessions` est l'extracteur principal des conversations
et couvre le schéma SQLite observé (`sessions`, `chat_entries`,
`file_references`, `global_checkpoint_log`). Utiliser `WALRecovery` quand une
conversation récente n'apparaît pas encore dans les pages committées — le WAL
peut contenir des lignes plus fraîches que la base principale. `Collection`
préserve les fichiers bruts (SQLite + WAL/SHM, zones de pièces jointes) avant
toute désinstallation ou purge.

## Garde-fous

- `Collection` exclut explicitement les binaires de modèles (`.internal\bundled-models`
  et équivalents) pour rester dans un volume raisonnable.
- `ParseSessions`/`WALRecovery` restituent le texte des messages tel que stocké ;
  aucun rôle ni horodatage n'est inventé quand le schéma ne les fournit pas.
- Les tables `file_references` et `global_checkpoint_log` peuvent être vides même
  quand une conversation mentionne un fichier généré : un texte produit par le
  modèle qui *décrit* un appel d'outil n'est pas la preuve qu'un fichier a été
  réellement créé — vérifier ces tables avant de conclure à une livraison de
  fichier.

## Validation et limites

Les 6 artefacts ont été chargés et exécutés sur `LOICCASTEL4922` (Windows,
Velociraptor 0.77.2) : Bionic `1.1.2+11`, Electron `43.1.0`. La collecte a
restitué 7 sessions et 30 entrées sur 3 bases acquises avec leurs WAL/SHM ;
les tables de pièces jointes et de checkpoints étaient vides sur cet hôte. Une
base vide ne prouve pas qu'aucune donnée n'y a jamais existé — une analyse NTFS
non allouée ou VSS pourrait viser des versions supprimées, non couverte ici.

Le format Bionic est récent et n'est pas documenté comme un contrat stable :
`ParseSessions`/`WALRecovery` se fondent sur le schéma SQLite réellement observé
sur cette version et doivent être recroisés avec un `SchemaDump`/diagnostic sur
toute autre version avant collecte à l'échelle.

Voir [la validation transversale](../../../docs/VALIDATION.md) et
[la provenance](../../../docs/SOURCES.md).
