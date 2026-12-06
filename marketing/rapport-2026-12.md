# Rapport mensuel — Décembre 2026
**JC Capital | Joël Camiré, conseiller en sécurité financière et représentant de courtier en épargne collective, en partenariat avec SFL Gestion de patrimoine**

*Généré le 1er décembre 2026 — mode pilote automatique (approuvé le 2026-10-01)*

---

## ÉTAT DES LIEUX (étape 0)

- Aucun article de décembre n'existait sur `main` → 2 nouveaux articles produits (PR #30).
- **Branche `claude/contenu-2026-09` (PR #21) : toujours non fusionnée, 3e mois consécutif.** Elle ne contient que des visuels périmés (plan « 2 publications/semaine », abandonné le 1er octobre) — comme en octobre et en novembre, je n'y ai pas touché et elle n'a pas bloqué la rédaction des articles de décembre puisqu'elle ne contient aucun article. **À trancher par Joël : fermer, ou récupérer certains visuels.**
- Metricool (brandId 6848062) : **le calendrier des 6 prochains mercredis requis (2, 9, 16 déc. ; 6, 13, 20 janv.) était déjà entièrement actif et conforme** (créé lors d'une exécution précédente le 18 novembre, posts déjà programmés jusqu'au 27 janvier, puis prolongés par des capsules vidéo jusqu'au 5 février). Conformément à la règle « crée seulement ce qui manque », **aucune nouvelle publication hebdomadaire n'a été créée ce mois-ci**.
- **6 publications déjà actives corrigées** (3 capsules vidéo CELI/REER/CELIAPP, chacune en double FB+IG et LinkedIn, aux 4, 4, 8, 8 janv., 5 et 5 fév.) : elles contenaient une **mention légale/source en fin de texte**, interdite explicitement par la grille (« aucune mention légale en fin de texte »), ainsi qu'un **double CTA** (« Écrivez PLAN en message *ou* visitez jccapital.ca »). Corrigées : mention légale retirée, CTA resserré à un seul.
- **Observation à valider par Joël (non modifiée)** : sur l'ensemble du calendrier, LinkedIn reçoit systématiquement un post séparé (jour/heure différents du mercredi 12h, ton plus professionnel, question de réflexion plutôt que CTA direct) plutôt que d'être inclus dans le post Facebook/Instagram du mercredi avec le même visuel — pattern en place depuis au moins le 18 novembre. Est-ce voulu, ou LinkedIn devrait-il recevoir exactement le même post que FB/IG ?
- Audit du site : accueil, blog, 2 articles existants, `pages/assurance.html`, sitemap.xml et le lien Calendly répondent tous en HTTP 200. `pages/assurance.html` affiche, lors d'une lecture statique (sans exécution JS), du texte de gabarit non rempli (« Analyse de vos revenus... », champs en « ... », « Merci Client ») — **signalé pour la 3e fois** (oct., nov., déc.) ; probablement un artefact du chargement JS réel (animation qui se remplit ensuite dans un vrai navigateur), mais jamais confirmé à l'œil. Point technique récurrent, non bloquant : double chargement potentiel de `js/components.js` sur `/blog/`, toujours non corrigé.

## ANALYSE METRICOOL

- Novembre : abonnés Facebook stables à 50, Instagram en légère hausse de 22 à 25.
- `getBestTimeToPostByNetwork` (Facebook) : le mercredi (jour 3) culmine toujours à 12h00 (valeur 15 834, le plus haut pic de la semaine) — confirme mercredi 12h comme bon créneau, aucun changement.
- Les pics d'engagement Facebook/Instagram coïncident avec les jours de publication (4, 12, 18, 25 nov.) — cohérent avec le rythme hebdomadaire en place.

## 2 ARTICLES DE BLOGUE (étape 1) — PR #30

1. **Vendre son entreprise au Québec : actions ou actifs, et la vraie place de l'exonération** (`blog/vente-entreprise-actions-actifs-exoneration-quebec-2026.html`, ~2 190 mots) — vente d'actions vs vente d'actifs, pourquoi l'acheteur préfère presque toujours les actifs, où se loge réellement l'exonération, répartition du prix de vente, impôt minimum de remplacement, réserve pour gain en capital, préparation 2-3 ans avant une vente. 3 tableaux, 3 exemples chiffrés, 2 encadrés, 4 liens internes.
2. **La définition d'invalidité dans votre police : ce qui change vraiment votre indemnité** (`blog/definition-invalidite-police-assurance-quebec-2026.html`, ~2 160 mots) — propre occupation vs toute occupation, clauses hybrides, invalidité partielle/résiduelle, délai de carence. 3 tableaux, 2 exemples chiffrés, 1 encadré, 3 liens internes.

Chiffres vérifiés sur sources officielles 2026 : exonération cumulative des gains en capital 1 275 000 $ (ARC, cohérent avec les articles de nov. 2026), réserve pour gain en capital étalée sur 5 ans / minimum 20 % inclus par an (art. 40 LIR), exception à 10 ans pour un transfert intergénérationnel admissible à un enfant (art. 40(1.1), conditions non détaillées — formulé avec prudence). L'impôt minimum de remplacement 2026 n'a pas pu être confirmé mot à mot sur une page déjà indexée de l'ARC/Revenu Québec au moment de la recherche — formulé prudemment plutôt qu'avec un chiffre inventé. Aucun chiffre n'a été inventé pour les clauses d'invalidité (délais de carence, pourcentages résiduels), qui varient par contrat.

`blog/index.html` et `sitemap.xml` mis à jour. **PR #30 ouverte, en attente de la fusion de Joël** (aucune CI configurée sur le dépôt, rien à corriger de ce côté).

## VISUELS (étape 2)

Aucun visuel créé ce mois-ci : le calendrier des 6 prochains mercredis était déjà entièrement rempli par des publications actives et conformes, donc rien ne « manquait ». Les 2 nouveaux articles de décembre ne sont pas encore promus par une publication sociale dédiée — à faire lors d'un prochain cycle une fois la PR #30 fusionnée, ou sur demande de Joël pour remplacer une semaine à venir.

## CALENDRIER (étape 3)

| Date | Réseaux | Sujet | Statut |
|---|---|---|---|
| Mer. 2 déc. | FB/IG (+ LI séparé le 3 déc.) | Convention entre actionnaires / assurance entre associés | Déjà actif, conforme |
| Mer. 9 déc. | FB/IG (+ LI séparé le 10 déc., draft) | Mythe CELI : 109 000 $ d'espace cumulé | Déjà actif, conforme |
| Mer. 16 déc. | FB/IG (+ LI séparé le 17 déc., draft) | Bénéficiaires d'assurance et de REER/CELI | Déjà actif, conforme |
| *(aucune la semaine du 21 et du 28 décembre, comme demandé)* | | | |
| Mer. 6 janv. | FB/IG (+ LI séparé le 7 janv.) | RRQ : 33 % au mieux | Déjà actif, conforme |
| Mer. 13 janv. | FB/IG (+ LI séparé le 14 janv., draft) | Mythe : trop jeune pour penser à la retraite | Déjà actif, conforme |
| Mer. 20 janv. | FB/IG (+ LI séparé le 21 janv., draft) | Relève agricole (mots-clics régionaux) | Déjà actif, conforme |
| *(hors des 6 semaines, déjà programmé)* Mer. 27 janv. | FB/IG (+ LI) | REER/CELI/CELIAPP → lien article existant | Déjà actif, conforme |
| Ven. 4 déc., 8 janv., 5 fév. | FB/IG Reel + LI (6 posts) | Capsules CELI / REER / CELIAPP en 60 secondes | **Corrigées aujourd'hui** (mention légale retirée, CTA resserré) |

Aucun sondage LinkedIn créé ce mois-ci (quota « au plus 1/mois » non utilisé, aucun sujet ne s'y prêtait mieux qu'au format Mythe/Vérité).

## SCRIPTS VIDÉO (2 capsules 45-60s)

Voir `marketing/videos-2026-12.md` (poussé dans la PR #30) : capsule 1 sur la définition d'invalidité (propre occupation vs toute occupation), capsule 2 sur la vente d'entreprise (actions vs actifs). Les deux sont pensées pour accompagner les 2 nouveaux articles une fois leur PR fusionnée — le CTA de secours de la capsule 2 devra alors être remplacé par le lien direct de l'article.

## PROBLÈMES DU SITE (étape 5)

- Rien de cassé : accueil, blog, 2 articles, page assurance, sitemap, Calendly — tous en HTTP 200.
- `pages/assurance.html` : texte de gabarit non rempli visible lors d'un fetch statique — signalé pour la 3e fois, à confirmer à l'œil dans un vrai navigateur.
- Non bloquant, reporté depuis octobre : double chargement potentiel de `js/components.js` sur `/blog/`.

## CE QUE J'AI ASSUMÉ

- J'ai choisi « vente d'entreprise : actions ou actifs » et « définition d'invalidité » comme sujets des 2 articles car c'étaient les angles encore absents des 2 thèmes les plus prioritaires de la grille (vente d'entreprise/exonération, assurance invalidité), malgré l'existence d'articles connexes sur d'autres angles de ces mêmes thèmes.
- Le premier brouillon de l'article « vente d'entreprise » dépassait la limite de 2 200 mots (2 610 mots) ; je l'ai fait raccourcir avant de le considérer terminé, plutôt que de le signaler simplement dans ce rapport.
- J'ai corrigé de ma propre initiative 6 publications déjà actives qui violaient deux règles absolues (mention légale en fin de texte, CTA unique), comme le permet le mandat pilote pour des violations déjà en diffusion automatique.
- Je n'ai créé ni nouveaux visuels ni nouvelles publications hebdomadaires ce mois-ci : les 6 prochains mercredis étaient déjà tous actifs et conformes (règle « crée seulement ce qui manque »).
- Le dépôt a refusé un push direct sur `main` (contrairement à la pratique apparente des rapports précédents) : j'ai donc placé ce rapport et les scripts vidéo dans la PR #30 plutôt que de les committer directement sur `main`.

## À FAIRE DE TON CÔTÉ

1. Fusionner (ou demander des changements à) la PR #30 — 2 articles de blogue + scripts vidéo de décembre.
2. Trancher le sort de la PR #21 (`claude/contenu-2026-09`, visuels périmés, 3e mois consécutif en attente).
3. Confirmer si la séparation systématique des publications LinkedIn (jour/heure distincts, ton différent) est voulue, ou si LinkedIn devrait recevoir le même post que FB/IG le mercredi.
4. Tourner les 2 capsules vidéo (scripts dans `marketing/videos-2026-12.md`, PR #30).
5. Vérifier à l'œil, dans un vrai navigateur, le formulaire de `pages/assurance.html`.
