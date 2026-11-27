---
title: GitHub
weight: 49
---

Que ce soit pour publier en SSH ou en FTP, il faut utiliser une action GitHub, c'est à dire une tâche qui va s'exécuter à chaque modification du site.

## SSH

Assurez-vous d'avoir toutes l'informations nécessaires :
- `SSH_HOST` : `[serveur hôte ci-dessus]`
- `SSH_PORT` : `[port SSH (par défaut 22)]`
- `SSH_PRIVATE_KEY` : `[la clé privée SSH]`
- `SSH_USER` : `[nom de l'utilisateur ci-dessus]`
- `SSH_WORKDIR` : `[dossier vers le site (exemple : /var/www)]`

### Configuration du déploiement

Aller sur GitHub, dans "Settings", "Secrets and variables", "Actions", puis dans l'onglet "Secrets", définissez les *repository secrets* ci-dessus.

Créer l'action automatisée dans le fichier `.github/workflows/deploy.yml`

```yaml {filename=".github/workflows/deploy.yml"}
name: ssh

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    name: Compilation du site Hugo et déploiement SSH
    runs-on: ubuntu-latest
    concurrency:
      group: ${{ github.workflow }}
      cancel-in-progress: true
    steps:
      - name: Récupération des données
        uses: actions/checkout@v6
        with:
          submodules: true

      - name: Installation de Node
        uses: actions/setup-node@v6
        with:
          node-version: 'lts/*'
          cache: 'yarn'

      - name: Installation des dépendances JavaScript
        run: yarn install --frozen-lockfile

      - name: Installation de Hugo
        uses: noesya/actions-hugo@release
        with:
          hugo-version: '0.165.0'
          extended: true

      - name: Compilation du site
        run: yarn osuny build

      - name: Installation de la clé SSH
        uses: shimataro/ssh-key-action@v2
        with:
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          known_hosts: 'just-a-placeholder-so-we-dont-get-errors'

      - name: Ajout dans les hôtes SSH connus
        run: ssh-keyscan -p ${{ secrets.SSH_PORT }} -H ${{ secrets.SSH_HOST }} >> ~/.ssh/known_hosts

      - name: Déploiement rsync
        run: rsync -avz --delete -e "ssh -p ${{ secrets.SSH_PORT }}" ./public/ ${{ secrets.SSH_USER }}@${{ secrets.SSH_HOST }}:${{ secrets.SSH_WORKDIR }}/

      - name: Notification Slack en cas d'échecs
        uses: rtCamp/action-slack-notify@v2
        if: failure()
        env:
          SLACK_WEBHOOK: ${{ secrets.SLACK_WEBHOOK_URL }}
          SLACK_TITLE: 'Problem on repo ${{ github.event.repository.name }}'
          SLACK_COLOR: '#FF0000'
```

## FTP

Assurez-vous d'avoir toutes l'informations nécessaires :
- `FTP_HOSTNAME` : `[serveur hôte ci-dessus]`
- `FTP_USERNAME` : `[nom de l'utilisateur ci-dessus]`
- `FTP_PASSWORD` : `[mot de passe ci-dessus]`
- `FTP_PORT` : `21`
- `FTP_LOCAL_DIR` : `./public/`
- `FTP_SERVER_DIR` : `[dossier vers le site]/`

*NOTE : Ne pas oublier le `/` à la fin du `FTP_SERVER_DIR`. Exemple : `/var/www/`*

## Configuration du déploiement

Aller sur GitHub, dans "Settings", "Secrets and variables", "Actions", puis dans l'onglet "Secrets", définissez les *repository secrets* ci-dessus.

Créer l'action automatisée dans le fichier `.github/workflows/deploy.yml`

```yaml {filename=".github/workflows/deploy.yml"}
name: ftp

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    name: Compilation du site Hugo et déploiement FTP
    runs-on: ubuntu-latest
    concurrency:
      group: ${{ github.workflow }}
      cancel-in-progress: true
    steps:
      - name: Récupération des données
        uses: actions/checkout@v6
        with:
          submodules: true

      - name: Installation de Node
        uses: actions/setup-node@v6
        with:
          node-version: 'lts/*'
          cache: 'yarn'

      - name: Installation des dépendances JavaScript
        run: yarn install --frozen-lockfile

      - name: Installation de Hugo
        uses: noesya/actions-hugo@release
        with:
          hugo-version: '0.165.0'
          extended: true

      - name: Compilation du site
        run: yarn osuny build

      - name: SFTP Deploy
        uses: SamKirkland/FTP-Deploy-Action@v4.3.4
        with:
          server: ${{ secrets.FTP_HOSTNAME }}
          username: ${{ secrets.FTP_USERNAME }}
          password: ${{ secrets.FTP_PASSWORD }}
          local-dir: ${{ secrets.FTP_LOCAL_DIR }}
          server-dir: ${{ secrets.FTP_SERVER_DIR }}

      - name: Notification Slack en cas d'échecs
        uses: rtCamp/action-slack-notify@v2
        if: failure()
        env:
          SLACK_WEBHOOK: ${{ secrets.SLACK_WEBHOOK_URL }}
          SLACK_TITLE: 'Problem on repo ${{ github.event.repository.name }}'
          SLACK_COLOR: '#FF0000'
```
