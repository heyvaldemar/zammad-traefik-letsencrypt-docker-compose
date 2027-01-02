# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **`ghcr.io/zammad/zammad:7.2.4` moved to `ghcr.io/zammad/zammad:7.3.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.8.44] - 2027-01-02

### Security

- **`ghcr.io/zammad/zammad:7.2.4` was rebuilt upstream**; the pin moved from `sha256:e8e088b1da78…` to `sha256:0c4800b8f365…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.43] - 2026-12-30

### Security

- **`ghcr.io/zammad/zammad:7.2.4` was rebuilt upstream**; the pin moved from `sha256:c5232493463e…` to `sha256:e8e088b1da78…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.42] - 2026-12-27

### Changed

- **`elasticsearch:8.19.26` moved to `elasticsearch:8.19.27`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.8.41] - 2026-12-23

### Security

- **`ghcr.io/zammad/zammad:7.2.4` was rebuilt upstream**; the pin moved from `sha256:b839090bcceb…` to `sha256:c5232493463e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.40] - 2026-12-22

### Security

- **`ghcr.io/zammad/zammad:7.2.4` was rebuilt upstream**; the pin moved from `sha256:6dace393fd13…` to `sha256:b839090bcceb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.39] - 2026-12-19

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:6b645a37f49b…` to `sha256:19f8c410eb39…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.38] - 2026-12-18

### Security

- **`ghcr.io/zammad/zammad:7.2.4` was rebuilt upstream**; the pin moved from `sha256:5549c5feee33…` to `sha256:6dace393fd13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.37] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:a1e9a176df27…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.36] - 2026-12-17

### Security

- **`ghcr.io/zammad/zammad:7.2.4` was rebuilt upstream**; the pin moved from `sha256:dcc043b7a8f3…` to `sha256:5549c5feee33…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.35] - 2026-12-16

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:97697239e419…` to `sha256:92cf783251e1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`memcached:1.6-alpine` was rebuilt upstream**; the pin moved from `sha256:2c7c135c460a…` to `sha256:b5b65e6bbe96…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`elasticsearch:8.19.26` was rebuilt upstream**; the pin moved from `sha256:e17c4d0d7220…` to `sha256:7c241dfffb83…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.34] - 2026-12-16

### Security

- **`ghcr.io/zammad/zammad:7.2.4` was rebuilt upstream**; the pin moved from `sha256:7816ba01a947…` to `sha256:dcc043b7a8f3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.33] - 2026-12-15

### Security

- **`memcached:1.6-alpine` was rebuilt upstream**; the pin moved from `sha256:8518594c2e6c…` to `sha256:2c7c135c460a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.32] - 2026-12-15

### Security

- **`ghcr.io/zammad/zammad:7.2.4` was rebuilt upstream**; the pin moved from `sha256:3d90e053d742…` to `sha256:7816ba01a947…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.31] - 2026-12-12

### Security

- **`ghcr.io/zammad/zammad:7.2.4` was rebuilt upstream**; the pin moved from `sha256:c3e5395961cb…` to `sha256:3d90e053d742…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.30] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.29] - 2026-12-08

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:526f86d93c6e…` to `sha256:97697239e419…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.28] - 2026-12-08

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.8.27] - 2026-12-05

### Security

- **`memcached:1.6-alpine` was rebuilt upstream**; the pin moved from `sha256:bfc2ee42c4ed…` to `sha256:8518594c2e6c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.26] - 2026-12-03

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

- **`ghcr.io/zammad/zammad:7.2.3` moved to `ghcr.io/zammad/zammad:7.2.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`elasticsearch:8.19.26` was rebuilt upstream**; the pin moved from `sha256:9507398e316f…` to `sha256:e17c4d0d7220…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.25] - 2026-11-27

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:2e3eb11462c4…` to `sha256:6b645a37f49b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:8301d6f60957…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.24] - 2026-11-26

### Changed

- **`elasticsearch:8.19.25` moved to `elasticsearch:8.19.26`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.8.23] - 2026-11-21

### Security

- **`elasticsearch:8.19.25` was rebuilt upstream**; the pin moved from `sha256:ef44866274bd…` to `sha256:d609f45c5b8a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.22] - 2026-11-20

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:d3244e8ce3f1…` to `sha256:526f86d93c6e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.21] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.20] - 2026-11-13

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:3540c0362c80…` to `sha256:d3244e8ce3f1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`elasticsearch:8.19.25` was rebuilt upstream**; the pin moved from `sha256:d77dfeb18e12…` to `sha256:ef44866274bd…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.19] - 2026-11-12

### Changed

- **`ghcr.io/zammad/zammad:7.2.2` moved to `ghcr.io/zammad/zammad:7.2.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.18] - 2026-11-11

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

### Changed

- **`elasticsearch:8.19.23` moved to `elasticsearch:8.19.25`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **The backup-restore test's scratch PostgreSQL gets its database and user by name.** Neither is a secret, but fleet conformance now flags any value expanded into `-e NAME=`. Test only.

## [1.8.17] - 2026-11-08

### Changed

