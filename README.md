# TaskFlow

TaskFlow est un petit gestionnaire de tâches qui s'utilise dans le terminal. Il est écrit en Python et enregistre les tâches dans un fichier `tasks.json`, créé dans le dossier où on lance la commande.

Projet réalisé seul, pour le cours DevOps (M1 Cybersécurité, ESGITECH). Le squelette, avec les commandes `add` et `list` et les tests, vient du sujet. Les commandes `done`, `delete`, `search` et `stats` ont été ajoutées chacune dans une branche et une Pull Request.

## Installation

Il faut Git et Python 3.10 ou plus.

```
git clone https://github.com/mlbchesgi/taskflow.git
cd taskflow
python -m venv .venv
```

Installer pytest sous Windows :

```
.venv\Scripts\python -m pip install -r requirements.txt
```

Sous Linux ou macOS :

```
.venv/bin/python -m pip install -r requirements.txt
```

L'application elle-même n'a besoin d'aucune bibliothèque. Seuls les tests utilisent pytest.

## Utilisation

| Commande | Effet |
|---|---|
| `python -m taskflow.cli add "Réviser Git" --priority haute` | Ajoute une tâche. Priorités possibles : `basse`, `normale`, `haute` |
| `python -m taskflow.cli list` | Affiche toutes les tâches |
| `python -m taskflow.cli list --pending` | Affiche seulement les tâches à faire |
| `python -m taskflow.cli done 1` | Marque la tâche 1 comme terminée |
| `python -m taskflow.cli delete 2` | Supprime la tâche 2 |
| `python -m taskflow.cli search git` | Cherche un mot, sans tenir compte des majuscules |
| `python -m taskflow.cli stats` | Affiche le total, les tâches terminées et les tâches restantes |

Exemple :

```
> python -m taskflow.cli add "Réviser Git" --priority haute
Tâche #1 ajoutée : Réviser Git
> python -m taskflow.cli add "Acheter du pain"
Tâche #2 ajoutée : Acheter du pain
> python -m taskflow.cli done 1
Tâche #1 terminée
> python -m taskflow.cli list
[x] #1 Réviser Git (haute)
[ ] #2 Acheter du pain (normale)
> python -m taskflow.cli stats
Total : 2 | Terminées : 1 | Restantes : 1
```

## Tests

Sous Windows :

```
.venv\Scripts\python -m pytest
```

Sous Linux ou macOS :

```
.venv/bin/python -m pytest
```

Les 8 tests doivent passer.

## Organisation du code

- `taskflow/cli.py` : lit les commandes tapées dans le terminal
- `taskflow/tasks.py` : ajoute, termine, supprime, cherche et compte les tâches
- `taskflow/storage.py` : lit et enregistre `tasks.json`
- `tests/test_tasks.py` : les tests

## Méthode de travail

Le projet suit le GitHub Flow : une issue par fonctionnalité, une branche `feature/...`, une Pull Request, puis la fusion dans `main`. La branche `main` est protégée : aucun changement n'y entre sans Pull Request.
