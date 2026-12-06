# AGENTS.md

Guidance for coding agents (and humans) working on the openHAB Docker images.

## Project

This repository builds the official openHAB Docker images (`openhab/openhab` on Docker Hub) based on Debian and Alpine.
Both images unpack the distribution ZIP built by [openhab-distro](https://github.com/openhab/openhab-distro) and run its [`start.sh`](https://github.com/openhab/openhab-distro/blob/main/distributions/openhab/src/main/resources/home/start.sh).
They download releases and milestones from JFrog and snapshots from the openHAB CI.
This repository only adds the Docker-specific parts, such as the entrypoint, the user and file ownership handling, and a Docker version of the update script.

`openhab-distro` also packages the distribution as a `tar.gz` archive, and other installation methods are based on these archives.
Make generic changes in `openhab-distro`, so all installation methods can use them, for example changes to `runtime/bin/setenv`, `update.lst`, `userdata_sysfiles.lst` or the default configuration.
This also applies to new environment variables: only add them to the Docker images when they configure Docker-specific behavior.
Environment variables for openHAB itself belong in the distribution's start scripts, like `EXTRA_JAVA_OPTS` and `OPENHAB_HTTP_PORT` in `runtime/bin/setenv`.

* `debian/Dockerfile` and `alpine/Dockerfile` build the images. Most changes apply to both, so keep them in sync.
* The build context is the repository root (see `.dockerignore`). Scripts shared by both images are in `common/`.
* `common/update` replaces the distribution's `runtime/bin/update`, but uses the distribution's `update.lst` and `userdata_sysfiles.lst`.
  When changing it, check whether the update script in openhab-distro needs the same change.
* `README.md` is also published to Docker Hub.

## Commands

Build local images for testing with the latest stable openHAB version (`./build` creates multi-platform release images and does not load them locally).
Use the `JAVA_VERSION` that `build` in `helper-functions` selects for the openHAB version:

```shell
(
  if ! OPENHAB_VERSION=$(bash -c 'source helper-functions && last_stable_version') || [ -z "$OPENHAB_VERSION" ]; then
    printf '%s\n' 'Could not determine the latest stable openHAB version.' >&2
    exit 1
  fi
  docker build --file debian/Dockerfile --build-arg JAVA_VERSION=21 --build-arg "OPENHAB_VERSION=$OPENHAB_VERSION" --tag ohtest:debian .
  docker build --file alpine/Dockerfile --build-arg JAVA_VERSION=21 --build-arg "OPENHAB_VERSION=$OPENHAB_VERSION" --tag ohtest:alpine .
)
```

Lint (CI only runs hadolint):

```shell
for d in debian alpine; do docker run --rm -i -v "$PWD/.github/hadolint.yml:/hadolint.yml:ro" hadolint/hadolint hadolint --config /hadolint.yml - < $d/Dockerfile; done
docker run --rm -v "$PWD/common:/mnt:ro" koalaman/shellcheck:stable /mnt/entrypoint /mnt/create-groups /mnt/update
```

Check the README length (Docker Hub allows at most 25,000 characters):

```shell
bash -c 'source helper-functions && validate_readme_constraints'
```

## Testing

* Use `--rm` and unique container names, and remove the images and volumes you created.
* A command passed to the container runs after the entrypoint, so quick checks do not need to start openHAB, e.g. `docker run --rm --user 9001 ohtest:debian id`.
* openHAB takes 1-2 minutes to start. Wait until `docker exec <container> curl -sf http://localhost:8080/` succeeds.
* Check the user and groups of openHAB with `docker exec <container> sh -c 'grep -E "^(Uid|Gid|Groups)" /proc/$(pgrep -o java)/status'`.
  Keep the single quotes, so `pgrep` runs in the container instead of on the host, and do not use `pgrep -f`, which also matches the shell running the check.
* Alpine uses BusyBox: `find` has no `-uid`, `-gid` or `-printf`, so a check like `find ... ! -uid 1234 | wc -l` prints an error, counts 0 and passes without checking anything. Use `stat -c '%u:%g'`.
* To smoke-test the `MOVE` and `REPLACE` upgrade steps, use disposable userdata and set `openhab-distro` in `userdata/etc/version.properties` to `2.4.0`.
  Create `userdata/config/org/eclipse/smarthome/core/i18nprovider.config` with the line `service.pid=org.eclipse.smarthome.core.i18nprovider`.
  Restart the container and verify that the original file is gone and `userdata/config/org/openhab/i18n.config` contains `service.pid=org.openhab.i18n`.
  Use userdata from an actual older installation when testing the full upgrade, including persistence migration.
* Test the startup modes, as root and as non-root user:
  * server mode: without a TTY (`docker run -d`), `server` is added to the default command
  * interactive mode: with a TTY (`docker run -it`), openHAB starts with its console
  * `docker exec <container> cat /proc/1/cmdline | tr '\0' ' '` shows `tini -s ./start.sh server` in server mode and `tini -s ./start.sh` in interactive mode.
    Without a terminal, use `docker run -d -t` to test interactive mode.
* Test that commands passed as container arguments still work and return their exit code:
  * `docker run --rm ohtest:debian id -u` prints `0`
  * `docker run --rm --user 9001 ohtest:debian su-exec openhab id -u` prints `9001` (`su-exec openhab` is removed for non-root users)
  * `docker run --rm ohtest:debian sh -c 'exit 3'` exits with `3`
  * `docker run -it ohtest:debian ./start_debug.sh` starts openHAB in debug mode
* Cover the setups affected by a change:
  * root (default) and `-e USER_ID=... -e GROUP_ID=...`
  * non-root: `--user 9001`, and `--user <uid>:<gid>` with bind mounts
  * read-only volumes (`--mount type=volume,dst=/openhab/conf,readonly`) and mounted `/etc/passwd` and `/etc/group`
  * `--cap-add NET_ADMIN --cap-add NET_RAW`, scripts in `/etc/cont-init.d`, and restarting the same container

## Rules

Shell scripts:

* Use `#!/bin/bash`, a one-line description and strict mode like the existing scripts, and keep them shellcheck clean.
  Disable a check only with a comment explaining why.
* Only use options that both GNU tools (Debian) and BusyBox (Alpine) support, e.g. use `tar -C /` with relative paths for excludes.
* Stop startup for invalid configuration or failure of a required step, such as initializing userdata or backing it up before an upgrade.
  For best-effort steps such as `sync`, print a warning and continue. Docker's restart policy determines whether the container restarts after a failure.
* `common/update` must continue after failed steps, so it has no `set -e` (see its header comment).
* Scripts in `/etc/cont-init.d` are sourced into the entrypoint: they share its variables and shell options, and `exit` ends the entrypoint.

Non-root and security:

* The container must start both as root and as non-root user (`docker run --user`). Guard steps that need root with `is_root`, and keep the `update` script working without root.
* Do not make system files writable for the `openhab` user to make root-only steps work as non-root user (e.g. a writable `/etc/passwd` lets the `openhab` user become root).
* The `openhab-gid-<gid>` groups from `common/create-groups` match device group IDs of host distributions. On Alpine some of them are existing groups (e.g. `wheel`); this is intended.

Dockerfiles:

* Copy files into `/openhab` with `COPY --chown=openhab:openhab`: the entrypoint changes the owner of other files at startup, which copies them into the container layer.
* Copy scripts with `COPY --chmod=755`, because file modes in a checkout depend on the umask and OS.

Compatibility:

* Many installations update to new images automatically. Treat changed defaults, file ownership, new startup errors and removed environment variables as breaking changes, and document what users need to do in `README.md`.
* Consider existing volumes, derived images (`FROM openhab/openhab`), mounted files in `/etc`, read-only mounts, non-root mode, Podman and Kubernetes.

Documentation:

* Write all text in US English: documentation, comments, log messages and commit messages.
* Keep `README.md` short: it is close to the Docker Hub limit.
* `update_readme` in `helper-functions` replaces versions in the README with `sed`, so use the existing formats in examples (`openhab/openhab:X.Y.Z`, `OPENHAB_VERSION=X.Y.Z`).
* Keep the table of contents and the "Environment variables" list in sync with the Dockerfiles.

## Before you finish

* When changing image contents or build logic, build both images and run the applicable lint checks.
* When changing container behavior, test it in both images, including non-root mode where applicable.
* Describe user-facing changes in `README.md` and run the README length check when editing it.

## Commits

Follow `CONTRIBUTING.md`: short imperative summaries (at most 50 characters), signed off (`git commit -s`), squashed into logical units including the documentation changes.