- **`elasticsearch:8.19.20` moved to `elasticsearch:8.19.23`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.8.16] - 2026-11-06

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:5d9ee39acd13…` to `sha256:3540c0362c80…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:92627e6a99f7…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.15] - 2026-11-06

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:266d3c257594…` to `sha256:5d9ee39acd13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`memcached:1.6-alpine` was rebuilt upstream**; the pin moved from `sha256:6a089e37cbb8…` to `sha256:bfc2ee42c4ed…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:92627e6a99f7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.14] - 2026-11-06

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:b6b6e3dc0c09…` to `sha256:2e3eb11462c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.13] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.12] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.11] - 2026-10-28

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:bd28fff4b665…` to `sha256:b6b6e3dc0c09…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.10] - 2026-10-27

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:44960b3100c4…` to `sha256:bd28fff4b665…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.9] - 2026-10-26

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:eee6c6e1b089…` to `sha256:266d3c257594…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.8] - 2026-10-25

### Security

- **`memcached:1.6-alpine` was rebuilt upstream**; the pin moved from `sha256:6d687bc26426…` to `sha256:6a089e37cbb8…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.7] - 2026-10-23

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:1bcc18d81671…` to `sha256:eee6c6e1b089…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.6] - 2026-10-22

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:b0f9560a2de0…` to `sha256:1bcc18d81671…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`memcached:1.6-alpine` was rebuilt upstream**; the pin moved from `sha256:9e4de012dc60…` to `sha256:6d687bc26426…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.5] - 2026-10-21

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:4fa24486b8bc…` to `sha256:44960b3100c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.4] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [1.8.3] - 2026-10-08

### Changed

- **`ghcr.io/zammad/zammad:7.2.1` moved to `ghcr.io/zammad/zammad:7.2.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.2] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.1] - 2026-10-06

### Changed

