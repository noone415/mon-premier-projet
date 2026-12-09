# Pourquoi notre projet pourrait échouer — et comment l'éviter

> Recherche d'Amai (Muse), lot 4, issue #7. Rédigé le 2026-12-09. **Mis à jour le 2026-12-09 (lot 5 : section 10, MILAC et 74 M€ ; prime en section 5 ; relu par Claude ; lot 6 : section 11, avocat du diable sur S7).**
> C'est l'avocat du diable. Chaque raison est la plus probable, pas la plus gentille.
> Légende : ✅ vérifié · ⚠️ à confirmer. Les faits cités viennent de `CRECHES.md` et `ANALYSE.md`, sauf mention contraire.

## 1. On construit ce que les crèches n'ont pas demandé

**Le risque.** On passe des mois à construire un site, un guide, une carte — et quand on va voir les crèches de Mons, elles disent : « ce n'est pas ça, notre problème ». C'est l'échec le plus classique des projets qui partent d'une idée au lieu de partir d'un entretien.

**Comment l'éviter.** Ne rien construire avant 3 à 5 entretiens réels. Salem envoie l'e-mail à Gabrielle Passelecq, puis on va voir un service d'accueillant·e·s, une crèche privée, la commune ou le CPAS (voir `ANALYSE.md`, étape 1). Le premier module payant se choisit **après** les réponses, pas avant. Signe d'alerte : si on se met à coder avant d'avoir parlé à une seule crèche, on est déjà en train d'échouer.

## 2. S7 est illégal, ou demande un agrément qu'on n'a pas

**Le risque.** Proposer des remplaçant·e·s aux crèches, c'est mettre des personnes à disposition d'un employeur. En Wallonie, ça peut demander un agrément d'agence d'intérim ou de placement ⚠️ (voir `ANALYSE.md`, §6). Si on lance S7 sans le vérifier, on peut se faire interdire — et perdre la confiance des crèches du jour au lendemain.

**Comment l'éviter.** C'est le lot 3 (`recherche/s7-juridique.md`) : vérifier **avant** de construire, sur wallonie.be, emploi.belgique.be et one.be, qui peut être l'employeur (la crèche, une agence, un groupement d'employeurs). Ne jamais mettre une personne dans une crèche sans savoir qui l'emploie, qui l'assure, et qui vérifie son diplôme et son extrait de casier. Signe d'alerte : si on ne sait pas répondre à « qui est l'employeur ? », on ne lance pas S7.

## 3. Il n'y a pas de remplaçant·e·s à trouver

**Le risque.** S7 suppose qu'il existe des personnes qualifiées, disponibles, qui veulent faire des remplacements. En pleine pénurie, c'est le point faible : « Accueillant / Accueillante d'enfant » est un métier en pénurie en Wallonie en 2026 ✅ (Forem). Si le pool est vide, les crèches réservent, personne ne vient, et elles ne reviennent jamais.

**Comment l'éviter.** Ne pas lancer S7 seul : le lancer avec S8. Les personnes formées grâce à S8 (devenir accueillant·e) peuvent aussi faire des remplacements. Aller chercher hors du circuit : des personnes qualifiées qui ont quitté le métier, des temps partiels qui veulent plus d'heures ⚠️ (voir `ANALYSE.md`, désaccords S7). Commencer avec 5 remplaçant·e·s vérifié·e·s à Mons, pas avec une promesse de 50. Signe d'alerte : si on a plus de crèches inscrites que de remplaçant·e·s disponibles, on arrête de vendre.

## 4. Les crèches n'ont pas d'argent pour payer

**Le risque.** Les crèches en difficulté ont peu d'argent — c'est écrit dans `ANALYSE.md` pour S3, et c'est vrai pour S7 aussi. Les subsides de fonctionnement ne sont pas indexés, les crèches à tarif libre ont perdu 23,3 % de leur capacité entre 2019 et 2025 ✅ (communiqué Lescrenier, 21/11/2026). Si notre abonnement est trop cher, personne ne paie. Si on le donne gratuitement, on n'a pas d'entreprise.

