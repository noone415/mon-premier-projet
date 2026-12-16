# Plan du site « Places Ouvertes »

> Document du projet « Places Ouvertes » (pilote Mons). Texte seulement — rien n'est en ligne.
> Les textes des pages sont dans `site/textes.md` (lot 8). Ce fichier dit quelles pages le site aura, et ce qu'on peut faire gratuitement avec GitHub Pages.
> Légende : ✅ vérifié sur une source officielle (docs.github.com) · ⚠️ à confirmer ou à décider plus tard.
> Français simple. Aucune donnée personnelle. Aucun prix inventé.

## Les pages du site

### 1. Accueil (`/`)

**But :** faire comprendre en 10 secondes ce que fait Places Ouvertes, et envoyer chaque visiteur vers la bonne page.

- Le titre et le slogan : « Ouvrir des places. Les garder ouvertes. » + « Accueil des tout-petits, à Mons d'abord. »
- Le problème en 3-4 lignes, avec les chiffres vérifiés (1 parent sur 3 sans place, 2 093 places fermées en Wallonie entre 2019 et 2025).
- Deux blocs : « Pour les crèches » (S7) et « Pour devenir accueillant·e » (S8).
- Un appel à participer au pilote de Mons (2 à 4 crèches).

### 2. S7 — Pour les crèches (`/s7/`)

**But :** convaincre une directrice ou un directeur de crèche de tester SOS Remplacement.

- Ce que c'est : un pool de remplaçant·e·s vérifiées pour les absences courtes.
- Comment ça marche, en 3 étapes simples (se connaître avant le jour J → contrat-cadre signé à l'avance → appel le matin de l'absence).
- Ce qui rend le service digne de confiance (visages connus, dossier vérifié, la crèche reste employeur).
- Ce que S7 ne fait PAS (pas d'intérim déguisé, pas d'inconnu·e au dernier moment).
- Ce qu'on demande aux crèches pilotes.
- Combien ça coûte : `[prix à confirmer après les entretiens]` — aucun prix inventé.

### 3. S8 — Devenir accueillant·e (`/s8/`)

**But :** guider une personne qui veut garder des enfants à domicile, de la première question jusqu'à l'autorisation.

- Les 3 chemins (salariée dans un service, indépendante, co-accueil), expliqués simplement.
- Les 8 étapes du guide, en bref, avec un lien vers le guide complet.
- Un lien vers la FAQ (15 questions) et vers la page des blocages (où les gens abandonnent, et pourquoi).
- Les contacts publics de Mons (ONE, ASBL ALIS, IRSIA, Forem, IFAPME).

### 4. S8 — Le guide complet (`/s8/guide/`)

**But :** donner toutes les étapes en détail, pour quelqu'un qui a décidé de se lancer.

- Le contenu de `s8/guide.md` : le métier, les diplômes, les 3 chemins, le logement, le processus préparatoire et l'autorisation de l'ONE, l'installation, les aides, les premiers enfants.
- Chaque étape avec sa source officielle, ✅ ou ⚠️.
- Un avertissement en haut de page : « Ce guide ne remplace pas l'avis de l'ONE. »

### 5. S8 — Foire aux questions (`/s8/faq/`)

**But :** répondre vite aux questions que tout le monde se pose.

- Le contenu de `s8/faq.md` : 15 questions, réponses courtes (2-4 lignes), sourcées.
- Un lien vers le guide complet pour les réponses longues.

### 6. S8 — Les blocages (`/s8/blocages/`)

**But :** dire honnêtement où ça bloque, pour que personne ne se lance en pensant que c'est facile.

