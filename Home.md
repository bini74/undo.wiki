# undo

**undo** est un filet de sécurité pour `rm` et `mv` sur macOS. Branché sur les alias du shell, il envoie tout ce que vous supprimez ou écrasez dans une corbeille, et chaque opération s'annule avec une commande.

```console
$ rm -rf rapport
✓ rapport → corbeille  (« undo » pour annuler)
$ undo
↩ restauré : /Users/moi/projet/rapport
```

## Pages

- [[Installation]] : compiler, installer, brancher les alias
- [[Commandes]] : toutes les commandes avec des exemples
- [[Configuration]] : rétention, taille max, purge automatique
- [[Fonctionnement]] : corbeille, journal, garde-fous
- [[FAQ]] : questions fréquentes et dépannage