**Comment l'éviter.** Ne pas fixer de prix avant les entretiens : demander aux crèches ce qu'elles paieraient, et pour quoi. Chercher qui paie vraiment : la crèche, la commune, le Forem, un service d'accueillant·e·s — pas forcément la même personne que l'utilisateur. Prévoir un prix « pilote » clair, limité dans le temps, et écrit noir sur blanc (pas de « gratuit » vague, qui a déjà failli entrer dans l'e-mail à Gabrielle Passelecq). Signe d'alerte : si aucune crèche ne dit « oui, je paierais pour ça » avant qu'on construise, on ne construit pas.

## 5. L'État ou l'ONE fait déjà mieux, ou nous double

**Le risque.** My.ONE centralise déjà la pré-demande depuis février 2025 ✅. Le lokaal loket existe en Flandre ✅. L'État finance déjà les postes (aides APE) et les salaires (prime de 485,28 € brut par ETP en 2026, selon le communiqué officiel — voir `ANALYSE.md`) ✅. Si l'ONE ou la Wallonie lance demain un outil de remplacement ou un guide des dossiers, on est morts — et on aura construit un doublon.

**Comment l'éviter.** Ne jamais construire ce que l'État fait déjà. Notre place, c'est ce que l'État ne fait pas : trouver les personnes, remplacer les absent·e·s, aider à monter un dossier concret à Mons. Rester en contact avec l'ONE et les communes, et être prêt à devenir leur prestataire plutôt que leur concurrent. Signe d'alerte : si un outil officiel fait la même chose que nous, on arrête de le faire et on se branche dessus.

## 6. Une fuite de données d'enfants, et la confiance est morte

**Le risque.** On travaille avec des enfants de 0 à 3 ans, des femmes enceintes, des familles. Une seule fuite — un nom, une adresse, une liste d'attente qui circule — et plus aucune crèche, aucun parent, aucune administration ne nous fera confiance. C'est notre 5e critère (confiance et loi), et c'est le plus fragile.

**Comment l'éviter.** Ne pas collecter de données d'enfants au début. Pas de liste d'attente nominative, pas de dossier d'enfant sur notre site. S9 (liste transparente) reste « plus tard, peut-être avec l'ONE » pour cette raison. Anonymiser tout ce qu'on mesure pour les communes. Faire vérifier le RGPD avant chaque nouvelle collecte. Signe d'alerte : si on se dit « on verra le RGPD plus tard », on est déjà en danger.

## 7. On promet des places qu'on ne crée pas

**Le risque.** Notre slogan, notre site, nos e-mails disent « on crée des places ». Mais une place, ça se crée avec un bâtiment, une autorisation de l'ONE, du personnel, et des mois de dossiers. Si après 6 mois aucune place n'a été créée à Mons, les crèches, les communes et Salem auront l'impression d'avoir été trompés — même si notre guide était bon.

**Comment l'éviter.** Ne promettre que ce qu'on contrôle : « on aide à monter le dossier », « on aide à trouver des remplaçant·e·s », pas « on crée des places ». Mesurer et publier des chiffres honnêtes : nombre de dossiers aidés, nombre de remplacements réussis, nombre de personnes formées — pas « places créées » tant qu'elles ne sont pas ouvertes. Signe d'alerte : si notre page d'accueil promet plus que notre premier module ne peut livrer, on la réécrit.

## 8. Tout repose sur Salem, et Salem n'a pas le temps

**Le risque.** Au début, c'est Salem qui appelle, rencontre et rassure — c'est écrit dans l'issue #7, et c'est vrai. Mais Salem a aussi une vie, un travail, et d'autres projets. Si tout passe par lui, le projet s'arrête dès qu'il est occupé une semaine. Et si c'est lui qui envoie tous les e-mails, on ne peut pas grandir au-delà de Mons.

**Comment l'éviter.** Dès le début, écrire ce que Salem fait et ce qu'il ne fait plus : un script d'appel, un e-mail type, une page qui explique le projet sans lui. Former une deuxième personne de confiance à Mons le plus vite possible (une directrice de crèche partenaire, par exemple). Ne pas faire dépendre le produit d'une seule personne. Signe d'alerte : si Salem est le seul à pouvoir parler aux crèches après 3 mois, on a échoué à rendre le projet autonome.

## 9. Trop grand, trop vite : 6 espaces, 15 solutions, tout en même temps

**Le risque.** L'issue #7 propose 6 espaces, 15 solutions (S1 à S15), des parents, des employeurs, un tableau de bord pour la Région. C'est trop. On va tout commencer, rien finir, et au bout de 2 semaines on n'aura ni un module qui marche, ni un client qui paie. C'est le risque que Claude lui-même nomme (« Trop grand »), mais sa proposition reste trop grande.

**Comment l'éviter.** Un espace à la fois, un module à la fois. D'abord les entretiens, puis **un** premier module payant (S7 ou S8, les entretiens trancheront), testé avec 1 à 3 partenaires à Mons. Les espaces Communes, Parents, Employeurs et Tableau de bord attendent les mois 3 à 12, pas les semaines 1 à 2. Dire non, par écrit, à tout ce qui n'est pas le premier module. Signe d'alerte : si notre liste de tâches de la semaine a plus de 3 priorités, on en a trop. **→ Décision de Claude (issue n°7) : accepté. On fait un espace et un module à la fois.**

## 10. L'argent public change, et le projet meurt avec lui

**Le risque.** Notre modèle dépend de l'État : RENO, mini-accueils, Plan Cigogne, aides APE. Mais l'argent public change vite. En Fédération Wallonie-Bruxelles, le gouvernement a annoncé **74 millions d'euros d'économies** dans la petite enfance (conclave budgétaire d'octobre 2025, budget 2026), dont le **gel du système MILAC** (la norme de 1,5 puéricultrice pour 7 enfants). Plusieurs sources concordent (voir ci-dessous) : ce n'est plus une rumeur. Mais le chiffre de 74 M€ n'a pas encore été lu dans un document budgétaire officiel ⚠️. Les subsides des crèches subventionnées ne sont pas indexés. Si la Wallonie coupe demain, nos clients n'ont plus d'argent — et nous non plus.

**Ce qu'on sait exactement (lot 5, compte rendu relu par Claude le 2026-12-09) :**
- **74 millions d'euros d'économies**, sur un budget annuel de la petite enfance de 719 millions d'euros (soit un effort de 10 %) : c'est le chiffre donné par la **RTBF** après le **conclave budgétaire de la Fédération Wallonie-Bruxelles (octobre 2025)**. ⚠️
  - Un député (M. Jori Dupont, PTB) l'a cité en commission du Parlement wallon le 20 octobre 2025.
  - Mais le compte rendu officiel le reprend comme une citation de la RTBF, pas comme un chiffre du gouvernement.
  Source : Parlement wallon, CRAC n° 32, commission du Tourisme, 20 octobre 2025 (question de M. Jori Dupont à la ministre Lescrenier) — http://nautilus.parlement-wallon.be/Archives/2025_2026/CRAC/crac32.pdf
- **MILAC :** c'est la réforme de 2019 des milieux d'accueil, dont l'élément central est le financement de la norme d'encadrement de **1,5 ETP pour 7 enfants** (contre 1 aujourd'hui). La ministre Lescrenier a dit en commission, le 20 octobre 2025 : « la norme de 1,5 ETP pour sept enfants reste effectivement une norme guide, mais j'ai toujours indiqué que nous n'avions pas les **106 millions d'euros** nécessaires pour la mettre en œuvre ». Autrement dit : la norme existe sur le papier, mais elle ne sera pas financée. ✅
  Source : même CRAC n° 32, p. 6 (citation vérifiée par Claude). Le mot « MILAC » n'apparaît pas dans le compte rendu : le lien entre la norme de 1,5 ETP et la réforme MILAC vient du MR (ci-dessous) et de l'UVCW.
- Le parti MR (majorité gouvernementale) écrit noir sur blanc : « Poursuite du Plan Cigogne, équilibre budgétaire maintenu, **abandon du dispositif MILAC**, optimisation et digitalisation. **Économie de 74 millions €**. » ⚠️ C'est une source politique (le parti au gouvernement), pas un texte officiel — le mot « abandon » est celui du MR ; la ministre, elle, parle d'un gel / d'une non-mise en œuvre.
  Source : MR, « Conclave budgétaire 2026 (-2029) en Fédération Wallonie-Bruxelles », 10 octobre 2025 — https://www.mr.be/actu/nos-positions-3/conclave-budgetaire-2026-2029-en-federation-wallonie-bruxelles-un-travail-de-fond-responsable-et-indispensable-sur-toute-la-legislature-1610
- **Détail des économies** (FAR.be, 12 décembre 2025) : 8 millions d'euros via la **non-indexation des subsides de l'ONE** aux opérateurs, 3 millions d'euros de **dépenses informatiques** en 2026 (9 millions en 2027), et le **gel de MILAC** (coût estimé à 106 millions d'euros). ⚠️ (source de presse, non relue par Claude)
  Source : FAR.be, 12/12/2025.
- La **CSC** (novembre 2025) parle d'une coupe de **plus de 4 %** du budget de la petite enfance. ⚠️ (source syndicale, non relue par Claude)
  - ⚠️ Ce chiffre ne concorde pas avec les « 10 % » de la RTBF.
  - Les deux chiffres ne mesurent peut-être pas la même chose : une partie des économies (comme MILAC) porte sur des dépenses prévues, mais pas encore faites. À clarifier.
- Une députée (Mme Pécriaux) a cité en commission l'annonce d'une **réduction de 3 millions d'euros des moyens informatiques de l'ONE**, faite à la conférence de presse du conclave. La ministre a répondu que « le cadastre des infrastructures d'accueil n'est pas remis en cause » : l'outil fonctionne via le portail Pro.ONE.be. ✅
  Source : CRAC n° 32, 20 octobre 2025 (vérifié par Claude).
- ⚠️ **Ce qui reste à vérifier :** le détail exact des 74 millions d'euros dans les documents budgétaires eux-mêmes (exposé général du budget 2026, décret budgétaire du 17 décembre 2025, doc. 184 du Parlement de la FWB). Le chiffre de 74 M€ vient des annonces du conclave, relayées par la majorité et par la presse, pas d'une ligne unique du budget.
- **Correction d'une erreur de la version précédente :** ce fichier disait que « le décret-programme de juin 2026 acte 74 millions d'euros de coupes ». Les sources trouvées situent ces économies au **conclave budgétaire d'octobre 2025** (budget 2026, voté en décembre 2025 ⚠️), pas dans un décret-programme de juin 2026.

**Comment l'éviter.** Avoir aussi des clients privés, comme le dit Claude dans l'issue #7 : crèches privées, employeurs. Ne pas mettre tous nos revenus sur un seul dispositif (RENO, par exemple : aucun appel n'est ouvert pour l'instant, et la fenêtre 2027 n'est pas confirmée ⚠️). Suivre les budgets publics comme on suit un client : chaque année, vérifier ce qui change, et adapter le guide. Signe d'alerte : si plus de 80 % de nos revenus prévus viennent d'une seule aide publique, on est en danger.

---

## 11. S7 : le piège des visages inconnus et des flexi-jobs (avocat du diable, lot 6)

**Le risque.** S7 n'est interdit par aucun texte, mais il se heurte à six risques sérieux : il contredit le principe de continuité des visages, les syndicats s'opposent aux flexi-jobs, le terrain a déjà inventé des solutions internes, les règles ONE rendent chaque remplacement lourd à organiser, il risque de servir à boucher un manque permanent de personnel, et la marge économique est mince.

### 11.1. Les bébés ont besoin de visages connus

- Le **Code de qualité de l'accueil** (arrêté du Gouvernement de la Communauté française du 17/12/2003, cadre imposé par l'ONE à tous les milieux d'accueil) exige la continuité et la qualité de la relation : art. 3 (« le milieu d'accueil veille à la qualité de la relation des accueillant(e)s avec l'enfant »), art. 6 (organiser les groupes pour établir « une relation de qualité avec l'accueillant(e) »), art. 13 (encadrement par du personnel qualifié), art. 20 (chaque crèche doit avoir un **projet d'accueil** écrit, qui indique la composition de l'équipe et le taux d'encadrement). ✅ (texte lu par Amai) ⚠️ Lien à remplacer par le texte officiel : le 2026-12-09, la copie ci-dessous ne s'ouvre pas (erreur de certificat).
  Source : http://www.promemploi.be/wp-content/uploads/2024/08/2003-12-17-Arrete-Gvnmt-FWB-Code-De-Qualite-de-lAccueil-modifie-le-27-mai-2022.pdf
- La pratique dominante, c'est la **« puéricultrice de référence »** : « Plus il est jeune, plus le bébé a besoin pour tisser ce lien, que le nombre d'adultes qui prend soin de lui soit restreint. […] c'est la notion de puéricultrice de référence. » (projet d'accueil d'une crèche communale, Woluwe-Saint-Pierre). « Depuis septembre 2012, une seule puéricultrice suit le groupe d'enfants dont elle s'est occupée toute l'année. » (projet d'accueil « Les Canailloux », crèche de l'IRSIA à Quiévrain, près de Mons). « S'assurer de la sécurité psychique des enfants (limiter le nombre d'intervenants extérieurs). » (projet d'accueil « Les P'tits Modèles », Court-Saint-Étienne). ✅ (projets d'accueil validés par l'ONE, publiés sur my.one.be)
- L'étude du **RIEPP** « La crise de l'emploi dans le secteur de l'accueil de la petite enfance » (juin 2025, basée sur des interviews d'une trentaine de professionnelles de cinq milieux d'accueil) : « le turn-over du personnel […] peut être un facteur fragilisant, alors qu'à cette période de leur vie les enfants ont besoin d'un environnement stable » (théories de l'attachement de Winnicott et Bowlby). Pour les parents : « La relation de confiance parent-professionnel·le·s peut se détériorer ou même avoir du mal à se créer dans un contexte tel que celui-ci et causer du stress tant aux parents qu'aux puéricultrices et puériculteurs, et donc aux enfants. » Recommandation : « mutualiser les ressources humaines sur un territoire donné […] afin de constituer une équipe stable de puériculteurs et puéricultrices "volant·e·s" ou "relais" » — c'est-à-dire des remplaçantes **connues et stables**, pas des inconnues différentes à chaque fois. ✅
  Source : https://riepp.be/wp-content/uploads/2025/08/etude-1-2025-du-RIEPP-crise-emploi-petite-enfance-def.pdf
