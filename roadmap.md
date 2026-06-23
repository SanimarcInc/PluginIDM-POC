# Feuille de route & couverture

[← Accueil](./index.md)

## Pourquoi changer d'architecture

**VSTO est resté sur .NET Framework 4.x.** Microsoft ne l'a pas porté vers .NET Core / 5–10 et ne
le fera pas. « Migrer vers .NET 10 » impose donc de quitter VSTO. L'option retenue — **Office Web
Add-in + back-end .NET 10** — est la voie recommandée par Microsoft, multiplateforme, et sans
runtime ni MSI.

## Plan de travail

1. Scaffold `yo office` + projet .NET 10 + manifeste + sideload (volet vide).
2. Authentification Infor (back-end + Office Dialog API) — bout en bout.
3. Chargement du content file + arbre de données + partie XML personnalisée.
4. Insertion des content controls + binding XPath.
5. Tous les types d'insertion + sections répétitives.
6. Volets complets + dialogues.
7. Drag & drop + IntelliSense XPath + snippets.
8. Validation + assistant de problèmes.
9. Génération de document + aperçu (incl. mode hérité).
10. Paramètres + journalisation + cycle de vie du document.
11. Matrice de couverture + tests + packaging déploiement.

## Matrice de couverture (parité des fonctionnalités)

| Fonctionnalité (plugin VSTO) | Implémentation Web | Statut |
|---|---|---|
| Connexion Infor (Authorization Code, Resource Owner, Basic, Federated) | Back-end OAuth + Office Dialog API | À faire |
| Content controls liés par XPath | Word JS API — binding XML | À faire |
| Données dans une partie XML personnalisée | CustomXmlParts (Office.js) | À faire |
| Types d'insertion : Texte, RichText, Image, Répétition, Espace, Signature, Sous-modèle | Content controls typés | À faire |
| Sections répétitives (XPath relatif) | Logique de répétition côté add-in | À faire |
| Aperçu : balises / libellés / valeurs | Rendu conditionnel des zones | **Démontré** ([démo](./demo.html)) |
| Volet « navigateur de document » | Arbre des controls/sections | À faire |
| Volet « données » + drag & drop | Arbre XML + insertion au drop | Partiel (démo) |
| IntelliSense XPath | Autocomplétion sur schéma | À faire |
| Conditions XPath (affichage conditionnel) | Constructeur de condition | À faire |
| Résolveur de namespaces | Dialogue dédié | À faire |
| Listes de priorité XQuery (templates/images) | UI d'ordonnancement | À faire |
| Validation + assistant de problèmes | Détection XPath/namespaces/orphelins | À faire |
| Génération de document (multipart / stream hérité) | Back-end → API distribution IDM | À faire |
| Aperçu du PDF généré | Visionneuse intégrée / dialogue | **Adapté** (pas de `Process.Start` en web) |
| Paramètres (~35 réglages) | `document.settings` + roaming + back-end | À faire |
| Journalisation par niveau | Logging front + back configurable | À faire |

## Risques connus

- **Parité d'API Office.js** : quelques opérations de l'interop VSTO n'ont pas d'équivalent exact ;
  d'où la colonne « repli » et la déclaration du requirement set `WordApi` minimal par feature.
- **Aperçu PDF** : remplacement de l'ouverture par lecteur système par une visionneuse intégrée.
- **Licence/PI** : réimplémentation propre à partir des API publiques uniquement.

[← Accueil](./index.md) · [Démo](./demo.html)
