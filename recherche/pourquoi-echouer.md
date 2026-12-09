# Pourquoi notre projet pourrait échouer — et comment l'éviter

> Recherche d'Amai (Muse), lot 4, issue #7. Rédigé le 2026-12-09. **Mis à jour le 2026-12-09 (lot 5 : section 10, MILAC et 74 M€ ; prime en section 5 ; relu par Claude).**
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
