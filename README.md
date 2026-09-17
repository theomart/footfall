# footfall

Mini-site statique pour l'app iOS Footfall : accueil, politique de confidentialité, assistance, conditions d'utilisation. HTML pur, CSS inline, zéro JavaScript, zéro dépendance externe. Conçu pour fournir les URLs que l'App Store Connect exige (politique de confidentialité + assistance).

## Publier sur GitHub Pages

```bash
cd /Users/t/repos/my-articles/projects/business-ideas/footfall/site
gh repo create theomart/footfall --public --source=. --remote=origin --push
```

Puis sur github.com : Settings > Pages > Build and deployment > Source = "Deploy from a branch" > Branch = `main` / `/ (root)`.

Si le repo existe déjà et qu'il faut juste pousser :

```bash
git push -u origin main
```

## URLs qui en découlent

- Accueil : `https://theomart.github.io/footfall/`
- Politique de confidentialité : `https://theomart.github.io/footfall/privacy.html`
- Assistance : `https://theomart.github.io/footfall/support.html`
- Conditions d'utilisation : `https://theomart.github.io/footfall/terms.html`

## Avant publication

- Remplacer le `href="#"` du bouton App Store dans `index.html` par l'URL réelle de la fiche.
- Déposer les 5 captures d'écran dans `screenshots/01.png` … `05.png` (le dossier existe, vide, avec un `.gitkeep`).
- Coller les deux URLs (`privacy.html`, `support.html`) dans App Store Connect une fois le site en ligne.
