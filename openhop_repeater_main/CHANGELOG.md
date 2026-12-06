# Changelog

## 2.1.7

- Track upstream `MAIN` commit `633bced` from `openhop/openhop-repeater:main`
- Previous tracked commit: `13eb8b2`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/13eb8b2ea8b1cdb4a07ed6e282dc99e3aa8a5a8b...633bced4a9971b69a43ac5b9efe680b8426abf99
- Included upstream commits:
  - `4c2f511` feat(analytics): report every radio's noise floor in /stats
  - `f56daf5` chore(web): rebuild bundled UI assets
  - `1046952` feat(mqtt): attribute published packets to the radio that carried them
  - `ce2e082` fix(mqtt): make the two publish filters actually filter
  - `7becb4a` fix(mqtt): stop the invalid-packet filter from swallowing TRACE
  - `043128e` feat(mqtt): report each radio's TX power in the status radio map
  - `8f16a2c` fix(fabric): validate fan-out where a caller can still act on it
  - `5347b23` fix(mqtt): a filtered broker is not an absent one

## 2.1.6

- Fix Main add-on startup for multi-radio configurations that have no legacy top-level `radio_type`; preserve their radio list, fabric settings, and credentials.
- This is an add-on-only multi-radio fix. It does not update openHop Repeater or change the tracked Repeater revision.

## 2.1.5

- Track upstream `MAIN` commit `13eb8b2` from `openhop/openhop-repeater:main`
- Previous tracked commit: `3a291a1`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/3a291a1b941791ad696822dae0df696525630b8d...13eb8b2ea8b1cdb4a07ed6e282dc99e3aa8a5a8b
- Included upstream commits:
  - `b730e9e` Merge pull request #461 from openhop-dev/main
  - `fb92b0c` feat: implement legacy restart fallback for non-root service restarts
  - `7dddebd` test: add case for legacy restart interrupted being likely successful
  - `13eb8b2` Merge pull request #462 from openhop-dev/fix-restart-fix

## 2.1.4

- Track upstream `MAIN` commit `3a291a1` from `openhop/openhop-repeater:main`
- Previous tracked commit: `fd2571b`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/fd2571b6e7c6817318f9f86aa84ecb6a4338891e...3a291a1b941791ad696822dae0df696525630b8d
- Included upstream commits:
  - `582ef4d` ci: publish main Docker images only from stable release tags
  - `883022c` style: format Docker release regression tests
  - `3a291a1` Merge pull request #460 from yellowcooln/fix/main-tagged-docker-release

## 2.1.3

- Track upstream `MAIN` commit `fd2571b` from `openhop/openhop-repeater:main`
- Previous tracked commit: `d0a34d1`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/d0a34d16e25f8985405eecbbb22f6720815b4a53...fd2571b6e7c6817318f9f86aa84ecb6a4338891e
- Included upstream commits:
  - `fd2571b` fix: ensure exact tags resolve correctly in version fetching logic

## 2.1.2

- Track upstream `MAIN` commit `d0a34d1` from `openhop/openhop-repeater:main`
- Previous tracked commit: `60357f5`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/60357f580876ceab5b3808a7ed00f81ae235c003...d0a34d16e25f8985405eecbbb22f6720815b4a53
- Included upstream commits:
  - `a208fc3` fix(repeater): relay multipart ACKs as regenerated direct ACKs
  - `034cd6f` fix(companion): persist queued message signal and channel data
  - `b9579b6` fix(airtime): delegate airtime math to the shared core estimator
  - `3e2231f` fix(repeater): wire the flood reception delay base into the dispatcher
  - `2d6b113` fix(storage): evict offline-queue rows set-based in insertion order
  - `8a776a1` fix(cli): point txdelay settings at the delays config section
  - `f91a30a` docs(engine): state TX delay factor semantics at startup
  - `7c2e121` refactor(daemon): resolve companion max TX power via the core resolver

## 2.1.1

- Prepare plugin-manager startup for the upcoming upstream Dev-to-Main promotion; this update does not switch Main to the Dev image.
- Retain direct Repeater startup for older images without the supervisor, and preserve configuration paths, clean-restart protection, and signal forwarding.

## 2.1.0

### Upgrade notes

