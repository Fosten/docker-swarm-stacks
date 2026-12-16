# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- You should *NOT* be adding new change log entries to this file.
     You should create a file in the news directory instead.
     For helpful instructions, please see:
     https://6.docs.plone.org/volto/developer-guidelines/contributing.html#create-a-pull-request
-->

<!-- towncrier release notes start -->

## [Unreleased]

- Install curl inside tt-rss container [fosten]
- Configure Gotify Keycloak [fosten]
- Enable postiz-net network and configure Temporal env vars [fosten]
- Configure Postiz Keycloak [fosten]
- Configure WUD Keycloak [fosten]
- Configure WUD_WATCHER_LOCAL_WATCHDIGESTDEFAULT env var [fosten]
- Remove traefik.swarm.network and traefik.constraint-label [fosten]
- Use TRAEFIK_RESOLVER_NAME for local stacks [fosten]
- Merge Traefik cloud and local dashboards [fosten]
- Configure local HTTPS support with custom TLS certificates [fosten]
- Configure startup grace period for Etherpad health check [fosten]
- Configure Dozzle Keycloak [fosten]
- Configure LLAMA_ARG_REASONING and LLAMA_ARG_REASONING_FORMAT env vars [fosten]
- Remove traefik-public for LLMs [fosten]
- Bump OpenCode from latest v1 to 2.5.1 [fosten]
- Use bare major version image tag 3 for loki [fosten]
- Configure N8N_LICENSE_ACTIVATION_KEY and KC_REALM env vars [fosten]
- Use bare major version image tag 2 for n8n [fosten]
- Add LocalAI [fosten]
- Add Piper [fosten]
- Add Faster-Whisper [fosten]
- Configure TZ env vars [fosten]
- Add Mumble [fosten]
- Add iGotify [fosten]
- Configure ntfy env vars [fosten]
- Configure FOCALBOARD_PROTOCOL env var [fosten]
- Create Actual Budget Local Deploy workflow [fosten]
- Configure Forgejo Keycloak settings [fosten]
- Add PiHole [fosten]
- Add TinyTinyRSS [fosten]
- Add Jellyfin [fosten]
- Update Shields.io table with project badges, logos, and stack links [fosten] 
- Add PG Backup [fosten]
- Configure plugin.keycloakopenid.CallbackURL and .TokenCookieName [fosten]
- Bump keycloakopenid traefik pluginfrom v0.1.47 to v0.2.0 [fosten]
- Bump Matomo from 5 to 6 [fosten]
- Bump traefik from v3.7 to v3.8 [fosten]
- Configure MANAGER_MATRIX and WORKER_MATRIX env vars [fosten]
- Configure HERMES_UID and HERMES_GID env vars [fosten]
- Enable OpenWebUI Tool Search and defer tools [fosten]
- Configure Open WebUI and llama.cpp CORS, disable LLAMA_ARG_NO_WARMUP [fosten]
- Disable llama.cpp thinking, disable Open WebUI generation and tools, configure OPENCODE_SERVER_PASSWORD [fosten]
- Configure Open WebUI admin account env vars and providers [fosten]
- Configure OpenCode JSONC bind mount [fosten]
- Configure ai-net for AI stacks [fosten]
- Configure portainer-net and AGENT_CLUSTER_ADDR [fosten]
- Add Penpot Admin Console [fosten]
- Add llama.cpp [fosten]
- Change tailscale network, remove sysctls [fosten]
- Bump keycloak from 26.6.1 to 26.8 [fosten]
- Standardize env vars _POSTGRES_DB, _POSTGRES_USER, _POSTGRES_PASSWORD [fosten]
- Refactor prometheus to support multi-environment deployments [fosten]
- Fix new stacks path in README.md resource links [fosten]
- Add stacks folder and update workflow paths [fosten]
- Add docs and envs folders [fosten]
- Bump rxresume from v5 to v6 [fosten]
- Update Shields.io table with deploy date, display all images within a stack [fosten]
- Update Shields.io table with database badges [fosten]
- Update Shields.io table with reference definitions, image badges, and tag badges [fosten]
- Update Shields.io table with postgres column [fosten]
- Update Shields.io table with deployment status column [fosten]
- Create Shields.io table of docker images, latest version numbers, release dates [fosten]
- Add INSTALL.md [fosten]
- Update latest tags to bare major tags [fosten]
- Add WUD [fosten]
- Configure Penpot for Keycloak [fosten]
- Add Penpot [fosten]
- Add Actual Budget [fosten]
- Add Dozzle [fosten]
- Add Apprise [fosten]
- Add Gotify [fosten]
- Add ntfy [fosten]
- Bump temporalio/auto-setup from 1.28.1 to 1.29.7 [fosten]
- Use Key-Value (Dictionary) Format for docker-compose environment [fosten]
- Add Focalboard [fosten]
- Add Audiobookshelf [fosten]
- Add Calibre Web [fosten]
- Add Kiwix [fosten]
- Add OpenCode [fosten]
- Disable traefik for prom/node-exporter and prom/alertmanager [fosten]
- Add Mixpost [fosten]
- Add n8n [fosten]
- Add Postiz [fosten]
- Pull alpine/minio image instead of minio/minio image [fosten]
- Configure traefik aliasHeadersStrategy for http/https [fosten]
- Configure OLLAMA_MEMORY_LIMIT env var [fosten]
- Add Open WebUI [fosten]
- Configure NVME env var for Ollama [fosten]
- Configure Openrouter and Matrix env vars [fosten]
- Configure Hermes dashboard auth env vars [fosten]
- Add new releases to CHANGELOG.md [fosten]
- Add Forgejo [fosten]
- Configure OLLAMA_CONTEXT_LENGTH env var [fosten]
- Add pgAdmin [fosten]
- Configure NEXTCLOUD_PROTOCOL env var [fosten]
- Updated nextcloud protocol related env vars [fosten]
- Configure PAPERLESS_PROTOCOL env var [fosten]
- Change local stack_param for invoiceninja, snipe-it, ethercalc, sphinx, stirlingpdf, and paperless-ngx [fosten]
- Remove ALLOY_HOST_DOCKER_GID in Alloy stack [fosten]
- Change local stack_param for grafana, alloy, loki, mimir, tempo, and prometheus [fosten]
- Bump nextcloud from v33 to v35 [fosten]
- Replace deprecated PAPERLESS_DBSSLMODE with PAPERLESS_DB_OPTIONS [fosten]
- Configure PAPERLESS_SECRET_KEY env var [fosten]

