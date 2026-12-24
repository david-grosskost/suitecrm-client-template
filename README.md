# SuiteCRM d'un client — modèle

Modèle des dépôts `suitecrm-client-<client>` : la prod SuiteCRM d'un client, née de sa démo
au passage en prod.

Ce dépôt fait partie de [la plateforme SuiteCRM](https://github.com/david-grosskost/suite-manager/blob/main/docs/plateforme.md) :
la page à lire en premier.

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
(`composer.json`), et son code à lui s'il en a.

## Créer le dépôt d'un client

Le **Suite Manager** fait tout au passage en prod, réglages GitHub compris
([Passer une démo en prod](https://github.com/david-grosskost/suite-manager/blob/main/docs/clients.md#passer-une-démo-en-prod)).
Le détail, pour le refaire à la main ou comprendre un échec :

1. il crée le dépôt depuis ce modèle, nommé `suitecrm-client-<client>` (ex.
   `suitecrm-client-cyclo-simon`), avec le même nom que sa démo sans `demo-` ;
2. il lance **Actions › Initialiser le client** (`init.yml`, depuis `main`) avec le nom du
   client (comme pour sa démo), ses extensions (séparées par des espaces, ex.
   `pwa custom-theme`) et, au besoin, l'adresse https de son logo. Le workflow :
   - lance `make client@init` : `.env`, nom du paquet, titre du `README.md`, et
     l'historique du modèle laissé derrière (le client commence en 1.0.0 : sa première
     version est sa livraison) ;
   - ajoute les extensions à `composer.json` (`david-grosskost/suitecrm-ext-<nom>`, avec
     leur dépôt) et met `composer.lock` à jour pour elles ;
   - garde le logo dans `docs/logo.png` (PNG ou JPEG de 2 Mo au plus, réécrit en PNG) ;
   - ouvre la pull request `chore/init` avec le jeton de la GitHub App du Suite Manager,
     pour que sa CI se lance. À relire puis fusionner.

   Il refuse de tourner une seconde fois (`APP_SLUG` n'est plus `client-template`) : il
   reste dans chaque dépôt client mais ne sert qu'une fois. Il lui faut la variable
   `SUITE_MANAGER_APP_CLIENT_ID` et le secret `SUITE_MANAGER_APP_PRIVATE_KEY`, et l'App
   installée sur le dépôt (Contents et Pull requests en écriture).

   À la main, sans le Suite Manager : sur une branche, `make client@init CLIENT="<Nom du
   client>" ABOUT="<son activité>"`, les extensions dans `require` de `composer.json`,
   `make composer@update`, puis une pull request.
3. Réglages GitHub : ceux de tout dépôt (règles, fusion en squash, GitHub App : voir
   [Réglages GitHub](https://github.com/david-grosskost/suitecrm-devkit/blob/main/docs/reglages-github.md)), puis :
   - environnement **`production`**, avec **Required reviewers**, et ses variables
     `APP_SLUG` (`<client>`), `APP_HOST` (`<client>.<domaine>`), `DEPLOY_HOST`,
     `DEPLOY_USER` (`deploy`) : le serveur de la prod ;
   - environnement **`staging`** ([ci-dessous](#staging-et-lots-dextensions)), et
     environnement **`support`** : les variables de `production`, sans relecteur ;
   - variables de dépôt **`DEMO_DEPLOY_HOST`** (le serveur de la démo, quand le Suite
     Manager ne le donne pas à « Passer en prod » : entrées `demo_host` et `demo_host_key`) et
     **`DEPLOY_KNOWN_HOSTS`** (les empreintes des deux serveurs, celui de la démo et celui
     de la prod) ;
   - secret **`DEPLOY_SSH_KEY`** : une clé propre au dépôt, dont la partie publique est
     autorisée sur les serveurs par **Actions › Autoriser une clé** de suitecrm-core
     (approbation de David) ;
   - secrets **`OVH_APPLICATION_KEY`**, **`OVH_APPLICATION_SECRET`** et
     **`OVH_CONSUMER_KEY`** : la clé qui écrit les adresses dans le DNS.

## Passer la démo en prod

Quand le client signe, le Suite Manager lance ce workflow. À la main :
**Actions › Passer en prod › Run workflow**, le tag de la dernière
release dans « Use workflow from », le nom de la démo (comme à sa création, ex. `Cyclo
Simon`) et, pour confirmer, le nom de la prod (`<client>`). Deux approbations : le
déploiement d'une prod neuve, puis le passage de la démo.

Ce que le prospect a saisi dans sa démo devient la prod : ses fiches, les comptes du
commercial et du prospect, le logo, les extensions installées. Les données de démo sont
retirées, et `admin` reprend le mot de passe de la prod (à usage unique). **Une seule
fois** : une prod déjà passée en prod est refusée, pour ne jamais écraser les saisies du
client. Ensuite :

1. régler le serveur d'envoi des e-mails du client (celui de la démo n'existe pas en
   prod), depuis la fiche du client dans le Suite Manager, ou à la main dans l'environnement
   GitHub `production` : variables `SMTP_HOST`, `SMTP_PORT`
   (587 par défaut), `SMTP_SECURITY` (`tls` par défaut, `ssl` ou `none`), `SMTP_USER`,
   `SMTP_FROM_ADDRESS`, `SMTP_FROM_NAME` et secret `SMTP_PASSWORD`, puis redéployer la
   prod (**Deploy**) : SuiteCRM les applique à chaque démarrage (image du core 0.33.0 ou
   plus, ligne `FROM` de `.docker/Dockerfile`). Sans `SMTP_HOST`, le régler dans SuiteCRM
   (Administration › Paramètres des e-mails) ;
2. supprimer la démo quand le client est content (workflow « Supprimer une démo » du core).

## Staging et lots d'extensions

Le staging (`staging-<client>`) est une copie de la prod du client, avec ses vraies données,
pour essayer une version et de nouvelles extensions avant de les livrer. Aucun e-mail n'en
part (tout reste dans son Mailpit) ; il se supprime à tout moment.

- **Actions › Staging › Run workflow** : « Use workflow from » le tag de la version à
  essayer (ou `main` pour la dernière release), recopier ou non les données de la prod (la
  copie attend l'approbation du relecteur de la prod), et les extensions du lot à essayer.
- **Actions › Supprimer le staging** : taper son nom pour confirmer.

**Livrer un lot** :

1. une pull request ajoute les extensions du lot au `composer.json`
   (`feat: lot 1, …` : release-please en fait une version et son changelog) ;
2. après la release, **Staging** avec cette version et les extensions du lot ; recette ;
3. **Deploy** en `production` avec la même version, puis **Installer des extensions**
   (environnement `production`, approbation) avec le même lot.

Réglages : l'environnement GitHub **`staging`** (`APP_SLUG` = `staging-<client>`,
`APP_HOST`, `DEPLOY_HOST` : son serveur, qui peut ne pas être celui de la prod) ; la clé
`DEPLOY_SSH_KEY` ouvre aussi ce serveur, et `DEPLOY_KNOWN_HOSTS` le connaît.

**Adresses** : chaque déploiement fait pointer l'adresse de l'instance vers son serveur
(API OVH, secrets `OVH_*` du dépôt) ; la suppression du staging retire les siennes.

## Changer de serveur

**Actions › Déménager** change le serveur de la prod ou du staging. Le Suite Manager le
lance (« Modifier l'emplacement sur les serveurs ») : il autorise d'abord la clé du dépôt
sur le nouveau serveur, puis écrit `DEPLOY_HOST` une fois le déménagement réussi (le
workflow ne le fait pas). Une prod : coupure de quelques minutes, approbation du relecteur
de la prod, l'ancienne instance reste arrêtée sur l'ancien serveur. Un staging : recréé
avec une copie de la prod. Détails : `docs/workflows.md` du devkit, « Déménager une
instance ».

## Retirer le client

**Actions › Retirer le client** efface le client des serveurs, à la fin d'un essai ou
d'un contrat : le staging et ses adresses, puis, après l'approbation du relecteur de la
prod, la prod et ses adresses, une ancienne copie laissée par un déménagement, et ses
sauvegardes et copies de secours (case cochée par défaut). Le Suite Manager le lance
(« Retirer un client »), puis retire la clé de déploiement, le dépôt et son image.
Détails : `docs/workflows.md` du devkit, « Retirer un client ».

## En local

```bash
make app@install     # https://<client>.dev.localhost
make db@seed         # données de démo, si besoin
make app@update      # après un changement d'extension ou de version du core
```

**Reproduire un problème du client avec ses vraies données** : `make app@install DATA=prod`
lance « Copie pour le support » et installe la copie, chiffrée pour ce poste.
`make app@uninstall` ensuite, dès que le problème est compris
([Support d'un client](https://github.com/david-grosskost/suitecrm-devkit/blob/main/docs/workflows.md#support-dun-client)).

## Mettre à jour

| Quoi | Comment |
|---|---|
| le core (SuiteCRM, configuration, ses extensions) | pull request Dependabot sur `.docker/Dockerfile` |
| une extension du client | pull request Dependabot sur `composer.json` |
| ajouter une extension | `require` de `composer.json`, puis `make composer@update` |
| le devkit | `composer.json` et les workflows ensemble, à la main |

Les commits `feat`, `fix` et `deps` fusionnés préparent une release (release-please) : fusionner
sa pull request la publie, avec son image sur GHCR.
La prod se déploie ensuite à la main : **Actions › Deploy › Run workflow**, le tag de la
release dans « Use workflow from », l'environnement `production`, puis l'approbation.

Chaque lundi, **Scan** cherche les failles connues dans l'image de la dernière release. Un échec
envoie un e-mail : publier une nouvelle version, qui reconstruit l'image, puis la déployer.