- Existing installations keep the same add-on slug, `/config` location, and persistent data path. Take a Home Assistant backup before upgrading as a normal precaution.
- Valid existing configuration values, custom keys, and non-empty credentials are preserved while newly introduced defaults from the upstream `:main` template are added.
- When new defaults must be merged, `config.yaml` is rewritten as normalized YAML. Values are preserved, but comments, blank lines, anchors, quoting, and custom formatting are not.
- An empty `repeater.security.jwt_secret` is replaced with a unique signing secret. Existing browser or JWT sessions may require signing in again.
- Existing admin and guest passwords are not changed. Installations still using `admin123` or `guest123` should replace them in `config.yaml`.
- Invalid YAML is never overwritten. The add-on stops with a clear error so the existing file can be corrected.
- `config.yaml` is secured as `0600`; Home Assistant Studio Code Server can continue editing it through `/addon_configs`.

### Changes

- Create new configurations atomically from the template included in the selected upstream `:main` image.
- Generate unique admin and guest passwords plus a unique JWT signing secret for new installations.
- Add cold-backup metadata, clean signal forwarding, child reaping, and rapid-restart protection.
- Add repository validation, lifecycle and configuration tests, shell checks, Python linting, and Docker build CI for both channels.
- Redesign the repository and channel READMEs with installation guidance, security notes, related projects, and verified `aarch64` and `amd64` architecture badges.
- Remove the experimental-stage label from the Home Assistant App Store listing.

## 2.0.1

- Track upstream `MAIN` commit `60357f5` from `openhop/openhop-repeater:main`
- Previous tracked commit: `e17d113`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/e17d1137ab2d2d5b86d03c99523272289b7688aa...60357f580876ceab5b3808a7ed00f81ae235c003
- Included upstream commits:
  - `2d5353a` fix(companion): improve transmission handling in RepeaterHandler
  - `e20eaa7` feat: add LAFVIN UPS Module 3S sensor plugin (lafvin_ups_3s)
  - `ab55748` fix: prevent advert echos in the packet table
  - `dc317b6` Merge pull request #261 from CarlsonCustoms/feat/lafvin-ups-3s-sensor
  - `37ee0e8` Add more unit tests for handler helpers, identity manager, CLI, key generation, and main functionality
  - `7b86716` Add unit tests for HTTP server, main daemon, service utilities, SQLite handler, and update endpoints
  - `31edaa9` fix: update installation scripts to use the correct branch name
  - `9da8317` docker: install rrdtool for runtime python

## 2.0.0

- Breaking rebrand to openHop Repeater add-on identifiers.
- Rename the add-on folder, slug, Home Assistant config folder hint, runtime config path, persistent data path, and bundled example file to openHop names.
- Remove automatic migration from legacy add-on config subfolders; copy any existing config and identity files into the new openHop add-on config folder before starting this version.

## 1.0.7

- Rebrand the add-on to openHop Repeater in Home Assistant metadata, docs, and bundled assets.
- Update upstream repository links and sync automation to `openhop-dev/openhop_repeater`.

## 1.0.6

- Track upstream `MAIN` commit `e17d113` from `openhopdev/openhop-repeater:main`
- Previous tracked commit: `a36cb6a`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/a36cb6af44ab63247dd6d0f414afc6e53de18012...e17d1137ab2d2d5b86d03c99523272289b7688aa
- Included upstream commits:
  - `18300cb` feat: add GPS diagnostics web UI
  - `9cd2de9` chore: move GPS diagnostics UI to frontend repo
  - `8ae1c0f` feat: sync system time from GPS
  - `53f6e8a` fix: Remove old letsmesh_handler.py file
  - `3a6da40` fix: Always parse additional brokers
  - `b3fdfee` fix: Handle TLS for all MQTT connections
  - `d4aecf7` fix: Stop warning spam if brokers are disabled
  - `bdb98f3` fix(docs): Updated example config with TLS information

## 1.0.5

- Add user-local Python site-packages directories to `PYTHONPATH` before startup

## 1.0.4

- Make startup config inspection resilient when the inline Python YAML import fails

## 1.0.3

- Handle rootless upstream image builds in the add-on Dockerfiles
- Run the add-on wrapper as root so startup can manage `/etc/openhop_repeater`

## 1.0.2

- Handle rootless upstream image builds in the add-on Dockerfiles
- Run the add-on wrapper as root so startup can manage `/etc/openhop_repeater`

## 1.0.1

- Enable host networking so companion nodes can bind dynamic host ports

## 1.0.0

- Initial release of the Home Assistant add-on repository
- Add separate `dev` and `main` channel add-ons with aligned behavior
- Prepare `openhop_repeater_main` to track upstream `openhopdev/openhop-repeater:main`