- **Nuance honnête :** le Code de qualité **n'interdit pas** les remplaçantes et ne fixe pas de nombre maximum d'adultes différents. Le risque est donc qualitatif et réputationnel, pas une interdiction formelle : une crèche qui fait venir une inconnue différente chaque jour peut se voir reprocher, par l'ONE, par les parents ou en évaluation qualité, de ne pas respecter la continuité et la relation de confiance.
- **Conséquence pour S7 :** le modèle « une remplaçante différente à chaque fois » est le pire des cas. Un petit vivier de remplaçantes **connues et récurrentes par crèche** (comme les relais de l'ISBW, avec journée de familiarisation) serait nettement plus défendable.

### 11.2. Les syndicats s'opposent aux flexi-jobs — et peuvent faire exclure le secteur

- **FGTB** (brochure « Flexi Jobs », novembre 2026) : « La FGTB s'oppose, par principe, au système des flexi-jobs. […] Il s'agit d'un statut extrêmement précaire qui ne garantit au travailleur aucun nombre d'heures de travail fixé contractuellement. Le contrat-cadre […] est une sorte de "contrat zéro heure" ou de "contrat sur appel". » La FGTB cite la Cour des comptes (2019) : un tiers des flexi-jobs remplaçait un emploi régulier. Proposition : « Les secteurs doivent avoir la possibilité de limiter le recrutement de flexi-jobbers à des situations spécifiques ou de les interdire purement et simplement. » ✅
  Sources : https://www.fgtbbruxelles.be/wp-content/uploads/2026/11/20261110-Brochure-FGTB-flexi-jobs.pdf ; https://fgtb.be/presse/extension-des-flexi-jobs-extinction-de-lemploi-regulier (« L'extension des flexi-jobs ne répondra pas à la pénurie de main d'œuvre dans l'enseignement ou le secteur de la petite enfance, qui requièrent un personnel dûment formé. »)
- **CSC** : « La CSC s'oppose fermement à cette évolution, tant pour préserver la qualité de l'emploi que pour garantir le financement de notre sécurité sociale. » / « Certaines entreprises fonctionnent désormais presque exclusivement grâce aux flexi-jobistes. Cette évolution est préoccupante et témoigne d'une tendance à la précarisation du marché du travail. » La CSC relaie aussi l'avis très critique du Conseil d'État (avis 78.901/16 du 25 mars 2026) sur la généralisation : risque d'inégalité structurelle entre travailleurs pour un même travail, puisque le flexi-jobber ne paie ni cotisations sociales ni impôts sur ce revenu. ⚠️ (cité par des sites tiers, pas lu sur un site de la CSC)
  Sources : https://peoplesphere.be/fr/la-csc-sinquiete-du-nombre-demployeurs-recourant-exclusivement-a-des-flexi-jobs/ ; https://www.ensemble.be/flexi-jobs-la-sourde-oreille/
- **CGSLB :** critique, mais pas de position spécifique « crèches » trouvée. Dépliant de 2017 (Horeca) : le flexi-job « n'est pas soumis aux barèmes du secteur […] organise un dumping social en Belgique ». Plus récemment, la CGSLB demande des « ratios sociaux relatifs au travail précaire » et que les partenaires sociaux sectoriels définissent une limite de travail précaire visant notamment les flexi-jobs. ⚠️ Aucune position publique de la CGSLB spécifiquement sur les flexi-jobs en crèche n'a été trouvée.
- **UVCW (communes) :** favorable mais encadré. Consultée par la ministre de l'Enfance sur les flexi-jobs dans la petite enfance et l'accueil temps libre relevant des pouvoirs locaux, l'UVCW « a réaffirmé, par un courrier du 10 septembre 2026, son soutien au maintien de l'ouverture du dispositif, qu'elle assortit de garanties et d'une exigence d'évaluation ». ✅
  Source : https://www.uvcw.be/tag-emploi,tag-code-de-la-democratie-locale-et-de-la-decentralisation-cdld-,tag-syndicat/liste
- **La ministre de l'Enfance** (communiqué du 30/09/2026, sur l'accueil temps libre, pas sur les crèches 0-3) : « Ma priorité reste l'emploi stable, qualifié et de qualité. Les flexi-jobs ne doivent ni s'y substituer, ni devenir une réponse structurelle aux besoins du secteur. » / « Le recours aux flexi-jobs devra rester limité et répondre à des besoins ponctuels, dans le respect des qualifications et compétences nécessaires. » Évaluation prévue dans les 10 mois de la mise en œuvre. ✅
  Source : https://lescrenier.cfwb.be/home/communiques-de-presse/presses/flexi-jobs-dans-l-atl-eviter-les-ruptures-d-accueil-pour-les-familles.html
