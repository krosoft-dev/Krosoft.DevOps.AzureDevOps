# Krosoft.DevOps.AzureDevOps

Templates Azure DevOps partagés par les repos Krosoft hébergés sur GitHub (endpoint `github.com_krosoft-dev`).

| Template | Usage |
|---|---|
| `templates/pipelines/node/ui-deploy-template.yml` | Front statique (build Vite) servi par nginx : image construite avec `templates/docker/ui/`, déployée par SSH derrière Traefik. |
| `templates/pipelines/node/api-deploy-template.yml` | API Node construite avec le `Dockerfile` du repo : compose tiré de `templates/docker/api/docker-compose.template.yml` (Traefik sur `Host && PathPrefix`, réseaux externes, limite mémoire), variables secrètes écrites dans le `.env` du conteneur. Étapes de l'appelant avant le démarrage (`postCopySteps`) et à la fin (`postDeploySteps`). Le `Dockerfile` reste dans le repo (il dépend de l'app) et reçoit en build-arg `NODE_VERSION` (de `templates/docker/api/.env`), `APP_VERSION`, `BUILD_DATE` (ISO, UTC) et `BUILD_COMMIT` ; il déclare (`ARG`) ceux qu'il utilise. |
| `templates/pipelines/dotnet/build-template.yml` | Build et tests .NET. |
| `templates/pipelines/node/api-deploy-with-database-template.yml` | Comme `api-deploy-template.yml`, avec création du rôle et de la base Postgres (s'ils manquent) avant le démarrage, à partir d'une URL de connexion (`databaseUrlVariable`, `databaseContainer`, `databaseAdminUser`). Les deux partagent `templates/jobs/node/api-deploy-environment-template.yml`. |
| `templates/steps/ssh/postgres-database-template.yml` | Crée s'ils manquent le rôle et la base d'une URL Postgres dans un conteneur du serveur (idempotent). |
| `templates/pipelines/ssh/*` | Installation de Docker et test SSH sur un serveur. |
