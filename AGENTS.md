# Drycc Addons Containers — Agent Instructions

> Component of the Drycc Workflow platform. `../workflow/AGENTS.md` defines
> the platform-wide rules — Language, commit format, design and test
> discipline, the Controller API contract, CI-injected build variables
> (DEV_REGISTRY/CODENAME), and the integration architecture — and they
> apply in full here. This file adds only the rules specific to this
> repository; update it in the same commit that changes them.

## Project

The Drycc Addons Containers Library: popular applications containerized
and ready to launch. Each application lives in `containers/<app>/` with a
functional `docker-compose.yml`, and images are built on the drycc `base`
Debian image. PRs that change container sources are vulnerability-scanned
with Trivy and Grype.