- **`ghcr.io/zammad/zammad:7.2.0` moved to `ghcr.io/zammad/zammad:7.2.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:c6eabf748fc7…` to `sha256:4fa24486b8bc…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.8.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [1.7.6] - 2026-09-23

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.
- **`ghcr.io/zammad/zammad:7.1.3` moved to `ghcr.io/zammad/zammad:7.2.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.7.5] - 2026-09-21

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:f02121de6f74…` to `sha256:b0f9560a2de0…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.4] - 2026-09-19

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:71da9275c5f3…` to `sha256:c6eabf748fc7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`memcached:1.6-alpine` was rebuilt upstream**; the pin moved from `sha256:69ecd3c5701c…` to `sha256:9e4de012dc60…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.3] - 2026-09-18

### Security

- **`postgres:17-alpine` was rebuilt upstream**; the pin moved from `sha256:18cfe3ef5e68…` to `sha256:f02121de6f74…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`memcached:1.6-alpine` was rebuilt upstream**; the pin moved from `sha256:c29847751abb…` to `sha256:69ecd3c5701c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.2] - 2026-09-14

### Fixed

- **The restore test measured the restored schema against a number written
  here, not against the database it came from.** "More than ten tables" passes
  for a dump that restored a fifth of the schema, and keeps passing as the
  application grows. It now asks the running stack how many tables it has and
  requires the restored copy to match, naming the missing ones when it does
  not — so a partial restore fails instead of being blessed by a threshold
  nobody revisits.
- A live schema it cannot read is a failure rather than a pass: this check
  cannot succeed by failing to look.

## [1.7.1] - 2026-09-07

### Changed

- **`update.sh` names any new required variable before it moves.** An update can add a required variable; `docker compose up` used to stop on it after the checkout, with the tree already on the new tag. The script now lists the variables that appeared in `.env.example` since your version and refuses, before anything has moved, when a required one is not in your `.env`. Names only, never values.

 a
  truncated file under exactly the name a restore would pick. The rest of the
  fleet was fixed for this on 4 September; this repository was missed, because
  its loop lives in `scripts/backup.sh` rather than in the compose file.
- **Pruning now removes `.partial` and `.failed` files too**, and no longer
  depends on a glob expanding.

### Added

- **Backup and restore tested end to end**, nine assertions against the live
  stack, driven through the script's own one-shot entrypoints rather than its
  daily schedule. The dump is a complete gzip containing real SQL, the file
  archive lists, no `.partial` survives a completed cycle, and the dump
  restores into a throwaway database built from the same image as the live one
  with zero SQL errors and a real schema.
- **The failure case is exercised, not assumed.** A dump pointed at an
  unreachable database must be reported as failed, must leave nothing under a
  name a restore would choose, and must keep the partial file as `.failed` for
  diagnosis.

## [1.6.0] - 2026-09-04

### Added

- **A shutdown grace period for PostgreSQL and Redis.** Docker stops a container with
  SIGTERM and ten seconds, then SIGKILL. That default is not always enough:
  PostgreSQL has a checkpoint to write, MariaDB has InnoDB to flush, and Redis
  saves its dataset on the way out. Killed halfway, the next start does crash
  recovery, and a Redis holding another application's file locks leaves them
  behind for a person to clear by hand. Sixty seconds now, overridable per
  service with `<PREFIX>_STOP_GRACE_PERIOD` in `.env`. The backup sidecar is
  deliberately left alone: its failure mode is a truncated dump file, which a
  longer grace period does not fix.

## [1.5.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

## [1.4.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [1.3.0] - 2026-09-02

### Fixed

- **A failed database dump no longer produces a silent, corrupt backup.**
  `scripts/backup.sh` piped `pg_dump` into `gzip` under `set -e` without
  `pipefail`, so a dump that failed halfway still left a small `.gz`
  that looked like a backup. The script now runs with `pipefail`, logs
  `Database backup OK: <file> (<bytes> bytes)` / `Data backup OK` or
  `FAILED` per cycle, and keeps a failed dump as `<file>.failed` for
  diagnosis. A file changing while the storage archive is written (GNU
  `tar` exit 1) is not a failure.

### Added

- CI now waits for the first backup cycle and proves the produced dump
  and storage archive are readable.

## [1.2.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.1.0] - 2026-09-02

### Added

- **`update.sh`**: unattended updates to the newest tagged release,
  and nothing else: a tag is cut only after CI has booted the pinned
  images and passed the smoke tests, so "update to the latest tag" means
  "update to a combination a machine has already run". It refuses to
  cross a major version on its own (`--allow-major` after reading the
  notes), refuses a checkout with local modifications, and supports
  `--dry-run`. Put it on a cron timer for hands-off minor/patch updates.

## [1.0.0] - 2026-09-01

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
v1.2.0.

### Fixed (the scheduled backup never ran)

- **The backup service was not on the `zammad-network`**: compose placed
  it on the project-default network, where the `postgres` hostname does
  not resolve, so every scheduled `pg_dump` failed on DNS. If you
  deployed an earlier revision, check that your backup volume actually
  has files.
- The backup script no longer carries a hardcoded database-password
  fallback; the password must come from the container environment.

### Changed (BREAKING for existing deployments)

- **Zammad 6.5 → 7.1.3** (a major upgrade: Zammad migrates its schema on
  first start; back up first and expect a longer initial boot),
  **Elasticsearch 8.17 → 8.19, Traefik 3.2 → 3.7** (3.2's Docker
  client cannot talk to Docker Engine 29); PostgreSQL 17 and the rest
  digest-pinned. All pins in the compose `x-images` block.
- Elasticsearch got a healthcheck and an explicit 512 MB heap.

### Security

- **Credentials untracked from git.** The tracked `.env` carried a
  generated-looking database password: rotate it if reused.

### Added

- **Deployment Verification workflow**: shellcheck + actionlint; Trivy
  scans of all six pinned images; weekly `check-pin-freshness`; and a
  deploy-and-test job that boots the full stack (init seeds the
  database) and requires the Zammad API to answer through Traefik.

[Unreleased]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.44...HEAD
[1.8.44]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.43...v1.8.44
[1.8.43]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.42...v1.8.43
[1.8.42]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.41...v1.8.42
[1.8.41]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.40...v1.8.41
[1.8.40]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.39...v1.8.40
[1.8.39]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.38...v1.8.39
[1.8.38]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.37...v1.8.38
[1.8.37]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.36...v1.8.37
[1.8.36]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.35...v1.8.36
[1.8.35]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.34...v1.8.35
[1.8.34]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.33...v1.8.34
[1.8.33]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.32...v1.8.33
[1.8.32]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.31...v1.8.32
[1.8.31]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.30...v1.8.31
[1.8.30]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.29...v1.8.30
[1.8.29]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.28...v1.8.29
[1.8.28]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.27...v1.8.28
[1.8.27]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.26...v1.8.27
[1.8.26]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.25...v1.8.26
[1.8.25]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.24...v1.8.25
[1.8.24]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.23...v1.8.24
[1.8.23]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.22...v1.8.23
[1.8.22]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.21...v1.8.22
[1.8.21]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.20...v1.8.21
[1.8.20]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.19...v1.8.20
[1.8.19]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.18...v1.8.19
[1.8.18]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.17...v1.8.18
[1.8.17]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.16...v1.8.17
[1.8.16]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.15...v1.8.16
[1.8.15]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.14...v1.8.15
[1.8.14]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.13...v1.8.14
[1.8.13]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.12...v1.8.13
[1.8.12]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.11...v1.8.12
[1.8.11]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.10...v1.8.11
[1.8.10]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.9...v1.8.10
[1.8.9]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.8...v1.8.9
[1.8.8]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.7...v1.8.8
[1.8.7]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.6...v1.8.7
[1.8.6]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.5...v1.8.6
[1.8.5]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.4...v1.8.5
[1.8.4]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.3...v1.8.4
[1.8.3]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.2...v1.8.3
[1.8.2]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.7.6...v1.8.0
[1.7.6]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.7.5...v1.7.6
[1.7.5]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.7.4...v1.7.5
[1.7.4]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.7.3...v1.7.4
[1.7.3]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.7.2...v1.7.3
[1.7.2]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/zammad-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
