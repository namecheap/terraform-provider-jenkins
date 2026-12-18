# Changelog

## [1.5.3](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.5.2...v1.5.3) (2026-12-18)


### Bug Fixes

* **deps:** bump github.com/bndr/gojenkins from 1.3.0 to 1.4.0 in the gomod group ([#296](https://github.com/namecheap/terraform-provider-jenkins/issues/296)) ([3633771](https://github.com/namecheap/terraform-provider-jenkins/commit/36337716db9fad5a511399364a7bb3b8c21942ba))

## [1.5.2](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.5.1...v1.5.2) (2026-12-10)


### Bug Fixes

* **deps:** bump github.com/bndr/gojenkins from 1.2.1-0.20261007145457-742374c74483 to 1.3.0 in the gomod group ([#294](https://github.com/namecheap/terraform-provider-jenkins/issues/294)) ([121c5d5](https://github.com/namecheap/terraform-provider-jenkins/commit/121c5d5178f183fd9313aedb2ebefb392c5a4014))

## [1.5.1](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.5.0...v1.5.1) (2026-11-26)


### Bug Fixes

* **deps:** bump golang.org/x/net to v0.62.0 ([#287](https://github.com/namecheap/terraform-provider-jenkins/issues/287)) ([384f49b](https://github.com/namecheap/terraform-provider-jenkins/commit/384f49baeb8bb54e0d33cf2494d74e5b52400731))

## [1.5.0](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.4.1...v1.5.0) (2026-11-20)


### Features

* **job:** add ignored_elements to leave elements plugins write into config.xml out of plans and keep Jenkins' copy on update ([f69cc0d](https://github.com/namecheap/terraform-provider-jenkins/commit/f69cc0db428ff64d8faed5e1e8aa80f43871be70))


### Bug Fixes

* **job:** drop only the leading XML declaration when comparing and validating templates, so a change later on its line is no longer hidden ([f69cc0d](https://github.com/namecheap/terraform-provider-jenkins/commit/f69cc0db428ff64d8faed5e1e8aa80f43871be70))
* **job:** keep an unmanaged folder credentials store on update when the template has a numeric reference to a control character ([f69cc0d](https://github.com/namecheap/terraform-provider-jenkins/commit/f69cc0db428ff64d8faed5e1e8aa80f43871be70))

## [1.4.1](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.4.0...v1.4.1) (2026-10-21)


### Bug Fixes

* **casc:** keep resolved secrets and unmanaged keys out of state on drift ([#253](https://github.com/namecheap/terraform-provider-jenkins/issues/253)) ([55799f0](https://github.com/namecheap/terraform-provider-jenkins/commit/55799f0d4fefb5320cc56a3c67b268e027cc3b74))
* **credential:** keep credential domain and ID inside their store's URL ([#252](https://github.com/namecheap/terraform-provider-jenkins/issues/252)) ([373175e](https://github.com/namecheap/terraform-provider-jenkins/commit/373175e24322f1ac026448d3500a0219a0aef56c))
* **credential:** re-send known secrets on update instead of erasing them ([#258](https://github.com/namecheap/terraform-provider-jenkins/issues/258)) ([cb257d4](https://github.com/namecheap/terraform-provider-jenkins/commit/cb257d4b88f94dba77f93de4c8f869a1ea35d752))
* **deps:** bump Go toolchain to 1.26.10 ([#277](https://github.com/namecheap/terraform-provider-jenkins/issues/277)) ([e1338d9](https://github.com/namecheap/terraform-provider-jenkins/commit/e1338d901a505a160d6e3118272061b33d0f4c02))
* **folder:** keep folder credentials and encrypted secrets out of template state ([#257](https://github.com/namecheap/terraform-provider-jenkins/issues/257)) ([479a739](https://github.com/namecheap/terraform-provider-jenkins/commit/479a739e9e27ebc043e8874785e483596abfc412))
* **role:** reject a comma in a role name or permission ID ([#256](https://github.com/namecheap/terraform-provider-jenkins/issues/256)) ([ec47f33](https://github.com/namecheap/terraform-provider-jenkins/commit/ec47f33ff443d16aea83124f38ca0d9e5b0f4f0c))

## [1.4.0](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.3.0...v1.4.0) (2026-10-19)


### Features

* **node:** add jenkins_node_secret ephemeral resource ([#244](https://github.com/namecheap/terraform-provider-jenkins/issues/244)) ([2aa85f2](https://github.com/namecheap/terraform-provider-jenkins/commit/2aa85f28db0ee81a3ec3f68ad6bc0148b3f9b84c))
* **node:** update in place, add job_restriction and web_socket ([#243](https://github.com/namecheap/terraform-provider-jenkins/issues/243)) ([ef4af5f](https://github.com/namecheap/terraform-provider-jenkins/commit/ef4af5fc1886eeb3fadd0dc53900677e4bd9ce5b))
* **role:** add typed users and groups assignments ([#245](https://github.com/namecheap/terraform-provider-jenkins/issues/245)) ([5c971ff](https://github.com/namecheap/terraform-provider-jenkins/commit/5c971ff10ccf2410981c89c2b2919adce75f59d2))

## [1.3.0](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.2.10...v1.3.0) (2026-10-14)


### Features

* **node:** add jenkins_node_secret data source ([#241](https://github.com/namecheap/terraform-provider-jenkins/issues/241)) ([38bdd48](https://github.com/namecheap/terraform-provider-jenkins/commit/38bdd484fe2d33b9bce0965c691d9e4f669dfa32))
* **node:** add mode attribute to jenkins_node ([#238](https://github.com/namecheap/terraform-provider-jenkins/issues/238)) ([273344d](https://github.com/namecheap/terraform-provider-jenkins/commit/273344d2ee73e673b60e9c28b34ae94a566816b6))

## [1.2.10](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.2.9...v1.2.10) (2026-10-12)


### Bug Fixes

* **deps:** bump Go toolchain to 1.26.9 and golang.org/x/net to v0.60.0 ([#239](https://github.com/namecheap/terraform-provider-jenkins/issues/239)) ([ca0109b](https://github.com/namecheap/terraform-provider-jenkins/commit/ca0109b59516c48484e07d7e45da3139633c6942))

## [1.2.9](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.2.8...v1.2.9) (2026-10-02)


### Bug Fixes

* **folder:** keep the folderViews class attribute on create and update ([#236](https://github.com/namecheap/terraform-provider-jenkins/issues/236)) ([e5751dc](https://github.com/namecheap/terraform-provider-jenkins/commit/e5751dcd0e55ec06682c1949063c6b217cf4142f))

## [1.2.8](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.2.7...v1.2.8) (2026-09-17)


### Bug Fixes

* **folder:** reject a second security block at plan time ([#219](https://github.com/namecheap/terraform-provider-jenkins/issues/219)) ([71009e8](https://github.com/namecheap/terraform-provider-jenkins/commit/71009e807bd3931f1a75e08bc774395e242d8f25))
* **folder:** report the server's security block on refresh ([#220](https://github.com/namecheap/terraform-provider-jenkins/issues/220)) ([e8498f0](https://github.com/namecheap/terraform-provider-jenkins/commit/e8498f076fbb21f5d1f876bebc5b287f3886158c))
* let a Jenkins 404 reach the caller as a status, not a decode error ([#228](https://github.com/namecheap/terraform-provider-jenkins/issues/228)) ([a7484ff](https://github.com/namecheap/terraform-provider-jenkins/commit/a7484ffa3bceec54cb3eea6ae00770c95727504c))

## [1.2.7](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.2.6...v1.2.7) (2026-09-09)


### Bug Fixes

* **deps:** bump google.golang.org/grpc from 1.83.1 to 1.83.2 ([#216](https://github.com/namecheap/terraform-provider-jenkins/issues/216)) ([dc81e78](https://github.com/namecheap/terraform-provider-jenkins/commit/dc81e78e541374091439d5929119dd38e303ec38))

## [1.2.6](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.2.5...v1.2.6) (2026-08-25)


### Bug Fixes

* bump Go to 1.26.6 to pick up stdlib security fixes flagged by govulncheck ([#208](https://github.com/namecheap/terraform-provider-jenkins/issues/208)) ([c9d8f75](https://github.com/namecheap/terraform-provider-jenkins/commit/c9d8f75e7083becbe001f3893eaa19bf423c4c92))
* **deps:** update transitive Go dependencies to latest versions ([#209](https://github.com/namecheap/terraform-provider-jenkins/issues/209)) ([f4221d3](https://github.com/namecheap/terraform-provider-jenkins/commit/f4221d366ed5c8f0f020362683a5cdca0333ad36))

## [1.2.5](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.2.4...v1.2.5) (2026-08-08)


### Bug Fixes

* **deps:** bump github.com/go-git/go-git/v5 from 5.19.1 to 5.19.2 ([#203](https://github.com/namecheap/terraform-provider-jenkins/issues/203)) ([41cac77](https://github.com/namecheap/terraform-provider-jenkins/commit/41cac772710724c0308ffb01466138c27a74a689))
* **deps:** bump github.com/hashicorp/terraform-plugin-log from 0.10.0 to 0.11.0 in the gomod group ([#202](https://github.com/namecheap/terraform-provider-jenkins/issues/202)) ([491c0fd](https://github.com/namecheap/terraform-provider-jenkins/commit/491c0fdc41fddff75ec20ec908b5b2dfa2d76954))

## [1.2.4](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.2.3...v1.2.4) (2026-08-05)


### Bug Fixes

* **folder:** normalize nil permissions slice to empty Set ([#192](https://github.com/namecheap/terraform-provider-jenkins/issues/192)) ([50a4ae5](https://github.com/namecheap/terraform-provider-jenkins/commit/50a4ae5d484ac546b202f0a45582858cc516fef9))

## [1.2.3](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.2.2...v1.2.3) (2026-08-04)


### Bug Fixes

* **folder:** preserve empty-permissions security block on read ([#190](https://github.com/namecheap/terraform-provider-jenkins/issues/190)) ([8757b5d](https://github.com/namecheap/terraform-provider-jenkins/commit/8757b5d2d5e637deab86ec8183fcbdfe61849096))

## [1.2.2](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.2.1...v1.2.2) (2026-08-04)


### Bug Fixes

* **folder:** use a Set for security.permissions to avoid apply-time consistency errors ([#188](https://github.com/namecheap/terraform-provider-jenkins/issues/188)) ([bf64936](https://github.com/namecheap/terraform-provider-jenkins/commit/bf649365a75873c628bbd7b6824b2707fc9e2dec))


### Notes

* **folder:** `security.permissions` changed from a list to a set in this release. Configuration and existing state are unaffected, but expressions that index into the attribute (`...permissions[0]`) and policy checks keyed on the `security.0.permissions.0` flatmap path stop working. See the [Upgrading to v1.2.2](https://registry.terraform.io/providers/namecheap/jenkins/latest/docs/guides/upgrading-to-1.2.2) guide. This note was added retroactively ([#196](https://github.com/namecheap/terraform-provider-jenkins/issues/196)); a schema type change warrants a `!`/`BREAKING CHANGE:` footer so the release automation cuts a minor rather than a patch.

## [1.2.1](https://github.com/namecheap/terraform-provider-jenkins/compare/v1.2.0...v1.2.1) (2026-07-27)


### Bug Fixes

* **deps:** update dependencies to latest patch versions ([#183](https://github.com/namecheap/terraform-provider-jenkins/issues/183)) ([d4213f3](https://github.com/namecheap/terraform-provider-jenkins/commit/d4213f306df770ea4dcfc81ff8086420a6c98be3))
