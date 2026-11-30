# Passation maître : projets vitrines de la candidature

État au 29/11/2026. Inventaire fait par lecture (sous-agents Haiku), sans exécution des tests : tout "non vérifié" l'est réellement.

Règles : dépôts publics sans fusion par l'API, commit anonyme, aucun nom de client ni donnée interne ni secret ni info personnelle, relecture Opus avant toute publication. Rien n'est envoyé à Anthropic ni à un tiers : brouillons seulement. Aucun fait, chiffre ou expérience inventé dans un texte de candidature : `[À COMPLÉTER]`.

## Projets

| Projet | Dépôts | But | État | Manques pour être présentable |
|---|---|---|---|---|
| regulated-fr | privé + `claude-regulated-fr-kit` (public) | Kit de référence pour déployer Claude en organisation réglementée française : passerelle, pseudonymisation FR, gouvernance agents/MCP, évaluation en français, conformité reliée aux tests. v0.8.0 | README anglais complet, CI (lint, tests, secrets, e2e, exit drill, redteam hebdo), Apache 2.0, 0 PR ouverte. Public en retard d'un commit sur le privé (21/11 contre 22/11) | `make demo` et `make ci` à rejouer sur clone propre ; relier chaque chiffre du README à un script ; cassettes d'éval écrites à la main et redteam sur faux modèle (déjà dit, à garder visible) ; `SECURITY.md` trop court ; textes de conformité en français seulement |
| ai-roi-value-case | privé + `ai-roi-value-case-public` | Calculateur de ROI d'un déploiement IA (page statique) et modèle de dossier de valeur, FR/EN | README bilingue, tests (47 + 21 annoncés, non relancés), CI avec scan de secrets, MIT, 0 PR ouverte. Public : 2 commits | Un seul exemple chiffré (2 mesures réelles) ; pas d'URL de démo dans le README ; l'auteur du dernier commit public porte une adresse personnelle (historique à réécrire : décision de l'auteur) ; historique public non scanné |
| boamp-llm-eval | privé + `boamp-llm-eval-public` | Benchmark reproductible Haiku/Sonnet/Opus 5.5 sur l'extraction de 9 champs d'avis BOAMP | README FR/EN, CI (ruff, pytest, secrets), MIT code + Licence Ouverte données. Public plus avancé (v2, 500 avis) ; privé a 1 PR brouillon (CI runner). Dépôts divergés | Écarts dev (0,852 / 0,864 / 0,917) avec intervalles qui se recouvrent : à formuler prudemment ; v2 absente du privé (réaligner) ; `docs/HANDOFF-v2.md` du public contient un terme interne à retirer ; données `data/*.jsonl` non scannées pour noms/e-mails |
| mcp-dpe-fr | `mcp-dpe-fr` (public) | Serveur MCP lecture seule sur les DPE ADEME, 6 outils agrégés, sans clé API | README anglais clair, CI 3 versions Python + ruff + replay + dérive API hebdo, publication PyPI par OIDC prévue, MIT. 1 seul commit (0.1.0) | Pas encore publié sur PyPI (à vérifier) ; pas de démo (capture, exemple de sortie) ; 19 questions en replay, aucune mesure de qualité ; HTTP sans authentification (documenté) |

## Points transverses

