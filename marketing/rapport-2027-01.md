# Rapport mensuel — Janvier 2027
**JC Capital | Joël Camiré, conseiller en sécurité financière et représentant de courtier en épargne collective, en partenariat avec SFL Gestion de patrimoine**

*Généré le 1er janvier 2027 — mode pilote automatique (approuvé le 2026-10-01)*

---

## ÉTAT DES LIEUX (étape 0)

- **PR #30 (`claude/contenu-2026-12`, 2 articles de décembre) : toujours non fusionnée, 1 mois après sa création.** Conformément à la règle (« seulement si aucun article n'a été publié ce mois-ci ET qu'aucune branche claude/contenu-* n'attend »), **aucun nouvel article n'a été rédigé ce mois-ci** — la branche contient déjà 2 articles prêts (vente d'entreprise actions/actifs, définition d'invalidité).
- **PR #21 (`claude/contenu-2026-09`) : toujours non fusionnée, 4e mois consécutif.** Elle ne contient que des visuels périmés (plan « 2 publications/semaine », abandonné le 1er octobre 2026) — aucun article. Je recommande de la fermer : rien d'utilisable n'y manque ailleurs.
- Metricool (brandId 6848062) : calendrier des 90 prochains jours inspecté. Les 4 prochains mercredis visibles (6, 13, 20, 27 janv.) étaient déjà actifs et conformes. **Deux lacunes trouvées et corrigées :**
  1. **3 publications LinkedIn programmées en `draft=true`** (14, 21, 28 janvier — les posts LinkedIn séparés du jeudi suivant chaque mercredi) : elles n'auraient donc jamais publié automatiquement, contrairement à leurs jumelles FB/IG. Corrigées en `draft=false` / `autoPublish=true`.
  2. **Aucune publication programmée pour les mercredis 3 février et 10 février**, pourtant dans la fenêtre des 6 prochaines semaines. Le calendrier hebdomadaire s'arrêtait net après le 27 janvier (seules des capsules vidéo bihebdomadaires existaient jusqu'en mars). **2 nouvelles publications créées** (voir Calendrier ci-dessous).
- Audit du site : accueil, blog, 2 articles existants, sitemap.xml, Calendly et `pages/assurance.html` répondent tous en HTTP 200. **Point técnique signalé 3 mois de suite (oct., nov., déc.) enfin vérifié à l'œil dans un vrai navigateur (Playwright/Chromium) : le formulaire de `pages/assurance.html` fonctionne parfaitement** (« Question 1 sur 12 », options d'âge, etc.) — le texte de gabarit vu lors des fetchs statiques précédents n'était qu'un artefact du chargement JS avant l'animation, pas un bug. **Ce point est clos.**
- 27 articles de blogue ↔ `blog/index.html` ↔ `sitemap.xml` : parfaitement alignés (27/27).

## ANALYSE METRICOOL

- Décembre : abonnés Facebook stables à 50, Instagram en légère hausse de 25 à 26.
- Pics d'engagement Facebook (FBEV18/FBEV34/FBEV16) concentrés sur les jours de publication (2 et 16 décembre) — cohérent avec le rythme hebdomadaire, rien d'anormal.
- `getBestTimeToPostByNetwork` (Facebook, semaine du 1er janvier) : le mercredi (jour 3) culmine toujours à 12h00 (valeur 15 834, le plus haut pic de la semaine) — confirme mercredi 12h comme bon créneau, aucun changement à faire.
- Format le plus abouti reconduit : Mythe/Vérité + liste numérotée + exemple chiffré + CTA unique — utilisé pour les 2 nouvelles publications de février.

## ARTICLES DE BLOGUE (étape 1)

