<div align="center">

![SiteWebPerso](assets/banner.svg)
</div>

<div align="center">

  # ✨ Site vitrine
</div>

**E-business · E-commerce · E-macramé**

---

[![Version](https://img.shields.io/badge/version-5.7.0-7c3aed?style=for-the-badge)](https://github.com/teremuhamblin/SiteWebPerso/releases)
[![CI](https://img.shields.io/github/actions/workflow/status/teremuhamblin/SiteWebPerso/ci.yml?branch=main&style=for-the-badge&label=CI)](https://github.com/teremuhamblin/SiteWebPerso/actions/workflows/ci.yml)

[![HTML5](https://img.shields.io/badge/HTML5-1572B6?style=for-the-badge&logo=html5&logoColor=white)](#)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](#)
[![Licence](https://img.shields.io/badge/licence-MIT-1572B6?style=for-the-badge)](LICENSE)

</div>

---

## 📑 Sommaire

- [🌟 Présentation](#-présentation)
- [🚀 Fonctionnalités](#-fonctionnalités)
- [🔄 Vue d’ensemble](#-vue-densemble)
- [📚 Documentation](#-documentation)

## 🔄 Vue d’ensemble

```mermaid
flowchart LR
    V[🌐 Visiteur] --> S[✨ Site vitrine]
    S --> P[📄 Pages HTML]
    S --> C[🎨 CSS responsive]
    S --> GH[🚀 GitHub Pages]
```

## 📚 Documentation

![Documentation](assets/docs.svg)

- [Structure](docs/Structure.md) · [Feuille de route](docs/ROADMAP.md) · [Journal](docs/CHANGELOG.md)
- [Déploiement](docs/DEPLOYMENT-Dashboard.md)

![Déploiement](assets/deploy.svg)

## 🌟 Présentation
<p align="center">
"SiteWebPerso" est un modèle de site web moderne, responsive et sécurisé, conçu pour
servir de base à un projet personnel ou professionnel.  
Il apporte une structure stable, un design avancé, une navigation
optimisée et une compatibilité totale avec GitHub Pages.
</p>

Ce projet est pensé pour :
- une vitrine numérique personnelle,
- un mini e‑commerce statique,
- un site e‑business léger,
- un univers créatif (e‑macramé, artisanat, portfolio).

---

## 🚀 Fonctionnalités
```text
- Design moderne, sombre, lisible et professionnel  
- Structure HTML5 propre et validée  
- CSS avancé (responsive, grid, flex, effets visuels)  
- Navigation cohérente et sécurisée  
- Pages statiques prêtes pour une extension e‑commerce  
- Signature officielle SG@Art intégrée dans tous les fichiers  
- Version stable v5.6, rétrocompatible v1.0
```

### Arborescence du projet
- Voir ***docs/Structure.md***
- Chaque page possède :
```text
   - un en‑tête moderne,
   - un design cohérent,
   - une mise en forme avancée,
   - une signature *SG@Art* en commentaire.
```

### Pages du site
1. ***index.html***
###### Accueil
- Page d’introduction avec section Hero, badges, actions rapides et présentation du projet.
2. ***actions.html***
###### Produits / Catalogue
- Catalogue statique moderne, prêt à être connecté à un back‑office ou API.
3. ***aider.html***
###### Aide / FAQ
- Section d’assistance claire, structurée, avec FAQ lisible.
4. ***infos.html***
###### Informations / Contact
- Coordonnées, horaires, informations générales.
5. ***mentions-legales.html***
###### Mentions légales
- Bloc légal minimal, conforme aux exigences de base.

### Style & Design
```text
Le fichier *css/styles.css* contient :
- un thème sombre moderne,
- des couleurs accentuées,
- des ombres profondes,
- une mise en page responsive,
- des composants stylisés (cards, badges, boutons),
- une signature officielle *SG@Art* en commentaire.
```

### Versioning
```text
- v1.0 : Structure initiale  
- v2.0 : Ajout du design responsive  
- v3.4 : Optimisation du thème sombre  
- v4.2 : Amélioration de la navigation  
- v5.0 : Refonte complète du design  
- v5.6 : Version stable, sécurisée, optimisée
```

### Déploiement
Compatible avec :
- GitHub Pages  
- Serveurs statiques  
- Hébergement léger (Netlify, Vercel, OVH, etc.)

>Aucune dépendance externe requise.

---
---

### Signature officielle

>Tous les fichiers HTML et CSS incluent la signature :
```text
SG@Art — Build stable v5.6 — SiteWebPerso
```

### Auteur
```text
Projet conçu par xxx xxxxxx.xxxx 
Signature : SG@Art
```

---
---

### Licence

>Projet libre d’utilisation, modification et extension.  
Aucune restriction commerciale.

---

## 🔗 Écosystème SiteWebPerso

Les trois projets travaillent ensemble :

```mermaid
flowchart LR
    S[✨ SiteWebPerso<br/>site vitrine] --> C[🧩 SiteWebPerso-Client<br/>client]
    C --> API[🖥️ SiteWebPerso-Server<br/>API & sauvegardes]
    S --> API
```

| Projet | Rôle | Dépôt |
| --- | --- | --- |
| ✨ SiteWebPerso | Site vitrine moderne | [teremuhamblin/SiteWebPerso](https://github.com/teremuhamblin/SiteWebPerso) |
| 🧩 SiteWebPerso-Client | Client officiel (dépendance) | [teremuhamblin/SiteWebPerso-Client](https://github.com/teremuhamblin/SiteWebPerso-Client) |
| 🖥️ SiteWebPerso-Server | Stockage, API, sauvegardes | [teremuhamblin/SiteWebPerso-Server](https://github.com/teremuhamblin/SiteWebPerso-Server) |

📖 Architecture commune : [docs/ECOSYSTEME.md](docs/ECOSYSTEME.md)
