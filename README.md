# Krosoft.DevOps.AzureDevOps

Templates Azure DevOps partagés par les repos Krosoft hébergés sur GitHub (endpoint `github.com_krosoft-dev`).

| Template | Usage |
|---|---|
| `templates/pipelines/node/spa-deploy-template.yml` | Front statique (build Vite) servi par nginx : image construite avec `templates/docker/spa/`, déployée par SSH derrière Traefik. |
| `templates/pipelines/node/service-deploy-template.yml` | Service Node (API) construit avec le `Dockerfile` du repo : compose généré (Traefik sur `Host && PathPrefix`, réseaux externes, limite mémoire), variables secrètes écrites dans le `.env` du conteneur. |
| `templates/pipelines/dotnet/build-template.yml` | Build et tests .NET. |
| `templates/pipelines/ssh/*` | Installation de Docker et test SSH sur un serveur. |
