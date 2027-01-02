# Changelog

## 2.1.109

- Track upstream `DEV` commit `9bc0b3a` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `c7bc48c`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/c7bc48c865978557b261c1848181a5d9b81aa0e8...9bc0b3aac0a71adea535e393b702c54946fb1ec8
- Included upstream commits:
  - `0721cf6` feat: add bounded read-only Path Explorer with bundled UI
  - `b3511d1` Merge upstream dev and rebuild UI with local Path Explorer
  - `7e7b0e7` build(ui): bundle persistent distance unit preference
  - `a8834a8` build(ui): hide distances for unset neighbour locations
  - `9bc0b3a` refactor: centralize Path Explorer SQLite reads

## 2.1.108

- Track upstream `DEV` commit `c7bc48c` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `56b130a`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/56b130af40bb83f12f29c69c9a613e2522e68301...c7bc48c865978557b261c1848181a5d9b81aa0e8
- Included upstream commits:
  - `13acfdb` Bundle RepeaterUI 0c71c1c for installed plugin updates
  - `c7bc48c` Merge pull request #693 from yellowcooln/fix/installed-plugin-update

## 2.1.107

- Track upstream `DEV` commit `56b130a` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `d019d89`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/d019d8950c1ab558e0f2b019b7d656f22d423c38...56b130af40bb83f12f29c69c9a613e2522e68301
- Included upstream commits:
  - `548775d` feat(radio): expose GDFU preset selection through modem leases
  - `56b130a` Merge pull request #691 from yellowcooln/feat/gdfu-presets

## 2.1.106

- Track upstream `DEV` commit `d019d89` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `2471b0a`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/2471b0a3e6caa52ea4cd22ed573d7694177cd61d...d019d8950c1ab558e0f2b019b7d656f22d423c38
- Included upstream commits:
  - `e633f6d` fix(plugins): keep only the current and previous release after an update
  - `3309303` fix(mqtt): refuse a broker transport the publisher cannot start with
  - `7b9b1bc` build: declare the MIT license as an SPDX expression
  - `0b19a7e` docs(config): explain identity_file saves and en_pin vs en_pins
  - `4bd18be` fix(status): match firmware RSSI fill-in and reply delay
  - `505c8c6` fix(plugins): a plugin that exits with the service is not a crash
  - `7ed79b9` fix(web): end event streams before joining HTTP workers
  - `33380f9` fix(advert): read the tier thresholds the API and config file write

## 2.1.105

- Track upstream `DEV` commit `2471b0a` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `f1a7569`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/f1a7569d06f07cc48787d507149269ff99e1068e...2471b0a3e6caa52ea4cd22ed573d7694177cd61d
- Included upstream commits:
  - `e2f197a` feat(policy): add regex operators to policy conditions
  - `ece6706` build(web): bundle RepeaterUI af12190608 for policy regex operators
  - `ccbb8b9` test(mcp): give the late initializer test a longer deadline
  - `dc09566` fix(policy): bound regex matching and isolate cache keys
  - `75091de` Merge PR #687: allow late MCP initializer cleanup on slow runners
  - `d5b42e9` build: require the tested regex baseline
  - `ff6d83f` build(web): bundle mobile policy condition editor
  - `f679bb6` feat(policy): preview draft rules against stored packets

## 2.1.104

- Track upstream `DEV` commit `f1a7569` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `c618d1f`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/c618d1f8edeb591ae0b03f66be6bdc240d42d43a...f1a7569d06f07cc48787d507149269ff99e1068e
- Included upstream commits:
  - `dea1a9f` Keep retention cleanup off the radio event loop
  - `6f93102` Queue periodic RF metrics on the existing storage writer
  - `6af1b13` Test repeater forwarding and accounting after CAD failures
  - `5ee4165` Index packet type and timestamp for recent filtered history
  - `f887766` Reuse the storage SQLite handler for HTTP API authentication
  - `795e847` Encode HTTP JSON responses in a single pass
  - `09f0193` Set native repeater allocator default during install and upgrade
  - `5623b53` Merge tested storage and memory fixes with latest dev

## 2.1.103

- Track upstream `DEV` commit `c618d1f` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `87edbeb`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/87edbeb5975935b93f8e901fbcaab637e08267a0...c618d1f8edeb591ae0b03f66be6bdc240d42d43a
- Included upstream commits:
  - `6ad4af9` docs(upgrade): explain stale Core on Repeater dev206 and trigger a new dev build
  - `c618d1f` Merge pull request #669 from yellowcooln/docs/repeater-core-dev8-upgrade

## 2.1.102

- Track upstream `DEV` commit `87edbeb` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `8f99be8`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/8f99be8f68399628d3e855ab0222fd943f501042...87edbeb5975935b93f8e901fbcaab637e08267a0
- Included upstream commits:
  - `76446d6` feat(radio): broker RX and opt-in duplex modem leases
  - `bd7bdc0` feat(radio): broker USB modem leases alongside TCP
  - `bb25fa1` feat(radio): select a fabric endpoint for a protocol-2 lease
  - `06b1812` fix(radio): report busy GFSK entry only after confirmed handback
  - `e09d5d8` fix(stats): report live modem connectivity during radio leases
  - `87edbeb` Merge pull request #668 from yellowcooln/feat/modem-gfsk-duplex

## 2.1.101

- Track upstream `DEV` commit `8f99be8` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `539d6c8`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/539d6c8b6722fca37c86bfcbedd9034c1d43f412...8f99be8f68399628d3e855ab0222fd943f501042
- Included upstream commits:
  - `b3fddb0` fix(api): report effective TCP modem token presence per radio
  - `43ba60d` build(web): bundle RepeaterUI 89b6d70999 for TCP token status
  - `1982ec8` build(web): ship RepeaterUI a0b405e292 to preserve inherited radio types
  - `8f99be8` Merge pull request #661 from yellowcooln/fix/modem-tcp-token-status

## 2.1.100

- Track upstream `DEV` commit `539d6c8` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `f111eae`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/f111eae96828f4b945adb4d63d31c02f1dfd590d...539d6c8b6722fca37c86bfcbedd9034c1d43f412
- Included upstream commits:
  - `d10586d` fix(config): keep a radio's modem token when it inherits radio_type
  - `539d6c8` Merge pull request #653 from Treehouse-00/fix/radios-inherited-type-token

## 2.1.99

- Track upstream `DEV` commit `f111eae` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `b504a5b`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/b504a5bfe3022345f8e570f754bc7432ddeaeb0d...f111eae96828f4b945adb4d63d31c02f1dfd590d
- Included upstream commits:
  - `d3c450d` feat(radio): radio lease so a plugin can borrow the LoRa chip without restarts
  - `8603823` fix(radio): mount radio lease as a nested endpoint so the OpenAPI contract check sees it
  - `70ba703` Merge radio lease API with safe handover and recovery
  - `cdde95d` Wait for native GPIO workers before radio handover
  - `0ef7a75` Keep CAD ownership across web server restarts
  - `dfee385` Consolidate radio lease checkpoint code and tests
  - `f111eae` Merge pull request #660 from openhop-dev/fix/radio-lease-lifecycle

## 2.1.98

- Track upstream `DEV` commit `b504a5b` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `842d2c6`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/842d2c60f07c5584ec97a22ed363b962560578f0...b504a5bfe3022345f8e570f754bc7432ddeaeb0d
- Included upstream commits:
  - `04fc384` Gate dashboard password hashing behind authoritative preflight
  - `5417dd5` Bundle password hashing dialog URL fix
  - `8502257` Reject malformed Argon2id salt and checksum encodings
  - `fd11ca0` Revalidate queued CLI password changes under the config write lock
  - `98d31ed` Revalidate credentials throughout WebSocket and SSE connections
  - `60a89c7` Require the patched PyJWT 2.x security baseline
  - `6306d3b` Upgrade Bandit and fail the security gate on scan errors
  - `f46ce4b` Annotate confirmed Bandit hardcoded-password false positives

## 2.1.97

- Track upstream `DEV` commit `842d2c6` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `f8d320d`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/f8d320d52b3da29f196e07a8c0520e9d9f321262...842d2c60f07c5584ec97a22ed363b962560578f0
- Included upstream commits:
  - `842d2c6` Add opt-in Argon2id password storage and restricted recovery

## 2.1.96

- Track upstream `DEV` commit `f8d320d` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `4540770`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/45407704563d1a0b253d8d239d6dac046135ec0d...f8d320d52b3da29f196e07a8c0520e9d9f321262
- Included upstream commits:
  - `21ac444` fix(mqtt): treat a blank IATA as XXX and warn on the old test default
  - `4aab9b9` fix(mqtt): trim spaces around the IATA code
  - `f8d320d` Merge pull request #650 from agessaman/fix/iata-blank-and-test

## 2.1.95

- Track upstream `DEV` commit `4540770` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `84d92de`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/84d92dee70565a5990bfdfccf70dd974f123c5c6...45407704563d1a0b253d8d239d6dac046135ec0d
- Included upstream commits:
  - `5b9b396` fix(engine): send locally originated packets without the relay delay
  - `0279cd1` fix(engine): keep the relay delay for relayed traces
  - `690685b` test(engine): release storage after the trace relay delay test
  - `d908960` Merge dev into fix/issue-533
  - `4540770` Merge pull request #647 from agessaman/fix/issue-533

## 2.1.94

- Track upstream `DEV` commit `84d92de` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `457c11a`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/457c11afb05b8fc0a42ccb258d8332aade9a605e...84d92dee70565a5990bfdfccf70dd974f123c5c6
- Included upstream commits:
  - `2ed1243` fix(config): only drop identity_key when the identity file holds it
  - `2eaf37c` Merge dev into fix/identity-file-strip
  - `8cc8a1c` fix(config): read the identity file the same way the loader does
  - `84d92de` Merge pull request #649 from agessaman/fix/identity-file-strip

## 2.1.93

- Track upstream `DEV` commit `457c11a` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `6cf6a9a`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/6cf6a9a79edfbf78ac8ffc989b05a759e574c0e6...457c11afb05b8fc0a42ccb258d8332aade9a605e
- Included upstream commits:
  - `32fe8e1` fix(regions): repair legacy transport keys and validate region names
  - `882150e` fix(regions): keep region sync and edits working with legacy names
  - `457c11a` Merge pull request #648 from agessaman/fix/core-62-transport-keys

## 2.1.92

- Track upstream `DEV` commit `6cf6a9a` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `7e6e771`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/7e6e7712c14a5417a873f9dcffb70eda13d33d0a...6cf6a9a79edfbf78ac8ffc989b05a759e574c0e6
- Included upstream commits:
  - `36f396d` fix(setup): write the preset's enable pin to the radio config
  - `05ada82` fix(config): keep en_pin and en_pins from contradicting each other
  - `da48288` fix(config): keep en_pin when en_pins is an empty list
  - `6cf6a9a` Merge pull request #643 from agessaman/fix/issue-467

## 2.1.91

- Track upstream `DEV` commit `7e6e771` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `fc3387e`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/fc3387e90d4c829c15f40c6045168a6bcc4cd902...7e6e7712c14a5417a873f9dcffb70eda13d33d0a
- Included upstream commits:
  - `3361c32` fix(discovery): stay silent to discovery requests when repeat is off
  - `9aff598` fix(room_server): grant read-write to a blank login on an open room
  - `2842e1a` feat(mqtt): report battery_mv in status stats
  - `7ad52b9` fix(mqtt): tolerate a collector built without a battery getter
  - `14f9970` Merge pull request #642 from agessaman/fix/issue-347
  - `eb5ec77` Merge pull request #644 from agessaman/fix/issue-564
  - `8fbd584` fix(room_server): warn when a room is open to anonymous posting
  - `7e6e771` Merge pull request #639 from agessaman/fix/issue-560

## 2.1.90

- Track upstream `DEV` commit `fc3387e` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `eb5ec77`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/eb5ec77bb6cc5312d12025c879f6e3620ab6b43b...fc3387e90d4c829c15f40c6045168a6bcc4cd902

## 2.1.89