## [2.0.0] (2026-07-22)

- Refactor sphinx to support multi-environment deployments [fosten]
- Refactor etherpad to support multi-environment deployments [fosten]
- Refactor snipe-it to support multi-environment deployments [fosten]
- Refactor paperless-ngx to support multi-environment deployments [fosten]
- Refactor invoiceninja to support multi-environment deployments [fosten]
- Deploy Tailscale globally [fosten]
- Update Ollama env vars [fosten]
- Merge hermes-gateway and hermes-dashboard [fosten]
- Update Alloy and Loki user, group, and hostname [fosten]
- Deprecate Promtail [fosten]
- Bind-mount Prometheus rules.yml [fosten]
- Add Prometheus Alert Manager [fosten]
- Add Prometheus Node Exporter [fosten]
- Configure Gitlab for Keycloak [fosten]
- Cleanup traefik env vars for cloud and local [fosten]
- Refactor ethercalc to support multi-environment deployments [fosten]
- Configure ollama memory limits and OMP_NUM_THREADS, OLLAMA_NOPRUNE env vars [fosten]
- Mount hermes shared profiles volume to sync dashboard settings with gateway [fosten]
- Rename config.alloy, set alloy user, mountd data dir, and disable auth in loki [fosten]
- Configure single-node replication factors for Mimir stack [fosten]
- Add Alloy [fosten]
- Change mimir port, set monolithic mode, disable multitenancy [fosten]
- Disable traefik for tempo [fosten]
- Fix ollama, opentelemetry, promtail misconfigruation errors in traefik [fosten]
- Reconfigure grafana stack and workflow to support multi-environment CI/CD [fosten]
- Add hermes-dashboard and support multi-environment deployments [fosten]
- Create .env.local.example and rename .env.example to .env.cloud.example [fosten]
- Move snipe-it proxy headers to snipe-it stack [fosten]
- Refactor portainer to support multi-environment deployments [fosten]
- Refactor traefik to support multi-environment deployments [fosten]
- Add Mimir [fosten]
- Add OpenTelemetry [fosten]
- Add Tempo [fosten]
- Add Promtail [fosten]
- Add Loki [fosten]
- Add Prometheus [fosten]
- Add Ollama [fosten]
- Add Hermes Agent [fosten]
- Reconfigure ethercalc workflow to support mulit-environment CI/CD [fosten]
- Reconfigure mailhog workflow to cloud mulit-environment CI/CD [fosten]
- Reconfigure stirling-pdf workflow to support mulit-environment CI/CD [fosten]
- Reconfigure postfix workflow to support mulit-environment CI/CD [fosten]
- Reconfigure exim workflow to support cloud environment CI/CD [fosten]
- Reconfigure portainer workflow to support multi-environment CI/CD [fosten]
- Reconfigure nextcloud workflow to support multi-environment CI/CD [fosten]
- Reconfigure vaultwarden workflow to support multi-environment CI/CD [fosten]
- Reconfigure traefik workflow to support multi-environment CI/CD [fosten]
- Reconfigure fail2ban workflow to support multi-environment CI/CD [fosten]
- Reconfigure tailscale workflow to support multi-environment CI/CD [fosten]

