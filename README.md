# Chocolatine ⚙️

**Un pipeline CI/CD GitHub Actions qui compile, teste, mesure la couverture et analyse le code d'une application C + TypeScript, et ne publie que du code validé.**

![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF) ![C](https://img.shields.io/badge/CLI-C%20%2F%20clang-A8B9CC) ![TypeScript](https://img.shields.io/badge/GUI-TypeScript%20%2F%20React-3178C6) ![Tests](https://img.shields.io/badge/tests-Criterion%20%7C%20Vitest-25A162)

## Contexte

Projet **DevOps** (module T-DOP-502) réalisé seule à **Epitech Marseille**, dans le cadre du **MSc Pro**, en décembre 2026.

Objectif : écrire le pipeline d'intégration et de déploiement continus de l'application **Infinite Calc**, une calculatrice en précision arbitraire en deux parties :

- `cli/` : une calculatrice en ligne de commande en **C** (`./infinite_calc "2 ^ 100 + 1"`) ;
- `gui/` : une interface web en **TypeScript / React** (Vite).

Le code fourni contenait des **bugs volontaires** : le pipeline devait les détecter, puis il fallait les corriger pour qu'il passe au vert.

## Fonctionnement du pipeline

Le workflow est dans [`.github/workflows/chocolatine.yml`](.github/workflows/chocolatine.yml). Il se lance à chaque `push` (toutes les branches) et à chaque `pull_request`.

```mermaid
flowchart LR
    push([push / pull_request]) --> cli[Check CLI<br/>make · Criterion · gcovr · clang-tidy]
    push --> gui[Check GUI<br/>npm ci · build · Vitest + couverture · ESLint]
    cli --> mirror[Push to mirror<br/>SSH ed25519]
    gui --> mirror
    mirror --> epitech[(Dépôt de rendu Epitech)]
```

Les deux jobs de vérification tournent **en parallèle**. Le mirror attend les deux (`needs`) : **si un seul check échoue, rien n'est publié**. Le mirror ne se fait que sur un `push`, jamais sur une pull request.

### Check CLI (C)

Sur `ubuntu-latest`, dans `cli/` :

| Étape | Commande |
| --- | --- |
| Installer les outils | `apt-get install` clang, make, Criterion, gcovr, llvm, clang-tidy |
| Build | `make` |
| Tests unitaires (Criterion) | `make tests_run` |
| Couverture (gcovr) | `make coverage` |
| Analyse statique | `make lint` (clang-tidy, tous les avertissements traités comme des erreurs) |

### Check GUI (TypeScript)

Dans un conteneur **`node:24`**, dans `gui/` :

| Étape | Commande |
| --- | --- |
| Cache npm et cache TypeScript | `actions/cache` |
| Installer les dépendances | `npm ci` |
| Build | `npm run build` (`tsc -b && vite build`) |
| Tests et couverture | `npm run coverage` (Vitest + coverage-v8) |
| Lint | `npm run lint` (ESLint) |

### Push to mirror

Récupère tout l'historique (`fetch-depth: 0`) et pousse la branche validée vers le dépôt de rendu Epitech par **SSH**, avec `yesolutions/mirror-action`.

## Choix techniques

- **3 actions externes maximum** (contrainte du sujet) : `actions/checkout`, `actions/cache` et `yesolutions/mirror-action`. Tout le reste passe par les commandes du projet (`make`, `npm`).
- **`container: node:24`** : `actions/setup-node` n'était pas autorisée, j'utilise donc une image Docker qui contient déjà Node.
- **`npm ci`** plutôt que `npm install` : installe exactement les versions du `package-lock.json`, sans le modifier. Le build est reproductible.
- **Deux caches** : dépendances npm (clé = hash du `package-lock.json`) et compilation incrémentale TypeScript (clé = hash de `gui/src`).
- **Timeouts** : 10 min par job de vérification, 5 min pour les installations et le mirror, au lieu des 360 min par défaut. Un job bloqué ne consomme pas de minutes inutilement.
- **`PUSH_ALL_REFS: "false"`** : seule la branche qui vient d'être validée est poussée, pas toutes les branches.
- **Condition `if: github.repository == 'liloutbbt/chocolatine-source'`** sur les jobs : le workflow est copié avec le code dans le dépôt Epitech. Sans cette condition, il s'y relancerait et tenterait un mirror vers lui-même. Le dépôt Epitech ne reçoit que du code déjà validé, il n'a donc pas besoin de refaire les vérifications.

### Secrets

- Clé SSH générée avec `ssh-keygen -t ed25519`.
- Clé **publique** ajoutée à mon compte GitHub et autorisée pour l'organisation Epitech (SSO).
- Clé **privée** stockée dans le secret `GIT_SSH_PRIVATE_KEY` du dépôt source. Elle n'apparaît ni dans le code ni dans l'historique, et GitHub la masque (`***`) dans les logs.

### Bug trouvé dans l'action de mirror

En version 0.7.0, `yesolutions/mirror-action` ne lit pas le fichier `known_hosts` fourni (le `~` du chemin n'est pas remplacé), donc la connexion SSH échoue. La correction n'était pas encore mergée ([PR #19](https://github.com/yesolutions/mirror-action/pull/19)). Contournement : `GIT_SSH_NO_VERIFY_HOST: "true"`, qui désactive la vérification de l'hôte en attendant le correctif.

## Technologies

GitHub Actions, YAML, SSH (ed25519), Docker (`node:24`) · **C** : clang, Make, Criterion, gcovr, llvm-cov, clang-tidy · **TypeScript** : React 19, Vite, Vitest, ESLint, npm.

## Lancer les vérifications en local

```sh
# CLI (nécessite clang, make, Criterion, gcovr, clang-tidy)
cd cli && make && make tests_run && make coverage && make lint

# GUI (nécessite Node.js 24)
cd gui && npm ci && npm run build && npm run coverage && npm run lint
```

> **Note sur ce dépôt** : c'est une copie de présentation du dépôt source `liloutbbt/chocolatine-source`, avec tout son historique. Les jobs sont limités au dépôt source par la condition `if: github.repository == ...`, ils apparaissent donc comme « skipped » ici et aucun mirror n'est tenté.

## Ce que j'ai réalisé

- **Le workflow complet** : deux jobs de vérification parallèles, mirror conditionné à leur réussite, caches, timeouts, conteneur Node, condition anti-boucle.
- **La mise en place du déploiement par SSH** : génération de la clé ed25519, clé publique sur GitHub, clé privée dans les secrets.
- **Le diagnostic du bug de l'action de mirror** (`known_hosts` ignoré) et son contournement documenté.
- **La correction des bugs volontaires**, trouvés grâce au pipeline :
  - **C** : erreur de compilation (`;` manquant), mauvais nom de fonction, retenue finale perdue dans l'addition, signe ignoré dans la division, zéros de tête non supprimés, priorité et associativité des opérateurs dans le parseur (`^` associatif à droite, `+`/`-` à gauche), puis les avertissements clang-tidy (accolades, nombres magiques, types `size_t`).
  - **TypeScript** : erreurs de build (fonction mal nommée, types `string`/`number`, `any`, dépendances de `useEffect`), tests aux résultats attendus faux (`-2 + 5`, `-4 × -5`, `9 / 3`, `-2 ^ 2`), division au mauvais niveau de priorité, expression régulière de validation non ancrée, puis les erreurs ESLint (`var`, `!=`).

## Ce que j'ai appris

- Concevoir un pipeline CI/CD qui bloque le déploiement tant que tout n'est pas vert.
- Paralléliser des jobs et les accélérer avec du cache et des timeouts.
- Gérer un secret de déploiement (clé SSH) sans jamais l'exposer.
- Lire le code d'une action tierce pour comprendre un échec et le contourner proprement.
- Utiliser les outils de qualité de deux écosystèmes : Criterion, gcovr et clang-tidy en C ; Vitest et ESLint en TypeScript.

---

## English summary

**Chocolatine** is a DevOps project from **Epitech Marseille (MSc Pro)**: a **GitHub Actions CI/CD pipeline** for *Infinite Calc*, an arbitrary-precision calculator with a **C command-line tool** and a **TypeScript/React GUI**. Two jobs run in parallel: the C job builds with `make`, runs **Criterion** unit tests, measures coverage with **gcovr** and lints with **clang-tidy**; the TypeScript job runs `npm ci` in a `node:24` container, builds, runs **Vitest** tests with coverage and **ESLint**. Only when both pass does a third job mirror the code to the Epitech submission repository over **SSH (ed25519 key stored in GitHub secrets)**. The pipeline uses npm/TypeScript caches, timeouts and at most 3 external actions.

**My part:** the whole workflow, the SSH deployment setup, a documented workaround for a bug in the mirror action (`known_hosts` ignored), and fixing the intentional bugs planted in the C and TypeScript code. In this showcase copy, jobs are restricted to the original source repository, so they show as skipped.
