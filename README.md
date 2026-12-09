# Krosoft.DevOps.AzureDevOps

Templates Azure DevOps partagés par les repos Krosoft hébergés sur GitHub (endpoint `github.com_krosoft-dev`).

| Template | Usage |
|---|---|
| `templates/pipelines/node/ui-deploy-template.yml` | Front statique (build Vite) servi par nginx : image construite avec `templates/docker/ui/`, déployée par SSH derrière Traefik. |
| `templates/pipelines/node/api-deploy-template.yml` | API Node construite avec le `Dockerfile` du repo : compose tiré de `templates/docker/api/docker-compose.template.yml` (Traefik sur `Host && PathPrefix`, réseaux externes, limite mémoire), variables secrètes écrites dans le `.env` du conteneur. |
| `templates/pipelines/dotnet/build-template.yml` | Build et tests .NET. |
| `templates/pipelines/ssh/*` | Installation de Docker et test SSH sur un serveur. |
