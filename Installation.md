# Installation

## Prérequis

- macOS
- `swiftc`, fourni par les outils de ligne de commande Xcode : `xcode-select --install`

## Compiler et installer

```sh
git clone https://github.com/bini74/undo.git
cd undo
./install.sh
```

Le script compile `undo.swift` en mode optimisé et place le binaire dans `~/.local/bin/undo`.

## Brancher les alias

Dans `~/.zshrc` (ou `~/.bashrc`) :

```sh
export PATH="$HOME/.local/bin:$PATH"
alias rm="undo rm"
alias mv="undo mv"
```

Ouvrez un nouveau terminal, puis vérifiez :

```sh
which undo        # → ~/.local/bin/undo
undo version
```

Les alias ne s'appliquent qu'au shell interactif : vos scripts continuent d'utiliser le vrai `rm`/`mv`, ce qui est voulu.

## Mettre à jour

```sh
cd undo && git pull && ./install.sh
```

## Désinstaller

Retirez les deux alias, puis :

```sh
\rm ~/.local/bin/undo
\rm -rf ~/.undo_trash ~/.undo_log.jsonl ~/.config/undo   # supprime aussi la corbeille
```
