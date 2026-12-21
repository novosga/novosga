# Changelog

## [2.3.5](https://github.com/novosga/novosga/compare/v2.3.4...v2.3.5) (2026-12-21)


### Bug Fixes

* deleting a Local always throws a DQL semantical error ([#542](https://github.com/novosga/novosga/issues/542)) ([d70d522](https://github.com/novosga/novosga/commit/d70d5227e7e1e81cb9c5b9a7de7c7ddb115b626c))
* **reports:** volta a exibir as senhas canceladas no relatório ([b2564cc](https://github.com/novosga/novosga/commit/b2564cc5a28421f489d4f6451807499d8ed6a5a9))

## [2.3.4](https://github.com/novosga/novosga/compare/v2.3.3...v2.3.4) (2026-10-22)


### Bug Fixes

* enable Mercure 0.x compatibility mode for FrankenPHP 1.13 ([#546](https://github.com/novosga/novosga/issues/546)) ([357caae](https://github.com/novosga/novosga/commit/357caaedf629928c75a55910452f18b75120e121))
* upgrade runtime to PHP 8.5 to address CVE-2026-109618 and CVE-2026-109619 ([#544](https://github.com/novosga/novosga/issues/544)) ([cdd6653](https://github.com/novosga/novosga/commit/cdd6653f29b4229c10de902220af9898cbbfbe7e))

## [2.3.3](https://github.com/novosga/novosga/compare/v2.3.2...v2.3.3) (2026-09-15)


### Bug Fixes

* adding an already-existing servico+unidade throws identity map error ([#536](https://github.com/novosga/novosga/issues/536)) ([7ec8a80](https://github.com/novosga/novosga/commit/7ec8a80e026fc698e99e5647265b183d3d3e4fdf))
* reset DBAL connection after install migrations to avoid SAVEPOINT crash ([#540](https://github.com/novosga/novosga/issues/540)) ([aaf5f0f](https://github.com/novosga/novosga/commit/aaf5f0fd7b0961edc770cf86693b5c0145c5f093))
* variable variable typo breaks redirect to a specific atendente ([#535](https://github.com/novosga/novosga/issues/535)) ([dce4bd2](https://github.com/novosga/novosga/commit/dce4bd227ba6622df7f0a68df87c5276ffee93cc))

## [2.3.2](https://github.com/novosga/novosga/compare/v2.3.1...v2.3.2) (2026-08-20)


### Bug Fixes

* update usuario ultimoAcesso and ip on login ([#533](https://github.com/novosga/novosga/issues/533)) ([1343a13](https://github.com/novosga/novosga/commit/1343a131df840a1d62da1cd8279039bab822bdf2))

## [2.2.13](https://github.com/novosga/novosga/compare/v2.2.12...v2.2.13) (2025-10-08)


### Bug Fixes

* report avg times ([#480](https://github.com/novosga/novosga/issues/480)) ([9781982](https://github.com/novosga/novosga/commit/978198288b615179d55b07bd4dab44117a9640d6))
* restricting image types of upload ([#482](https://github.com/novosga/novosga/issues/482)) ([424957a](https://github.com/novosga/novosga/commit/424957aeeaa3b24880d081ff699f5d677c57e235))

## [2.2.12](https://github.com/novosga/novosga/compare/v2.2.11...v2.2.12) (2025-09-18)


### Bug Fixes

* nao existe lotacao para usuario atual ([#476](https://github.com/novosga/novosga/issues/476)) ([28c494e](https://github.com/novosga/novosga/commit/28c494e011a979712f16754d2ba68bcda5d66456))

## [2.2.11](https://github.com/novosga/novosga/compare/v2.2.10...v2.2.11) (2025-09-17)


### Bug Fixes

* Balanceamento no PostgreSQL ([#473](https://github.com/novosga/novosga/issues/473)) ([d013805](https://github.com/novosga/novosga/commit/d013805196fa72b839631953f678ff95ec53c814))

## [2.2.10](https://github.com/novosga/novosga/compare/v2.2.9...v2.2.10) (2025-09-10)


### Bug Fixes

* Exposing codificados field to json ([#469](https://github.com/novosga/novosga/issues/469)) ([bd4d0c2](https://github.com/novosga/novosga/commit/bd4d0c26b5542418beb7564f9b8b72714a329631))
* report page title ([#471](https://github.com/novosga/novosga/issues/471)) ([1897381](https://github.com/novosga/novosga/commit/1897381320222d9b8bea82eba3c1a4fc644b1158))

## [2.2.9](https://github.com/novosga/novosga/compare/v2.2.8...v2.2.9) (2025-09-09)


### Bug Fixes

* installer priority color ([#466](https://github.com/novosga/novosga/issues/466)) ([db077e9](https://github.com/novosga/novosga/commit/db077e94006f86494692d1ecf03ec920ebd96086))
* triage fixes ([#468](https://github.com/novosga/novosga/issues/468)) ([bfd6888](https://github.com/novosga/novosga/commit/bfd6888994e481ae01e6dd793ba5baadbaeb5202))

## [2.2.8](https://github.com/novosga/novosga/compare/v2.2.7...v2.2.8) (2025-09-06)


### Bug Fixes

* attendance bundle page title ([#463](https://github.com/novosga/novosga/issues/463)) ([b6c2a4d](https://github.com/novosga/novosga/commit/b6c2a4d81ec452df6228b16f67e2c1dff86dee49))
* Webhooks removal ([#465](https://github.com/novosga/novosga/issues/465)) ([3e1f2c7](https://github.com/novosga/novosga/commit/3e1f2c7c8ff1e233a665a534ef50070c6cb591d2))

## [2.2.7](https://github.com/novosga/novosga/compare/v2.2.6...v2.2.7) (2025-08-05)


### Bug Fixes

* Applying module fixes ([#448](https://github.com/novosga/novosga/issues/448)) ([29153bf](https://github.com/novosga/novosga/commit/29153bf0dea05944c60f9af040e60fcbde12126f))
* place info in the json ([#446](https://github.com/novosga/novosga/issues/446)) ([8ba7013](https://github.com/novosga/novosga/commit/8ba70133018b35f3e77a957e97087dc383db4d58))

## [2.2.6](https://github.com/novosga/novosga/compare/v2.2.5...v2.2.6) (2025-05-08)


### Bug Fixes

* Change servico usuario ([#441](https://github.com/novosga/novosga/issues/441)) ([ec46b43](https://github.com/novosga/novosga/commit/ec46b438e7ed1c2a37f4441890084137481bc8a6))
* Fixing Access-Control-Allow-Headers header on kernel.response ([#439](https://github.com/novosga/novosga/issues/439)) ([5985447](https://github.com/novosga/novosga/commit/59854478e2d819fd6d21eb67ac42080e8ef48c94))

## [2.2.5](https://github.com/novosga/novosga/compare/v2.2.4...v2.2.5) (2025-04-28)


### Bug Fixes

* Adding support for servidor.peso ordering ([#437](https://github.com/novosga/novosga/issues/437)) ([212ee67](https://github.com/novosga/novosga/commit/212ee6773c3ff61eb578b10a7cdd445ebb85bcc5))

## [2.2.4](https://github.com/novosga/novosga/compare/v2.2.3...v2.2.4) (2025-04-25)


### Bug Fixes

* Generating certificate on Dockerfile ([3665091](https://github.com/novosga/novosga/commit/3665091db96e76129892f5d3facda5458b9b855f))

## [2.2.3](https://github.com/novosga/novosga/compare/v2.2.2...v2.2.3) (2025-04-24)


### Bug Fixes

* Fixing disabled account being able to login ([#432](https://github.com/novosga/novosga/issues/432)) ([146c6ef](https://github.com/novosga/novosga/commit/146c6ef07fa6d72f774abf670d294401215f2da3))

## [2.2.2](https://github.com/novosga/novosga/compare/v2.2.1...v2.2.2) (2025-04-16)


### Bug Fixes

* Avoid to update sessionId from OAuth2 token ([#429](https://github.com/novosga/novosga/issues/429)) ([ab0a525](https://github.com/novosga/novosga/commit/ab0a525e63807a81f1a537523efbd662bf45d5fe))
