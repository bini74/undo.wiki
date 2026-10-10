# Fonctionnement

## Fichiers

| Chemin | Contenu |
|---|---|
| `~/.undo_trash/` | la corbeille ; chaque élément est nommé `UUID_nomOriginal` |
| `~/.undo_log.jsonl` | le journal, une ligne JSON par événement |
| `~/.config/undo/config.json` | la configuration (optionnelle) |

## Le journal

Le journal est **append-only** : on n'y réécrit jamais une ligne, on en ajoute. Quatre types d'événements :

- `op` : une opération `rm` ou `mv`, avec ses éléments (chemin d'origine, chemin en corbeille, ou source/destination) ;
- `undo` / `redo` : annulation ou rétablissement de certains éléments d'une opération ;
- `purge` : éléments supprimés définitivement.

L'état de chaque élément (actif, annulé, purgé) se reconstruit en relisant le journal. Il est compacté automatiquement, et `undo doctor` le compacte aussi.

Un verrou (`flock` sur `~/.undo_trash/.lock`) évite que deux terminaux écrivent en même temps.

## Garde-fous

undo refuse de toucher à :

- `/`, votre dossier personnel, `/Users`, `/System`, `/Library`, `/Applications`, `/bin`, `/sbin`, `/usr`, `/etc`, `/var`, `/opt`, `/private`, `/tmp`, `/Volumes`, `/dev`, `/cores` ;
- la racine d'un volume (`/Volumes/Disque`) ;
- la corbeille elle-même, ou un dossier qui la contient ;
- le répertoire courant.

Sans `-f`, il demande confirmation au-delà de 1000 éléments (voir [[Configuration]]).

## Même disque, autre disque

Sur le même volume, la mise en corbeille est un simple renommage, donc instantanée quelle que soit la taille. Depuis un autre volume, les données sont copiées vers `~/.undo_trash`.