**Aucun article rédigé ce mois-ci** : la branche `claude/contenu-2026-12` (PR #30) contient déjà 2 articles non fusionnés, donc la condition « aucune branche en attente » n'est pas remplie. Dès que Joël fusionne la PR #30 (ou la ferme), la prochaine exécution pourra produire 2 nouveaux articles si le mois courant n'en a pas encore.

## VISUELS (étape 2) — branche `claude/visuels-2026-09`

2 nouveaux visuels 1080×1350, gabarit « photo plein cadre » reproduit à l'identique (eyebrow 34 px, petite ligne 52 px barrée, rendu Chromium headless avec attente de `document.fonts.ready`) :

| Fichier | Usage | Photo Pexels |
|---|---|---|
| `2027-02/03-mythe-definition-invalidite.png` | Mercredi 3 février — assurance invalidité | [41195797](https://www.pexels.com/photo/41195797/) — travailleur de la construction sur chantier |
| `2027-02/10-mythe-vente-actions.png` | Mercredi 10 février — vente d'entreprise | [39148380](https://www.pexels.com/photo/39148380/) — main signant un document |

Les deux URLs `raw.githubusercontent.com` ont été vérifiées en HTTP 200 avant la programmation des publications. Aucune des deux photos n'avait été utilisée précédemment (vérifié contre `img/social/2026-10` et `2026-11`).

## CALENDRIER (étape 3)

| Date | Réseaux | Sujet | Statut |
|---|---|---|---|
| Mer. 6 janv. | FB/IG + LI séparé (7 janv.) | Mythe : le RRQ suffira (33 % au mieux) | Déjà actif, conforme |
| Mer. 13 janv. | FB/IG + LI séparé (14 janv.) | Mythe : trop jeune pour penser à la retraite | **LinkedIn corrigé** (était en brouillon, maintenant actif) |
| Mer. 20 janv. | FB/IG + LI séparé (21 janv.) | Relève agricole (mots-clics régionaux) | **LinkedIn corrigé** (était en brouillon, maintenant actif) |
| Mer. 27 janv. | FB/IG + LI séparé (28 janv.) | REER/CELI/CELIAPP → lien article existant | **LinkedIn corrigé** (était en brouillon, maintenant actif) |
| Mer. 3 févr. | FB/IG + LI séparé (4 févr.) | Mythe : définition d'invalidité dans la police — CTA questionnaire assurance (obligatoire) | **Créée aujourd'hui** (lacune comblée) |
| Mer. 10 févr. | FB/IG + LI séparé (11 févr.) | Mythe : vendre ses actions règle tout (vente d'entreprise / exonération) | **Créée aujourd'hui** (lacune comblée) |
| *(hors fenêtre, déjà actif)* Ven. 5 févr. et 5 mars | Capsules CELIAPP / REEI (FB/IG Reel + LI) | Série vidéo REER/CELI/CELIAPP/REEI | Déjà actif, conforme |

Aucun sondage LinkedIn créé ce mois-ci (quota « au plus 1/mois » non utilisé, aucun sujet ne s'y prêtait mieux qu'au format Mythe/Vérité).

## SCRIPTS VIDÉO (2 capsules 45-60s)

Voir `marketing/videos-2027-01.md` : capsule 1 sur la définition d'invalidité (propre occupation vs toute occupation), capsule 2 sur la vente d'entreprise (actions vs actifs). Les deux accompagnent les publications de février et, pour la capsule 2, pourront pointer directement vers l'article une fois la PR #30 fusionnée.

## PROBLÈMES DU SITE (étape 5)

- Rien de cassé : accueil, blog, 2 articles, page assurance, sitemap, Calendly — tous en HTTP 200.
- **`pages/assurance.html` : confirmé fonctionnel à l'œil (Playwright), le signalement répété d'oct./nov./déc. est clos.**
- Non bloquant, reporté depuis octobre : double chargement potentiel de `js/components.js` sur `/blog/` — toujours non corrigé, toujours non prioritaire.

## CE QUE J'AI ASSUMÉ

- J'ai choisi de ne pas relancer la question de la séparation FB/IG vs LinkedIn (posée dans les rapports de novembre et décembre, restée sans réponse) : j'ai gardé le pattern établi (post FB/IG le mercredi 12h, post LinkedIn distinct le jeudi 11h, ton plus professionnel) pour les 2 nouvelles semaines, puisque le mandat pilote me demande de décider plutôt que d'attendre une confirmation. Si ce n'est pas le bon choix, dis-le-moi et je corrige dès la prochaine exécution.
- J'ai traité les 3 publications LinkedIn en brouillon comme une anomalie à corriger immédiatement (et non à signaler seulement), puisqu'une publication en `draft=true` ne respecte pas la règle absolue « draft=false et autoPublish=true » et qu'elle était déjà en diffusion programmée.
- Pour les 2 nouvelles publications de février, j'ai choisi les thèmes « définition d'invalidité » et « vente d'entreprise : actions vs actifs » parce que ce sont deux des thèmes les plus prioritaires de ta grille, qu'ils n'ont pas été utilisés dans les 4 dernières semaines, et qu'ils annoncent déjà les 2 articles de la PR #30 — sans dépendre de sa fusion (CTA questionnaire ou message PLAN plutôt qu'un lien d'article, pour rester actives dès maintenant).
- J'ai vérifié manuellement (navigateur réel) le point récurrent sur `pages/assurance.html` plutôt que de le signaler une 4e fois sans réponse : c'est un faux positif des vérifications HTTP statiques, clos.

## À FAIRE DE TON CÔTÉ

1. Fusionner (ou fermer) la PR #30 — 2 articles de blogue de décembre, toujours en attente.
2. Trancher le sort de la PR #21 (`claude/contenu-2026-09`), en attente depuis 4 mois — je recommande de la fermer.
3. Fusionner la branche `claude/rapport-2027-01` (ce rapport + scripts vidéo) et `claude/visuels-2026-09` (2 nouveaux visuels).
4. Tourner les 2 capsules vidéo (scripts dans `marketing/videos-2027-01.md`).
5. Dis-moi si tu veux que je change le pattern LinkedIn (post séparé) — sinon je le garde tel quel sans repasser la question.
