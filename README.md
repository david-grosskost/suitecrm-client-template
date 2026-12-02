# SuiteCRM d'un client — modèle

Modèle des dépôts `suitecrm-client-<client>` : la prod SuiteCRM d'un client, née de sa démo
au passage en prod (étape 3 du cycle de vie d'un projet client).

Un dépôt client est **léger** :

- son **image** part de celle de [suitecrm-core](https://github.com/david-grosskost/suitecrm-core)
  (`.docker/Dockerfile`, ligne `FROM`) et n'y ajoute que **ses versions des extensions**
  (`composer.json`) : SuiteCRM, sa configuration française, les scripts et les autres
  extensions viennent du core ;
- les **fichiers de l'instance** (Compose, `.env.local.example`) et les **commandes**
  (`make app@…`, `db@…`, `user@…`, `extensions@…`) viennent du
  [devkit](https://github.com/david-grosskost/suitecrm-devkit) ;
- **Dependabot** propose chaque semaine les nouvelles versions du core et des extensions du
  client : une pull request, une release, puis un déploiement à la main.

Le dépôt ne contient que ce qui est propre au client : son nom (`.env`), ses extensions
(`composer.json`), et plus tard son code à lui s'il en a.

## Créer le dépôt d'un client

1. Sur GitHub, **Use this template › Create a new repository**, nommé
   `suitecrm-client-<client>` (ex. `suitecrm-client-cyclo-simon`), avec le même nom
   que sa démo sans `demo-`.
2. Dans le nouveau dépôt :
   - `.env` : `APP_SLUG=<client>` et `APP_IMAGE=ghcr.io/david-grosskost/suitecrm-client-<client>` ;
   - `composer.json` : `"name": "david-grosskost/suitecrm-client-<client>"`, et dans
     `require` les extensions du client (`"david-grosskost/suitecrm-ext-pwa": "^0.1"`…) ;
   - `make composer@update`, qui écrit `composer.lock` (à versionner).
3. Réglages GitHub : ceux de tout dépôt (règles, fusion en squash, `RELEASE_TOKEN` : voir
   `docs/reglages-github.md` du devkit), puis :
   - environnement **`production`**, avec **Required reviewers**, et ses variables
     `APP_SLUG` (`<client>`), `APP_HOST` (`<client>.<domaine>`), `DEPLOY_HOST`,
     `DEPLOY_USER` (`deploy`), `DEPLOY_KNOWN_HOSTS` : le serveur de la prod ;
   - secret **`DEPLOY_SSH_KEY`** : une clé propre au dépôt, dont la partie publique est
     dans `/home/deploy/.ssh/authorized_keys` du serveur (option `restrict`).

## En local

```bash
make app@install     # https://<client>.dev.localhost
make db@seed         # données de démo, si besoin
make app@update      # après un changement d'extension ou de version du core
```

## Mettre à jour

| Quoi | Comment |
|---|---|
| le core (SuiteCRM, configuration, ses extensions) | pull request Dependabot sur `.docker/Dockerfile` |
| une extension du client | pull request Dependabot sur `composer.json` |
| ajouter une extension | `require` de `composer.json`, puis `make composer@update` |
| le devkit | `composer.json` et les workflows ensemble, à la main |

Chaque pull request fusionnée produit une release (release-please) et son image sur GHCR.
La prod se déploie ensuite à la main : **Actions › Deploy › Run workflow**, le tag de la
release dans « Use workflow from », l'environnement `production`, puis l'approbation.