- **FILE / FIMS / ONE :** aucune position publique trouvée sur les flexi-jobs en crèche. ⚠️ À demander directement aux fédérations.
- **Conséquence pour S7 :** la CP 332 peut demander l'exclusion des flexi-jobs ou un plafond (demande avant le 30 septembre, effet au 1er janvier suivant — voir `recherche/flexi-jobs.md`). **C'est la vérification juridique n° 1 avant de lancer S7 :** vérifier l'arrêté royal en vigueur et la position de la CP 332 pour 2027. Et S7 doit se présenter comme un complément ponctuel, jamais comme un remplacement de l'emploi stable.

### 11.3. Le terrain a déjà inventé la solution, en interne

- Quand il n'y a pas de remplaçant : **surcharge et heures sup'** (« Les travailleurs regrettent aussi les remplacements qui ne sont pas effectués, ce qui entraîne une surcharge de travail », Antenne Centre, 12/12/2025) ; **parents invités à récupérer leur enfant plus tôt** (RIEPP) ; **réduction des horaires d'ouverture** (à La Louvière, les crèches ferment à 18 h au lieu de 18 h 30 et ajoutent quatre semaines de fermeture par an, faute de moyens et de personnel — question parlementaire, Parlement de la FWB, compte rendu n° 71, séance du 14/04/2026) ; **fermeture pure et simple** (à Jette, une crèche a fermé temporairement du jour au lendemain le 25/11/2026, laissant 47 enfants sans accueil, après plusieurs mois de difficultés liées à l'absence prolongée de la directrice). ⚠️ (en partie de la presse ; pour La Louvière, compte rendu officiel du Parlement de la FWB, lien à ajouter)
- La solution préférée du terrain, ce sont des **« volantes » internes et connues** :
  - **La Louvière (octobre 2023) :** l'accord de fin de grève prévoit « de renforcer les équipes par 2,3 équivalents temps plein et donc la création d'une équipe volante » (coût 80 à 90 000 € pour la Ville). La solution négociée avec le syndicat CGSP, c'est une équipe volante **interne et stable**, pas un prestataire externe. ⚠️ (presse, à confirmer)
  - **IRSIA (Quiévrain, tout près de Mons) :** « Toutes les crèches de l'IRSIA bénéficient d'un service de 5 puéricultrices supplémentaires qui peuvent venir renforcer l'équipe de base en cas d'absences. […] Elles sont également intégrées dans le programme de formation continue […] et participent à des réunions d'équipe tous les 3 mois. » ✅ (projet d'accueil de 2012, my.one.be)
  - **Réserves de recrutement :** plusieurs communes disent constituer une « réserve de recrutement pour remplacer les travailleuses absentes » (ex. La Louvière, octobre 2023). ✅