## [1.9.0] (2026-06-02)

- Configure nextcloud CA cert mount and PGSSLROOTCERT env var [fosten]
- Change nextcloud PGSSLMODE from require to prefer [fosten]
- Split TSDProxy into separate stack [fosten]
- Configure stirling-pdf healthcheck [fosten]
- Remove browserless/chromium from rxresume [fosten]
- Add Sphinx [fosten]
- Add ethercalc-indexer [fosten]
- Configure ethercalc-static router [fosten]
- Set ethercalc passhostheader flag, env vars, and sslheader middleware [fosten]
- Bump ethercalc from 0.20170704.0 to 0.20260424.0 and remove redis [fosten]

## [1.8.0] (2026-05-12)

- Bump keycloak from 26.3.0 to 26.6.1 [fosten]
- Remove keycloak env var KC_FEATURES: persistent-user-sessions [fosten]
- Set keycloak path normalization flag [fosten]
- Set nextcloud PGSSLMODE env var to require [fosten]
- Bump nextcloud from v32 to v33 [fosten]
- Reattach nextcloud volumes after v32 Engine is unpacked [fosten]
- Bump nextcloud from v31 to v32 [fosten]
- Add graylog config bind mount volume [fosten]
- Bump graylog from 6.3.1 to 7.1, Bump mongodb from 6.0 to 8.2 [fosten]
- Disable gitlab internal postgres [fosten]
- Disable gitlab gitaly cgropus [fosten]
- Disable gitlab rake_cache_clear [fosten]
- Add rxresume data volume bind mount [fosten]
- Remove rxresume healthcheck [fosten]
- Add footer links to CHANGELOG.md [fosten]

## [1.7.0] (2026-02-15)

- Enable Vaultwarden SSO [fosten]
- Use fail2ban-public tailscale-public networks [fosten]
- Change APP_URL in rxresume to https [fosten]
- Change rxresume env vars from OPENID to OAUTH [fosten]
- Add healthcheck for rxresume [fosten]
- Add env vars for rxresume 5.x [fosten]
- Configure traefik forwardedHeaders [fosten]
- Add Snipe-IT [fosten]
- Bump traefik from v3.5 to v3.7 [fosten]
- Bump netdata from v2.6 to stable [fosten]
- Remove minor GHA releases from dependabot [fosten]

## [1.6.0] (2025-08-06)

- Bump traefik from v3.5.0-rc1 to v3.5 [fosten]
- Add Invoice Ninja [fosten]
- Configure Minio API path [fosten]
- Add RxResume [fosten]
- Bump paperless-ngx redis from 8.0.2 to 8.0.3 [fosten]
- Change portainer-ce and portainer/agent image tags from latest to sts [fosten]
- Change jenkins image tag from lts to jdk21 [fosten]
- Bump graylog and graylog-datanode from 6.1 to 6.3.1
- Bump netdata from v2.5.4 to v2.6 [fosten]
- Add basic and trusted keycloakopenid middlewares [fosten]
- Add Fail2ban [fosten]
- Add nginx logs volumes [fosten]
- Add TSDProxy and Stirling-PDF [fosten]
- Rename ethercalc-redis [fosten]
- Add Vaultwarden [fosten]
- Add Tailscale [fosten]
- Remove dummy service for ethercalc-redis, gitlab-runner, graylog-mongodb, graylog-datanode, jenkins-ssh-agent, netdata-client, portainer-agent [fosten]
- Add Paperless-ngx [fosten]
- Add Nginx [fosten]

## [1.5.0] (2025-07-05)

- Configure keycloak commands and volumes [fosten]
- Bump keycloak from 25.0.6 to 26.3.0 [fosten]
- Enable keycloak persistent user sessions [fosten]
- Fix env var typo, remove dummy service in matomo_db [fosten]
- Remove providers.docker references [fosten]
- Bump gitlab-runner from alpine to latest, add volumes [fosten]
- Bump ethercalc redis from 6-alpine to 8.0.3 [fosten]
- Bump portainer-ce from 2.19.5 to latest [fosten]
- Remove duplicate gzip middleware declarations [fosten]
- Add internal docker networks to gitlab, jenkins, netdata [fosten]
- Bump traefik from v3.4.1 to v3.5.0-rc1 [fosten]
- Bump netdata from v2.5.3 to v2.5.4 [fosten]
- Add new releases to CHANGELOG.md [fosten]
- Remove unused Docker image env vars [fosten]
- Use Key-Value (Dictionary) Format for docker-compose environment [fosten]
- Use docker-compose version 3.9 in jenkins and keycloak [fosten]
- Cleanup postfix and mailhog [fosten]
- Insert blank line at the end of source files [fosten]
- Add author username to CHANGELOG entries [fosten]
- Implement more HOSTNAME env vars [fosten]
- Rename SMTP to Exim [fosten]
- Add .env.example [fosten]

