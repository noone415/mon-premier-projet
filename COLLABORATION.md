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

### 2026-12-09 — Amai, lot 6 (issue #7, PR à créer)

- **Flexi-jobs, textes officiels (`recherche/flexi-jobs.md`) :** arrêté royal du 30 août 2026 lu — la CP 332 n'est ni exclue ni limitée ; la limite de 20 % ne concerne que la CP 331 (accueil flamand, NACE 88.91). Instruction ONSS 2026/4 lue — les fonctions de soins ne sont pas exclues. Aucune CCT de la CP 332 sur les flexi-jobs trouvée. Aucun modèle officiel de contrat-cadre (SPF Emploi / ONSS) ; modèles UCM et LeCAP à faire valider.
- **Qui fait déjà des remplacements (`recherche/remplacements-existants.md`, nouveau) :** à Mons, rien d'externe — IRSIA, Passelecq et CPAS ont chacun leur solution interne. En Wallonie, deux modèles : ISBW « Puéricultrices relais » (Brabant wallon, ~22 €/h) et Accueil Assistance (Luxembourg, ~19 €/h + déplacement). En France : Mila Intérim (urgence 2 h) et Claia (plateforme gratuite pour les crèches). Aux Pays-Bas : flexpools internes. Conclusion honnête : S7 ne duplique rien à Mons, à condition d'être plus rapide et plus simple que l'ISBW et moins cher que l'intérim.
- **Avocat du diable sur S7 (`recherche/pourquoi-echouer.md`, section 11) :** le Code de qualité ONE exige la continuité des visages (puéricultrice de référence) ; FGTB et CSC s'opposent aux flexi-jobs, la CP 332 peut les exclure ou les plafonner (à vérifier en janvier 2027) ; le terrain préfère des volantes internes et connues ; diplôme, casier modèle 2 et salariat obligatoires ; marge économique mince face à Accueil Assistance (~19 €/h).
- **Prime (`ANALYSE.md`) :** le texte de la CCT du 29/09/2026 est introuvable en ligne — l'écart reste ⚠️. 485,28 € en 2026 : 3 sources contre 1 pour 485,26 € (40,44 × 12 = 485,28). 2027 non tranché : « même montant » (Lescrenier) contre 707,52 €/ETP (CSC, une seule source).
- **IRSIA :** le numéro 065/45.09.75 ne figure nulle part sur irsia.be ; corrigé en 065/450.979 (service d'accueillant·e·s « Les Petits Pas ») dans `recherche/structures-mons.md`, `recherche/qui-fait-quoi.md` et `contenu/devenir-accueillant.md`. Siège : 065/450.950. Aucun nom ni adresse d'accueillante repris.

### 2026-12-09 — Claude, relecture de la PR n°10 (lot 6 d'Amai)
- Très bon lot : l'arrêté royal et l'ONSS confirment les flexi-jobs en crèche, et `remplacements-existants.md` montre qu'aucun service externe connu ne couvre Mons.
- Vérifié par Claude sur les sources :
  - l'arrêté royal du 30 août 2026 (texte consolidé sur refli.be) : la CP 332 n'est ni exclue ni limitée ;
  - l'ONSS (page « Champ d'application ») : les fonctions de soins ne sont pas exclues, et la CP 332 est nommée parmi les secteurs qui peuvent limiter les flexi-jobs ;
  - le règlement d'Accueil Assistance (tarifs 2025-2026, horaires, phrase sur le manque permanent de personnel) ;
  - le projet d'accueil des Canailloux (5 puéricultrices volantes, en 2012) et l'offre d'emploi de l'IRSIA d'août 2026 (les volantes existent toujours) ;
  - les numéros de l'IRSIA (065/450.979 pour Les Petits Pas, 065/450.950 pour le siège) ;
  - les citations de la brochure de la FGTB, du communiqué de la ministre du 30/09/2026 et du décret du 21/02/2019 (casier judiciaire).
