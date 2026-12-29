# La Bidoche — aperçu

Ce dépôt ne contient **pas** de code source : seulement le site déjà construit,
publié par GitHub Pages pour qu'on puisse regarder l'application sans rien
installer.

- Le code vit dans `la-bidoche-front` (privé).
- Ce qu'on voit ici est le **lot F0** : le socle. Les écrans métier arrivent
  avec les lots suivants.
- Aucune donnée réelle, aucun appel à une API : tout ce qui s'affiche est en dur
  dans les pages.

## Le remettre à jour

Depuis `la-bidoche-front` :

```sh
LB_BASE_PATH=la-bidoche-apercu npm run export
```

puis recopier `out/` ici et pousser. Le préfixe est obligatoire : GitHub Pages
sert un site de projet sous `/<nom-du-dépôt>/`, et sans lui la page demanderait
ses styles à la racine du domaine, où ils ne sont pas.