## [1.4.0] (2025-06-22)

- Add Nextcloud [fosten]
- Add keycloakopenid middleware to ethercalc, mailhog, etherpad, netdata, traefik [fosten]
- Add traefik plugin keycloakopenid [fosten]
- Pin Keycloak to 25.0.6 for redirect_uri deprecation [fosten]
- Configure psql for Keycloak, Gitlab Grafana [fosten]
- Add Ethercalc [fosten]
- Add Grafana [fosten]
- Add Graylog [fosten]
- Add GitLab [fosten]
- Add Keycloak [fosten]
- Add Jenkins [fosten]
- Add Postfix [fosten]
- Bump traefik from v3.3.4 to v3.4.1 [fosten]
- Bump netdata from v2.3.0 to v2.5.3 [fosten]

## [1.3.0] (2025-04-04)

- Add ETHERPAD_TRUST_PROXY env var [fosten]
- Enable basicauth on etherpad [fosten]
- Change node.label.type for listmonk, mailhog, exim, etherpad [fosten]
- Add Etherpad [fosten]
- Add CHANGELOG.md [fosten]
- Add README.md [fosten]
- Bump traefik from v3.3.1 to v3.3.4 [fosten]
- Bump netdata from v2.1.1 to v2.3.0 [fosten]

## [1.2.0] (2025-01-10)

- Add motomo-blockpath router [fosten]
- Add listmonk uploads volume [fosten]
- Bump netdata from v2.0.0 to v2.2.1 [fosten]
- Bump traefik from v3.2.0 to v3.3.1 [fosten]
- Change traefik.docker to traefik.swarm [fosten]
- Add entrypoint for gzip global middleware [fosten]
- Add dummy services [fosten]
- Add netdata [fosten]
- Use simple HostRegexp for traefik v3 [fosten]
- Fix https-redirect middleware [fosten]
- Pin portainer-ce to 2.19.5 for legacy browsers [fosten]

## [1.1.0] (2024-10-07)

- Update mailhog entrypoints and add hashed pw var [fosten]
- Bump traefik from v2.10.4 to v3.1.5 [fosten]
- Add dummy services for portainer, exim, matomo-db [fosten]
- Bump docker-compose to 3.9 [fosten]
- Change portainer to portainer-ce [fosten]
- Add mailhog [fosten]
- Move Exim to separate stack [fosten]
- Add listmonk [fosten]
- Add dependabot [fosten]

## [1.0.0] (2023-10-18)

- Update deployments workflow [fosten]
- Add matomo [fosten]
- Add portainer [fosten]
- Add traefik [fosten]

## [0.1.0] (2023-10-18)

- Initial commit [fosten]

[Unreleased]: https://github.com/Fosten/docker-swarm-stacks/compare/2.0.0...main
[2.0.0]: https://github.com/Fosten/docker-swarm-stacks/releases/tag/2.0.0
[1.9.0]: https://github.com/Fosten/docker-swarm-stacks/releases/tag/1.9.0
[1.8.0]: https://github.com/Fosten/docker-swarm-stacks/releases/tag/1.8.0
[1.7.0]: https://github.com/Fosten/docker-swarm-stacks/releases/tag/1.7.0
[1.6.0]: https://github.com/Fosten/docker-swarm-stacks/releases/tag/1.6.0
[1.5.0]: https://github.com/Fosten/docker-swarm-stacks/releases/tag/1.5.0
[1.4.0]: https://github.com/Fosten/docker-swarm-stacks/releases/tag/1.4.0
[1.3.0]: https://github.com/Fosten/docker-swarm-stacks/releases/tag/1.3.0
[1.2.0]: https://github.com/Fosten/docker-swarm-stacks/releases/tag/1.2.0
[1.1.0]: https://github.com/Fosten/docker-swarm-stacks/releases/tag/1.1.0
[1.0.0]: https://github.com/Fosten/docker-swarm-stacks/releases/tag/1.0.0
[0.1.0]: https://github.com/Fosten/docker-swarm-stacks/releases/tag/0.1.0
[fosten]: https://github.com/Fosten