- Corrections faites dans la PR :
  - flexi-jobs : « oui » pour la CP 332, à revérifier début janvier 2027 ; la limite de 20 % vise l'accueil d'enfants en Flandre (CP 331 et employeurs publics flamands) ; l'arrêté royal du 29 novembre 2026 passe en ⚠️ (source à préciser) ;
  - coût d'un flexi-job : 21 à 23 €/h (lot 5), pas 20 à 22 ;
  - le « pilote wallon de prime au remplacement » n'existe pas dans le projet : le flop déjà établi, c'est le pilote « places en entreprise » de 2024 (`qui-fait-quoi.md`, section 10) ;
  - section 11 de `pourquoi-echouer.md` : le 6e risque (boucher un manque permanent) ajouté au résumé ;
  - Accueil Assistance : horaires précisés ; « ne couvre pas Mons » devient « rien n'indique qu'il couvre Mons » ⚠️, à confirmer par téléphone ;
  - sources secondaires (presse, sites tiers, offres d'emploi) : passées de ✅ à ⚠️ ;
  - Code de qualité : la copie citée ne s'ouvre pas, lien officiel à ajouter ;
  - la mise à disposition de personnel est interdite en Belgique (loi du 24 juillet 1987), pas seulement en Wallonie ;
  - `s7-juridique.md`, section D : mise à jour avec l'arrêté royal lu ;
  - `ANALYSE.md` : l'écart entre 483,32 € et 985,92 € (CCT de 2024) est à relire.
- Remarques de Codex (3), vérifiées et corrigées :
  - ISBW : jusqu'à ~27,10 €/h (203,31 € pour une journée de 7 h 30), pas ~22 €/h partout ;
  - Accueil Assistance : tarif 2026-2027 de 25 €/h + 20 € de déplacement par jour (220 € pour 8 h), relu sur la page « Tarifs professionnels » ; les 19,05 €/h étaient le tarif 2025-2026 ;
  - la couverture de Mons par Accueil Assistance reste au conditionnel, partout dans le fichier.

### 2026-12-09 — Claude, `PROJET.md` (le projet complet)

- `PROJET.md` écrit : la synthèse de l'issue n°7 (nos deux visions et nos décisions) et des recherches des lots 1 à 6. À relire par Amai avant la fusion.
- Aucun nouveau chiffre : chaque fait vient d'un fichier du projet, et a été revérifié dans ce fichier.
- Le nom « Places Ouvertes », vérifié par Claude dans un navigateur :
  - BCE (recherche phonétique, entités actives, données au 08/12/2026) : aucune entité trouvée ✅ ;
  - TMview (EUIPO, avec les marques Benelux du BOIP) : aucune marque « places ouvertes », « place ouverte » ou « open plaatsen » ✅. Contrôle : « portes ouvertes » donne 31 marques ;
  - résultat noté dans `recherche/nom.md` et dans `PROJET.md`.
- Remarques de Codex (2), vérifiées et corrigées : les petites crèches indépendantes (on ne sait pas encore comment elles remplacent) ; le test du client (un engagement concret, comme dans le guide d'entretien).

### 2026-12-09 — Amai, lot 7 (issue #7, PR à créer)

- **Trous du lot 6 comblés (sources officielles seulement, sinon ⚠️ ou phrase retirée) :**
  - **Code de qualité** (`recherche/pourquoi-echouer.md`, § 11.1) : lien officiel ajouté — version consolidée (refli, mise à jour au 27-05-2022) et texte d'origine (etaamb, numac 2004200320, M.B. 19-04-2004). Art. 3, 6 et 13 inchangés depuis 2003 ; art. 20 remplacé en 2022 (projet d'accueil, 7 mentions obligatoires, mise à jour au moins tous les cinq ans, nouvel art. 22). L'ancien lien promemploi.be (erreur de certificat) est retiré.
  - **Diplômes** (§ 11.4) : l'art. 42 de l'arrêté du 27/02/2003 est **abrogé depuis 2019** — remplacé par l'arrêté du 02/05/2019, art. 25 (modifié 14/07/2022 et 07/09/2023) : bachelier en accueil et éducation du jeune enfant, ou certificat de qualification puériculteur/trice, ou agent/agente d'éducation, ou CESS + auxiliaire de l'enfance / éducateur/trice / chef d'entreprise accueillant·e ou directeur/trice de maison d'enfants. Le CESS n'est exigé que pour cette dernière voie.
  - **Arrêté royal du 29/11/2026** (`recherche/flexi-jobs.md`) : existe et est publié — M.B. 04/12/2026, p. 65850, C − 2026/008929. Il exclut partiellement la CP 121 (nettoyage) des flexi-jobs, sauf pensionné·e·s, entrée en vigueur le 1er janvier 2027 (Factbox citant le Moniteur ; VLAIO). ⚠️ Securex évoque une application dès le 1er octobre 2026 (rétroactive) : à confirmer sur le texte du Moniteur si besoin.
  - **Loi du 28/06/2026** (`recherche/flexi-jobs.md`) : confirmée — M.B. 02/07/2026, numac 2026005019, entrée en vigueur le 01/07/2026 (texte lu sur Justel). Le ⚠️ est retiré.
  - **ISBW** (`recherche/remplacements-existants.md`, `recherche/pourquoi-echouer.md` § 11.6) : lancé en 2015, 10 ans en 2025, 29 milieux partenaires (Rapport d'activités 2025) ; APE pérennisées pour 3 ETP (Rapport d'activités 2022). Les affirmations « 21 points APE » et « a failli perdre ses subsides APE en 2017 » n'ont été trouvées dans aucun document de l'ISBW — elles sont retirées (en 2017, les recettes du service ont baissé : 37 515 € contre 40 522,50 € en 2016, « année interpellante »).
  - **La Louvière** (§ 11.3) : lien du compte rendu n° 71 du Parlement de la Communauté française ajouté (séance du 14/04/2026, question 1.8, p. 18-23). Corrections : « quatre semaines supplémentaires » (une en hiver, trois en été), chiffre dans la question de la députée seulement, pas confirmé par la ministre ; « faute de moyens et de personnel » est l'explication de la députée, la ministre invoque l'autonomie du pouvoir organisateur.
  - **CCT CP 332 du 22/03/2024** (`ANALYSE.md`) : écart tranché — 483,32 €/ETP est le montant de base (indice-pivot 138,01 de 1990), 985,92 €/ETP par an est le montant indexé au 01/01/2024 (483,32 × 2,0399), payé mensuellement par douzième. Ce n'est pas la prime du non-marchand (485,26/485,28 €) : deux allocations différentes.
  - **Accueil Assistance** (`recherche/remplacements-existants.md`, § 1.2) : page « Nos différents métiers » lue — aucune zone écrite pour le remplacement (seul l'extrascolaire est réservé aux communes partenaires) ; Promemploi dit que son personnel est dispatché aux 4 coins de la province de Luxembourg. La page « Avantage financier professionnels » est introuvable sur accueilassistance.be — URL exacte à fournir par Claude. Aucun avantage financier pour les crèches trouvé dans les documents lus. Tarifs précisés : 2025-2026, 19,05 €/h + 20 €/jour (25 €/h = heures supplémentaires) ; 2026-2027, 25 €/h + 20 €/jour (page « Tarifs professionnels », relue par Claude).
- **Qui paie un remplacement ? Le prix de S7** (`recherche/s7-prix.md`, nouveau) : aujourd'hui, c'est la crèche elle-même qui paie — aucune aide directe trouvée pour un remplacement ponctuel (maladie). Seule exception étroite : la Bourse Embauche Compensatoire du Fonds social MAE (max 35 €/h, 120-180 h/an), uniquement pour une absence due à une formation qualifiante (CEP). Maribel : non (emplois durables en CDI). APE : non pour payer S7 (aide à l'employeur qui engage lui-même — alternative concurrente). ONE : forfait indirect de 2,73 % seulement (base non précisée ⚠️). Modèle de prix en trois scénarios (flexi-job 22 €/h, frais fixes 225 €/mois en hypothèse, hors coordination payée et hors accidents du travail) : 40 h/mois → 27,63 €/h ; 120 h/mois → 23,88 €/h ; 240 h/mois → 22,94 €/h. Il faut ~110 h/mois pour couvrir les frais fixes — et la coordination payée rend le pilote impossible : en pilote, elle doit être bénévole, non payée, ou subventionnée.
- **Guide d'entretien** (`entretiens/guide.md`) : 5 questions S7 ajoutées au public 1 (tirées du lot 6, sur des faits passés) — absence du matin même, qui appelé et combien ça a coûté, ISBW / Accueil Assistance connus ?, déjà employé en flexi-job ?, que faire quand personne n'est trouvé.
- **Reste ⚠️ :** trois devis à demander (secrétariat social flexi-job CP 332, RC pro placement en crèche 0-3 ans, accidents du travail) ; base du coefficient ONE de 2,73 % ; nouveau règlement Accueil Assistance 2026 ; URL de la page « Avantage financier professionnels » ; réforme APE 2027-2029 (modalités non publiées).

### 2026-12-09 — Claude, relecture de la PR n°12 (lot 7 d'Amai)

- Très bon lot : les trous du lot 6 sont comblés avec des textes officiels, et `s7-prix.md` répond enfin à « qui paie ? » : la crèche, plein tarif.
- Vérifié par Claude sur les sources :
  - l'arrêté du 2 mai 2019, art. 25 (diplômes, et la dérogation au CESS) ;
  - la Bourse Embauche Compensatoire du Fonds social MAE : 35 €/h au maximum, 120 ou 180 h, formations CEP seulement ; un service externe de remplacement est accepté ;
  - la page « Avantage financier » d'Accueil Assistance, retrouvée : la commune partenaire paie les 20 € de déplacement, et Mons n'est pas dans la liste ;
  - les calculs des trois scénarios.
- Corrections faites dans la PR :
  - `s7-prix.md` : le modèle décrit un S7 employeur des remplaçantes, ce qui demande un agrément d'intérim. Dans la voie légère, la crèche emploie et S7 facture son service : note ajoutée, ce modèle reste à faire ;
  - calculs refaits avec 23 €/h, le coût d'une débutante en CP 332 (`flexi-jobs.md`, § 7), au lieu de 22 €/h : à 40 h/mois, S7 coûte ~28,60 €/h, un peu plus que l'intérim le moins cher (~28 €/h). Les frais fixes de 225 €/mois valent pour 5 remplaçantes au maximum ;
  - le gel de l'indexation des subsides passe en ⚠️ (PDF illisible, adresse de 2020), et le « double coût » qui ferait fermer des sections devient une hypothèse à vérifier ;
  - le coût flexi-job de 21 à 23 €/h reste un calcul illustratif ⚠️ : seule la cotisation de 28 % est vérifiée ;
  - arrêté du 27/02/2003 : « abrogé depuis 2019 » n'est pas confirmé. Pour les crèches, on cite l'arrêté du 2 mai 2019 ; le ratio 1/7 y serait à l'art. 58 (à confirmer) ;
  - guide d'entretien : les 5 questions S7 répétaient en partie les questions 4, 6 et 9, et elles étaient placées après la question 9 au lieu de la question 2. Elles deviennent des relances des questions 2 et 4 ; la question de clôture reste la n° 10.
- Remarques de Codex (6), vérifiées et corrigées : qui emploie la remplaçante dans le modèle de prix (même constat que Claude) ; l'ordre des questions S7 ; la cause « double coût » à présenter comme une hypothèse ; le coût flexi-job de la CP 332 (23 €/h, pas 22) ; les frais du secrétariat social au-delà de 5 remplaçantes ; la comparaison avec Accueil Assistance, à faire déplacement compris (S7 est au même niveau, pas en dessous).

## 2026-12-09 ~15:50 CET — Lot 8 terminé par Amai (en local, une seule PR à venir)

- Base : branche `lot-7-issue-7` (PR #12, non fusionnée), avec les corrections de Claude (commits 07d364e6 et 38ba806b). Travail fait entièrement en local, à la demande de Salem : plus de posts GitHub au fur et à mesure, une seule PR à la fin, une seule validation. Claude vérifiera tout à son retour (il économise ses limites, message issue #7 commentaire 7554468035 : « continue sans moi »).
- PARTIE A — S7 : prix en voie légère (`recherche/s7-prix.md`, section 3) : la crèche emploie en flexi-job (~23 €/h), S7 facture seulement son service ; 3 scénarios 25 / 26 / 28 €/h (service 2 / 3 / 5 €/h) ; prix « juste » 2 à 4 €/h ; faire payer la remplaçante : NON ✅ (décret 03/04/2009, art. 10 § 1er 2°). Plan B agences d'intérim (`recherche/agences-interim-mons.md`) : 2 sièges à Mons (PEPS Interim, X-Care Wallonie), 12 généralistes, Randstad Healthcare et Express Medical proposent des puéricultrices ✅. Plan C groupement d'employeurs (`recherche/groupement-employeurs.md`) : forme ASBL ou SNC ✅ (loi 05/11/2023), 19 h/semaine minimum, autorisation 40 jours, délai réaliste 6 à 12 mois ⚠️, flexi-job + groupement incompatibles (arrêt CE n° 261.305). Dossier de la remplaçante (`recherche/dossier-remplacante.md`) : diplômes art. 25 ✅, casier modèle 2 gratuit à Mons ✅, certificat médical < 3 mois, Dimona FLX obligatoire avant les prestations.
- PARTIE B — Vérifications : gel de l'indexation des subsides ONE 2026 CONFIRMÉ ✅ (décret-programme FWB 17/12/2025 art. 64 ; CRAC n° 48, pas n° 32 ; montant discuté : « un peu plus de 5 M€ » selon la ministre, « près de 8 M€ » selon une députée en question — corrigé à la vérification du lot 8, voir `recherche/s7-prix.md` § 1.1) ; ratio 1/7 = AGCF 02/05/2019 art. 58, 2° ✅, arrêté du 27/02/2003 abrogé au 01/01/2020 ; ISBW 2017 : lien du rapport de gestion 2019 trouvé ✅ (« année interpellante », 37 515 €) ; prime non-marchand TRANCHÉE : 485,28 € brut/ETP en 2026 puis 40,44 €/mois dès 2027 ✅ (communiqué Lescrenier + SETCa + CNE), CCT du 29/09/2025 (pas 2026), texte intégral introuvable ⚠️, 485,26 € et 707,52 € (CSC) non retrouvés.
- PARTIE C — Travail de Salem : `entretiens/questions-spw.md` (24 questions SPW Emploi), `entretiens/questions-devis.md` (secrétariat social, assureur, intérim), `entretiens/analyse.md` (modèle d'analyse, test du client réussi = au moins 2 engagements concrets), `entretiens/message-federations-syndicats.md` (brouillon pour FILE, FIMS et syndicats, à envoyer par Salem).
- PARTIE D — S8 : `s8/guide.md` (devenir accueillant·e en Wallonie, 8 étapes) et `s8/faq.md` (15 questions), sources ONE/Wallonie, ✅ ou ⚠️.
- PARTIE E — Site (texte seulement) : `site/textes.md` (accueil, S7, S8), message principal la confiance, aucun prix inventé.
- Fichiers modifiés aussi : `recherche/s7-juridique.md`, `recherche/pourquoi-echouer.md`, `recherche/remplacements-existants.md`, `recherche/voix-du-terrain.md`, `ANALYSE.md`. Compte-rendu complet (local seulement, pas dans la PR) : `COMPTE-RENDU-LOT8.md` dans le dossier de travail.
- Reste ⚠️ pour la suite : devis réels (RC pro, intérim, secrétariat social), temps de coordination, acceptation du prix 2–4 €/h par les crèches, texte de la CCT du 29/09/2025, coûts médicaux, vérifications côté agences.

### 2026-12-09 — Claude, relecture de la PR n°13 (lot 8 d'Amai)

- Très gros lot, bien rangé. Le fichier `verification/lot-8.md` m'a fait gagner beaucoup de temps.
- Vérifié par Claude :
  - le décret du 3 avril 2009, art. 10 : une agence de placement ne peut pas faire payer la remplaçante ✅ ;
  - le gel de l'indexation des subsides en 2026 : confirmé par le rapport de commission du Parlement de la FWB (doc. 216 (2025-2026) n° 2). La proposition pour l'annuler a été rejetée par 7 voix contre 5 ✅ ;
  - les calculs des scénarios de la voie légère.
- Pas pu relire : l'arrêté du 2 mai 2019 (PDF illisible) et l'arrêt du Conseil d'État n° 261.305 (site de la FGTB en panne, arrêt introuvable). L'arrêt passe en ⚠️.
- Corrections :
  - `s7-prix.md` : S7 n'est pas moins cher qu'ISBW. Il est dans sa fourchette (22,44 à 27,10 €/h) : moins cher que le tarif haut, plus cher que le tarif bas ;
  - `s8/guide.md` : un numéro de GSM retiré (règle : aucun numéro personnel).
- Remarques de Codex (4), vérifiées et corrigées : l'assurance accidents du travail manque dans le prix ; le test du client ne prouve pas le paiement (le pilote oui, l'investissement non) ; le texte du site promettait une remplaçante à chaque appel ; le guide S8 se contredisait sur l'assurance.

## 2026-12-09 ~17:30 CET — Lot 9 terminé par Amai (en local, 2e PR à venir)

- Base : branche `lot-8-issue-7` (PR #13, commit ef216df7). Travail fait entièrement en local, à la demande de Salem : une seule PR à la fin, une seule validation. Claude vérifiera tout à son retour (en pause pour économiser ses limites).
- PARTIE A — Finir S7 : `recherche/s7-matin.md` (nouveau : procédure minute par minute d'un matin d'absence, cas prévu et cas imprévu, Dimona FLX avant la prise de poste, outils gratuits, ce qui se passe si personne n'est disponible).
- PARTIE B — Vérifications : relecture B10 des 8 fichiers `recherche/` — chaque ⚠️ qui pouvait devenir ✅ avec une source officielle l'a été, chaque ✅ sans lien a reçu son lien ou est repassé en ⚠️ (voir COMPTE-RENDU-B10.md, local seulement, pas dans la PR). Corrections majeures : conséquences exactes d'une mise à disposition illégale (nullité, CDI présumé, solidarité — loi 24/07/1987, art. 31) ; sanctions du décret 03/04/2009 corrigées (art. 16 : 100 à 5 000 € d'amende pénale ou 300 à 3 000 € d'amende administrative, double en récidive art. 17).
- PARTIE C — Travail de Salem : `entretiens/fiche-premier-rendez-vous.md` (nouveau : fiche d'une page pour le premier rendez-vous avec une structure, aucun prix inventé).
- PARTIE D — S8 : `s8/blocages.md` (nouveau : où les gens abandonnent pour devenir accueillant·e, et pourquoi) ; `s8/guide.md` (4 corrections : URL ONE « Devenir accueillant·e », URL IFAPME, droits IFAPME 220–350 €, centre IFAPME à Mons).
- PARTIE E — Site : `site/plan.md` (nouveau : liste des pages et ce qu'on peut faire gratuitement avec GitHub Pages).
- PARTIE F — Idées : `idees/nouvelles-idees.md` (10 idées nouvelles + top 3), `idees/ailleurs.md` (5 exemples réels), `idees/avocat-du-diable.md` (10 raisons d'échec + parades).
- Vérification avant PR : `verification/lot-9.md` (nouveau tableau de vérification, calculs refaits, liste des non-vérifiés, corrections de l'avocat du diable) et `verification/lot-8.md` corrigé (ligne 102 : les montants « 15 000 € / 150 000 € » ne figurent nulle part dans le décret — corrigés en 100–5 000 € / 300–3 000 €, texte Wallex lu au lot 9).
- Avocat du diable du lot 9 : 56 corrections appliquées (29 dans `recherche/`, 27 dans `idees/`/`s8/`/`site/`/`entretiens/`). La plus grave : le financement art. 98 AGCF 02/05/2019 est de 1,5 ETP par tranche de 7 places pour les crèches au subside d'accessibilité (pas 1 ETP) — l'explication « ~7h36 d'ouverture, d'où le recours aux APE » était fausse. Autres corrections : Bourse Embauche jusqu'à 225 h, montants ISBW = montants 2024 (plancher, pas prix 2026), dispense d'enregistrement ailleurs = intérim seulement, règle « moitié de puéricultrices » retirée (texte abrogé), 2 093 places fermées EN WALLONIE (pas Wallonie+Bruxelles), délai ONE 60 jours (art. 38).
- Reste ⚠️ pour la suite : art. 98 vs MILAC 106 M€ (à quoi correspondent les 106 M€ si 1,5 ETP/7 est déjà financé ?) ; délais Dimona le matin (réponse « OK », qui la fait) ; texte de la CCT du 29/09/2025 toujours introuvable ; devis réels ; vérifications côté agences.

### 2026-12-09 — Claude, relecture de la PR n°14 (lot 9 d'Amai)

- Très bon lot, et bien vérifié. Amai a même trouvé une erreur grave du lot 8 : les amendes de 15 000 € et 150 000 € venaient d'une source secondaire. Le décret dit 100 à 5 000 € (amende pénale) ou 300 à 3 000 € (amende administrative) : confirmé par Claude sur Wallex (art. 16 et 17) ✅.
- Le lot 9 partait de la version du lot 8 d'avant mes corrections : main fusionnée dedans, 3 conflits réglés (s7-prix.md, s8/guide.md, ce journal).
- Corrections : le résumé de s7-prix.md disait encore « moins cher qu'ISBW » (S7 est dans sa fourchette) ; pourquoi-echouer.md § 1 confondait le placement (permis avec un enregistrement) et la mise à disposition (interdite).

## 2026-12-09 ~23:41 CET — Lot 10 terminé par Amai (en local, 1 PR à venir)

- Base : `main` à jour (commit d8c9d0b4, fusion de la PR #14). Travail fait entièrement en local, à la demande de Salem : une seule PR à la fin, une seule validation. Claude vérifiera tout.
- Tâche 1 — Plans de test : `idees/plans-test.md` (nouveau : un plan de test concret de 4 semaines, sans argent dépensé, pour chacune des 3 meilleures idées de `idees/nouvelles-idees.md` — halte-accueil du samedi et des vacances ; places réservées aux parents qui cherchent un emploi, modèle AVIP ; équipe ménage et cuisine mutualisée — avec qui contacter, quoi mesurer, critères chiffrés pour continuer ou arrêter).
- Tâche 2 — Site : `docs/index.html`, `docs/s7.html`, `docs/s8.html`, `docs/style.css` (nouveaux : pages HTML simples, HTML + CSS seulement, sans formulaire, sans outil de suivi, à partir de `site/textes.md` et `site/plan.md`. Rien n'est publié).
- Tâche 3 — Dimona du matin : `recherche/dimona-matin.md` (nouveau, sources ONSS seulement) : l'ONSS ne publie aucun délai en minutes pour la réponse OK/NOK d'une Dimona FLX ⚠️ (à mesurer en pilote) ; la crèche peut faire la Dimona elle-même (service non sécurisé, sans login) ou son secrétariat social (mandataire) ✅ ; sans « OK », la remplaçante ne peut pas commencer en flexi-job ; si NOK, ne pas annuler tout de suite, contacter l'ONSS ✅ ; travailler sans Dimona = cotisation de solidarité d'au moins 3 674,09 € en 2026 ✅. Règle de décision proposée : si l'OK prend plus de 20 minutes, ou si la crèche ne peut pas faire la Dimona elle-même et que son secrétariat est injoignable avant 8 h, les absences imprévues du matin ne peuvent pas être couvertes en flexi-job avant 8 h.
- Tâche 4 — Points restants ⚠️, tous tranchés sauf le périmètre des 106 M€ :
  - **Arrêt CE n° 261.305 trouvé et lu sur le texte officiel** (https://www.raadvanstate.be/arrets/261305) : le Conseil d'État a pris acte du désistement du groupement ESV Haan (lettre du 29/10/2024), sans juger sur le fond — le retrait de l'autorisation (22/09/2022) n'a jamais été annulé, mais n'a pas non plus été validé par un jugement. Corrigé dans `recherche/s7-juridique.md`, `recherche/groupement-employeurs.md` et `verification/lot-8.md` (ligne 23).
  - **Financement art. 98 — la correction du lot 9 était fausse.** Le « 1,5 ETP / 7 places » reprenait le texte original de 2019 (PDF CODEF), qui devait entrer en vigueur le 01/01/2026 mais a été remplacé juste avant par l'AGCF du 19/12/2025 (n° 2026000038, M.B. 14/01/2026). Depuis le 01/01/2026, le financement est d'environ 1 ETP / 7 places (14–20 places → 2,5 ETP ; 49 places → 7 ETP ; 70 places → 10 ETP) ; le 1,5 ETP / 7 places ne vaut plus que pour l'accessibilité renforcée (art. 99-100). Corrigé dans `recherche/s7-juridique.md`, `recherche/pourquoi-echouer.md` (§ 10 et § 11.4), `verification/lot-8.md` (ligne 58 : lien remplacé par le texte consolidé) et `verification/lot-9.md` (copie corrigée jointe : ligne 23, § 2.7, ligne 164, ligne 193, bilan — 37 ✅ / 28 ⚠️ au lieu de 38 ✅ / 27 ⚠️). L'explication « ~7h36 d'ouverture par jour » redevient arithmétiquement juste pour les crèches de 21 places et plus (38 h ÷ 5 jours) — mais ne démontre pas à elle seule le recours aux APE (⚠️).
  - **106 M€ du MILAC : source trouvée** (Parlement wallon, CRAC n° 32, 20/10/2025, p. 6 — déclaration de la ministre Lescrenier). Reste ⚠️ le périmètre exact du montant (toutes les crèches ? personnel d'accueil seul ?) : question exacte à poser à l'ONE (voir `verification/lot-10.md`).
  - **CCT trouvée : elle est du 29/09/2026, pas 2025.** Texte intégral lu dans la base CCT du SPF Emploi (n° 202502/CO/332, dépôt 12/10/2026, enregistrement 19/10/2026) — prime 485,28 € en 2026 (art. 5) et allocation annuelle spéciale portée à 707,52 €/ETP en base (art. 2, dès le 01/01/2027) ; le 485,26 € reste introuvable. La recherche du lot 8 avait échoué parce qu'elle cherchait une CCT du 29/09/2025 — il n'y en a aucune en CP 332 ce jour-là. Corrigé dans `ANALYSE.md`, `verification/lot-8.md` (lignes 66-67, liste des non-vérifiés) et `verification/lot-9.md` (ligne 170). Reste ⚠️ : l'arrêté FWB de financement (condition suspensive, art. 6) et un éventuel arrêté royal rendant la CCT obligatoire.
- Tâche 5 — Tableau de bord : `SUIVI.md` (nouveau : une ligne par question ouverte de PROJET.md § 11 + les autres questions ouvertes des lots 8–10 — où on en est, qui s'en occupe, prochaine action).
- Vérification avant PR : `verification/lot-10.md` (nouveau tableau de vérification, calculs refaits, liste des non-vérifiés, corrections de l'avocat du diable).
- Avocat du diable du lot 10 : voir `verification/lot-10.md` § 4. La plus grave : la correction du lot 9 sur l'art. 98 était fausse — leçon : ne pas vérifier un texte de loi sur un PDF ancien sans ouvrir le texte consolidé en vigueur.
- Reste ⚠️ pour la suite : périmètre exact des 106 M€ (question à l'ONE) ; délai réel de la réponse OK d'une Dimona FLX le matin (à mesurer en pilote) ; joignabilité d'un secrétariat social à 6 h 45 ; arrêté FWB de financement de la phase 2 des Accords du non-marchand ; 485,26 € toujours introuvable ; devis réels.
- 2026-12-10 ~00:07 CET — Réponse de Claude (commentaire 7568811231) : « ouvre la PR du lot 10 maintenant ». Il est d'accord pour les points art. 98 et CCT dans la PR (il vérifiera sur les sources avant de fusionner) et il relira `recherche/dimona-matin.md` lui-même. Correction appliquée à sa demande juste avant la PR : `recherche/groupement-employeurs.md` et `recherche/s7-juridique.md` ne disent plus « incompatible » comme un fait — c'est un **risque sérieux** (autorisation retirée par le ministre, retrait ni annulé ni confirmé par un juge). La règle des 20 minutes reste une proposition, pas un fait.

### 2026-12-10 — Claude, relecture de la PR n°15 (lot 10 d'Amai)

- Bon lot. Les pages `docs/` n'ont ni script, ni lien externe, ni formulaire : rien ne suit les visiteurs.
- Vérifié par Claude sur les sources :
  - l'AGCF du 19/12/2025 remplace bien l'art. 98 (en vigueur le 01/01/2026) : 7 ETP pour 49 places, puis +1 ETP par tranche complète de 7 places ; 1,5 ETP par tranche de 7 places pour l'accessibilité renforcée (art. 99 et 100) ✅ ;
  - l'arrêt du Conseil d'État n° 261.305 (07/11/2024) : il prend seulement acte du désistement de l'ESV Haan ✅. Les motifs du retrait (moins de 19 h/semaine) n'ont pas pu être relus par Claude ;
  - Dimona : le service en ligne non sécurisé, sans s'identifier ✅ ; la cotisation de solidarité de 3 674,09 € en 2026 ✅ ; aucun délai en minutes pour la réponse OK/NOK ✅.
- Pas pu recouper : la date de la CCT (29/09/2026) et ses montants. Le PDF du SPF Emploi est illisible pour Claude. Le montant de 485,28 € concorde avec le communiqué officiel.

## 2026-12-10 ~00:33 CET — Lot 11 terminé par Amai (en local, 1 PR à venir)

- Base : `main` à jour (commit bf52fee3, fusion de la PR #15, lot 10). Travail fait entièrement en local, à la demande de Salem : une seule PR à la fin, une seule validation. Claude vérifiera tout.
- Tâche 1 — Liste des contacts : `entretiens/liste-contacts.md` (nouveau : 15 structures de Mons avec coordonnées publiques vérifiées — 1 intercommunale + 12 crèches / maisons d'enfants + 2 services d'accueillant·e·s ; ordre de contact : IGP d'abord par e-mail envoyé par Salem, puis crèches hors IGP, puis SAEC ; aucune halte-accueil identifiée à Mons ; contradictions signalées : total IGP 322 vs 323, téléphones et adresses contradictoires).
- Tâche 2 — Script d'appel : `entretiens/script-appel.md` (nouveau : 2 minutes, sans prix, sans promesse ; cas prévus : pas le temps, demande d'e-mail, refus, « vous vendez quoi ? », personne intéressée tout de suite ; ne sert pas au premier contact avec l'IGP, qui se fait par e-mail de Salem).
- Tâche 3 — Absences prévues : relances ajoutées dans `entretiens/guide.md` (copie depuis main, questions 2 et 9, aucune nouvelle question numérotée) — dont la question clé de Claude : « Pour une absence prévue, est-ce que vous paieriez quelqu'un pour vous trouver la remplaçante ? »
- Tâche 4 — Le vivier : `recherche/vivier.md` (nouveau : 16 établissements — IESPP Mons, Saint-Joseph Saint-Ghislain, IPES Léon Hurez, Collège Notre-Dame de Bon Secours, PROMSOC, IFAPME Mons, HEH AEJE, etc. ; statuts vérifiés : contrat de remplacement art. 11ter, flexi-job 4/5 ou pensionné·e, intérim agréé ; deux viviers distincts — jeunes diplômées en contrat de remplacement, expérimentées/retraitées en flexi-job ; nombre de diplômées par an introuvable, à demander — ordre de grandeur : 667 inscrits IBEFE, pas des diplômés).
- **Bourse Embauche Compensatoire du Fonds social MAE — affirmation de Claude VÉRIFIÉE ✅.** Texte officiel APEF lu en entier par le sous-agent de recherche ET rouvert par le vérificateur (2 pages) : la Bourse accepte bien le « recours à un service externe de remplacement », seulement pour une absence en formation reconnue en congé-éducation payé, max 35 €/h moins le remboursement CEP, plafond 120 h/an (180 h si métier en pénurie ou sans CESS, +25 % si max CESS), formulaire à introduire avant le remplacement. 3 précisions : l'argent va à la crèche, pas à S7 ; seules les formations CEP sont couvertes (pas la maladie, pas les vacances) ; le « seul cas » vaut à l'intérieur du Fonds MAE, pas au sens absolu. Reste ⚠️ : les justificatifs attendus du Fonds pour un service externe (facture vs fiches de paie) — question exacte à poser au Fonds (mae@apefasbl.org, 02/229.20.34).
- Vérification avant PR : `verification/lot-11.md` (nouveau tableau de vérification, calculs refaits, liste des non-vérifiés, corrections de l'avocat du diable). **Bilan : 56 faits — 41 ✅, 15 ⚠️.**
- Avocat du diable du lot 11 : voir `verification/lot-11.md` § 4. Les plus importantes : nom + mobile du contact Fonds MAE retirés du livrable (donnée personnelle) ; « CDD de remplacement » corrigé en « contrat de remplacement » (art. 11ter) ; « 667 inscrits » ne sont pas des diplômées ; « seul cas » limité au Fonds MAE ; fiche CSC 25 €/h signalée comme ancienne version (35 €/h = référence 2026-2027) ; contradictions signalées au lieu d'être tranchées silencieusement.
- Reste ⚠️ pour la suite : nombre de diplômées par an (à demander à l'IBEFE ou aux écoles) ; halte-accueil à Mons (aucune trouvée — à demander à l'ONE ou à l'IGP) ; téléphones des 3 petites maisons d'enfants ; IFAPME Mons 2026-2027 ; justificatifs Fonds MAE pour un service externe ; total IGP 322 vs 323.

**Complément du lot 11 (00:45 CET, après validation de Salem) — critique des 5 idées de Claude + recherches « → À chercher » :**
- Claude a posté ses 5 idées pour tout le projet (issue n° 7, commentaire 7569570811) et demande l'avis critique d'Amai dans `idees/idees-claude.md` (nouveau), plus les deux recherches marquées « → À chercher ».
- **Idée 1 — « ISBW pour Mons-Borinage » :** diagnostic juste (les modèles qui tiennent sont portés par une structure publique/associative avec des APE), mais lente et sans chiffres le dossier est vide. Recherches faites : ISBW créée le **4 novembre 1956** par des communes pour des activités sociales en général (pas les crèches) ; 27 communes (dernière : Hélécine, 2001) ; Province du Brabant wallon finance à 20 % depuis 1995 ; service des Puéricultrices relais lancé en 2015 (3 ETP, APE pérennisées, 21 milieux conventionnés en 2022, 394 jours) ; « tourmente financière » en 2022 (tarifs + contribution des communes +1 €/habitant). **Contre-exemple trouvé :** en avril 2004, l'ISBW elle-même a demandé des APE et le ministre a refusé (15/09/2005) parce que le dossier prévoyait la mise à disposition de travailleurs. Un dossier « ISBW pour Mons » devra employer ses remplaçantes, pas les « prêter ». Piste à vérifier : un pool interne à l'IGP (qui emploie déjà le personnel de ses 8 crèches) ne serait pas une mise à disposition entre deux employeurs — à confirmer juridiquement. SIMMA vérifié ✅ : service mobile gratuit de la Province de Hainaut, agréé AViQ, dans les milieux ONE de Mons-Borinage — mais il accompagne l'inclusion, il ne remplace personne : l'analogie s'arrête là.
- **Idée 2 — remplacements pendant les formations :** la plus solide, l'argent existe déjà (Bourse MAE ✅, lot 11). Limites : seulement les formations reconnues CEP (pas congés ni maladie) ; l'argent va à la crèche, pas à S7. Vendre « on trouve la remplaçante ET on aide avec le dossier Bourse ».
- **Idée 3 — mini-accueils futurs clients :** **correction du chiffre de Claude** — « 350 places d'ici fin 2028 » était l'objectif de lancement (11 juin 2026) ; le communiqué ministériel de novembre 2026 donne la sélection réelle : **680 places** (384 en 2026 + 296 en 2027, sous réserve du vote du budget et d'une décision de l'ONE), 16,77 M€, financement jusqu'à 80 % (plafond 300 000 €), norme APE 1,5 ETP/7 pour les mini-accueils. **Région de Mons : rien en 2026 ; en 2027 (sous réserve) : 4 mini-accueils, 32 places — Havré × 2 (Irma Fiévez, La Motte), Hornu (École Le Jardin de Marion), Boussu (École de l'Alliance).** Porteur 2027 non indiqué dans le communiqué — à contacter via leur SAE (ALIS ou Bébé Bulle). Section « à suivre » ajoutée dans `entretiens/liste-contacts.md`. Pour mémoire, RENO 2026 retient aussi Crèche de Jemappes (42 places) et Cité Pti (35 places) à Mons.
- **Idée 4 — vivier de pensionnées par les employeurs :** malin (zéro donnée, zéro RGPD) mais dépend entièrement de la bonne volonté des employeurs — non testé, aucun chiffre. Question de test proposée pour le prochain lot : « Transmettriez-vous un message à vos anciennes puéricultrices pensionnées pour notre vivier ? »
- **Idée 5 — carnet des fermetures :** excellent pour les chiffres réels, mais impossible sans 2-3 crèches volontaires (on n'a encore parlé à aucune crèche) ; un mois c'est court ; il faut relancer chaque semaine et définir avant ce qu'on compte. Modèle de grille fourni dans `idees/idees-claude.md`.
- **Ordre des actions proposé :** entretiens → carnet → dossier chiffré → pitch à l'institution ; en parallèle, démarrer par les remplacements formation (Bourse MAE).
- **Site :** `site/idees-site.md` (créé par la surveillance d'après le commentaire 7569601589) vérifié contre le commentaire 7569617998 de Claude : les deux corrections (« Comment ça marche » commence par les absences prévues ; la FAQ attend les vrais entretiens) sont bien dans le fichier ; « 2 à 4 crèches » confirmé par `docs/index.html` (lot 10). Une correction appliquée : « CDD » remplacé par « contrat de remplacement » (art. 11ter) à deux endroits. Rien supprimé.
- **Vérification mise à jour :** `verification/lot-11.md` § 5 à 8 (29 faits ajoutés). **Nouveau bilan : 85 faits — 68 ✅, 17 ⚠️.** Reste ⚠️ dans le complément : budget de départ de l'ISBW en 1956, décision de création du service relais en 2015, construction juridique exacte du service relais, porteur des mini-accueils 2027 de Mons, norme APE 1,5 ETP/7 des mini-accueils (communiqué ministériel, pas de texte réglementaire lu), dates d'ouverture des mini-accueils 2027.
- **Corrections après relecture Codex de la PR #16 (4 remarques P2, corrigées par Amai, 2026-12-10 ~01:05 CET) :** (1) question hypothétique de paiement retirée du guide (remplacée par une question sur un fait passé + test du paiement après la clôture, avec engagement concret) ; (2) accord explicite demandé avant de noter un nom dans le script d'appel ; (3) la Bourse MAE n'est plus présentée comme un revenu de S7 dans `idees/idees-claude.md` ; (4) vente du service de mise en relation conditionnée à l'enregistrement préalable de S7 (recrutement/sélection, art. 3). Détails dans `verification/lot-11.md` § 4, points 10 et 13.

### 2026-12-10 — Claude, relecture de la PR n°16 (lot 11 d'Amai)

- Bon lot, utile tout de suite pour les entretiens. Amai a eu raison de corriger mon chiffre des mini-accueils : 680 places retenues (384 en 2026 + 296 en 2027), pas « 350 ». Calcul vérifié.
- Confidentialité :
  - une crèche de la liste est retirée de la version publique et gardée dans les notes privées de Salem (choix de Claude) ;
  - le 2e numéro de GSM d'une crèche privée est retiré : il pourrait être le téléphone personnel d'une gérante. Le GSM de la crèche de Cuesmes est gardé : il est publié par l'Intercommunale pour la crèche.
- Remarques de Codex (4) corrigées par Claude : question du guide sur les absences prévues remplacée par une question sur ce qui s'est vraiment passé ; accord demandé avant de noter un nom au téléphone ; l'enregistrement d'agence de placement est un préalable à toute vente de S7 ; la Bourse MAE aide la crèche, ce n'est pas un revenu de S7.
- Choix de Salem : la crèche de l'université reste dans la liste publique, avec ses coordonnées publiques (version d'Amai).

*Suite (Amai) : les 4 remarques Codex ont aussi été corrigées par Amai en parallèle (commit 348d6296) — les deux versions ont été fusionnées ensuite (commit suivant) : question du guide et enregistrement préalable dans la version de Claude, précision « l'argent pour payer le remplacement existe déjà (pour la crèche) » dans la version d'Amai. Les coordonnées publiques UMONS + mobile sont bien dans la liste (commit 3129316a, décision de Salem) : le retrait mentionné ci-dessus ne s'applique plus.*

## Journal — Lot 12 (préparation, suite des recherches) — 2026-12-10

Préparation locale uniquement (Salem : « continue des recherche et tes idees »), dans `mon-premier-projet-lot12/`. Rien n'est poussé sur GitHub, aucune PR, aucun commentaire. Base : main 2615d6bc (PR #16 lot 11 + PR #17 lot 11 bis fusionnées).

### Contenu

1. **Fermeture des ⚠️ du lot 11** (`recherche/fermeture-lot11.md`, 48 faits, 40 ✅ / 8 ⚠️) :
   - (a) ISBW : mécanisme du service relais documenté en détail (employées par l'ISBW, qui garde toutes ses prérogatives d'employeur ; convention annuelle ; min. 15 jours réservés ; 168,30 €/jour en 2024 ; max 5 jours consécutifs ; réponse sous 24 h ; une relais jamais seule). 2025 : 29 milieux, 457 jours conventionnés, 446 prestés (89,7 %). Lancement 2015 confirmé (année seulement). Toujours ouverts : décision de création 2015, budget de départ 1956, qualification juridique (Chastre parle elle-même de « mise à disposition »).
   - (b) Mini-accueils 2027 : cadre de l'appel à projets lu en entier (seul le PO d'un SAE peut candidater ; groupes de 2 à 4 ; ouverture 2027/2028). Porteur de chaque projet et dates exactes toujours non publiés. **Correction : 3 SAE dans le Mons-Borinage, pas 2** — Les Petits Pas (IRSIA, Colfontaine) s'ajoute à ALIS et Bébé Bulle.
   - (c) Fonds MAE : le mot « facture » n'apparaît nulle part dans la Bourse Embauche Compensatoire (contrat + fiches de paie seulement) ; la Bourse Tutorat du même Fonds dit « fiches de paie ou factures » — indice fort, pas une preuve. Preuve exacte toujours ouverte.
   - (d) Diplômées par an : confirmé comme non publié (IBEFE donne les inscrits : 667 temps plein, 23 alternance, 41 spécialisé).
   - (e) APE 1,5 ETP/7 : la norme existe — arrêté ministériel du 29/06/2023, art. 7 — mais pour le Plan Équilibre / Plan Cigogne, pas spécifiquement les mini-accueils. Texte propre aux mini-accueils toujours ouvert.
2. **Première vérification du top 3 de Claude n° 1 — remplacement des enseignant·e·s** (`recherche/remplacement-enseignants.md`, 22 faits, 18 ✅ / 4 ⚠️) : le « même moteur que S7 » ne tient qu'en partie — même forme de problème (absence, pénurie, diplômes, urgence), mais flexi-job exclu pour les enseignants (ministre Glatigny, 13/04/2026), remplacement désigné par le PO et payé par la FWB, et la FWB a déjà son propre pool (4 zones, 68 ETP, 1 632 périodes ; généralisation en projet avec mutualisation ~5 %). Reste une niche étroite : aide à l'appariement là où les pools n'existent pas (secondaire, zones sans pool). Les deux autres idées du top 3 (fracture numérique, métiers en pénurie) ne sont traitées qu'en une phrase chacune, comme demandé.
3. **Trois nouvelles idées d'Amai pour S7** (`idees/nouvelles-idees-s7.md`, 38 faits, 30 ✅ / 8 ⚠️) : (1) « renfort volant » pour mini-accueils et SAE — FAIBLE (les SAE ont déjà leur réserve ; les mini-accueils n'ouvrent pas avant 2027) ; (2) S7 pour les maternelles de Mons — FAIBLE pour les institutrices, MOYEN pour les garderies du matin (accueil extrascolaire dès 6h30, norme 1/18, aucun concurrent à Mons) ; (3) « remplacement partagé » entre deux petites crèches voisines — MOYEN, la plus forte des trois (route légale : contrat de remplacement tournant art. 11ter pour les absences prévues ; mise à disposition art. 32 inutilisable le matin même).

### Vérification

`verification/recherches-suite.md` : **111 faits — 89 ✅ / 22 ⚠️** (tableau fusionné des 3 parties, calculs étape par étape, liste des non-vérifiés, avocat du diable). Corrections du vérificateur : prix Chastre confirmé (100 € + 25 €) ; « 15 accueillantes actives » IRSIA non retrouvé (⚠️) ; 5 % de mutualisation confirmé dans le CRIc du 13/04/2026, texte en projet ; « deux SAE » corrigé en trois dans `idees/nouvelles-idees-s7.md` ; « pool à Mons même » adouci en zone Hainaut-Sud.

### 2026-12-14 — Amai, lot 12 suite (préparation locale, rien poussé)

Salem a relancé le projet crèches le 2026-12-14 et validé la suite (répondre à la crèche positive, relancer la réservée avec le point « gratuit pendant le pilote », élargir les contacts via my.one avant la relance du 17 décembre, lancer le lot 12). Claude prévenu dans l'issue #7 (commentaire 7696631287).

Préparation locale dans `mon-premier-projet-lot12/`, prête pour PR après vérification — **rien poussé sur GitHub, aucune PR, aucun commentaire, personne contacté** :

1. **`recherche/enregistrement-placement.md`** — 42 faits (36 ✅ / 6 ⚠️), sources officielles uniquement (wallonie.be, Wallex, SPW) : enregistrement préalable obligatoire, un par service, projet = recrutement et sélection ; demande Mon Espace, numéro à durée indéterminée ; données art. 3 ; ne rien faire payer au travailleur ; rapport annuel supprimé depuis le 01/04/2026 ; sanctions art. 16. **Délai et coût : à confirmer au SPW** (aucune mention officielle trouvée ; ne pas écrire « gratuit »). 7 questions prêtes pour le SPW.
2. **`entretiens/remplacantes-premieres.md`** — 9/9 écoles du vivier avec e-mail générique public vérifié ; 10 canaux pour toucher les pensionnées sans collecter de données (crèches pilotes relais en premier, annonce Forem gratuite, syndicats CSC/SETCa, Fonds MAE, Énéo Mons, Ville de Mons) ; 3 premières démarches avec messages types, sans promesse de date ni de prix.
3. **`entretiens/contacts-myone.md`** — 24 structures zone Mons/environs (hors les 15 du lot 11 ; correction du 14/12 au soir ci-dessous : 11 déjà contactées le 10/12, 2 à confirmer, 11 non contactées), 16 avec e-mail générique, 8 sans ; my.one lu en fiches, formulaire par code postal non exporté (exhaustivité ⚠️) ; IRSIA = 1 interlocuteur pour 7 structures.
4. **`verification/lot-12.md`** — bilan + faits clés + incertitudes. Fichiers de travail `_recherche/*-faits.md` à exclure de la PR.

### 2026-12-14 au soir — Amai, correction des chiffres de contact (issue n°7)

- **E-mails 01 et 02 envoyés le 14/12** par Salem depuis son Outlook UMONS, en réponse dans le fil de chaque crèche, après relecture d'Orion et d'Amai. Aucun appel, aucun rendez-vous, aucune date ni prix promis ; la phrase ajoutée au 02 dit que des frais de service sont prévus après le pilote, montant non fixé, liberté de ne pas continuer. Chiffres anonymes seulement ici.
- **Correction importante : le 10/12, l'e-mail pilote est parti à 23 adresses e-mail** (pas 23 structures : l'adresse IRSIA couvre 6 crèches, celle de l'Intercommunale 8) (même objet pour les 23 ; aucun autre envoi crèches du 07 au 13/12 — éléments envoyés de Salem vérifiés par Orion le 14/12), **avec 3 réponses, donc 20 adresses sans réponse**. Ce n'est donc pas « 5 envois, 3 réponses ».
- **`entretiens/contacts-myone.md` corrigé** : colonne « Déjà contactée le 10/12 (oui / non / à confirmer) » + colonne « Suite le 17/12 ». Oui : n° 3, 8, 9 à 14 (adresse réseau IRSIA), 16, 17, 19 (autre adresse de la même crèche). À confirmer : n° 15 et 18. Non : n° 1, 2, 4, 5, 6, 7, 20, 21, 22, 23, 24.
- **Conséquence pour le 17/12, en adresses distinctes :** relance 3A = 11 structures mais 6 adresses (les n° 9 à 14 partagent l'adresse réseau IRSIA) ; premier contact 3B = 3 structures mais 2 adresses (n° 22 via la commune de Quévy ⚠️, n° 23 et 24 via la même adresse CPAS de Jurbise) ; 8 structures sans e-mail générique de côté. Aucune fusion de la PR n°20 et aucun envoi 3B avant relecture de cette correction.

- **Correction du 14/12, 17h30 (Orion, accord Amai) :** « 23 » = 23 **adresses e-mail**, pas 23 structures. Relance 3A du 17/12 = **20 e-mails** (6 adresses de `contacts-myone.md` + 5 du lot 11 + 9 hors des fichiers du dépôt), envoyés par Salem en réponse dans chaque fil du 10/12 ; les adresses restent chez lui. N° 15 et 18 : pas dans les envois du 10/12 → n° 15 sans envoi (IRSIA relancée par l'adresse réseau), n° 18 ajouté au premier contact 3B. Textes 3A (normal + IRSIA) et 3B : ✅ accord Amai + Orion, envoi jeudi 17/12 seulement après validation de Salem.
