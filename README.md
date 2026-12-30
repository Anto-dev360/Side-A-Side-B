# Side A / Side B

Un livre ↔ un morceau. Deux faces, un même disque.

Site éditorial construit avec [Astro](https://astro.build/) et déployé sur GitHub Pages.

## Développement

```sh
npm install
npm run dev
```

## Publication

Le workflow GitHub Actions `.github/workflows/deploy.yml` construit le site et le publie sur GitHub Pages à chaque push sur `main`.

Dans **Settings → Pages**, sélectionner **GitHub Actions** comme source de déploiement.