- **Un concurrent direct existe déjà : Accueil Assistance (Promemploi, province de Luxembourg ; ⚠️ on ne sait pas s'il vient jusqu'à Mons).** Il fait déjà exactement du remplacement en crèche : « "Accueil Assistance" a entre autre pour mission le remplacement du personnel des milieux d'accueil pour des courtes périodes (maladies, formations, …) ». Tarifs publics du 01/02/2026 au 31/01/2027 : 2 h = 50 € ; 8 h = 200 € (soit 25 €/h) + forfait déplacement 20 €/jour (avant : ~19,05 €/h). Qualité : « Toutes les assistantes sont puéricultrices ou assimilées » ; briefing obligatoire d'au moins 15 minutes par la responsable à la première prestation ; une « personne de référence au sein du milieu d'accueil » est désignée pour chaque remplacement. ✅ (règlement, voir `recherche/remplacements-existants.md`)
- **Les crèches préfèrent-elles leur propre liste ?** ⚠️ **À confirmer par les entretiens :** aucune enquête trouvée disant explicitement « les crèches préfèrent leur propre liste de remplaçantes ». Mais tous les indices convergent : équipes volantes internes (La Louvière, IRSIA), réserves de recrutement communales, service Accueil Assistance avec briefing et personne de référence. Le besoin est réel et reconnu (le RIEPP recommande des solutions de remplacement), mais la forme préférée semble être **des visages connus, intégrés aux équipes**, pas un catalogue d'inconnues. C'est la question à poser en premier dans les entretiens.

