# IDM Template Studio — site & démo

Site de présentation (GitHub Pages) + démo interactive pour la réimplémentation, en **Office Web
Add-in + .NET 10**, d'un éditeur de templates de documents pour Infor IDM.

## Contenu

```
.
├── index.md               # page d'accueil
├── architecture.md        # composants & flux
├── auth-and-generation.md # OAuth ION API + génération de document
├── roadmap.md             # plan + matrice de couverture
├── demo.html              # démo interactive (maquette du task pane)
└── _config.yml            # config Jekyll (thème Cayman)
```

## Publier sur GitHub Pages

1. Crée un dépôt et copie ces fichiers à la racine (ou dans un dossier `docs/`).
2. Dans **Settings → Pages**, choisis la branche (`main`) et le dossier source (`/root` ou
   `/docs`).
3. GitHub build le site avec Jekyll ; il sera servi sur `https://<user>.github.io/<repo>/`.
4. La démo est accessible à `…/demo.html` (fichier statique, fonctionne tel quel).

> Astuce : `index.md` devient la page d'accueil. `demo.html` est servi directement, sans
> traitement Jekyll.

## Note licence / propriété intellectuelle

Réimplémentation **propre** dialoguant avec les **API publiques Infor ION/IDM**. Ce dépôt ne
contient ni code ni binaire propriétaire Infor. Vérifiez vos conditions de licence avant tout
déploiement en entreprise.
