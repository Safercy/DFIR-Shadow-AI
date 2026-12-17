# Claude Desktop sur Windows

Quatre artefacts issus de la campagne Claude Desktop (septembre 2026). Ils
couvrent les deux modes d'installation observés : Squirrel
(`%LOCALAPPDATA%\AnthropicClaude`) et MSIX/Store, dont le profil réel se trouve
sous `%LOCALAPPDATA%\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude`.

| Fichier | Fonction |
|---|---|
| `Inventory.yaml` | Présence, processus, arborescence du profil, fichiers Cowork/Code, logs, métadonnées des cookies (sans valeur), Local Storage, registre et UserAssist |
| `PromptExtraction.yaml` | Métadonnées de conversations, résidus de brouillons, projets, compte et offre, modèle, versions et rollout ; résidus IndexedDB obtenus par carving |
| `ContentAndAttachments.yaml` | Fragments de messages et pièces jointes : caches HTTP (carving), transcripts agentiques JSONL et fichiers déposés dans `uploads/` |
| `Collection.yaml` | Acquisition NTFS ciblée en lecture seule des stockages Chromium, caches HTTP, logs, sessions agentiques et fichiers de configuration, avec SHA-256 source |

## Ordre conseillé

Lancer `Collection` **avant toute déconnexion** : le gestionnaire de logout
vide Local Storage et Session Storage et invalide le cookie `sessionKey`.
Quitter l'application préserve ces données, se déconnecter les détruit.
Utiliser ensuite `Inventory` pour confirmer le mode d'installation et le profil
actif, puis `PromptExtraction` et `ContentAndAttachments` pour le contenu.

## Garde-fous

- Accès en lecture seule. Aucun déchiffrement de cookie ou DPAPI, aucun appel
  réseau, et Claude n'est ni lancé ni déconnecté.
- L'accesseur `ntfs` est recommandé pour lire les bases LevelDB/SQLite
  verrouillées sur un poste actif.
- Velociraptor 0.77.2 n'a pas de parseur natif pour la sérialisation Blink/V8
  d'IndexedDB, ni pour le `Cache_Data` de Chromium. Les sources
  `IndexedDBResidue`, `CacheMessages` et `CacheAttachments` sont donc des
  résultats de carving, pas des transcripts complets. Les sessions JSON/JSONL
  et les fichiers de `uploads/` gardent une structure et une provenance plus
  fiables.
- `claude_desktop_config.json` peut contenir des secrets en clair dans les
  blocs `env` des serveurs MCP : traiter la collecte comme sensible.

## Validation et limites

Les artefacts ont été exécutés sur `LOICCASTEL4922` (Windows 11 ARM64,
Velociraptor 0.77.2) avec Claude Desktop MSIX `1.49585.0.0`. La collecte NTFS
ciblée a restitué 243 fichiers (3,9 Mo) avec leur SHA-256 source. Sur cet hôte,
le cache conversationnel avait été vidé juste avant l'analyse : seuls des
brouillons, des identifiants de conversation et de projet, ainsi que des
métadonnées de compte et de version ont pu être récupérés, sans réponse
complète de l'assistant.

Limites connues :

- La première version d'`Inventory` appelait `leveldb(path=...)`, refusé par
  0.77.2. La version publiée utilise `leveldb(file=...)` ; la réexécution
  complète n'est pas consignée.
- Le parsing IndexedDB de référence a été fait hors ligne avec
  `ccl_chromium_reader` sur la copie collectée. Les sources de carving VQL
  doivent être recroisées avec cet outil avant toute conclusion sur l'absence
  d'un message.
- Les sorties des tests de `PromptExtraction` et `ContentAndAttachments` ne
  sont pas conservées : refaire une exécution sur un hôte de lab avant un
  déploiement à l'échelle.
- Aucune session Cowork JSONL ni aucun fichier dans `uploads/` n'était présent
  sur l'hôte de test : ces sources n'ont pas été validées sur des données
  réelles.

Voir [la validation transversale](../../../docs/VALIDATION.md) et
[la provenance](../../../docs/SOURCES.md).