- Track upstream `DEV` commit `eb5ec77` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `b55fdc1`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/b55fdc11ef7a5c53c03a02d6e4f3dde0755468a1...eb5ec77bb6cc5312d12025c879f6e3620ab6b43b
- Included upstream commits:
  - `3361c32` fix(discovery): stay silent to discovery requests when repeat is off
  - `5aac102` fix(mqtt): stop defaulting the observer IATA to the test region
  - `2842e1a` feat(mqtt): report battery_mv in status stats
  - `7ad52b9` fix(mqtt): tolerate a collector built without a battery getter
  - `fc3387e` Merge pull request #641 from agessaman/fix/issue-476
  - `14f9970` Merge pull request #642 from agessaman/fix/issue-347
  - `eb5ec77` Merge pull request #644 from agessaman/fix/issue-564

## 2.1.88

- Track upstream `DEV` commit `b55fdc1` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `14f9970`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/14f99708ac9b8c947b774874f6f5dc047bee0a1b...b55fdc11ef7a5c53c03a02d6e4f3dde0755468a1

## 2.1.87

- Track upstream `DEV` commit `14f9970` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `629bad7`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/629bad7b7b0a588891069f1e79582c443ec909c9...14f99708ac9b8c947b774874f6f5dc047bee0a1b
- Included upstream commits:
  - `3361c32` fix(discovery): stay silent to discovery requests when repeat is off
  - `5aac102` fix(mqtt): stop defaulting the observer IATA to the test region
  - `c8fb5f9` fix(config): keep a file-backed identity key out of config.yaml
  - `b55fdc1` Merge pull request #640 from agessaman/fix/issue-586
  - `fc3387e` Merge pull request #641 from agessaman/fix/issue-476
  - `14f9970` Merge pull request #642 from agessaman/fix/issue-347

## 2.1.86

- Track upstream `DEV` commit `629bad7` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `e693d68`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/e693d68ef876617270aa1889dae09adaa184361e...629bad7b7b0a588891069f1e79582c443ec909c9
- Included upstream commits:
  - `977f7e3` fix(engine): attribute single-radio transmits to the only radio
  - `629bad7` Merge pull request #637 from agessaman/fix/single-radio-tx-id

## 2.1.85

- Track upstream `DEV` commit `e693d68` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `1186e7e`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/1186e7ec523723f89ccd38b7c23d694715c2fbee...e693d68ef876617270aa1889dae09adaa184361e
- Included upstream commits:
  - `7591be0` fix(room_server): stop evicting idle and unreachable room members
  - `e1af758` fix(room_server): stop re-pushing a client's newest post after login
  - `c4cb139` Merge remote-tracking branch 'upstream/dev' into fix/room-member-eviction
  - `41a1d50` merge: integrate upstream dev into room member eviction fix
  - `b72c165` fix(room_server): match firmware member and push pause behaviour
  - `92e944c` fix(room_server): defer pushes after successful login
  - `4b922fd` fix(room_server): clear stale push state once per process
  - `e693d68` Merge pull request #635 from agessaman/fix/room-member-eviction

## 2.1.84

- Track upstream `DEV` commit `1186e7e` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `c051bcd`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/c051bcdfa00e6994719bfc0085ca55c81bfc53af...1186e7ec523723f89ccd38b7c23d694715c2fbee
- Included upstream commits:
  - `cf53192` fix(engine): treat a 0 dBm noise floor reading as no reading
  - `9e636d6` merge: integrate upstream dev into zero noise floor fix
  - `69fd700` fix(engine): scope zero noise floor warnings to each radio
  - `7dba371` fix(engine): reset the zero noise floor count after a good reading
  - `1186e7e` Merge pull request #636 from agessaman/fix/ignore-zero-noise-floor-stack

## 2.1.83

- Track upstream `DEV` commit `c051bcd` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `f9a30f2`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/f9a30f21501ea001121d83b0c0cb19f7930eb8e3...c051bcdfa00e6994719bfc0085ca55c81bfc53af
- Included upstream commits:
  - `46c71e8` fix(router): offer only the first copy of a packet to local handlers
  - `67c08e9` Merge remote-tracking branch 'upstream/dev' into fix/first-copy-forwarding
  - `1eca9d4` fix(router): keep pending duplicates out of RF forwarding
  - `6942151` refactor(router): let the engine track first copies and bound duplicate history
  - `e415b8f` fix(router): retry eligible paths and preserve originals after failed forwarding
  - `490c776` fix(companion): report radio errors in the legacy packet stats fallback
  - `f85daa5` fix(repeater): account for actual dispatcher drops and preserve eligible paths
  - `e186b2a` fix(router): share slots across copies and commit authenticated delivery immediately

## 2.1.82

