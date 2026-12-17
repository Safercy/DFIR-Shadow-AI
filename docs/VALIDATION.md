# Validation de la préparation

Contrôles effectués les 10, 11 et 13 septembre 2026 :

- 48 noms d'artefacts uniques ; doublons ChatGPT éliminés par comparaison du contenu.
- Tous les artefacts sont du YAML bloc, avec VQL multiligne lisible.
- Chargement syntaxique des 48 artefacts réussi avec Velociraptor 0.77.2.
- OpenClaw : les 12 définitions finales du dossier de recherche ont été reprises.
  Leur campagne source rapporte 12/12 exécutions terminées sur macOS ARM avec
  OpenClaw 2026.6.9 ; TCC n'a produit aucune ligne à cause d'un refus macOS
  `operation not permitted`, documenté comme une limite d'accès.
- Correction Codex CLI : tests synthétiques de portée entre deux bases, texte
  Unicode, nombre de parties, commandes, prompts de rollout et événements de jetons.
- Bionic (LM Studio) : les 6 artefacts ont été exécutés sur un poste de lab Windows
  (Windows, Velociraptor 0.77.2), Bionic `1.1.2+11` ; 7 sessions et 30 entrées
  restituées sur 3 bases `ng-sessions.sqlite` acquises avec WAL/SHM. Tables de
  pièces jointes et de checkpoints vides sur cet hôte — non généralisable à
  d'autres installations.
- Wispr Flow : les 4 artefacts ont été exécutés sur un poste de lab Windows, Wispr Flow
  `1.6.827` ; 13 lignes `History` restituées (neuf ASR non vides, neuf textes
  édités). `Registry` a produit des lignes utiles mais aussi une pile interne
  VQL sur certaines valeurs sur cet hôte ; sa couverture n'est pas exhaustive.
- Fireflies Desktop : les 5 artefacts ont été chargés côté serveur et exécutés
  réellement sur un poste de lab Windows, Fireflies `0.1.44`. `LocalContent` reproduit
  en VQL pur les métadonnées déjà connues (2 enregistrements, 1 note manuelle).
  `AskFredMessages` a restitué un thread complet (4 échanges, 8 messages) en
  609 ms sans upload, avec correspondance exacte contre le parseur Python hors
  ligne après normalisation ; le cas d'absence (`NoCacheEntryFileMatched`) a
  été testé sans plantage. `ImportExtractedContent` a été testé avec des
  données réelles, un motif sans correspondance et une fixture
  Unicode/multiligne + JSON invalide (erreur explicitement journalisée, pas de
  succès silencieux).
- Claude Code CLI (Linux) : les 4 artefacts ont été exécutés sur un hôte Debian
  12 amd64. Un premier essai cible a échoué (`ERROR` après 6 636 lignes, accès
  direct à `uuid` sur des types qui ne l'exposent pas tous) ; conservé comme
  preuve négative, corrigé avec un accès optionnel aux champs. Le retest final
  a traité six JSONL (14 831 534 octets) en 4,30 s : 6 573 entrées, 3 244 blocs
  normalisés, 48 entrées d'historique ; `.credentials.json` jamais lu.
- Claude Desktop : les artefacts ont été exécutés sur un poste de lab (Windows 11
  ARM64), Claude Desktop MSIX `1.49585.0.0`. La collecte NTFS ciblée a restitué
  243 fichiers avec SHA-256 source. Le cache conversationnel ayant été vidé avant
  l'analyse, seuls brouillons, identifiants de conversation/projet et métadonnées
  ont été récupérés. Les sorties de test de `PromptExtraction` et
  `ContentAndAttachments` ne sont pas conservées, et la correction
  `leveldb(file=...)` d'`Inventory` n'a pas de réexécution consignée.
- Vérification ciblée des fichiers retenus pour exclure configurations d'accès,
  clés privées, identifiants de machines/clients/flows et adresses du laboratoire.

```sh
velociraptor --nocolor artifacts verify artifacts integrations
```

## Ce que ces contrôles ne prouvent pas

La préparation du dépôt n'a lancé aucune nouvelle collecte distante.
Les validations Windows et macOS antérieures sont résumées par application et ne sont
pas rejouées ici. Codex PromptExtraction corrigé est validé syntaxiquement et
sur fixtures locales, pas sur Windows. L'intégration M365 exige un bundle et
une URL configurés : une validation syntaxique ne valide pas ces dépendances.
Les schémas applicatifs différents et l'exhaustivité des conversations ne sont
pas garantis. Les résultats, logs et fixtures contenant les données de recherche
ne sont pas inclus dans ce dépôt minimal. Le format Bionic (`ng-sessions.sqlite`)
est particulièrement récent et non documenté comme stable : la validation ci-dessus
porte sur le schéma observé sur une seule version, pas sur une garantie de
compatibilité future. Le filtre `Registry` de Wispr Flow reste à fiabiliser
avant une collecte à l'échelle sur d'autres hôtes. La résolution de l'URI
Fireflies `fireflies://recordings/<id>.webm` vers un fichier disque réel n'est
pas tranchée (bundle renderer de l'app non acquis) et la transcription
complète d'une réunion n'a pas été retrouvée localement — seuls des extraits
via AskFred le sont. Les traces Claude Code supprimées par rétention ou
`claude project purge` ne sont pas reconstituées par une lecture logique des
JSONL restants.
