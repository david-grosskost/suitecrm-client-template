# SuiteCRM d'un client

Ce dépôt est **la prod SuiteCRM d'un client** des projets de David Grosskost (ou le modèle
de ces dépôts) : l'image de suitecrm-core, plus les extensions du client.

## Avec qui tu travailles

La personne en face n'est pas forcément développeur. Parle en français, en mots métier,
sans jargon ; fais toi-même le travail technique et explique ce que tu vérifies et pourquoi.

## Règles qui ne se discutent pas

- **Ne jamais modifier SuiteCRM ni le core ici** : ce qui manque se fait dans une extension
  (son propre dépôt) ou dans suitecrm-core, puis arrive par Dependabot.
- **Tout passe par une pull request relue par un humain** : jamais de push sur `main`.
- **Aucun secret** dans le code, les commits ou la conversation.
- **La prod d'un client** : jamais de déploiement, de restauration ou de suppression sans
  l'accord explicite de la personne.
- Code, commentaires et messages de commit **en anglais** (Conventional Commits) ; textes
  visibles par l'utilisateur **en français**.

## Où mettre quoi

| Fichier | Pour |
|---|---|
| `.env` | le nom du client (`APP_SLUG`) et son image (`APP_IMAGE`) |
| `composer.json` | ses extensions (`require`) |
| `.docker/Dockerfile` | la version du core (ligne `FROM`, montée par Dependabot) |

Le reste (fichiers Compose, commandes `make`) vient du devkit : `make` les liste.