- Track upstream `DEV` commit `f9a30f2` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `55e03e5`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/55e03e5f767e951026ea5ad79413a02e849e3be7...f9a30f21501ea001121d83b0c0cb19f7930eb8e3
- Included upstream commits:
  - `a33cd86` fix(mqtt): retry a broker connect that fails before the handshake
  - `cc3e277` fix(airtime): chart a relayed packet's reception on a single radio
  - `bcc49ab` Merge single-radio RX airtime accounting fix (PR #578)
  - `4d6b73f` Merge MQTT initial connection retry fix (PR #506)
  - `cfb9797` Merge upstream dev while retaining local bug fixes
  - `f9a30f2` fix: Ui timezones

## 2.1.81

- Track upstream `DEV` commit `55e03e5` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `ecf24ab`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/ecf24ab1a04de699bb63441cd4cceeb0ba347573...55e03e5f767e951026ea5ad79413a02e849e3be7
- Included upstream commits:
  - `9c8fc06` feat(sensors): read per-radio modem diagnostics and active TCP ports
  - `c7e0389` test(sensors): check modem authorization on the original request only
  - `45d82d6` fix(sensors): show every reported radio regardless of controller or readiness
  - `90904ec` Merge upstream dev into the multi-radio modem sensor branch
  - `55e03e5` Merge pull request #631 from yellowcooln/feat/modem-sensor-multi-radio

## 2.1.80

- Track upstream `DEV` commit `ecf24ab` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `1611ee3`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/1611ee3f95f24ae16d5f49ae039f3fb51597b262...ecf24ab1a04de699bb63441cd4cceeb0ba347573
- Included upstream commits:
  - `74562bc` Report shared dispatcher packet counters to hosted companions
  - `ecf24ab` Merge pull request #630 from agessaman/fix/companion-radio-stats

## 2.1.79

- Track upstream `DEV` commit `1611ee3` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `a6b063a`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/a6b063a64045d990b961331fbacbff0ac6370f3d...1611ee3f95f24ae16d5f49ae039f3fb51597b262
- Included upstream commits:
  - `bdbc422` fix(mqtt): merge a preset override's tls settings key by key
  - `5330ec6` fix(rooms): keep room passwords on the room and room sync I/O off the loop
  - `724c9c2` Merge feat/meshcore-1.19-parity into fix/room-cli-credentials-and-sync-io
  - `e21e5f2` Merge remote-tracking branch 'origin/feat/meshcore-1.19-parity' into fix/room-cli-credentials-and-sync-io
  - `0fb5dd6` fix(gps): keep every satellite system listed and drop credentials from /api/gps
  - `b782eab` Merge GPS parsing and credential fixes (PR #628)
  - `38a302b` Merge MQTT TLS preset override fix (PR #508)
  - `042748c` Require a returned trace for neighbor ping success

## 2.1.78

- Track upstream `DEV` commit `a6b063a` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `1af37d5`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/1af37d5e1713eb1747bb49101618f8cce9653997...a6b063a64045d990b961331fbacbff0ac6370f3d
- Included upstream commits:
  - `ca45773` fix(status): fit RepeaterStats fields to their wire types
  - `4a2177c` feat(status): answer MeshCore 1.19 status for repeaters and rooms
  - `0b0e98a` feat(text): check server text as MeshCore 1.19 does
  - `37404d0` feat(flood): forward scope-0 transport floods as unscoped
  - `181bc01` feat(acl): read-only password and shared logins as MeshCore 1.19 does
  - `db93335` feat(telemetry): answer MeshCore 1.19 telemetry subscriptions
  - `0687aea` feat(cli): add MeshCore 1.19 advert.loc, ro.password and dutycycle
  - `dff3e77` fix(review): skip removed subscribers and keep passwords out of CLI logs

## 2.1.77

- Track upstream `DEV` commit `1af37d5` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `12e3569`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/12e3569b8e0a8c7ba93cb290feabbe9f2aa40038...1af37d5e1713eb1747bb49101618f8cce9653997
- Included upstream commits:
  - `c477bce` feat: add native read-only MCP with LAN tokens and optional OAuth
  - `828261e` docs: record MCP rebase verification and candidate provenance
  - `fbee92f` fix: gate MCP visibility on explicit YAML opt-in
  - `53512eb` feat: add explicit read-write MCP tokens and scoped controls
  - `b78b51b` refactor: simplify native MCP to scoped agent tokens
  - `0ccf38f` feat: support normal MCP upgrades and automatic LAN setup
  - `6d730a7` build: bundle universal MCP client setup prompt
  - `5e2b401` ci: remove personal fork routing from upstream publishing

## 2.1.76

- Track upstream `DEV` commit `12e3569` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `7763012`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/77630120c1d5e059cc5526c997d1e5e24c8a886d...12e3569b8e0a8c7ba93cb290feabbe9f2aa40038
- Included upstream commits:
  - `633bced` Merge pull request #605 from openhop-dev/dev
  - `12e3569` Merge 1.1.5 release history back into dev

## 2.1.75

- Track upstream `DEV` commit `7763012` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `b544ddd`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/b544ddd590a73dc07fda2e2684f7af7d68601acf...77630120c1d5e059cc5526c997d1e5e24c8a886d
- Included upstream commits:
  - `7763012` Restore Core Git dependency for development builds

## 2.1.74

- Track upstream `DEV` commit `b544ddd` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `a82d269`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/a82d2697f48bf0aebfff6ac523ff840a6013811b...b544ddd590a73dc07fda2e2684f7af7d68601acf
- Included upstream commits:
  - `8499c54` Refresh Repeater README and documentation navigation
  - `77aedcf` Bundle translated mobile UI for Repeater release
  - `a872d80` Pin Repeater to published Core 1.1.4
  - `77cb4a5` Bundle offline release notes and branded upgrade dialog
  - `6b0f86f` Remove internal planning documents
  - `b544ddd` Merge pull request #604 from openhop-dev/chore/repeater-release-prep

## 2.1.73

- Track upstream `DEV` commit `a82d269` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `e13ba61`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/e13ba6178345f2169af74538bcc04c76e3ae36c2...a82d2697f48bf0aebfff6ac523ff840a6013811b
- Included upstream commits:
  - `206ca3f` Return the full CRC history window by default
  - `a82d269` Merge pull request #603 from openhop-dev/fix-v-dec5

## 2.1.72

- Track upstream `DEV` commit `e13ba61` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `37e4f2f`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/37e4f2f0cff6229773dc49f24829eef17268f8d1...e13ba6178345f2169af74538bcc04c76e3ae36c2
- Included upstream commits:
  - `092aa38` fix(router): say when no_tx mode is what blocked an injected TX
  - `e13ba61` Merge pull request #584 from rmurray484/fix/explain-no-tx-inject-failure

## 2.1.71

- Track upstream `DEV` commit `37e4f2f` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `d26a884`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/d26a884632af054f1d4a6a2919250e39ccaa94ac...37e4f2f0cff6229773dc49f24829eef17268f8d1
- Included upstream commits:
  - `c54bc5f` perf(router): wait on the queue instead of polling it every 100 ms
  - `37e4f2f` Merge pull request #571 from Treehouse-00/perf/idle-wakeups

## 2.1.70

- Track upstream `DEV` commit `d26a884` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `687aa56`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/687aa56b201cc604c7a5c2af39a330d4b26b574b...d26a884632af054f1d4a6a2919250e39ccaa94ac
- Included upstream commits:
  - `0bbe9f2` fix(airtime): record a packet's length on air, not its payload's
  - `d26a884` Merge pull request #577 from Treehouse-00/fix/airtime-chart-raw-length

## 2.1.69

- Track upstream `DEV` commit `687aa56` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `371cafe`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/371cafe3fc930b06fb2f0f0802c7ef7ba44344de...687aa56b201cc604c7a5c2af39a330d4b26b574b
- Included upstream commits:
  - `9914c33` Fix malformed policy conditions matching every packet
  - `daff69a` Prevent duplicate companion delivery during SQLite writes
  - `44b9736` Apply preamble updates and round radio frequency to whole hertz
  - `8f664de` Preserve configured modem TX limits for companions
  - `b570fa4` Expose modem-reported TX power in stats and companion settings
  - `bf0ccc6` Bundle MQTT packet-exclusion persistence fix
  - `10d7581` Bundle MQTT packet selectors and stable chunk imports
  - `9882ff7` Fix offline radio preset parsing

## 2.1.68

- Track upstream `DEV` commit `371cafe` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `521ff9c`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/521ff9c279919e2918a3477084857147f7391191...371cafe3fc930b06fb2f0f0802c7ef7ba44344de
- Included upstream commits:
  - `340d92f` fix(sensors): make the I2C schema defaults load; UPS (E) current
  - `371cafe` Merge pull request #529 from Treehouse-00/fix/sensor-i2c-address

## 2.1.67

- Track upstream `DEV` commit `521ff9c` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `5429321`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/5429321eeddfc1674a07a07833ceff7fbf269063...521ff9c279919e2918a3477084857147f7391191
- Included upstream commits:
  - `c29ac08` fix(test): Test suite silently exits at ~84% when run in a container
  - `521ff9c` Merge pull request #593 from coliss86/fix/setup-wizard-test

## 2.1.66

- Track upstream `DEV` commit `5429321` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `c6b0fb6`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/c6b0fb66ea6f8b7cf789283733e476041e6dc362...5429321eeddfc1674a07a07833ceff7fbf269063
- Included upstream commits:
  - `6f12608` fix(config): preserve modem tokens for matching radios
  - `5429321` Merge pull request #562 from agessaman/fix/radios-modem-token

## 2.1.65

- Track upstream `DEV` commit `c6b0fb6` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `88c6131`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/88c61319890b8a9514f40f40051865c2a798ad0f...c6b0fb66ea6f8b7cf789283733e476041e6dc362
- Included upstream commits:
  - `aca6a9c` fix(test): Fix OS-dependent collector tests in `test_default_route.py`
  - `c6b0fb6` Merge pull request #595 from coliss86/fix/default_route

## 2.1.64

- Track upstream `DEV` commit `88c6131` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `646940d`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/646940da53b4aedbc84c6092bd63d40bc6cdc2a8...88c61319890b8a9514f40f40051865c2a798ad0f
- Included upstream commits:
  - `aa3afae` fix(api): read the JSON body in db_purge again
  - `88c6131` Merge pull request #591 from Treehouse-00/fix/db-purge-json-body

## 2.1.63

- Track upstream `DEV` commit `646940d` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `f651db8`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/f651db813076d238df5f4496053ff9f6151a1d40...646940da53b4aedbc84c6092bd63d40bc6cdc2a8
- Included upstream commits:
  - `b38e66c` fix(sensors): read the VE.Direct port once even past its deadline
  - `646940d` Merge pull request #555 from Treehouse-00/fix/vedirect-read-past-deadline

## 2.1.62

- Track upstream `DEV` commit `f651db8` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `b6f789c`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/b6f789ce2cf66cf3bc751ad7c1e43a2a14571f0d...f651db813076d238df5f4496053ff9f6151a1d40
- Included upstream commits:
  - `5929b1e` Add BME680 sensor plug-in
  - `f933a39` fix(rrdtool): keep the packet counters in the RRD handler
  - `6dda3b7` Merge pull request #582 from Treehouse-00/perf/rrd-cumulative-counts
  - `f651db8` Merge pull request #580 from SparkyJosh/add-bme680-sensor

## 2.1.61

- Track upstream `DEV` commit `b6f789c` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `6dda3b7`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/6dda3b79fb5bafffbb3f0117b9569f929d539f80...b6f789ce2cf66cf3bc751ad7c1e43a2a14571f0d

## 2.1.60

- Track upstream `DEV` commit `6dda3b7` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `9844406`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/98444069ee49d21aff1e2a4d67a53ae7c53fecaa...6dda3b79fb5bafffbb3f0117b9569f929d539f80
- Included upstream commits:
  - `f933a39` fix(rrdtool): keep the packet counters in the RRD handler
  - `5159e9c` Fix json required in api
  - `b6f789c` Merge pull request #590 from coliss86/fix/unsupported
  - `6dda3b7` Merge pull request #582 from Treehouse-00/perf/rrd-cumulative-counts

## 2.1.59

- Track upstream `DEV` commit `9844406` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `772a287`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/772a28748e8b2d81ec7418ca47075691230900f9...98444069ee49d21aff1e2a4d67a53ae7c53fecaa
- Included upstream commits:
  - `1b74154` feat(kiss): hardware-backed AGC reset interval and FEM gain control
  - `004a28a` fix(kiss): retry unconfirmed AGC/FEM settings and roll back failed CLI saves
  - `8e35df3` feat(web): add /api/radio_frontend for KISS AGC and FEM control
  - `4d00ed2` chore(web): rebuild bundled UI assets
  - `eb96781` feat(kiss): control the modem's radio chip boosted RX gain
  - `bca8123` chore(web): rebuild bundled UI assets
  - `3a94515` chore(web): rebuild bundled UI assets
  - `ea44b07` chore(web): rebuild bundled UI assets

## 2.1.58

- Track upstream `DEV` commit `772a287` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `c59d7e0`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/c59d7e00cb87cf2a04a8ca06e5a904e0c3ef9468...772a28748e8b2d81ec7418ca47075691230900f9

## 2.1.57

- Track upstream `DEV` commit `c59d7e0` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `3dfbdaf`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/3dfbdaf60a4c845a37780ec5a896c90faf58d438...c59d7e00cb87cf2a04a8ca06e5a904e0c3ef9468
- Included upstream commits:
  - `f27fafc` fix(text): route DM ACKs on the client's known out_path
  - `0cae93f` fix(login): forget a client's route on a flood login
  - `58b8bd2` Merge dev into fix/dm-ack-route
  - `772a287` Merge pull request #544 from anieto/fix/dm-ack-route
  - `c59d7e0` Merge pull request #559 from agessaman/fix/login-clears-out-path

## 2.1.56

- Track upstream `DEV` commit `3dfbdaf` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `9fe27fb`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/9fe27fbd0eec46385e5afb6d331bd1b9f0dd2764...3dfbdaf60a4c845a37780ec5a896c90faf58d438
- Included upstream commits:
  - `deb4481` feat(api): answer companion sends with the sent packet's hash
  - `f0cea30` Merge dev into feat/send-packet-hash
  - `3dfbdaf` Merge pull request #554 from Treehouse-00/feat/send-packet-hash

## 2.1.55

- Track upstream `DEV` commit `9fe27fb` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `a86a05c`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/a86a05c0c55852a5f25b4db61a1c73b4dea68980...9fe27fbd0eec46385e5afb6d331bd1b9f0dd2764
- Included upstream commits:
  - `e281571` feat(api): per-message flood scope and timestamp on send_channel_message
  - `9fe27fb` Merge pull request #553 from Treehouse-00/feat/send-channel-scope-timestamp

## 2.1.54

- Track upstream `DEV` commit `a86a05c` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `f1e7602`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/f1e76020cb7ba7fd496d027dfae9716d7bbc1102...a86a05c0c55852a5f25b4db61a1c73b4dea68980
- Included upstream commits:
  - `2d67e9d` feat(api): let companion send_text answer at transmit
  - `a86a05c` Merge pull request #552 from Treehouse-00/feat/send-text-wait-for-ack

## 2.1.53

- Track upstream `DEV` commit `f1e7602` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `ed5a7e8`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/ed5a7e88b2ea73b0b4c48101442e15d16b622c18...f1e76020cb7ba7fd496d027dfae9716d7bbc1102
- Included upstream commits:
  - `5d4adf4` feat(api): pass attempt and timestamp through companion send_text
  - `f1e7602` Merge pull request #551 from Treehouse-00/feat/send-text-attempt

## 2.1.52

- Track upstream `DEV` commit `ed5a7e8` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `22ae151`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/22ae151a10a091f639eeb59675db4caac4f35785...ed5a7e88b2ea73b0b4c48101442e15d16b622c18
- Included upstream commits:
  - `2080a19` test(companion): read the channel send's result as truthy
  - `ed5a7e8` Merge pull request #558 from agessaman/fix/scoped-send-test-sentresult

## 2.1.51

- Track upstream `DEV` commit `22ae151` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `0ba7f5a`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/0ba7f5ad72713acaa2a192b95895487d44215de5...22ae151a10a091f639eeb59675db4caac4f35785
- Included upstream commits:
  - `04f2952` fix(companion): tidy up after merging message history and companion delete
  - `72bbeb9` fix(companion): answer send_channel_message's sent as a bool
  - `22ae151` Merge pull request #556 from agessaman/fix/companion-channel-send-sent-bool

## 2.1.50

- Track upstream `DEV` commit `0ba7f5a` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `04f2952`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/04f29527d35524033ce3a6051a84eda1ac9f233e...0ba7f5ad72713acaa2a192b95895487d44215de5

## 2.1.49

- Track upstream `DEV` commit `04f2952` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `dc8a55e`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/dc8a55e885f776aa34520a1fcc00fca00b607692...04f29527d35524033ce3a6051a84eda1ac9f233e
- Included upstream commits:
  - `bf72af2` feat(companion): opt-in history of sent and received messages
  - `842c13c` fix: stop companion runtime when deleting its identity
  - `8afe4eb` Merge pull request #479 from Treehouse-00/feat/companion-message-history-rebased
  - `0ba7f5a` Merge pull request #477 from Treehouse-00/codex/fix-companion-delete
  - `04f2952` fix(companion): tidy up after merging message history and companion delete

## 2.1.48

- Track upstream `DEV` commit `dc8a55e` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `570a467`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/570a467fff5bd50c9dc7c4771cfd702bd66f25ad...dc8a55e885f776aa34520a1fcc00fca00b607692
- Included upstream commits:
  - `c6d4c7c` fix(web): ship merged RepeaterUI in backend packages
  - `dc8a55e` Merge pull request #550 from yellowcooln/fix/bundle-current-repeater-ui

## 2.1.47

- Track upstream `DEV` commit `570a467` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `72266e2`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/72266e24f5f62caeae49cbe75d02183f8ec6176c...570a467fff5bd50c9dc7c4771cfd702bd66f25ad
- Included upstream commits:
  - `4520a98` feat: add persistent network and MQTT usage buckets
  - `7dcce57` feat: collect persistent interface and per-broker MQTT usage
  - `25a5d74` feat: support rolling hour windows for network usage
  - `36a97b6` feat(mqtt): report what each broker has been sent
  - `a505d36` feat: recommend default network interface and document MQTT session counters
  - `8d3cad6` test: catch futures timeout correctly on Python 3.10
  - `5e3d1f9` fix(dependencies): install setuptools with the dev extras
  - `570a467` Merge pull request #549 from yellowcooln/feat/network-mqtt-usage

## 2.1.46

- Track upstream `DEV` commit `72266e2` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `85fc14a`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/85fc14a6b212f149e31a680453aa2ba707cd7d67...72266e24f5f62caeae49cbe75d02183f8ec6176c
- Included upstream commits:
  - `e1ca34e` feat(api): add direct multi-hop TRACE endpoint
  - `65288f7` feat(trace): enhance trace logging and validation for path hops
  - `6023e5d` fix(tests): remove unnecessary blank line in test_trace_api.py
  - `49c9cda` fix(api): keep MQTT broker passwords out of stats and the config export
  - `67df87c` feat(api): enhance MQTT config handling for renamed brokers and password validation
  - `a5cccc5` updated UI
  - `71495b6` test(policy_engine): add regression test for cache leakage across evaluations
  - `72266e2` fix(api): accept RRD query parameters during HTTP dispatch

## 2.1.45

- Track upstream `DEV` commit `85fc14a` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `fa29225`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/fa2922511d2a39e753e8d71a0fd5514e796afe4c...85fc14a6b212f149e31a680453aa2ba707cd7d67
- Included upstream commits:
  - `85fc14a` feat(theme): implement theme management

## 2.1.44

- Track upstream `DEV` commit `fa29225` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `ad83191`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/ad83191b54d60953d37856c700e167f524810b5c...fa2922511d2a39e753e8d71a0fd5514e796afe4c
- Included upstream commits:
  - `f2401f4` Clear the policy decrypt cache at the start of evaluate()
  - `fa29225` Merge pull request #521 from flackrat/patch-1

## 2.1.43

- Track upstream `DEV` commit `ad83191` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `a50e449`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/a50e449bbd4136f8cd6e9721b2d2483ec1abf7fb...ad83191b54d60953d37856c700e167f524810b5c
- Included upstream commits:
  - `17aa44b` feat(sensors): add read-only Victron VE.Direct telemetry
  - `88e55c0` feat(sensors): label Victron charge states using official protocol
  - `98016dc` fix(sensors): render Victron statuses through metric descriptors
  - `3c9b5ca` merge: sync Victron sensor branch with upstream dev
  - `e94810c` fix(sensors): decode Victron values in the drop-in sensor
  - `8449a63` fix(sensors): preserve V1 grouping with readable status labels
  - `1f2fb86` feat(sensors): calculate Victron load power from voltage and current
  - `127b0a4` fix(sensors): normalize Victron power precision and dependency setup

## 2.1.42

- Track upstream `DEV` commit `a50e449` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `3c4bf3a`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/3c4bf3a9586d1e0b3871091649bc3fd09da3b662...a50e449bbd4136f8cd6e9721b2d2483ec1abf7fb
- Included upstream commits:
  - `d8cc460` fix(router): confirm companion sends from early direct and multipart ACKs
  - `a50e449` Merge pull request #522 from agessaman/fix/companion-early-and-multipart-acks

## 2.1.41

- Track upstream `DEV` commit `3c4bf3a` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `4519085`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/4519085b86f9a5aa64e1fdbdc736ae983216f43e...3c4bf3a9586d1e0b3871091649bc3fd09da3b662
- Included upstream commits:
  - `737fda2` feat(acl): admit a blank password as guest when the repeater has no guest password
  - `2078873` fix(acl): authenticate by registered type and keep stored grants from blank logins
  - `3c4bf3a` Merge pull request #513 from agessaman/feat/guest-login-empty-guest-password

## 2.1.40

- Track upstream `DEV` commit `4519085` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `9c958e3`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/9c958e3111604aca5ab664c9feead8c8bc5e4240...4519085b86f9a5aa64e1fdbdc736ae983216f43e
- Included upstream commits:
  - `8c08bc9` fix(api): match ACL targets on the full multi-byte identity hash
  - `5bbc01f` fix(api): keep one-byte numeric ACL hashes and filter acl_clients by prefix
  - `4519085` Merge pull request #512 from agessaman/fix/acl-target-multibyte-hash

## 2.1.39

- Track upstream `DEV` commit `9c958e3` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `05bea63`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/05bea635fdc0dcf116c4ee7714cbd3370c6d1486...9c958e3111604aca5ab664c9feead8c8bc5e4240
- Included upstream commits:
  - `9c958e3` feat: update ui

## 2.1.38

- Track upstream `DEV` commit `05bea63` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `bc5d4da`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/bc5d4dac37997bef196afe08a03ca04f18c8aef9...05bea635fdc0dcf116c4ee7714cbd3370c6d1486
- Included upstream commits:
  - `5de9f03` fix: stop replaced RoomServer sync loops on identity re-registration
  - `8c58266` feat(sensors): discover bounded modem diagnostic metrics
  - `1be2696` fix(api): preserve null availability reason in schema
  - `70d6531` fix(cli): require `neighbor.remove all` to clear every neighbor
  - `488df47` fix(cli): clear only the listed neighbors with `neighbor.remove all`
  - `4beae18` feat(config): warn when a USB/TCP modem is not on MeshCore's sync word
  - `ca5e33d` fix(cli): report the installed repeater and core versions from `ver`
  - `1f30d68` fix(cli): don't report OK when neighbor.remove all can't read neighbors

## 2.1.37

- Accept existing multi-radio configurations without a legacy top-level `radio_type` on Dev add-on startup.
- Preserve the radio list, fabric settings, and credentials without adding a template single-radio type.

## 2.1.36

- Track upstream `DEV` commit `bc5d4da` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `b846c79`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/b846c79123c21c08424f5d62cd9dbf2bedfa6e0d...bc5d4dac37997bef196afe08a03ca04f18c8aef9
- Included upstream commits:
  - `bc5310d` fix(companion): delete an overwritten contact from storage
  - `bc5d4da` Merge pull request #500 from Treehouse-00/fix/companion-evicted-contact

## 2.1.35

- Track upstream `DEV` commit `b846c79` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `6f856b8`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/6f856b8f832db6c05979d224cf00cbfa21f7811d...b846c79123c21c08424f5d62cd9dbf2bedfa6e0d
- Included upstream commits:
  - `f001827` Refresh radio presets from MeshCore configuration feed
  - `6a7a4ba` fix(config): overlay per-radio config sections on global defaults
  - `2ee015c` test(airtime): meter a partial radios[] entry on the node's own air settings
  - `bd1ff3d` fix(mqtt): capture the radio status baseline at boot, not on first publish
  - `05500fc` feat(sensor-manager): add sensor configuration API and OpenAPI spec
  - `bd561e8` fix(repeater): remove API route blocking in default handler
  - `4958cbf` fix(repeater): delegate sensor endpoints from StatsApp to APIEndpoints
  - `a18122e` fix(sensors): secure configuration and support multiple modems

## 2.1.34

- Track upstream `DEV` commit `6f856b8` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `277f11c`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/277f11c3f9f5a6c740788dc3553515410618c959...6f856b8f832db6c05979d224cf00cbfa21f7811d
- Included upstream commits:
  - `11d6391` feat(mqtt): report RX airtime in the status message
  - `a103465` fix(mqtt): report the default radio's noise floor, not the newest sample
  - `ab35e01` fix(mqtt): report real receive errors in the status message
  - `566498c` feat(mqtt): report each radio's own telemetry in the status radio map
  - `a439c24` fix(stats): count CRC errors for the node, not the default radio
  - `6f856b8` Merge pull request #488 from agessaman/feat/letsmesh-airtime-utilization-edd3fa

## 2.1.33

- Track upstream `DEV` commit `277f11c` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `7161ba4`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/7161ba4724cf5c6c7e5f136d3474f2430b88ebf4...277f11c3f9f5a6c740788dc3553515410618c959
- Included upstream commits:
  - `2f560e4` test(companion): guard inheritance of Core's per-message flood scope
  - `58f7293` fix(companion): skip the scope guard when Core predates the feature
  - `71837f2` test(companion): drive the scope override through the real repeater path
  - `277f11c` Merge pull request #473 from agessaman/feat/channel-scope-override

## 2.1.32

- Track upstream `DEV` commit `7161ba4` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `9e375da`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/9e375da776826632a0b7b6a25a529b102e864018...7161ba4724cf5c6c7e5f136d3474f2430b88ebf4
- Included upstream commits:
  - `f510aed` feat(fabric): repeat on both sides of a two-radio bridge
  - `76c1a69` feat(airtime): attribute airtime to the radio that carried it
  - `5b1fea2` chore(web): rebuild bundled UI assets
  - `b9fdeb5` Merge branch 'dev' into feat/fabric-bridge-repeat
  - `071196c` refactor(fabric): rename local_tx_mode to origin_tx
  - `2494e0c` fix(airtime): keep the airtime chart query index-only
  - `e4f882d` feat(analytics): break packet stats, routes and neighbour links down per radio
  - `da7c399` feat(neighbours): attribute link observations to their radio, ignore our own echo

## 2.1.31

- Track upstream `DEV` commit `9e375da` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `c02b3cb`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/c02b3cb738987fe78f0b9a37eae55c46f87b7c44...9e375da776826632a0b7b6a25a529b102e864018
- Included upstream commits:
  - `22d2721` fix: AitTime Chart
  - `9e375da` fix(dependencies): update openhop_core to use core_dev git repository

## 2.1.30

- Track upstream `DEV` commit `c02b3cb` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `4705c99`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/4705c99c38c8413c64c5a1902db42547d76b03c1...c02b3cb738987fe78f0b9a37eae55c46f87b7c44
- Included upstream commits:
  - `56e2fd6` feat(ws): accept API tokens on /ws/companion_frame
  - `c02b3cb` Merge pull request #469 from Treehouse-00/feat/ws-companion-frame-api-key

## 2.1.29

- Track upstream `DEV` commit `4705c99` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `47e49e6`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/47e49e64aaf39ae17827def617dd1190e2149101...4705c99c38c8413c64c5a1902db42547d76b03c1
- Included upstream commits:
  - `c91b331` fix(engine): preserve scope on relayed flood packets
  - `4705c99` Merge pull request #466 from agessaman/fix/plain-flood-default-scope

## 2.1.28

- Track upstream `DEV` commit `47e49e6` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `fb92b0c`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/fb92b0c4ebd865942740d1f467dcf308f59abf2f...47e49e64aaf39ae17827def617dd1190e2149101
- Included upstream commits:
  - `7dddebd` test: add case for legacy restart interrupted being likely successful
  - `13eb8b2` Merge pull request #462 from openhop-dev/fix-restart-fix
  - `47e49e6` Merge pull request #463 from openhop-dev/main

## 2.1.27

- Track upstream `DEV` commit `fb92b0c` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `b730e9e`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/b730e9eda969d24058b4dff0f56d85baa561de1a...fb92b0c4ebd865942740d1f467dcf308f59abf2f
- Included upstream commits:
  - `fb92b0c` feat: implement legacy restart fallback for non-root service restarts

## 2.1.26

- Track upstream `DEV` commit `b730e9e` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `55e8411`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/55e841189adc9d38a9d8bf017b7e0f298c423b1c...b730e9eda969d24058b4dff0f56d85baa561de1a
- Included upstream commits:
  - `d0a34d1` Merge pull request #459 from openhop-dev/dev
  - `fd2571b` fix: ensure exact tags resolve correctly in version fetching logic
  - `582ef4d` ci: publish main Docker images only from stable release tags
  - `883022c` style: format Docker release regression tests
  - `3a291a1` Merge pull request #460 from yellowcooln/fix/main-tagged-docker-release
  - `b730e9e` Merge pull request #461 from openhop-dev/main

## 2.1.25

- Track upstream `DEV` commit `55e8411` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `ffd239d`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/ffd239dd826e2c0b3185ba8358f9a4f9cb530aba...55e841189adc9d38a9d8bf017b7e0f298c423b1c
- Included upstream commits:
  - `28dcfa1` feat: Added a QR action next to each neighbor pubkey
  - `55e8411` fix: pin openhop_core dependencies to version 1.1.3 and update related documentation

## 2.1.24

- Track upstream `DEV` commit `ffd239d` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `0e726f0`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/0e726f0700e00752e748154ffcb9a8b9541d03c5...ffd239dd826e2c0b3185ba8358f9a4f9cb530aba
- Included upstream commits:
  - `5fcb457` fix: synchronize radio presets with stock MeshCore
  - `547c178` docs: clarify upstream source in preset info message
  - `ffd239d` Merge pull request #458 from yellowcooln/fix/sync-stock-meshcore-presets

## 2.1.23

- Track upstream `DEV` commit `0e726f0` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `ab7479c`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/ab7479c55c01fb0163c0032f854e04917eedab90...0e726f0700e00752e748154ffcb9a8b9541d03c5
- Included upstream commits:
  - `0969335` fix(config): preserve persisted and runtime state on save failure
  - `e47a68e` fix(auth): bound and expire login throttle state
  - `004723d` Add Philadelphia preset
  - `e4276b4` fix(service): schedule restarts outside the daemon process group
  - `054ddd0` fix(manage): render container warning with real line breaks
  - `ef1355f` Merge branch 'pr-454' into merge-pr-454-455
  - `cc4be95` Merge branch 'pr-455' into merge-pr-454-455
  - `0e726f0` Merge pull request #456 from openhop-dev/merge-pr-454-455

## 2.1.22

- Track upstream `DEV` commit `ab7479c` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `5409029`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/5409029a30a40cbbcf71f9b43e55edc59afb3e25...ab7479c55c01fb0163c0032f854e04917eedab90
- Included upstream commits:
  - `ab7479c` fix(companion): re-assert SSE push callbacks on every stream open

## 2.1.21

- Track upstream `DEV` commit `5409029` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `6ca305f`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/6ca305fa6acd26a83117d4e668c06f5d4f946e7d...5409029a30a40cbbcf71f9b43e55edc59afb3e25
- Included upstream commits:
  - `5409029` fix: fix plugin padding and add toast alert for new updates.

## 2.1.20

- Track upstream `DEV` commit `6ca305f` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `aeb7492`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/aeb749218f15a2b627ce53a07a1c5bb492bc7587...6ca305fa6acd26a83117d4e668c06f5d4f946e7d
- Included upstream commits:
  - `369c614` fix(text): gate the CLI on the text type, not the text
  - `e6d1a43` fix(room): a guest may read the room, not post to it
  - `0d50f5f` fix(text): dispatch on the text type and guard replays
  - `1e61b39` fix(text): withhold the ACK for anything a server would refuse
  - `2cf65ab` fix(room): end a pushed post's text at an embedded NUL
  - `0cecb17` fix(engine): wait out a radio-link outage instead of spending the retry on it
  - `6ca305f` fix(region-map): resolve mesh.default_region onto the dispatcher default scope

## 2.1.19

- Track upstream `DEV` commit `aeb7492` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `a2f883f`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/a2f883fd7d3b16b8cf7533d18e759d029f7a173a...aeb749218f15a2b627ce53a07a1c5bb492bc7587
- Included upstream commits:
  - `b9c73de` feat: enhance plugin web path resolution and normalization in API endpoints and HTTP server
  - `89d8a98` perf(web): send the frontend compressed and cacheable
  - `4d8f8d4` feat(plugins): stream an install or update's progress over server-sent events
  - `0a4c31c` fix(manager): Add SSE to UI
  - `b526343` feat(api): summarise neighbor link history in buckets
  - `aeb7492` fix: dash packet order summary as aggregate details

## 2.1.18

- Track upstream `DEV` commit `a2f883f` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `726cbf9`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/726cbf99b92d7601458fb3034aef685be8fcbca7...a2f883fd7d3b16b8cf7533d18e759d029f7a173a
- Included upstream commits:
  - `3efcd37` ci: reformat two files ruff 0.15.14 would rewrite
  - `a2f883f` Merge pull request #452 from agessaman/ci/ruff-format-dev

## 2.1.17

- Track upstream `DEV` commit `726cbf9` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `b65e541`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/b65e54196b8fa1a7f3fc54a02e4bfc1d939e0408...726cbf99b92d7601458fb3034aef685be8fcbca7
- Included upstream commits:
  - `3afec59` feat: implement plugin manager service bootstrap and add tests
  - `b1c9b6f` fix: enhance plugin manager service bootstrap to support sudo execution
  - `cc7a1c4` fix: add notes on how to fix the issue.
  - `ab2e79d` add further ins to update process.
  - `63ce5b4` fix: include public key in API response for configured room servers
  - `0b98d2b` add qr code to FE
  - `2eaf380` fix: add nosec comments for subprocess.run calls in service_utils.py
  - `726cbf9` Merge pull request #448 from openhop-dev/fix-post-upgrade

## 2.1.16

- Fix unavailable plugin management and catalogue access by starting the packaged Repeater/plugin-manager supervisor.
- Retain direct Repeater startup for older images without the supervisor, and preserve configuration paths, clean-restart protection, and signal forwarding.

## 2.1.15

- Track upstream `DEV` commit `b65e541` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `f634c68`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/f634c684ce7053c92366d61c757d90afd818592c...b65e54196b8fa1a7f3fc54a02e4bfc1d939e0408
- Included upstream commits:
  - `72da7ee` fix(companion): make bulk contact import match stored advert types
  - `c9fddbf` fix: update file handling to use UTF-8 encoding for YAML operations
  - `b65e541` Merge branch 'pr-436' into dev

## 2.1.14

- Track upstream `DEV` commit `f634c68` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `efc5616`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/efc5616ec4f0bf15c951e9babcf7c6054dc48927...f634c684ce7053c92366d61c757d90afd818592c
- Included upstream commits:
  - `f665237` ci: format room server for pre-commit
  - `1d5b8f8` ci: expand pull request validation
  - `19ab3df` test: stop the suite killing itself part-way through
  - `af21189` Merge pull request #431 from pfmos/fix/test-suite-self-kill
  - `e476b6f` fix(api): improve send_advert function handling and response messages
  - `77e938a` Merge pull request #427 from yellowcooln/ci/fix-precommit-format
  - `bddb21a` fix: correct project description in pyproject.toml
  - `bd0c340` fix(sqlite): stop creating the upstream index before its columns exist

## 2.1.13

- Track upstream `DEV` commit `efc5616` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `ca3d4ec`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/ca3d4ecb8f9fc29faea7f970e7c71fed039fa9a7...efc5616ec4f0bf15c951e9babcf7c6054dc48927
- Included upstream commits:
  - `0a2eeea` fix(companion): report real battery voltage in core stats
  - `a3f8ec1` fix(companion): report battery and storage to companion clients
  - `e2ea8b0` fix(companion): reject non-finite battery values
  - `991cf8c` fix(companion): resolve storage paths consistently
  - `efc5616` Merge pull request #421 from Wild-Nisse/fix/companion-battery-mv

## 2.1.12

- Track upstream `DEV` commit `ca3d4ec` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `a0d75b6`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/a0d75b67398a98f85fc243d0248f4a379aca2d23...ca3d4ecb8f9fc29faea7f970e7c71fed039fa9a7
- Included upstream commits:
  - `035ba2f` bus current power sensor payload
  - `40a4e4f` fix(sensors): normalize modem power telemetry
  - `0d28072` merge: sync modem power telemetry PR with dev
  - `50921e1` refactor(sensors): remove legacy Station G3 fallback
  - `5c4615d` Merge branch 'pr-422' into dev
  - `ca3d4ec` fix(docs): update references from pyMC to openHop in README

## 2.1.11

- Track upstream `DEV` commit `a0d75b6` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `e28be27`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/e28be27a7795b410cc92f1189c68eeef9111b9e8...a0d75b67398a98f85fc243d0248f4a379aca2d23
- Included upstream commits:
  - `0431dfe` feat: modernize Proxmox LXC installer
  - `4e8be75` fix: harden Proxmox installer inputs
  - `4031512` test: allow installer runs from fork branches
  - `4fadb3b` fix: match LXC template to host architecture
  - `7fce3b0` feat: add VLAN option and valid default password
  - `7664eb0` feat: confirm updates and manage Console checkout
  - `41205b4` feat: skip USB passthrough unless CH341 selected
  - `a92ec8c` feat: always enable USB passthrough, keep udev rule opt-in

## 2.1.10

- Track upstream `DEV` commit `e28be27` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `a6a75f8`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/a6a75f84ef611ed6ac805f97561b7b61b1df0262...e28be27a7795b410cc92f1189c68eeef9111b9e8
- Included upstream commits:
  - `a725dfb` fix(api): persist the mode selected through set_mode
  - `af3d128` docs: add CARTO basemap key example
  - `3b974f3` Merge branch 'pr-415' into dev
  - `8bc2cd6` fix: update map UI
  - `e28be27` Merge branch 'pr-402' into dev

## 2.1.9

- Track upstream `DEV` commit `a6a75f8` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `539f9d4`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/539f9d4454aa0cec7dda389a5eec3f9a276c28cf...a6a75f84ef611ed6ac805f97561b7b61b1df0262
- Included upstream commits:
  - `a6a75f8` fix: bump default value for max_clients

## 2.1.8

- Track upstream `DEV` commit `539f9d4` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `b4b2619`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/b4b261980af5b71bef942b35d0bbb22912e34111...539f9d4454aa0cec7dda389a5eec3f9a276c28cf
- Included upstream commits:
  - `9511a84` feat: migrate openHop modem transport names
  - `76e9a9c` feat: migrate openHop modem sensor
  - `301ba2c` fix: read canonical modem token status
  - `4ec79ed` fix: centralize config redaction marker
  - `8008f09` feat(ws): carry the sidebar vitals in the stats broadcast, decimate the 24h aggregate
  - `8acba83` fix(rooms): advertise settings.node_name from the CLI path too
  - `7bd0c77` Merge branch 'pr-403' into dev
  - `047a687` Merge branch 'pr-408' into dev

## 2.1.7

- Track upstream `DEV` commit `b4b2619` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `5c318e0`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/5c318e0d7fac4cb1804bcb0cd7f4935d3ba89ea4...b4b261980af5b71bef942b35d0bbb22912e34111
- Included upstream commits:
  - `b4b2619` feat(manage): add cleanup for broken distribution metadata and service diagnostics

## 2.1.6

- Track upstream `DEV` commit `5c318e0` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `2a55dd6`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/2a55dd60347429a37ac7b1946839e2e365df5972...5c318e0d7fac4cb1804bcb0cd7f4935d3ba89ea4
- Included upstream commits:
  - `3023eac` fix(acl): align ACL role numbering with upstream MeshCore
  - `437a7ee` fix(api): declare read_write in the ACL client permissions enum
  - `7a2fb9b` fix(acl): fail closed when openhop_core is too old for the role numbering
  - `f91d2e9` test(acl): drive the wire tests from core's conformance vectors
  - `5c318e0` Merge pull request #404 from agessaman/fix/login-perms

## 2.1.5

- Track upstream `DEV` commit `2a55dd6` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `653733a`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/653733a8b5f5cd96635cd69ca98010ec0dbf2ea4...2a55dd60347429a37ac7b1946839e2e365df5972
- Included upstream commits:
  - `9708cbe` ci: publish versioned Docker image tags
  - `2d04085` ci: use upstream tags for fork image versions
  - `05db509` refactor: rename bundled openHop Console build settings
  - `bd6b452` ci: constrain automatic Docker channel builds
  - `2a55dd6` Merge pull request #396 from yellowcooln/ci/versioned-docker-tags

## 2.1.4

- Track upstream `DEV` commit `653733a` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `c7157d2`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/c7157d280b7f53338b3de8f0592125028866fe5b...653733a8b5f5cd96635cd69ca98010ec0dbf2ea4
- Included upstream commits:
  - `1035666` feat(config): add direct_advert_interval_hours to repeater configuration stats
  - `4633520` fix: add missing stats item for direct adverts + extra filters to archive packets screen.
  - `653733a` feat(mqtt): add support for custom base topic in MQTT configuration UI

## 2.1.3

- Track upstream `DEV` commit `c7157d2` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `6028dcd`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/6028dcdc336da3ce48ce13f6ff16a3b871a4bf71...c7157d280b7f53338b3de8f0592125028866fe5b
- Included upstream commits:
  - `823f604` Flag serial ports whose path Docker cannot map in the port picker
  - `fd4e364` Install the USB modem udev rule and document the Docker device path limitation
  - `1de4aa2` feat(presets): add chimesh broker preset for ChicagolandMesh.org
  - `0fc2c69` enable neighbors
  - `2f6dcf3` feat(advert): add direct advert interval configuration and scheduling
  - `6e5c2d3` feat(advert): enhance advert sending with mode selection and routing options
  - `9c1b3b4` fix(update): never install a fabricated version
  - `f75200d` Merge branch 'pr-393' into dev

## 2.1.2

- Track upstream `DEV` commit `6028dcd` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `d57baab`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/d57baabf2e5069a2461b290a6586a3f57cafb20f...6028dcdc336da3ce48ce13f6ff16a3b871a4bf71
- Included upstream commits:
  - `43c1b34` fix: assign one telemetry channel per sensor reading
  - `5b5f2a0` docs: point Repeater guidance to central site
  - `4c2a3af` feat: add multi-radio stack support and related tests
  - `22acdff` feat(sensors): add BME280 temperature/humidity/pressure plug-in
  - `258c256` feat(telemetry): emit barometric pressure in environment telemetry
  - `6d3218d` Merge branch 'pr-389' into intergration
  - `51e16ef` Merge branch 'pr-387' into intergration
  - `fd2c610` Merge branch 'pr-386' into intergration

## 2.1.1

- Track upstream `DEV` commit `d57baab` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `420f8e2`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/420f8e2230f48b7e98953aa68192d39f72939431...d57baabf2e5069a2461b290a6586a3f57cafb20f
- Included upstream commits:
  - `d57baab` bug: fix ui Neigbours/map and filters.

## 2.1.0

### Upgrade notes

- Existing installations keep the same add-on slug, `/config` location, and persistent data path. Take a Home Assistant backup before upgrading as a normal precaution.
- Valid existing configuration values, custom keys, and non-empty credentials are preserved while newly introduced defaults from the upstream `:dev` template are added.
- When new defaults must be merged, `config.yaml` is rewritten as normalized YAML. Values are preserved, but comments, blank lines, anchors, quoting, and custom formatting are not.
- An empty `repeater.security.jwt_secret` is replaced with a unique signing secret. Existing browser or JWT sessions may require signing in again.
- Existing admin and guest passwords are not changed. Installations still using `admin123` or `guest123` should replace them in `config.yaml`.
- Invalid YAML is never overwritten. The add-on stops with a clear error so the existing file can be corrected.
- `config.yaml` is secured as `0600`; Home Assistant Studio Code Server can continue editing it through `/addon_configs`.

### Changes

- Create new configurations atomically from the template included in the selected upstream `:dev` image.
- Generate unique admin and guest passwords plus a unique JWT signing secret for new installations.
- Add cold-backup metadata, clean signal forwarding, child reaping, and rapid-restart protection.
- Add repository validation, lifecycle and configuration tests, shell checks, Python linting, and Docker build CI for both channels.
- Redesign the repository and channel READMEs with installation guidance, security notes, related projects, and verified `aarch64` and `amd64` architecture badges.
- Remove the experimental-stage label from the Home Assistant App Store listing.

## 2.0.24

- Track upstream `DEV` commit `420f8e2` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `2c66e9c`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/2c66e9c51e6fd422b3844088e3e27f421d0f1c0c...420f8e2230f48b7e98953aa68192d39f72939431
- Included upstream commits:
  - `420f8e2` feat(manage): update package installation to use python3-pip and install setuptools_scm in venv

## 2.0.23

- Track upstream `DEV` commit `2c66e9c` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `73d685e`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/73d685ea4bd2172f812c6e749cc55e0130c85d75...2c66e9c51e6fd422b3844088e3e27f421d0f1c0c
- Included upstream commits:
  - `f6bba07` fix: enable DIO3 TCXO and DIO2 RF switch for MeshAdv Mini preset
  - `2c66e9c` Merge pull request #369 from d3c3p710n/fix/meshadv-mini-dio-flags

## 2.0.22

- Track upstream `DEV` commit `73d685e` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `2f39e52`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/2f39e52f4372562ae3850821f130fb23b75f71f4...73d685ea4bd2172f812c6e749cc55e0130c85d75
- Included upstream commits:
  - `e1b480d` feat(mqtt): enable neighbors configuration in meshat-se preset
  - `73d685e` Merge pull request #380 from agessaman/feat/neighbors-defaults

## 2.0.21

- Track upstream `DEV` commit `2f39e52` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `34d020a`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/34d020a7b80ee9dc4a487e82f27df255f8c30507...2f39e52f4372562ae3850821f130fb23b75f71f4
- Included upstream commits:
  - `eaf28e2` feat(mqtt): periodic neighbours publication with serialized scope discovery
  - `48919c4` fix(mqtt): address adversarial review of the neighbours feature
  - `2aafeda` fix(discovery): persist discover.neighbors results with the storage actually wired in
  - `4fa2589` feat(mqtt): neighbours trigger endpoint, payload counters, persistent schedule
  - `7f79b67` chore(web): rebuild bundled UI assets
  - `9c41747` feat(neighbors): persist neighbour scopes and expose them over the API
  - `4585094` chore(web): rebuild bundled UI assets
  - `2b8be8c` feat(api): enhance neighbor scopes API with served scopes

## 2.0.20

- Track upstream `DEV` commit `34d020a` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `13421d6`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/13421d605778cdf6cd92eeae09fae3ced7174b1d...34d020a7b80ee9dc4a487e82f27df255f8c30507
- Included upstream commits:
  - `34d020a` feat: add more logging/checks to manage.sh

## 2.0.19

- Track upstream `DEV` commit `13421d6` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `88dd2a8`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/88dd2a85d8093eb5de32db66b645142d885dc828...13421d605778cdf6cd92eeae09fae3ced7174b1d
- Included upstream commits:
  - `2467357` fix: update get_noise_floor_history to include offset parameter
  - `13421d6` fix: add toggle to drop reasons in RF charts

## 2.0.18

- Track upstream `DEV` commit `88dd2a8` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `e657e61`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/e657e61d7c32454dcd40ea36c83680a2f7298cff...88dd2a85d8093eb5de32db66b645142d885dc828
- Included upstream commits:
  - `e8385da` fix(repeater): implement origin exclusion for injected packets
  - `88dd2a8` Merge pull request #377 from agessaman/feat/origin-exclusion

## 2.0.17

- Track upstream `DEV` commit `e657e61` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `aae40fd`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/aae40fd1e13afb374da36088cf4a0ecccbdb91c0...e657e61d7c32454dcd40ea36c83680a2f7298cff
- Included upstream commits:
  - `d796833` fix: data encoding in protocol_request.py
  - `e657e61` fix: NF calcs in ui

## 2.0.16

- Track upstream `DEV` commit `aae40fd` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `0c9980b`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/0c9980badf31bf538b16b6b313ae87c5787be779...aae40fd1e13afb374da36088cf4a0ecccbdb91c0
- Included upstream commits:
  - `6cb3166` enable battery percentage on repeater stats page
  - `30fe28f` added current and power to telemetry page.
  - `b955f1d` added current and power to telemetry page
  - `aae40fd` Merge pull request #375 from lbibass/ina219-telemetry-fix

## 2.0.15

- Track upstream `DEV` commit `0c9980b` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `ebf05db`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/ebf05db44b9506eda3244b5b824b8dba8603c034...0c9980badf31bf538b16b6b313ae87c5787be779
- Included upstream commits:
  - `05dae76` fix(repeater): feed each bridge every pre-dedup flood copy
  - `8310ccd` fix(repeater): make SIGTERM actually shut the daemon down
  - `0c9980b` Merge pull request #376 from agessaman/fix/more-things

## 2.0.14

- Track upstream `DEV` commit `ebf05db` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `3d03864`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/3d03864f9847c27b7c61df5ba11dfa4948a1b9c1...ebf05db44b9506eda3244b5b824b8dba8603c034
- Included upstream commits:
  - `a321fce` fix(web): normalize request handling
  - `ebf05db` Merge pull request #372 from yellowcooln/fix/web-request-handling

## 2.0.13

- Track upstream `DEV` commit `3d03864` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `b1ea257`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/b1ea25727cbe086e422d8671cf77032597ce2621...3d03864f9847c27b7c61df5ba11dfa4948a1b9c1
- Included upstream commits:
  - `3d89174` fix(repeater): report all boot-time config errors without a stack trace
  - `3d03864` Merge pull request #371 from agessaman/fix/more-things

## 2.0.12

- Track upstream `DEV` commit `b1ea257` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `c2d6396`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/c2d63968bb79af37a8407f0632194ac361d2a92d...b1ea25727cbe086e422d8671cf77032597ce2621
- Included upstream commits:
  - `72e874f` fix(regions): scope flood replies to the request's region
  - `95555e0` fix(repeater): relax identity prefix guard to same-namespace collisions
  - `6e5d029` fix(repeater): report identity config errors without a stack trace
  - `b1ea257` Merge pull request #370 from agessaman/fix/more-things

## 2.0.11

- Track upstream `DEV` commit `c2d6396` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `5d75cb9`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/5d75cb9ad409bd73520e0f7530f3ee7bdf7c783e...c2d63968bb79af37a8407f0632194ac361d2a92d
- Included upstream commits:
  - `6f61365` feat: enhance flood loop detection with hash size validation and update tests
  - `e5d72ea` feat: update advert packet sending with error handling and add corresponding tests
  - `e2172c2` refactor: separate import statements for clarity
  - `a0eb0fc` feat: TX delay update calculation with route-aware random window and update tests
  - `8875177` fix(router): consume packets only on authenticated local handling (#353)
  - `8d766c8` Merge pull request #357 from agessaman/fix/consume-on-decrypt
  - `62ad742` fix(router): consume PATH and RESPONSE only after MAC authentication
  - `059065c` fix(router): never forward control packets to the engine

## 2.0.10

- Track upstream `DEV` commit `5d75cb9` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `86a2ac3`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/86a2ac308329387c1323a79f583b14c5bcff89e3...5d75cb9ad409bd73520e0f7530f3ee7bdf7c783e
- Included upstream commits:
  - `fac5b1b` feat: add CAD calibration session configuration and manual check endpoint
  - `0485023` feat: add CAD symbol number configuration with validation and logging
  - `4990322` feat: implement dynamic serving of frontend static assets and enhance error handling for unraisable exceptions
  - `ad87ca3` feat: enhance CAD configuration with dynamic symbol number handling and update OpenAPI documentation
  - `5d75cb9` feat: add manual cad tests to cad UI

## 2.0.9

- Track upstream `DEV` commit `86a2ac3` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `25db2d1`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/25db2d19fcb9120e6523f1a65473abbf41e88456...86a2ac308329387c1323a79f583b14c5bcff89e3
- Included upstream commits:
  - `86a2ac3` feat: enhance CAD calibration thresholds and sensitivity scoring

## 2.0.8

- Track upstream `DEV` commit `25db2d1` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `95500ec`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/95500ece09e8a5badc1973b5e62623769dff6f0b...25db2d19fcb9120e6523f1a65473abbf41e88456
- Included upstream commits:
  - `b2eb45b` feat: Add LBT diagnostics endpoint with correlation analysis
  - `25db2d1` feat:add LBT reporting chart/heat map UI

## 2.0.7

- Track upstream `DEV` commit `95500ec` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `ff53b25`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/ff53b2520b1f56815025001fcf27727dcc9b27ba...95500ece09e8a5badc1973b5e62623769dff6f0b
- Included upstream commits:
  - `fa046a1` feat: allow unauthenticated config import during first-run setup
  - `95500ec` feat:add restore config to first time setup

## 2.0.6

- Track upstream `DEV` commit `ff53b25` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `05d1e39`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/05d1e391d65e951ba5628d987293372162db3da2...ff53b2520b1f56815025001fcf27727dcc9b27ba
- Included upstream commits:
  - `17f8bcc` feat: Allow setting max. flood interval to 50
  - `667169c` feat: Bump to 168 hours to match docs.meshcore.io
  - `d1a9230` feat: allow API key authentication in WebSocket handler
  - `4a12478` Replace favicon with openhop favicon
  - `d8bc448` fix: update dependencies for platform-specific installation of openhop_core
  - `676e2ce` perf: add covering index for airtime chart queries
  - `e225148` perf: force timestamp range scan for windowed packet-stats GROUP BYs
  - `9231023` fix: correct model name in MeshCoreToMqttPusher class

## 2.0.5

- Track upstream `DEV` commit `05d1e39` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `143c763`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/143c7633bf61e80c3242ac2d54b3d72463d4907d...05d1e391d65e951ba5628d987293372162db3da2
- Included upstream commits:
  - `141126a` Clean up radio-settings.json by removing unused fields
  - `f158845` Merge branch 'dev' into patch-1
  - `90d63d6` Merge branch 'pr-340' into dev
  - `1a0823b` fix: rename radio settings entry for rak6421-13300x-slot2 to rak6421-13300x-slot2-hw-mod
  - `9177d1a` feat: add repeat on/off to status for mqtt
  - `4a055be` fix(router): try both companion and server on colliding dest hash
  - `630f2cf` Merge branch 'pr-343' into dev
  - `05d1e39` Merge branch 'dev' of https://github.com/rightup/pyMC_Repeater into dev

## 2.0.4

- Track upstream `DEV` commit `143c763` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `7d30dd4`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/7d30dd42476051bd96461368b14f1b9cb0cb6917...143c7633bf61e80c3242ac2d54b3d72463d4907d
- Included upstream commits:
  - `c14d8b2` fix: refresh bundled console in docker builds
  - `143c763` Merge pull request #344 from yellowcooln/fix/docker-console-cache-bust

## 2.0.3

- Track upstream `DEV` commit `7d30dd4` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `0561803`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/0561803eeb5766382fc2e4128b32cd305added3f...7d30dd42476051bd96461368b14f1b9cb0cb6917
- Included upstream commits:
  - `172c8cc` Initialise MQTT handler only when at least one broker is configured to save some lil cpu and logging
  - `a53df3d` feat: implement MeshCore-compatible key generation for all identity keys with guards for 0x00 and 0xff prefixs
  - `38efb05` fix: expose effective drop reason to PacketRouter
  - `9be74ef` Merge remote-tracking branch 'origin/feat-std-key-formats' into dev
  - `a964062` Merge branch 'pr-323' into dev
  - `823308a` fix: update drop reason handling in PacketRouter and RepeaterHandler
  - `baa89e8` updated working zebra duo config radio 0 / 1
  - `b84479d` fixed rak6421 config.

## 2.0.2

- Track upstream `DEV` commit `0561803` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `6de2b23`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/6de2b23266c771cc4e0a8062eb6ac032213cc13f...0561803eeb5766382fc2e4128b32cd305added3f
- Included upstream commits:
  - `60357f5` Merge pull request #320 from openhop-dev/dev
  - `add7011` feat: bundle PyMC Console in Docker image
  - `4a7720e` fix: route fork Docker image publishes
  - `f3d3129` fix: route fork Docker image publishes
  - `a88ac21` Merge pull request #330 from yellowcooln/dev
  - `0561803` merge: sync dev with main

## 2.0.1

- Track upstream `DEV` commit `6de2b23` from `openhop/openhop-repeater:dev`
- Previous tracked commit: `2b07e79`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/2b07e79ccd3f5077f08b5ad12aa987c19f771638...6de2b23266c771cc4e0a8062eb6ac032213cc13f
- Included upstream commits:
  - `b4b4483` feat: integrate openHop Glass inform policy sync
  - `44a2d2f` feat: add system info to hardware stats sensor
  - `71f4e47` Bundle policy objects UI
  - `cf896b2` Revert "Bundle policy objects UI"
  - `2b67dea` refactor:rename-project-to-openhop
  - `ffb0836` refactor: update legacy paths and cleanup in management scripts
  - `6f6e984` refactor: simplify hardware dependency in optional dependencies
  - `16e8857` refactor: migrate legacy pymc paths to openhop and clean up system packages

## 2.0.0

- Breaking rebrand to openHop Repeater add-on identifiers.
- Rename the add-on folder, slug, Home Assistant config folder hint, runtime config path, persistent data path, and bundled example file to openHop names.
- Remove automatic migration from legacy add-on config subfolders; copy any existing config and identity files into the new openHop add-on config folder before starting this version.

## 1.0.42

- Rebrand the add-on to openHop Repeater in Home Assistant metadata, docs, and bundled assets.
- Update upstream repository links and sync automation to `openhop-dev/openhop_repeater`.

## 1.0.41

- Track upstream `DEV` commit `2b07e79` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `c0d919c`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/c0d919c0e2ae9a0232e2f7249c814fa82ea11b34...2b07e79ccd3f5077f08b5ad12aa987c19f771638
- Included upstream commits:
  - `f1e860d` feat(presets): add Meshat.se broker preset
  - `2b07e79` Merge pull request #309 from Bjorkan/dev

## 1.0.40

- Track upstream `DEV` commit `c0d919c` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `0c6d27a`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/0c6d27a9b109042cc1713a8bc529c0e103115a4d...c0d919c0e2ae9a0232e2f7249c814fa82ea11b34
- Included upstream commits:
  - `77fc244` fix: baseline openHop modem CRC stats
  - `dde487b` fix: add generic openHop modem stats sensor
  - `642c019` fix: preserve modem GPS satellites in view
  - `5d3733a` fix: satisfy pre-commit for modem HTTP telemetry
  - `f2b7d25` fix: slow sensor polling to 60 seconds
  - `1c186d7` fix: throttle only openHop modem sensor polling
  - `5aebb4d` style: format sensor manager polling change
  - `1881ad9` feat: derive modem battery percent from voltage

## 1.0.39

- Track upstream `DEV` commit `0c6d27a` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `0f980e4`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/0f980e4e03e90625da3bb3310ce42e0c3ce2d9cc...0c6d27a9b109042cc1713a8bc529c0e103115a4d
- Included upstream commits:
  - `2435757` feat: enhance SQLiteHandler and StorageCollector for improved caching and async performance
  - `cd763e2` feat: implement threaded stats broadcasting in StorageCollector
  - `0c6d27a` Merge pull request #304 from agessaman/feat/database-load-mitigations

## 1.0.38

- Track upstream `DEV` commit `0f980e4` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `19ae451`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/19ae4516da2d68683d1473f0d8af9d9efaa0d1aa...0f980e4e03e90625da3bb3310ce42e0c3ce2d9cc
- Included upstream commits:
  - `0ccc353` feat: improve Proxmox LXC installer prompts
  - `0f980e4` Merge pull request #302 from yellowcooln/feat/lxc-installer-curl-container-id

## 1.0.37

- Track upstream `DEV` commit `19ae451` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `6e9b798`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/6e9b798ef389ac93d5ed6998be2153932ac771a3...19ae4516da2d68683d1473f0d8af9d9efaa0d1aa
- Included upstream commits:
  - `8fd28b7` added zebra hat duo
  - `a152e0e` Update radio-settings.json
  - `bca3f37` Update radio-settings.json
  - `19ae451` Merge pull request #297 from Littleaton/dev

## 1.0.36

- Track upstream `DEV` commit `6e9b798` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `9f18a1d`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/9f18a1db79fe48518b1e9d37c7e8a1d138ee4fa1...6e9b798ef389ac93d5ed6998be2153932ac771a3
- Included upstream commits:
  - `3d97413` fix: add dialout group to Docker image
  - `6e9b798` Merge pull request #296 from yellowcooln/fix/docker-dialout-group

## 1.0.35

- Track upstream `DEV` commit `9f18a1d` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `de129c1`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/de129c1c1503e1f251a9ceb8eff38dbd50f9154a...9f18a1db79fe48518b1e9d37c7e8a1d138ee4fa1
- Included upstream commits:
  - `b659aa0` Update Femtofox radio settings, remove gpiod requirement and set 1w as 22db (boosts to 30db anyway on hardware)
  - `40c7933` Merge branch 'dev' of https://github.com/theshaun/openhop_repeater into dev
  - `b9c82b5` Resolve gpio_chip + use_gpiod_backend not being set during setup
  - `8b948e1` dont be silly shaun
  - `9f18a1d` Merge pull request #295 from theshaun/dev

## 1.0.34

- Track upstream `DEV` commit `de129c1` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `9459dd5`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/9459dd5bba4cb32edb84b9c0a28a03d16d4eb342...de129c1c1503e1f251a9ceb8eff38dbd50f9154a
- Included upstream commits:
  - `23078de` Enhance contact import logic to respect max_contacts limit and trim excess entries. Update tests to validate trimming behavior and ensure correct handling of favourites during import.
  - `dcaa4ac` Refactor contact trimming logic for improved readability by consolidating function calls into single lines. Update related test cases for consistency.
  - `de129c1` Merge pull request #293 from agessaman/fix/companion-contact-import

## 1.0.33

- Track upstream `DEV` commit `9459dd5` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `291c1a6`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/291c1a6ed9a6aab575eb89b13917a0eede89cb60...9459dd5bba4cb32edb84b9c0a28a03d16d4eb342
- Included upstream commits:
  - `7968473` initial support for station g3
  - `9459dd5` Merge pull request #292 from recrof/dev

## 1.0.32

- Track upstream `DEV` commit `291c1a6` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `99a0429`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/99a04295da33790d0bdd876a7acbe5367017cd8f...291c1a6ed9a6aab575eb89b13917a0eede89cb60
- Included upstream commits:
  - `063c8ee` Fix companion identity OpenAPI contract
  - `aeea4bb` Format OpenAPI identity test
  - `291c1a6` fix:update statics for companion ui fix

## 1.0.31

- Track upstream `DEV` commit `99a0429` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `1f9be5a`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/1f9be5a02430b41ef65f539a35105c0ad8afdceb...99a04295da33790d0bdd876a7acbe5367017cd8f
- Included upstream commits:
  - `1836502` feat(config): add optional KISS CSMA tuning parameters
  - `0b4571c` Stop tracking policy.yaml and add it to .gitignore
  - `99a0429` Merge pull request #287 from agessaman/kiss/tuning-options

## 1.0.30

- Track upstream `DEV` commit `1f9be5a` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `2b7b2b5`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/2b7b2b5b4e7250c94d9c335a2bd32ea0de1d7243...1f9be5a02430b41ef65f539a35105c0ad8afdceb
- Included upstream commits:
  - `524359d` Made requested changed to docker setup
  - `8882003` Delete .env.example
  - `7b85cfc` Delete docker-compose.yml
  - `10b64bc` added current docker compose and env
  - `1f9be5a` Merge pull request #284 from MSmithDev/main

## 1.0.29

- Track upstream `DEV` commit `2b7b2b5` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `00682e8`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/00682e80864b0bfe82a9cf38dd041e4e01369b03...2b7b2b5b4e7250c94d9c335a2bd32ea0de1d7243
- Included upstream commits:
  - `5dfa98c` Rewrite README with expanded docs and images
  - `a308ddc` docker: add gpio and spi groups
  - `9e8c152` docker: tolerate read-only config during merge
  - `b5df705` docs: clarify docker setup config steps
  - `7015e0e` docs: document docker gpio gids
  - `d333deb` docker: clarify compose env setup
  - `ca50656` docs: remove fork image from env example
  - `77480c6` docker: use named volumes by default

## 1.0.28

- Track upstream `DEV` commit `00682e8` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `af603d7`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/af603d78d0f3e37a6855a67e2fb113a887885446...00682e80864b0bfe82a9cf38dd041e4e01369b03
- Included upstream commits:
  - `7d57b34` feat(companion): enhance contact capacity management and bridge settings
  - `499f871` Merge upstream/dev into companion/advanced-settings
  - `7fe1b19` fix: update packet injector to include origin hash for companion bridge
  - `dac6044` feat(companion): implement contact trimming and retention policies
  - `ea6e660` refactor(api_endpoints): improve sqlite_handler retrieval logic
  - `f3146eb` fix(companion): clean up ruff errors
  - `00682e8` Merge pull request #282 from agessaman/companion/advanced-settings

## 1.0.27

- Track upstream `DEV` commit `af603d7` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `225feda`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/225feda19572d72508ea034047c1c55d8e708cba...af603d78d0f3e37a6855a67e2fb113a887885446
- Included upstream commits:
  - `4abc497` MeshSmith: Change tx_power from 22 to 18
  - `e9a9f21` feat: update preamble_length to 32 for radio configurations
  - `b5b2c60` Update MQTT host and audience to meshmapper.net
  - `8926b3d` Fix URL in test_get_preset_meshmapper_is_single_broker_mc2mqtt
  - `767c070` Update broker host and audience in tests
  - `da95c67` fix: improve error logging for invalid policy entries and adjust test configuration
  - `b3119f9` Merge branch 'pr-281' into dev
  - `879aac1` Merge branch 'pr-280' into dev

## 1.0.26

- Track upstream `DEV` commit `225feda` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `cd7058b`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/cd7058be990f7c635cd2e094058ea5afb0a6eb86...225feda19572d72508ea034047c1c55d8e708cba
- Included upstream commits:
  - `14b4804` feat: Enhance logging system and introduce policy management endpoints
  - `225feda` feat:ui for policy and logging update

## 1.0.25

- Track upstream `DEV` commit `cd7058b` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `416310b`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/416310befd838118a1f64fd24cecdc66c35a972a...cd7058be990f7c635cd2e094058ea5afb0a6eb86
- Included upstream commits:
  - `cd7058b` fix: update packet router debugs for less noise and policy prep for advanced filters works

## 1.0.24

- Track upstream `DEV` commit `416310b` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `d7e74e0`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/d7e74e0a898650fb77ce52cd869a651a4ca2d4a5...416310befd838118a1f64fd24cecdc66c35a972a
- Included upstream commits:
  - `9e26068` feat: enhance installation process to align web/OTA updates with manage.sh defaults
  - `416310b` refactor: improve code readability

## 1.0.23

- Track upstream `DEV` commit `d7e74e0` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `2cacb7c`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/2cacb7cfc02024cc65dc30df7533c4c6e2668735...d7e74e0a898650fb77ce52cd869a651a4ca2d4a5
- Included upstream commits:
  - `2d5353a` fix(companion): improve transmission handling in RepeaterHandler
  - `5fcb625` feat: enhance login handler with anonymous request support and region name formatting
  - `778adb6` feat: implement randomized response jitter in DiscoveryHelper to prevent packet collisions
  - `5a9e1c8` Merge branch 'fix/companion-message-send' into feat/pre-1160-compatibility-sendfix
  - `ee92f5b` test: expect True from deferred local TX mock after companion send fix
  - `e24cdca` feat(companion): echo injected TX to companion clients as raw RX (0x88)
  - `d7e74e0` Merge pull request #278 from agessaman/feat/pre-1160-compatibility-sendfix

## 1.0.22

- Track upstream `DEV` commit `2cacb7c` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `730eaa9`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/730eaa97f79d3e10d5dda129b0bb63194169711b...2cacb7cfc02024cc65dc30df7533c4c6e2668735
- Included upstream commits:
  - `0f6a7dc` feat: support 64-byte identity keys in identity validation and tests
  - `d1dc57c` feat: add OpenAPI contract check script and integrate into pre-commit hooks
  - `caf048f` refactor: clean up code formatting in check_openapi_contract.py
  - `9e1dabd` feat: add PUT endpoint for updating transport keys in OpenAPI specification
  - `2cacb7c` Merge pull request #276 from openhop-dev/feat-open-api

## 1.0.21

- Track upstream `DEV` commit `730eaa9` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `5df8b16`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/5df8b160e5f554f2eee6e3a3e1db1f75bdc0a69e...730eaa97f79d3e10d5dda129b0bb63194169711b
- Included upstream commits:
  - `6295f0f` feat: add utility function to restore bytes from JSON and enhance prefs handling in RepeaterCompanionBridge
  - `730eaa9` Merge pull request #275 from agessaman/fix/binary-persist-1150

## 1.0.20

- Track upstream `DEV` commit `5df8b16` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `723e912`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/723e912d486dd1b1c240f4a9c8be75d88a21c64e...5df8b160e5f554f2eee6e3a3e1db1f75bdc0a69e
- Included upstream commits:
  - `f44d225` Add support for Nebra Duo Hat, E22P radio only.
  - `b921160` Merge pull request #270 from bplein/nebra-duo-hat
  - `7b224e2` Updated settings for Nebra Hat Duo E22P 1W
  - `5df8b16` Merge pull request #271 from bplein/nebra-duo-hat

## 1.0.19

- Track upstream `DEV` commit `723e912` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `8eaf24a`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/8eaf24ab35dd51d394199ccf24c5daae2cd07cfa...723e912d486dd1b1c240f4a9c8be75d88a21c64e
- Included upstream commits:
  - `62f35c4` fix: update transport key generation to use 16-byte length and add corresponding test
  - `456e97a` refactor: update pre-commit configuration and dependencies for improved Python 3.9 support
  - `faa3296` refactor: remove unused imports from test files for cleaner code
  - `45a44eb` Refactor test cases and base code for consistency and readability
  - `0c33483` refactor: clean up import statements and whitespace in local_cli, base, and update_endpoints modules
  - `5f25d3b` refactor: update bandit arguments and change pytest entry to use a script
  - `a5355f1` feat: add PR checks workflow for pre-commit validation
  - `60ca184` refactor: enhance security comments and error handling across multiple modules

## 1.0.18

- Track upstream `DEV` commit `8eaf24a` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `36aa8ec`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/36aa8ecf0d5a33256c2651a71b999aa1aec7fee2...8eaf24ab35dd51d394199ccf24c5daae2cd07cfa
- Included upstream commits:
  - `7db6535` fix: Python 3.10 compat for datetime.UTC in api_endpoints
  - `9fe0142` fix: replace datetime.UTC with timezone.utc for Python 3.10 compat
  - `a1c6610` fix: remove datetime.UTC from mqtt_handler and add 3.10 compat test
  - `d597ab2` fix: replace datetime.UTC attribute access in repeater_cli
  - `8eaf24a` Merge pull request #266 from zindello/fix/python310-datetime-utc

## 1.0.17

- Track upstream `DEV` commit `36aa8ec` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `31edaa9`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/31edaa9c7651a059d3b27b28cc43a915c8b27af8...36aa8ecf0d5a33256c2651a71b999aa1aec7fee2
- Included upstream commits:
  - `9da8317` docker: install rrdtool for runtime python
  - `36aa8ec` Merge pull request #265 from yellowcooln/dev

## 1.0.16

- Track upstream `DEV` commit `31edaa9` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `dc317b6`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/dc317b6568f14d1a9b97d0c942eccb693e0ad796...31edaa9c7651a059d3b27b28cc43a915c8b27af8
- Included upstream commits:
  - `37ee0e8` Add more unit tests for handler helpers, identity manager, CLI, key generation, and main functionality
  - `7b86716` Add unit tests for HTTP server, main daemon, service utilities, SQLite handler, and update endpoints
  - `31edaa9` fix: update installation scripts to use the correct branch name

## 1.0.15

- Track upstream `DEV` commit `dc317b6` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `ab55748`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/ab55748f3f7856db207e093a00dbbc5e8bdd69aa...dc317b6568f14d1a9b97d0c942eccb693e0ad796
- Included upstream commits:
  - `e17d113` Merge pull request #259 from openhop-dev/dev
  - `e20eaa7` feat: add LAFVIN UPS Module 3S sensor plugin (lafvin_ups_3s)
  - `dc317b6` Merge pull request #261 from CarlsonCustoms/feat/lafvin-ups-3s-sensor

## 1.0.14

- Track upstream `DEV` commit `ab55748` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `85f2823`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/85f282357ca6cd6516d961eb8650ecc2a6286f74...ab55748f3f7856db207e093a00dbbc5e8bdd69aa
- Included upstream commits:
  - `ab55748` fix: prevent advert echos in the packet table

## 1.0.13

- Track upstream `DEV` commit `85f2823` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `a48b298`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/a48b29837acab532f576c5486b6aeae6ee458ed3...85f282357ca6cd6516d961eb8650ecc2a6286f74
- Included upstream commits:
  - `85f2823` feat: expand allowed sections for configuration imports to include additional radio types

## 1.0.12

- Track upstream `DEV` commit `a48b298` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `4cf04f8`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/4cf04f87d1b2fa6c4ddcbd8a8bc9591077ca2295...a48b29837acab532f576c5486b6aeae6ee458ed3
- Included upstream commits:
  - `5c68707` feat: add endpoint to discover available serial/USB modem device paths
  - `3244f7b` feat: add validation for TX power settings and update API endpoint for serial ports
  - `2a031b7` feat: add validate_config endpoint to check config.yaml syntax and required settings
  - `78648f2` feat: add site_info endpoint to return site identification name without authentication
  - `a48b298` feat: pre-restart config validation and site identification

## 1.0.11

- Track upstream `DEV` commit `4cf04f8` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `8f3477d`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/8f3477ddd6fa879368dad99e18b258770bdeb380...4cf04f87d1b2fa6c4ddcbd8a8bc9591077ca2295
- Included upstream commits:
  - `d25e97a` feat: implement setup status check and reject subsequent setups after completion
  - `5b93d10` fix: update loop detection thresholds and improve path hash handling in API endpoints
  - `b464fa8` docs: update example configuration for Waveshare UPS D and E Hats
  - `22b39e5` fix: update maintainer information in changelog, control, and build scripts
  - `4cf04f8` test: sensor tests with mock implementations and additional assertions

## 1.0.10

- Track upstream `DEV` commit `8f3477d` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `22adbd1`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/22adbd1a84b48bf2143065dca03504b0c3dbcaaa...8f3477ddd6fa879368dad99e18b258770bdeb380
- Included upstream commits:
  - `6e89272` Add Waveshare UPS HAT (E) sensor plug-in
  - `8f3477d` Merge pull request #256 from CarlsonCustoms/add-waveshare-ups-hat-e

## 1.0.9

- Track upstream `DEV` commit `22adbd1` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `6aab7ec`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/6aab7ec67632cb00ff29cb4e8dab2404cf788339...22adbd1a84b48bf2143065dca03504b0c3dbcaaa
- Included upstream commits:
  - `22adbd1` feat: add setup usb/tcp details on setup

## 1.0.8

- Track upstream `DEV` commit `6aab7ec` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `cbfcb69`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/cbfcb69c07adc893a5f4eaac8f3aa1cb47afb970...6aab7ec67632cb00ff29cb4e8dab2404cf788339
- Included upstream commits:
  - `7d54859` Add example configurations for SHTC3 and Waveshare UPS Hat sensors
  - `6aab7ec` fix:update-restart-functions

## 1.0.7

- Track upstream `DEV` commit `cbfcb69` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `13ea672`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/13ea67259711913c498081071fe5b86eb6b283f0...cbfcb69c07adc893a5f4eaac8f3aa1cb47afb970
- Included upstream commits:
  - `9c1661f` Add SHTC3 and Waveshare UPS HAT (D) sensor plug-ins
  - `8b0607a` Add NMEA GPS sensor plug-in
  - `f88d3c5` Revert "Add NMEA GPS sensor plug-in"
  - `cbfcb69` Merge pull request #255 from CarlsonCustoms/add-shtc3-waveshare-sensors

## 1.0.6

- Track upstream `DEV` commit `13ea672` from `openhopdev/openhop-repeater:dev`
- Previous tracked commit: `193b428`
- Upstream diff: https://github.com/openhop-dev/openhop_repeater/compare/193b428cc2949695f3c3434ef3349d32ee3a207d...13ea67259711913c498081071fe5b86eb6b283f0
- Included upstream commits:
  - `7b6babd` service: restart containers by exiting process
  - `ab8ae30` web: clarify docker restart update messaging
  - `11e2b90` ci: route docker publish by repository owner
  - `f21aba0` docker: mount config directory in compose
  - `13ea672` Merge pull request #254 from yellowcooln/dev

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
- Track upstream `openhopdev/openhop-repeater:dev` in `openhop_repeater_dev`
