![Portail SysExpo](docs/apercu-portail.png)

# SysExpo
Modules de révision pour **comprendre la conception de systèmes** : comment une application passe d'un seul serveur à des millions d'utilisateurs, étape par étape, et ce qui la fait tomber en chemin.

**Ouvrir SysExpo :** https://sugira-yannick.github.io/SysExpo/

**Anatomy interactive :** https://sugira-yannick.github.io/SysExpo/SysExpo_Anatomy.html

![Une étape de l'Anatomy](docs/apercu-anatomy.png)

## Modules

| Fichier | Module |
|---|---|
| [`index.html`](https://sugira-yannick.github.io/SysExpo/) | Portail : point d'entrée vers tous les modules |
| [`SysExpo_Anatomy.html`](https://sugira-yannick.github.io/SysExpo/SysExpo_Anatomy.html) | Anatomy : 40 notions en 9 zones, parcours complet, simulation de 11 incidents, 5 architectures appliquées, 9 fiches de théorie, 445 étapes en schéma animé avec leurs mesures (Capture), recherche (Ctrl K) |
| [`Schema_logique_SysExpo.html`](https://sugira-yannick.github.io/SysExpo/Schema_logique_SysExpo.html) | Schéma logique : 5 architectures (SaaS, boutique, place de marché, mobile, vidéo), 6 paliers de croissance chacune, export PDF |
| [`ateliers.html`](https://sugira-yannick.github.io/SysExpo/ateliers.html) | Ateliers : 8 incidents à résoudre, 3 repérages sur schéma, 3 séries de calculs |
| [`fiches.html`](https://sugira-yannick.github.io/SysExpo/fiches.html) | Théorie : 9 fiches de synthèse imprimables |
| [`qcm-01-fondations-donnees.html`](https://sugira-yannick.github.io/SysExpo/qcm-01-fondations-donnees.html) | QCM 1 : fondations, charge et données (24 questions) |
| [`qcm-02-communication-architecture.html`](https://sugira-yannick.github.io/SysExpo/qcm-02-communication-architecture.html) | QCM 2 : communication, fiabilité, architecture (30 questions) |
| [`qcm-03-securite-systemes.html`](https://sugira-yannick.github.io/SysExpo/qcm-03-securite-systemes.html) | QCM 3 : sécurité, livraison, systèmes (29 questions) |
| [`qcm-04-examen-complet.html`](https://sugira-yannick.github.io/SysExpo/qcm-04-examen-complet.html) | QCM 4 : examen complet (83 questions) |

## Ce qui est corrigé ou complété
35 corrections et 98 compléments, chacun avec sa source, sont listés dans [`docs/CORRECTIONS.md`](docs/CORRECTIONS.md) et signalés dans les pages. La correspondance avec le cours d'origine est dans [`docs/COUVERTURE.md`](docs/COUVERTURE.md), les couleurs dans [`docs/PALETTE.md`](docs/PALETTE.md).

## Utiliser
En ligne : https://sugira-yannick.github.io/SysExpo/. En local : téléchargez le dépôt et ouvrez `index.html` dans un navigateur. Aucune installation, aucune donnée envoyée : l'avancement reste dans le navigateur. Les polices viennent de Google Fonts ; sans connexion, les pages utilisent celles du système.

## Source
SysExpo suit le programme de « System Design, an interactive course » de [Dilum Sanjaya](https://designed-to-scale.vercel.app/). Les textes ont été réécrits en français, corrigés et complétés ; le moteur de schémas, les pages et le design sont propres à SysExpo et à [NetExpo](https://github.com/Sugira-Yannick/netexpo).

## Licence
[MIT](LICENSE) pour le code et les textes de SysExpo. Le cours d'origine reste la propriété de son auteur.
