# Déploiement sur Vercel — Site statique exporté depuis Framer

Ce dossier contient votre site (fichiers HTML) + une configuration `vercel.json` prête pour l’hébergement statique.

## Structure
- `index.html` (copie de `index.htm` pour compatibilité Vercel)
- Pages légales :
  - `mentions-légales.html`
  - `politique-de-confidentialité-rgpd.html`
  - `conditions-générales-de-vente.html`
  - `conditions-générales-d’utilisation.html`
- `404.html` page d’erreur
- `vercel.json` configuration Vercel (routes + cache)

> ⚠️ Si votre site référence des images, polices, CSS ou JS dans des dossiers `assets/`, `images/`, `css/`, `js/`, pensez à **ajouter ces dossiers** ici. Sans eux, il y aura des ressources manquantes.

## Déploiement (méthode CLI)
```bash
npm i -g vercel
vercel login
vercel --prod
```
Vercel retournera une URL `https://xxxxxx.vercel.app`.

## Déploiement (GitHub → Vercel)
1. Initialisez un repo et poussez ce dossier sur GitHub.
2. Sur https://vercel.com → New Project → Import from GitHub → sélectionnez le repo.
3. Framework Preset : **Other**. Laissez `Build Command` vide (site statique) et `Output Directory` sur la racine.
4. Deploy.

## URLs propres (routes)
Les routes suivantes sont configurées :
- `/mentions-legales` → `mentions-légales.html`
- `/politique-de-confidentialite-rgpd` → `politique-de-confidentialité-rgpd.html`
- `/cgv` → `conditions-générales-de-vente.html`
- `/cgu` → `conditions-générales-d’utilisation.html`

## Conseils
- Si des chemins pointent vers `https://framerusercontent.com/...`, vous pouvez les laisser (dépendance au CDN Framer) ou rapatrier les fichiers localement et réécrire les chemins en relatifs.
- Pour de meilleures perfs, mettez vos assets dans `assets/` et référencez-les avec des chemins relatifs (`./assets/...`). La config cache des assets est déjà activée dans `vercel.json`.