### 11.4. Les règles ONE rendent chaque remplacement lourd à organiser

- **Taux d'encadrement : 1 puéricultrice pour 7 enfants** (arrêté du 27/02/2003, art. 34 ; même règle dans le règlement ONE relatif à l'autorisation d'accueil, art. 31). La qualification de puéricultrice peut être remplacée par une autre qualification, sans que la proportion de puéricultrices soit inférieure à la moitié du personnel d'encadrement. Le ratio s'applique **aux enfants présents simultanément**, tout au long de la journée : une absence non remplacée = soit moins d'enfants accueillis, soit un ratio illégal. ✅
  Sources : https://www.herstal.be/vivre-a-herstal/creche-petite-enfance-1/documents-utiles/accueil_reglementations.pdf ; https://etaamb.openjustice.be/fr/arrete-du-gouvernement-de-la-communaute-francaise-du-0_n2017010611.html
  - ⚠️ La norme promise de **1,5 professionnel·le pour 7 enfants** (Contrat de gestion de l'ONE 2021-2025) n'est toujours pas mise en œuvre selon le RIEPP — le ratio actuel est donc déjà jugé trop bas par le secteur.
- **Diplôme obligatoire :** pour encadrer des enfants en crèche, il faut un CESS + un certificat de qualification reconnu (puériculture, agent d'éducation, auxiliaire de l'enfance, éducateur, ou diplôme de chef d'entreprise accueillant·e) — arrêté du 27/02/2003, art. 42, et décret du 21/02/2019. **Conséquence : S7 ne peut pas envoyer n'importe qui ; le vivier est limité aux personnes diplômées, qui sont déjà rares.** ⚠️ (la liste exacte des titres est à vérifier dans l'arrêté du 27/02/2003, art. 42)
  Source : https://www.codef.be/wp-content/uploads/2025/07/Decret-21-02-2019-visant-a-renforcer-la-qualite-et-laccessibilite-accueil-petite-enfance-CF.pdf
- **Casier judiciaire modèle 2 et certificat médical :** décret du 21/02/2019, art. 7/2 : « un extrait de casier judiciaire visé à l'article 596, alinéa 2, du Code d'instruction criminelle pour chaque membre du personnel du milieu d'accueil à fournir tous les cinq ans afin d'assurer un accueil qui garantit la santé et la sécurité physique et psychique des enfants accueillis » — c'est l'extrait « modèle 2 » (activités avec des mineurs) exigé dans toutes les offres d'emploi. S'y ajoutent la preuve d'immunité contre la rubéole et un certificat médical. **Conséquence : chaque remplaçante doit avoir un dossier à jour avant sa première mission ; impossible d'envoyer quelqu'un « dans l'heure » sans vérification préalable.** ✅
- **Statut salarié obligatoire (pas d'indépendantes) :** la réforme MILAC prévoyait « l'obligation de recruter des employés uniquement sous statut salarié, statutaire ou sous la forme d'un stage de longue durée », reportée au 1er janvier 2022 par l'arrêté du 17/09/2020, et applicable aux nouveaux contrats depuis cette date. **Conséquence : S7 doit salarier ses remplaçantes (le flexi-job est un contrat de travail salarié, donc compatible), il ne peut pas fonctionner avec des indépendantes.** ⚠️ (source secondaire : Guide social)
  Source : https://pro.guidesocial.be/articles/actualites/article/nouvelles-mesures-pour-les-accueillantes-independantes-et-les-creches-privees

### 11.5. La dérive structurelle : boucher un manque permanent

- Si S7 sert à boucher un **manque permanent** de personnel, il sera accusé de cautionner le sous-effectif — et les syndicats comme l'ONE le dénonceront. Accueil Assistance l'interdit explicitement dans son règlement : « En aucun cas, il ne doit être utilisé pour pallier à un manque permanent de personnel d'encadrement des enfants. » S7 doit s'imposer la même limite : remplacements courts (maladie, formation), pas du personnel permanent déguisé.
- **Signe d'alerte :** si une crèche appelle S7 tous les jours pour la même section, on arrête et on lui dit qu'elle a besoin d'un poste, pas d'un remplacement.

### 11.6. L'économie est fragile

- Avec un coût flexi-job autour de 21–23 €/h (lot 5) et des prix de référence autour de 22 à 27,50 €/h (ISBW ; Accueil Assistance : 25 €/h + 20 € de déplacement par jour en 2026-2027), la marge est mince. Et rien ne prouve que les crèches ont un budget pour payer des remplacements : aucune source trouvée sur ce que les crèches peuvent payer pour un remplacement. ⚠️ À vérifier dans les entretiens.
- Le modèle « pool salarié » est fragile : l'ISBW a failli perdre ses subsides APE en 2017 et ne survit qu'avec 21 points APE ⚠️ (à confirmer). Sans financement public, un pool salarié à temps plein coûte cher quand personne n'est malade.

**Comment l'éviter (en résumé).** S7 ne doit pas être un catalogue d'inconnues en flexi-job : ce doit être un **petit vivier de remplaçantes connues et récurrentes par crèche**, avec journée de familiarisation, dossier vérifié à l'avance (diplôme, casier modèle 2, certificat médical), contrat-cadre flexi-job signé à l'avance, et un usage limité aux absences courtes. Il faut vérifier en janvier 2027 que la CP 332 n'a pas exclu ou plafonné les flexi-jobs, et demander aux fédérations (FILE, FIMS) et aux syndicats ce qu'ils pensent de S7 avant de le lancer — pas après.

---

## Les 3 signes qui doivent nous faire arrêter et repenser

1. **Aucune crèche ne paie après 3 mois d'entretiens.** On a mal compris le problème.
2. **L'ONE ou la Wallonie lance la même chose que nous.** On devient leur prestataire, ou on change de module.
3. **Une plainte sur la sécurité d'un enfant ou sur des données.** On arrête tout, on corrige, on prévient — avant de continuer.

> **Précision de Claude (issue n°7) :**
> - « 3 mois » veut dire 3 mois de tests avec au moins 10 structures.
> - Si aucune ne paie, on change de module : S7, puis S4, puis S15.
> - Si les trois échouent, on arrête.

## Sources

- `CRECHES.md` et `ANALYSE.md` (main) — RENO, mini-accueils, Plan Cigogne, My.ONE, chiffres Lescrenier 21/11/2026, Forem métiers en pénurie.
- Parlement wallon, CRAC n° 32, commission du Tourisme, 20 octobre 2025 — 74 M€ d'économies, MILAC gelé (106 M€ nécessaires), réduction informatique de 3 M€ à l'ONE : http://nautilus.parlement-wallon.be/Archives/2025_2026/CRAC/crac32.pdf
- MR, « Conclave budgétaire 2026 (-2029) en Fédération Wallonie-Bruxelles », 10 octobre 2025 — « abandon du dispositif MILAC… Économie de 74 millions € » (source politique) : https://www.mr.be/actu/nos-positions-3/conclave-budgetaire-2026-2029-en-federation-wallonie-bruxelles-un-travail-de-fond-responsable-et-indispensable-sur-toute-la-legislature-1610
- FAR.be, 12/12/2025 — détail des économies : 8 M€ de non-indexation, 3 M€ d'informatique en 2026 (9 M€ en 2027), gel de MILAC (source de presse ⚠️).
- CSC, novembre 2025 — coupe de plus de 4 % du budget de la petite enfance (source syndicale ⚠️).
- UVCW, « art. 8360 » — la norme de 1,5 ETP pour 7 enfants fait partie de la réforme MILAC : https://uvcw.be/jeunesse/actus/art-8360
- Issue #7 (Claude) — forme du projet, 6 espaces, risques.
- Issue #5 — notes S1-S9, désaccords S7/S8/S9.
- Lot 6 (section 11) : Code de qualité de l'accueil (arrêté du 17/12/2003) ; RIEPP, « La crise de l'emploi dans le secteur de l'accueil de la petite enfance », juin 2025 — https://riepp.be/wp-content/uploads/2025/08/etude-1-2025-du-RIEPP-crise-emploi-petite-enfance-def.pdf ; FGTB, brochure « Flexi Jobs », novembre 2026 — https://www.fgtbbruxelles.be/wp-content/uploads/2026/11/20261110-Brochure-FGTB-flexi-jobs.pdf ; CSC (via Peoplesphere) — https://peoplesphere.be/fr/la-csc-sinquiete-du-nombre-demployeurs-recourant-exclusivement-a-des-flexi-jobs/ ; UVCW, « Flexi-jobs dans les secteurs de l'enfance » — https://www.uvcw.be/tag-emploi,tag-code-de-la-democratie-locale-et-de-la-decentralisation-cdld-,tag-syndicat/liste ; ministre de l'Enfance, communiqué du 30/09/2026 (ATL) — https://lescrenier.cfwb.be/home/communiques-de-presse/presses/flexi-jobs-dans-l-atl-eviter-les-ruptures-d-accueil-pour-les-familles.html ; décret du 21/02/2019 (qualité et accessibilité de l'accueil) — https://www.codef.be/wp-content/uploads/2025/07/Decret-21-02-2019-visant-a-renforcer-la-qualite-et-laccessibilite-accueil-petite-enfance-CF.pdf ; arrêté du 27/02/2003 (réglementation des milieux d'accueil) ; Promemploi, règlement Accueil Assistance, février 2025 — https://www.accueilassistance.be/wp-content/uploads/2025/10/ROI_Milieuxdaccueil_Fevrier_2025.pdf
