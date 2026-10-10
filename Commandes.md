# Commandes

## Supprimer et déplacer (via les alias)

| Commande | Effet |
|---|---|
| `rm fichier`, `rm a b c` | met en corbeille |
| `rm -r dossier`, `rm -rf dossier` | idem pour un dossier |
| `mv a b` | renomme / déplace |
| `mv a b c dossier/` | déplace plusieurs sources |
| `rm` (sans argument) | annule le dernier `rm` |
| `mv` (sans argument) | annule le dernier `mv` |

Options reconnues : `rm -r -R -f -i -d -v` (et formes longues), `mv -f -i -n -v`.

Si un `mv` écrase un fichier existant, l'ancien part en corbeille : `undo` le remet en place.

## Annuler / refaire

```sh
undo            # annule la dernière opération
undo 3          # annule les 3 dernières
undo redo       # refait la dernière annulation
undo redo 2
```

## Historique et restauration

```sh
undo list           # 15 dernières opérations
undo list 50
undo restore rapport    # restaure par nom
undo restore #2         # restaure l'entrée n°2 de « undo list »
```

Si l'emplacement d'origine est déjà occupé, undo propose d'écraser (l'existant part en corbeille), de renommer en `nom (restauré).ext` ou d'ignorer.

## Corbeille

```sh
undo trash          # contenu et taille
undo open           # ouvre la corbeille dans le Finder
undo purge --dry-run            # ce qui serait supprimé
undo purge                      # applique la rétention configurée
undo purge --older-than 7d      # plus vieux que 7 jours (aussi h, min)
undo purge --all                # vide tout (définitif)
```

## Maintenance

```sh
undo doctor         # répare l'accord journal ↔ corbeille, compacte le journal
undo config         # affiche la configuration
undo config init    # crée le fichier de configuration
undo version
undo help
```

## Contourner undo

`/bin/rm`, `/bin/mv`, ou `\rm`, `\mv` (l'antislash désactive l'alias).
