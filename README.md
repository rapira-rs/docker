# PHP images

This repository builds multi-architecture (`linux/amd64`, `linux/arm64`) PHP CLI images for `ghcr.io/rapira-rs/php`. The `ghcr.io/rapira-rs/rapira` image builds on the [official PHP images](https://hub.docker.com/_/php) (`php:8.4-zts-trixie`, `php:8.5-zts-trixie`, and `php:8.6-cli-trixie`).

## Images and tags

- **Versions and source:** PHP `8.4`, `8.5`, and `8.6`, compiled from signed `php/php-src` tags (`php-X.Y.Z`) verified against the release manager GPG keys of each minor.
- **Suites and variants:** `trixie`, `bookworm`, `alpine3.25`, and `alpine3.24`, each built as `nts` and `zts` with `libphp.so` (`--enable-embed`), official extensions, and the `docker-php-*` helper scripts (`docker-php-ext-install`, `docker-php-ext-enable`, `docker-php-ext-configure`, `docker-php-source`).

| Tag | Example | Meaning |
|---|---|---|
| `<X.Y.Z>-<suite>-<variant>` | `8.5.13-alpine3.25-nts` | Pinned patch release |
| `<X.Y>-<suite>-<variant>` | `8.5-alpine3.25-nts` | Latest patch release of the minor |
| `<X.Y.Z>-<variant>`, `<X.Y>-<variant>` | `8.5-nts` | Aliases for `trixie` |

```dockerfile
FROM ghcr.io/rapira-rs/php:8.5-nts
RUN docker-php-ext-install bcmath
```

## How these images are managed

- **PHP releases:** Self-hosted Renovate polls `php/php-src` tags every 15 minutes ([renovate.json](renovate.json)), opens a pull request that updates [versions.json](versions.json) for each new patch release, and auto-merges when `Verify Templating` passes.
- **Image builds:** [.github/workflows/php.yml](.github/workflows/php.yml) builds only the changed minor when `versions.json` updates on `main`, builds all minors when generated Dockerfiles or `docker-php-*` scripts change, and supports manual `workflow_dispatch` with `force`. The repository runs no weekly rebuilds, so published patch tags stay stable between PHP releases.
- **Upstream tracking:** Templates and `docker-php-*` scripts follow [docker-library/php](https://github.com/docker-library/php) (baseline commit `601e3d72b97ca388b5161cbf19587ad6d6f306f3`). A daily Kubernetes CronJob checks watched upstream files (`Dockerfile-linux.template`, `apply-templates.sh`, `versions.sh`, `docker-php-*`, `LICENSE`) and opens or updates a tracking issue in [rapira-rs/rapira](https://github.com/rapira-rs/rapira) when they change. Maintainers copy applicable updates by hand.
- **Automation host:** Renovate and the daily upstream check run as CronJobs in the owner's Kubernetes cluster using the `rapira-renovate` GitHub App.

## Local changes and builds

Do not edit `<minor>/<suite>/<variant>/Dockerfile` directly. Edit [Dockerfile-linux.template](Dockerfile-linux.template) or [versions.json](versions.json), run [apply-templates.sh](apply-templates.sh) (requires `bash`, `gawk`, `jq`, and `wget`), and commit all changed files together. Adding a new PHP minor also requires its release manager keys in `GPG_KEYS`.

```sh
docker build -f 8.5/alpine3.25/nts/Dockerfile --build-arg PHP_VERSION=8.5.13 .
```

`PHP_VERSION` must be `8.4.28`, `8.5.13`, `8.6.0`, or a newer patch tag (older tags run `makedist` with `wget`, which the source stage omits).

## License

MIT, see [LICENSE](LICENSE). The template, `apply-templates.sh`, and `docker-php-*` scripts come from [docker-library/php](https://github.com/docker-library/php) under the MIT license, Copyright (c) 2014 Docker, Inc., see [LICENSE.docker-library](LICENSE.docker-library).
