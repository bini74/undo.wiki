# Configuration

Fichier optionnel : `~/.config/undo/config.json`. Créez-le avec `undo config init`, puis modifiez-le.

```json
{
  "retention_days": 30,
  "max_trash_gb": 5,
  "confirm_over_files": 1000,
  "auto_purge": true
}
```

| Clé | Défaut | Rôle |
|---|---|---|
| `retention_days` | `30` | âge au-delà duquel un élément est purgé définitivement |
| `max_trash_gb` | `5` | taille max de la corbeille ; au-delà, les plus anciens partent d'abord |
| `confirm_over_files` | `1000` | sans `-f`, demande confirmation au-delà de ce nombre d'éléments |
| `auto_purge` | `true` | purge automatique (au plus une fois par heure, lors d'une opération) |

## Variable d'environnement

`UNDO_HOME` remplace le dossier personnel utilisé pour la corbeille, le journal et la configuration. C'est pratique pour tester sans toucher à vos vraies données :

```sh
UNDO_HOME=/tmp/essai undo rm fichier
```