- Avant tout export public : relancer le contrôle des termes interdits côté privé (le script d'export le fait) et le contrôle d'identité des commits.
- Statut CI des derniers commits : non vérifié sur les 7 dépôts.
- Clés `AKIA…` dans le kit : valeurs fictives de test, pas de secret repéré (contrôle partiel).

## Prochaines actions (proposées, ordre soumis à l'auteur par QCM)

1. Vérification : rejouer tests et démo sur clones propres, statut CI, scan d'historique des dépôts publics.
2. Réaligner privé/public (kit en retard, boamp divergé) et corriger l'identité du dernier commit public ROI.
3. Mesures : dossier de preuves chiffré par projet (chaque chiffre relié à un script).
4. Démo et lisibilité : URL ou capture par projet, `SECURITY.md`, résumé anglais en tête de chaque README.
5. Publication mcp-dpe-fr sur PyPI (après relecture).
6. Brouillons de candidature (CV, lettre, page de synthèse des 4 projets) : `[À COMPLÉTER]` pour tout fait non documenté. Envoi par l'auteur seul.

## Sous-sessions actives (état au 30/11)

- Aucune session active : toutes les sous-sessions sont archivées.
- Projet 4, étude de cas CA-App en anglais (`session_01DLnEr9mEuWdE87nQU1r8Ze`) : brouillon dans la PR #276 (non fusionnée) ; la vérification VPS n'a pas été faite et les chiffres viennent de la note du 12/11.
- Relecture Opus : kit #2 et privé #65 fusionnés (`session_01DLnEr97cj6XaHfSecbSW83`) ; la branche `claude/maitre-candidature` du kit reste à supprimer à la main.
- README public boamp (`session_01DLnErBy7q5QMe66jvAYU26`) : le run de 500 avis est ajouté aux deux README ; le hash de gel de `reports/results-v2.md` est encore l'ancien.
- Publié sur LinkedIn : les deux articles du kit (FR et EN). BOAMP et ROI restent en brouillon.

## Liste CV complète (retrouvée sur le VPS, SESSION.md de CA_Webhosting, 16/11)

1. Kit public « Claude pour entreprise réglementée » (ce dépôt).
2. Outil d'évaluation sur appels d'offres publics (boamp-llm-eval).
3. Calculateur de retour sur investissement (ai-roi-value-case).
4. Étude de cas CA-App en anglais (sous-session ouverte le 29/11).
5. Serveur MCP sur données ouvertes (mcp-dpe-fr).
6. Articles et meetup (attend la fin des projets 1 à 3 et 5). Déjà publiés sur LinkedIn par Julian (constaté sur son profil le 30/11) : « Claude dans une banque française : un kit qui vérifie où partent les données » et sa version anglaise « Claude in a French bank: a kit that checks where your data goes » (projet 1). Les articles des projets 2 et 3 restent des brouillons non publiés.

## Skills CV installés (29/11, audités : aucun appel réseau ni exécution dans les SKILL.md et scripts)

- `resume-ats-linkedin-optimizer` (artificialguybr, MIT, commit 210486f1d14013f740a067ad24652a6dae51523f) : CV, LinkedIn, lettre, contrôle ATS, zéro invention.
- `cv-screener` (LoreJob, MIT, commit 2da1e9828aa5f41a8dd2bdb29c14b406f4d229cb) : relecture sévère par un recruteur de secteur.
- `ats-latex-cv` (NoahMustafa, sans licence, commit 5e4e0b4dec4ad14f6b8d770e757050168a535ba5) : usage local seulement, non redistribué.

## À faire par Julian (seul lui peut ou doit le faire)

Mis à jour le 29/11/2026. Ce que les sessions peuvent faire elles-mêmes n'est pas ici.

| # | Action | Pourquoi lui seul | Bloque |
|---|---|---|---|
| 1 | Décider s'il faut réécrire l'historique du dépôt public ROI (dernier commit signé avec une adresse personnelle) | Réécrire un historique public est irréversible et touche à l'identité de l'auteur | Publication propre du projet 3 |
| 2 | Valider le diff du README public boamp (à venir de la session `session_01DLnErBy7q5QMe66jvAYU26`) avant tout push public | Toute publication exige son accord | Mise à jour du public boamp |
| 3 | Décider de la fusion du kit #2 et du privé #65 après relecture Opus, si la relecture demande un choix | Fusion réservée par la règle si doute | Projet 1 |
| 4 | Lever la limite de dépense GitHub, ou confirmer que la CI passe sur les runners du VPS (règle « CI gratuite ») | Réglage de facturation du compte | CI des PR (la PR #26 boamp a été fusionnée sans CI) |
| 5 | Publication de mcp-dpe-fr sur PyPI : créer le compte et déclarer l'éditeur de confiance (OIDC) si ce n'est pas fait ; non vérifié | Compte chez un prestataire | Projet 5 |
| 6 | Relire et compléter les `[À COMPLÉTER]` des brouillons (CV, lettre, synthèse des projets) | Faits personnels que les sessions ne connaissent pas | Candidature |
| 7 | Envoyer la candidature (Technical Deployment Lead, Paris), cible vers le 15/12 ; aucune session n'envoie | Règle : brouillons seulement | Candidature |
| 8 | Dire si l'on vise aussi Applied AI Engineer, Enterprise (Paris) en seconde candidature (BACKLOG-FULL-ACESS.md) | Choix de stratégie | Adaptation du CV et de la lettre |
| 9 | Piste 6 (articles et meetup) : choisir les sujets, le lieu et la date du meetup ; publier les articles de BOAMP et ROI (celui du kit est publié, FR et EN) | Publication et engagement public | Projet 6 |
| 10 | Si les skills CV doivent rester dans l'environnement Default : valider l'ajout au script de démarrage (commits épinglés plus haut) | Modification de l'environnement | Skills disponibles à chaque session |
