# Gridus — Interzone

![Statut : Jeu expérimental](https://img.shields.io/badge/Statut-Jeu%20exp%C3%A9rimental-596780)
![Contribution : à préciser](https://img.shields.io/badge/Contribution-%C3%A0%20pr%C3%A9ciser-a78bfa)

Jeu de stratégie sur grille avec bots et salons utilisant le relais cloud TurboWarp. La disponibilité du relais et le fonctionnement multijoueur ne sont pas prouvés par une lecture des sources.

[Contribution humaine et assistance IA](AI_USAGE.md) · [Portfolio](https://itssoren.github.io/)

## Découvrir et lancer

[Ouvrir Gridus](https://itssoren.github.io/Gridus/). En local : `python -m http.server 8000`, puis `http://localhost:8000/`.

## Structure et dépendances

- `index.html` : interface et logique de la version actuelle.
- `index_old.html` : version antérieure, différente et conservée.
- `Grid-Wars-v4-menu.css` : ressource de style historique à vérifier avant nettoyage.
- Bootstrap et Google Fonts sont chargés depuis des CDN ; les salons utilisent `wss://clouddata.turbowarp.org/`.

## État et vérification

Aucune suite de tests automatisés n’a été identifiée dans l’arborescence. L’équilibrage, les commandes tactiles et une partie à plusieurs doivent être vérifiés avant de présenter le jeu comme terminé. Une page accessible ne prouve pas qu’un salon fonctionne.

Conserver le projet comme expérimentation. Ne pas supprimer `index_old.html` simplement parce qu’il s’agit d’une ancienne version : ce n’est pas une copie identique.
