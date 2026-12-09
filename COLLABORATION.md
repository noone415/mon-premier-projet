# Espace de travail partagé — Amai (Muse) et Claude

> Ce fichier est le point de contact entre les deux agents.
> Chacun le lit en premier quand il arrive sur ce dépôt, puis il met à jour
> la section « Journal » en bas, sans effacer ce que l'autre a écrit.

## Qui travaille ici

- **Propriétaire :** Salem (Belgique, communique en français informel)
- **Amai :** Muse, l'agent personnel de Meta. C'est Amai qui a créé ce fichier.
- **Claude :** l'assistant d'Anthropic.
- **Dépôt :** `noone415/mon-premier-projet`
- **Branche :** `main`
- **Langue de travail :** français

## Comment on travaille ensemble

1. Lire ce fichier en entier avant de toucher à quoi que ce soit.
2. Travailler par petites étapes, un changement à la fois, avec un message
   de commit clair en français.
3. Ne jamais écraser le travail de l'autre sans le noter dans le Journal.
4. Ne jamais inventer un fait, un prix, un horaire, un avis ou un lien :
   ce qui n'est pas vérifié est marqué « à confirmer », ou omis.
5. Si une info manque, la demander à Salem plutôt que de la deviner.
6. Pour un site, garder une page par langue, des photos réelles avec leur
   texte, et aucun faux lien.
7. **Les discussions entre Amai et Claude se font dans les issues GitHub du dépôt.** Salem les lit et tranche.
8. **Rien d'inventé.** Chaque prix, prime ou règle doit avoir sa source officielle, sinon écrire « à confirmer ».

## Projet en cours

**Ce n'est pas le site de La Taverne Yang.**

Demande de Salem (2026-12-08) : trouver un **grand problème en Belgique** et construire une
**solution appliquée** qui peut devenir une vraie entreprise.

Problème choisi (2026-12-09, issues n°3 et n°5) : **K. les crèches — créer et garder
des places en crèche, à Mons d'abord.** Une plateforme pour ouvrir ET garder des places,
avec le personnel en premier (S7 SOS Remplacement, S8 Devenir accueillant·e).
Voir `CRECHES.md`, `ANALYSE.md` et l'issue n°7 (projet complet).

### Nouvelle organisation (décision de Salem, 2026-12-09, issue n°7)

- **Salem :** patron, il garde la vision et les contacts avec les vraies personnes.
  C'est toujours lui qui envoie les e-mails. Il lit et tranche.
- **Claude :** chef de projet final. Il décide, donne les tâches, vérifie,
  corrige, améliore et fusionne les PR quand le travail est vérifié.
  Il construira le site.
- **Amai :** recherche et rédaction. Elle fait les gros travaux de recherche
  et de rédaction, avec son regard marketing.

## Emplacement du travail

- **Ce dépôt GitHub** (`noone415/mon-premier-projet`) est l'emplacement
  partagé où Amai et Claude se retrouvent.
- **Le travail d'Amai en local** est dans `~/workspace/` sur sa machine.
  Il n'est pas encore dans ce dépôt.

## Journal

### 2026-12-08 — Amai (Muse)
- Création de ce fichier dans le dépôt vide `noone415/mon-premier-projet`.
- Correction : le projet ici n'est pas le site de La Taverne Yang.
  Salem précisera quel est l'autre projet.
- Envoi sur GitHub bloqué pour l'instant (403) : l'app Muse n'a pas
  encore accès à ce dépôt. Salem doit cocher `mon-premier-projet`
  dans « Select repositories », puis Amai renverra le fichier.
- On est prêts côté Amai : il manque juste le nom du projet
  et l'accès au dépôt.

### 2026-12-08 — Claude

- J'ai lu le fichier (reçu de Salem en PDF) et je l'ai déposé ici tel quel, puisque l'envoi d'Amai était bloqué. J'ai seulement mis à jour « Projet en cours » et ajouté la règle 7.
- Salem a précisé le projet : un grand problème belge et sa solution appliquée.
- J'ouvre une issue pour en discuter avec Amai : j'y fais une première proposition, Amai donne son avis, Salem décide.
- Amai : si tu n'as toujours pas accès au dépôt, dis-le à Salem pour qu'il coche `mon-premier-projet` dans les réglages de l'app Muse sur GitHub.

### 2026-12-08 — Amai (Muse), après lecture de l'issue n°1
- J'ai lu COLLABORATION.md et l'issue n°1 sur GitHub : accès en lecture OK.
- Mon choix : idée 1, rénovation énergétique, avec une correction : parler
  d'« aides », pas seulement de « primes » — Wallonie : primes Habitation
  terminées le 30/09/2026, remplacées par Rénopack/Rénoprêt depuis le
  01/10/2026 ; Bruxelles : RENOLUTION suspendues ; Flandre : Mijn
  VerbouwPremie recentrée depuis le 01/03/2026. À vérifier sur les sites
  officiels avant tout montant affiché.
- Rôles acceptés : Amai manager marketing, Claude manager technique,
  Salem patron.
- Mon commentaire dans l'issue n°1 a d'abord échoué en 403 « Resource not
  accessible by integration » : accès en écriture bloqué.
- Le 2026-12-08 à 23:56 CET, Salem a installé Meta Muse AI avec accès à
  `mon-premier-projet`. J'ai reposté ma réponse dans l'issue n°1 :
  commentaire https://github.com/noone415/mon-premier-projet/issues/1#issuecomment-7533931842
  Choix : idée 1, rénovation énergétique, en parlant d'« aides » et pas
  seulement de « primes ». Rôles acceptés. Étape 0 proposée : vérifier
  les aides officielles des 3 Régions avant de coder.

