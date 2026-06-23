# Architecture

[← Accueil](./index.md)

## Vue d'ensemble

```
┌─────────────────────────────────────────┐        ┌────────────────────────┐
│                 WORD                      │        │     Back-end .NET 10    │
│  ┌─────────────────────────────────────┐ │  HTTPS │   (ASP.NET Core)        │
│  │  Office Web Add-in (Office.js / TS) │ │◀──────▶│  • proxy d'auth Infor   │
│  │  • Ruban + volets + dialogues       │ │  JSON  │  • appels API IDM       │
│  │  • Binding XPath (content controls) │ │        │  • génération de doc    │
│  │  • Aperçu (balises/libellés/valeurs)│ │        │  • tokens & secrets     │
│  └─────────────────────────────────────┘ │        └───────────┬────────────┘
└─────────────────────────────────────────┘                    │
                                                                 ▼
                                                       ┌────────────────────┐
                                                       │  Infor ION / IDM    │
                                                       │  (OAuth + services) │
                                                       └────────────────────┘
```

Le front ne détient **aucun secret**. Tout ce qui touche à l'authentification Infor, aux clés et
aux tokens vit côté **back-end**, qui sert de proxy vers ION/IDM.

## Front-end (Office Web Add-in)

- **TypeScript + React + Fluent UI v9** — cohérent avec l'esthétique Office.
- **Office.js / Word JavaScript API** pour agir sur le document : content controls, parties XML
  personnalisées (données), insertion/lecture de texte, sections répétitives.
- Scaffold via `yo office`, bundling webpack, HTTPS local via `office-addin-dev-certs`.

### Modèle de templating (cœur)

- Les données du modèle vivent dans une **partie XML personnalisée** du document (le *content
  file*, chargé depuis IDM ou un fichier local) ; les **namespaces** XML sont gérés et résolus.
- Chaque zone liée est un **content control** relié à un nœud XML par une **expression XPath**
  (binding XML).
- Les métadonnées d'une zone (type, format, valeur par défaut, condition) sont sérialisées en
  JSON et stockées sur le content control.
- L'affichage des zones bascule entre **balises** (l'XPath/libellé) et **valeurs** (valeur
  d'exemple), pour la conception puis l'aperçu.

## Back-end (.NET 10)

- **ASP.NET Core Minimal API**.
- Authentification Infor (OAuth/ION) : voir [Connexion & génération](./auth-and-generation.md).
- Appels aux services IDM (recherche de templates/images, génération de document).
- Stockage sécurisé des tokens, refresh automatique avant expiration.

## Déploiement

- **Dev** : sideload du manifeste, HTTPS local.
- **Entreprise** : **déploiement centralisé** via le centre d'administration Microsoft 365
  (Integrated Apps). Aucun MSI, aucun droit admin sur le poste, aucun runtime VSTO.

## Points d'attention (parité d'API)

Certaines opérations que faisait l'interop VSTO n'ont pas d'équivalent strict en Office.js. Chaque
fonctionnalité déclare son **requirement set `WordApi`** minimal, et un repli est prévu là où une
capacité manque. La matrice complète est dans la [feuille de route](./roadmap.md).