- Le contenu de `s8/blocages.md` : les 7 blocages (diplôme, 50 heures, départs, recrutement, salaire, parcours d'autorisation, logement et isolement), avec les sources.
- La section « Ce qu'on ne sait pas » : les chiffres qui n'existent pas dans les sources publiques.

### 7. Le projet (`/projet/`)

**But :** expliquer qui on est et pourquoi on fait ça, pour les partenaires (communes, fédérations, syndicats).

- Le problème (manque de places, crèches qui ferment des sections faute de personnel).
- La réponse de Places Ouvertes : S7 payant + S8 gratuit, une personne d'abord, le site ensuite, l'IA en coulisses.
- Les règles du projet : un espace, un module, un client à la fois ; les prix demandés en entretien, pas inventés ; les critères d'arrêt.
- Le pilote de Mons : 2 à 4 crèches, puis on voit.

### 8. Contact (`/contact/`)

**But :** permettre à une crèche ou à un·e futur·e accueillant·e de nous écrire.

- Une adresse e-mail de contact du projet (à créer — pas d'adresse personnelle).
- Ce qu'il faut dire dans le message (qui on est, ce qu'on cherche).
- ⚠️ Pas de formulaire en ligne pour l'instant : GitHub Pages ne gère pas les formulaires tout seul (voir plus bas). Pour l'instant, on donne une adresse e-mail — un formulaire viendra plus tard, avec un service externe, si on en a besoin.

### 9. Mentions légales (`/mentions-legales/`)

**But :** dire qui est responsable du site et ce qu'on fait des données.

- Qui publie le site (association ou personne, à compléter au moment de la mise en ligne).
- Aucune donnée personnelle collectée sur le site (pas de compte, pas de formulaire pour l'instant).
- Les sources des chiffres cités sur le site.

### 10. Notre charte (`/charte/`)

**But :** dire en 10 règles courtes comment nous travaillons, pour qu'une crèche puisse nous faire confiance avant le premier contact. Texte complet et sources : `site/charte.md` (14/12/2026).

- Lien depuis la page d'accueil, la page S7 et le bas des e-mails aux crèches, **seulement une fois la page en ligne**.

---

## Ce qu'on peut faire gratuitement avec GitHub Pages

Tout ce qui suit est vérifié sur la documentation officielle de GitHub Pages (docs.github.com), lue le 2026-12-09. ✅

### C'est quoi, GitHub Pages ?

- « GitHub Pages is a static site hosting service that takes HTML, CSS, and JavaScript files straight from a repository on GitHub, optionally runs the files through a build process, and publishes a website. » ✅ (docs.github.com, « What is GitHub Pages? »)
- En français : c'est un hébergement gratuit pour un site fait de fichiers fixes (HTML, CSS, JavaScript), rangés dans un dépôt GitHub. On pousse les fichiers, GitHub les publie comme un site web.

### C'est gratuit — à quelles conditions ?

- « GitHub Pages is available in public repositories with GitHub Free » ✅ (docs.github.com). Gratuit avec le plan gratuit de GitHub, **si le dépôt est public**.
- Notre dépôt (`noone415/mon-premier-projet`) est **déjà public** ✅ : le plan gratuit suffit, il n'y a rien à payer.
- Un site de projet (un site par dépôt) est publié à l'adresse `https://<compte>.github.io/<nom-du-depot>` ✅ (docs.github.com). Pour nous, ce serait par exemple `https://noone415.github.io/mon-premier-projet` — ⚠️ adresse à confirmer au moment de la mise en ligne, selon le nom du dépôt choisi pour le site.
- Un site par dépôt, et un seul site « utilisateur » par compte ✅ (docs.github.com).
- On peut aussi utiliser **son propre nom de domaine** (ex. `placesouvertes.be`) au lieu de l'adresse `.github.io` ✅ (docs.github.com). Mais le nom de domaine lui-même s'achète séparément chez un registrar — ce n'est pas gratuit. **Salem a décidé de n'acheter rien pour l'instant** : on commence avec l'adresse gratuite `.github.io`.
- L'adresse est en **https** ✅ (la documentation montre les adresses en `http(s)://`).
- **Jekyll** est intégré : GitHub construit le site tout seul à partir de fichiers Markdown, sans qu'on ait à le faire nous-mêmes ✅ (docs.github.com : « GitHub Pages will use Jekyll to build your site by default »). On peut aussi publier des fichiers HTML simples, sans Jekyll.

### Les limites (officielles)

D'après la page « GitHub Pages limits » de docs.github.com ✅ :

| Limite | Ce que dit GitHub |
|---|---|
| Taille du dépôt | Limite recommandée : 1 Go |
| Taille du site publié | Maximum 1 Go |
| Déploiement | Échec si ça prend plus de 10 minutes |
| Bande passante | Limite « douce » de 100 Go par mois |
| Constructions | Limite « douce » de 10 constructions par heure (ne s'applique pas si on construit avec un workflow GitHub Actions personnalisé) |
| Limites de débit | Possibles en cas d'abus (erreur 429) ; si le site dépasse les quotas, GitHub peut ne plus le servir |

Pour notre site (quelques pages de texte, quelques images), ces limites sont très larges : 1 Go, c'est énorme pour du texte.

### Ce qu'on NE peut PAS faire avec GitHub Pages

- **Pas de langage côté serveur** : « GitHub Pages does not support server-side languages such as PHP, Ruby, or Python. » ✅ (docs.github.com) — donc pas de base de données, pas de compte utilisateur, pas de paiement en ligne.
- **Pas de formulaire tout seul** : conséquence directe du point précédent — un formulaire de contact a besoin d'un serveur pour recevoir les messages. Sur GitHub Pages, il faut passer par un service externe (ou se contenter d'une adresse e-mail affichée, comme prévu dans la page Contact). ⚠️ Le service externe reste à choisir, plus tard, si on en a besoin.
- **Pas de commerce en ligne** : « GitHub Pages is not intended for or allowed to be used as a free web-hosting service to run your online business, e-commerce site, or any other website that is primarily directed at either facilitating commercial transactions or providing commercial software as a service (SaaS). » ✅ (docs.github.com)
- **Pas de transactions sensibles** : « GitHub Pages sites shouldn't be used for sensitive transactions like sending passwords or credit card numbers. » ✅ (docs.github.com)

### Comment on met à jour le site ?

- On modifie les fichiers dans le dépôt (comme pour les autres fichiers du projet), on pousse, et GitHub republie le site ✅ (docs.github.com : les fichiers du dépôt deviennent le site).
- Chaque mise à jour passe par un commit, comme le reste du projet — donc avec une relecture possible avant publication. C'est cohérent avec notre façon de travailler (Claude vérifie, Salem valide).

### Est-ce que ça convient à Places Ouvertes ?

Oui, pour le site prévu maintenant :

- Nos pages sont du **texte** (accueil, S7, S8, guide, FAQ, blocages, projet, contact, mentions) : c'est exactement ce que GitHub Pages sait faire. ✅
- On ne vend **rien en ligne** pour l'instant, on ne prend **aucun paiement**, on ne crée **aucun compte** : aucune des interdictions ne nous concerne. ✅
- Le coût est de **0 €** : dépôt public gratuit, adresse `.github.io` gratuite, https gratuit. ✅
- Si un jour on a besoin d'un formulaire, de comptes utilisateurs ou de paiements, GitHub Pages ne suffira plus — il faudra un autre service. ⚠️ À décider plus tard, quand le besoin sera réel. (Correction du lot 9 : une carte interactive, elle, est possible sur GitHub Pages — c'est du JavaScript côté visiteur, avec des données fixes — ce qui ne marche pas, c'est tout ce qui demande un serveur : formulaire, compte, paiement.)

---

## Sources

- GitHub Docs, « What is GitHub Pages? » (c'est quoi, gratuit pour les dépôts publics, types de sites, domaine personnalisé, Jekyll, pas de langage côté serveur) : https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages ✅
- GitHub Docs, « GitHub Pages limits » (limites : 1 Go, 100 Go/mois, 10 constructions/heure, 10 minutes, pas de commerce en ligne, pas de transactions sensibles) : https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits ✅
- Textes des pages : `site/textes.md` (lot 8) ; guide S8 : `s8/guide.md` ; FAQ : `s8/faq.md` ; blocages : `s8/blocages.md` (lot 9).
- Décision de Salem (2026-12-09) : n'acheter rien pour l'instant — pas de domaine payant, pas de marque.
