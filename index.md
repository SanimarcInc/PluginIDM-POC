# IDM Template Studio

**Un éditeur de templates de documents pour Infor IDM, reconstruit en Office Web Add-in.**

Le plugin d'origine est un add-in **VSTO** (.NET Framework, Windows uniquement) qui demande le
*VSTO Runtime* et une installation MSI. Ce projet le réimplémente proprement en **Office Web
Add-in** (Office.js / TypeScript) avec un **back-end .NET 10** — donc sans runtime VSTO, sans
MSI, et fonctionnel dans **Word desktop (Windows + Mac), Word web et iPad**.

> ⚠️ **Réimplémentation propre.** Ce dépôt ne contient ni le code ni les binaires propriétaires
> d'Infor. Il décrit une architecture neuve qui dialogue avec les **API publiques Infor ION /
> IDM**. Vérifiez vos propres conditions de licence avant tout déploiement.

---

## 👉 Démo interactive

**[Ouvrir la démo »](./demo.html)**

La démo reproduit le geste central de l'add-in, entièrement en HTML/JS — la preuve que le concept
tient dans le sandbox d'un Office Web Add-in :

- choisir un champ de données (arbre XML) ;
- le **lier** à une zone du document via une expression **XPath** (content control) ;
- basculer l'aperçu entre **Balises**, **Libellés** et **Valeurs** ;
- **générer** un aperçu de document à partir des valeurs liées.

---

## Ce que fait l'add-in

Un utilisateur métier conçoit, dans Word, un **modèle** où des zones sont liées à des **données
XML**. Il prévisualise avec des valeurs d'exemple, puis génère le document final (PDF) via les
services IDM. Le document Word *est* le template ; les données sont chargées séparément pour le
binding et l'aperçu.

| Brique | Rôle |
|---|---|
| **Front Office.js** | UI dans Word : ruban, volets (données, navigateur, réglages), dialogues, binding XPath |
| **Back-end .NET 10** | Auth Infor (OAuth/ION), appels API IDM, génération de document, secrets & tokens |
| **Manifeste** | Déclare ruban/volets/permissions ; déploiement centralisé M365 (pas de MSI) |

## Documentation

- [Architecture](./architecture.md) — composants, flux de données, choix techniques
- [Connexion & génération](./auth-and-generation.md) — OAuth ION API et rendu de document
- [Feuille de route & couverture](./roadmap.md) — plan de migration et parité des fonctionnalités

## Pourquoi pas une « migration » VSTO → .NET 10 ?

Parce que **VSTO n'existe pas sur .NET moderne** : Microsoft ne l'a jamais porté au-delà de .NET
Framework 4.x. Passer à .NET 10 implique donc de **changer d'architecture** — d'où le choix de
l'Office Web Add-in, recommandé par Microsoft et pérenne. Détails dans la
[feuille de route](./roadmap.md).
