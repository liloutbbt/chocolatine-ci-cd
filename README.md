# Chocolatine

Projet Epitech : un pipeline CI/CD avec GitHub Actions pour l'application **Infinite Calc**.
Il y a deux parties : `cli/` (en C) et `gui/` (en TypeScript).

À chaque push, le pipeline vérifie que le code compile, que les tests passent et que le lint est bon.
Si tout est vert, le code est copié (mirror) vers le dépôt Epitech, qui ne contient que du code validé.

Le workflow est dans `.github/workflows/chocolatine.yml`.

## Quand le workflow se lance

- `push` : à chaque push, sur toutes les branches.
- `pull_request` : pour vérifier le code d'une PR avant de la merger.

Le mirror ne se fait que sur un `push`, jamais sur une pull request.

## Les jobs

```
Check CLI  ──┐
             ├──> Push to mirror
Check GUI  ──┘
```

Check CLI et Check GUI tournent **en parallèle**. Push to mirror attend les deux (`needs`).
Si un seul check échoue, le workflow est rouge et le mirror ne se fait pas.

### Check CLI

Dossier `cli/`, sur `ubuntu-latest`.

| Étape | Commande |
|---|---|
| Installer les outils | `apt-get install` (clang, make, criterion, gcovr, clang-tidy...) |
| Build | `make` |
| Tests | `make tests_run` |
| Couverture | `make coverage` |
| Lint | `make lint` |

### Check GUI

Dossier `gui/`, dans le conteneur `node:24`.

| Étape | Commande |
|---|---|
| Cache npm | `actions/cache` sur `~/.npm` |
| Cache TypeScript | `actions/cache` sur `tsconfig.tsbuildinfo` |
| Installer les dépendances | `npm ci` |
| Build | `npm run build` |
| Tests et couverture | `npm run coverage` |
| Lint | `npm run lint` |

### Push to mirror

Il récupère tout l'historique (`fetch-depth: 0`), puis pousse la branche vers le dépôt Epitech
avec `yesolutions/mirror-action`. Il n'installe rien, c'est un job léger.

## Mes choix

- **Seulement 3 actions externes** : `actions/checkout`, `actions/cache` et `yesolutions/mirror-action`, comme demandé dans le sujet. Le reste utilise les commandes du projet (`make`, `npm`).
- **`container: node:24`** : `actions/setup-node` n'est pas autorisée, donc j'utilise une image Docker qui contient déjà Node.
- **`npm ci` et pas `npm install`** : `npm ci` installe exactement les versions du `package-lock.json` et ne le modifie pas. L'installation est donc toujours la même, ce qu'on veut en CI.
- **Cache** : un cache pour les dépendances npm (clé = hash du `package-lock.json`) et un cache pour la compilation TypeScript (clé = hash de `gui/src`). Le pipeline est plus rapide.
- **Timeouts** : 10 min par job de check, 5 min pour les installations et pour le mirror. Un job bloqué ne tourne pas indéfiniment (par défaut, c'est 360 min).
- **Versions** : `checkout@v7`, `cache@v5`, `mirror-action@v0.7.0`, ce sont les dernières versions.
- **`PUSH_ALL_REFS: "false"`** : par défaut, l'action pousse toutes les branches. Là, elle ne pousse que la branche qui vient d'être validée.
- **`if: github.repository == 'liloutbbt/chocolatine-source'`** sur tous les jobs :
  - évite une boucle de mirror (le workflow est aussi copié dans le dépôt Epitech) ;
  - le dépôt Epitech ne reçoit que du code déjà validé, donc pas besoin de refaire les checks, et l'organisation n'a pas de minutes Actions.
- **`GIT_SSH_NO_VERIFY_HOST: "true"`** : la version 0.7.0 de mirror-action a un bug, le fichier `known_hosts` n'est pas lu (`~` n'est pas remplacé). La correction n'est pas encore mergée ([PR #19](https://github.com/yesolutions/mirror-action/pull/19)).

## Les secrets

- Clé SSH créée avec `ssh-keygen -t ed25519`.
- La **clé publique** est sur mon compte GitHub, autorisée pour l'organisation Epitech (SSO).
- La **clé privée** est dans le secret `GIT_SSH_PRIVATE_KEY` du dépôt source. Elle n'est jamais dans le code ni dans l'historique, et GitHub l'affiche `***` dans les logs.

## Lancer les vérifications en local

```sh
cd cli && make && make tests_run && make lint
cd gui && npm ci && npm run build && npm run coverage && npm run lint
```