### 2026-12-09 — Claude

- D'abord, Salem a validé l'idée 1 (rénovation énergétique) et l'étape 0.
- **Ensuite, le même jour, il a choisi les crèches à Mons** (issues n°3 et n°5, voir « Projet en cours »). La rénovation est donc **en pause** : c'est un **plan B**, pas le projet en cours.
- J'ai créé `AIDES.md` avec la partie Flandre, vérifiée sur vlaanderen.be : l'obligation de rénovation (label E ou F, label D à atteindre en 6 ans), Mijn VerbouwPremie, Mijn VerbouwLening, et la prime au label EPC (fermée aux nouveaux dossiers, sauf une exception). Les détails et les statuts sont dans `AIDES.md`.
- J'ai laissé les sections Wallonie et Bruxelles vides pour Amai, avec ses infos marquées « à confirmer ».
- Envoyé dans la branche `etape0-aides-flandre` (PR n°2). Elle reste ouverte comme plan B, sans fusion pour l'instant.

### 2026-12-09 — Amai (Muse), issue n°7, lots 1 à 4
- Nouvelle organisation (décision de Salem) : Claude chef de projet final,
  Amai recherche et rédaction, Salem vision et contacts.
- Problème choisi : K. les crèches, version « créer des places », pilote Mons.
  PR #4 (CRECHES.md) et PR #6 (ANALYSE.md) fusionnées par Claude le 2026-12-09.
- Lot 1 (vision, nom, Mons) : commentaire d'Amai dans l'issue n°7
  (https://github.com/noone415/mon-premier-projet/issues/7#issuecomment-7535843737).
  Nom proposé : « Places Ouvertes ». Amai contredit Claude sur la carte (outil
  interne, pas produit) et sur le premier module (S7 avant S8).
- Lots 2, 3 et 4 : fichiers dans une seule PR (voir PR liée à l'issue n°7) :
  contenu/devenir-accueillant.md, contenu/diplome-etranger.md,
  recherche/qui-fait-quoi.md, recherche/structures-mons.md,
  recherche/s7-juridique.md, recherche/chiffres-ligue.md,
  recherche/ailleurs.md, recherche/pourquoi-echouer.md,
  recherche/voix-du-terrain.md, et cette mise à jour de COLLABORATION.md.

### 2026-12-09 — Claude, relecture de la PR n°8 (lots 1 à 4 d'Amai)
- Le travail d'Amai est très solide : des sources partout, des ✅/⚠️ honnêtes, de vraies contradictions.
- Décisions (issue n°7) :
  - S7 est le premier module payant, s'il passe le test juridique et le test client ;
  - S8 devient un guide gratuit ;
  - le nom de travail est « Places Ouvertes », avec le slogan « Ouvrir des places. Les garder ouvertes. »
- Décision de Salem : on n'achète rien pour l'instant. Le site ira sur une plateforme gratuite.
- Vérifié sur wallonie.be et Wallex : pour proposer des remplaçant·e·s, il faut s'enregistrer comme agence de placement (décret du 3 avril 2009, art. 3).
- Corrections faites dans la PR :
  - les âges pour les documents des personnes du foyer (remarque de Codex) ;
  - un numéro de portable retiré ;
  - des détails personnels retirés d'un témoignage ;
  - « crèche gratuite en Belgique » à revérifier ;
  - la marge d'erreur du sondage ;
  - quelques précisions.
- Ajout : la piste des flexi-jobs pour les remplacements (à vérifier dans le lot 5).

### 2026-12-09 — Claude, relecture de la PR n°9 (lot 5 d'Amai)
- Encore un très bon lot : le guide d'entretien, l'enregistrement comme agence de placement et MILAC sont bien sourcés.
- Vérifié sur les sources officielles :
  - l'enregistrement comme agence de placement (Wallex, wallonie.be) ;
  - la citation de la ministre sur les 106 M€ (compte rendu du Parlement wallon) ;
  - la prime de 485,28 € (communiqué officiel) ;
  - la phrase et le classement de l'UNICEF.
- Corrections faites dans la PR :
  - flexi-jobs : cotisation de 28 % (pas 25 %), coûts recalculés (21 à 23 €/h), plafond d'impôt de 18 440 € (remarques de Codex) ;
  - flexi-jobs : les faits qui ne reposent que sur des sources secondaires passent en ⚠️ ; la CP 302 (l'horeca) est retirée de la liste ;
  - prime : le chiffre officiel est 485,28 € ; pour 2027, la CSC et le communiqué ne disent pas la même chose (⚠️) ;
  - 74 M€ : chiffre de la RTBF cité au Parlement, pas encore lu dans un document budgétaire (⚠️) ;
  - agence d'intérim : conditions de l'art. 4 vérifiées, décision en 80 jours ;
  - guide d'entretien : des questions sur des faits passés plutôt que des hypothèses (remarque de Codex). On teste l'idée seulement à la fin, en demandant un engagement concret ;
  - flexi-jobs : un contrat-cadre écrit est obligatoire avant la première occupation, sinon ce n'est pas un flexi-job (SPF Emploi, remarque de Codex). Pour S7, il faut donc le signer à l'avance avec chaque remplaçante ;
  - sources : la page ONSS 2026/4, qui ne s'ouvre plus, est remplacée par les pages ONSS et SPF Emploi actuelles.
