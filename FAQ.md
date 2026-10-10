# FAQ

**Comment supprimer vraiment, tout de suite ?**
`/bin/rm` ou `\rm`. Ou `rm` puis `undo purge --all` pour vider la corbeille.

**Mon disque se remplit.**
`undo trash` montre la taille. Baissez `max_trash_gb` ou `retention_days` (voir [[Configuration]]), ou lancez `undo purge`.

**`which undo` ne pointe pas vers `~/.local/bin/undo`.**
`~/.local/bin` doit être placé avant les autres dossiers dans le `PATH` de `~/.zshrc`.

**Un script qui utilise `rm` passe-t-il par undo ?**
Non. Les alias ne valent que dans le shell interactif, ce qui évite de remplir la corbeille avec les fichiers temporaires des scripts.

**La corbeille contient des fichiers que `undo list` ne connaît pas.**
`undo doctor` les « adopte » : ils redeviennent restaurables (vers `~/undo_restauré/`).

**Linux ?**
Pas pour l'instant : le code utilise Darwin et le Finder.

**Ça remplace Time Machine ?**
Non. undo protège des erreurs de frappe dans le terminal, pas d'une panne de disque.
