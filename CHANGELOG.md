## [1.11.2](https://github.com/RouHim/schweinehund/compare/v1.11.1...v1.11.2) (2026-12-30)

### Bug Fixes

* **deps:** update rust crate mimalloc to v3 ([7e5f14d](https://github.com/RouHim/schweinehund/commit/7e5f14d2c9c7b4998e30f2399babdb6692846e89))

## [1.11.1](https://github.com/RouHim/schweinehund/compare/v1.11.0...v1.11.1) (2026-05-01)


### Bug Fixes

* **e2e:** use future dates in start-date test to prevent time-based flakiness ([b26a149](https://github.com/RouHim/schweinehund/commit/b26a1496529bde4d50dc152e01d76971e21a5e72))

# [1.11.0](https://github.com/RouHim/schweinehund/compare/v1.10.1...v1.11.0) (2026-02-22)


### Bug Fixes

* **notifications:** reset enabled on reset-all ([61bd8d3](https://github.com/RouHim/schweinehund/commit/61bd8d3bdf4fd9bfd83f79be730dc10ca64a41c1))
* **ui:** delegate notification time removal ([ce6bef5](https://github.com/RouHim/schweinehund/commit/ce6bef50207d55c8b67e278691d8feed8ad3cbd2))


### Features

* add JSON export/import for task data ([b44ea29](https://github.com/RouHim/schweinehund/commit/b44ea2955aadeb10e5c0fbd65b73e432e66feca4))

## [1.10.1](https://github.com/RouHim/schweinehund/compare/v1.10.0...v1.10.1) (2026-02-22)


### Bug Fixes

* **ui:** correct notification time button styling ([a1cd092](https://github.com/RouHim/schweinehund/commit/a1cd0924bcbec1252d93e115d22d3d9a457e3bfb))

# [1.10.0](https://github.com/RouHim/schweinehund/compare/v1.9.1...v1.10.0) (2026-02-21)


### Features

* **notifications:** support up to 3 notification times per day ([4675848](https://github.com/RouHim/schweinehund/commit/46758481dbd69e961a1d395b18812f44cef913de))
* **ui:** add create task buttons to Alle Aufgaben tab ([6dde10d](https://github.com/RouHim/schweinehund/commit/6dde10df9f30f35646c22f7af1f9520ab8de91b4))

## [1.9.1](https://github.com/RouHim/schweinehund/compare/v1.9.0...v1.9.1) (2026-02-15)


### Bug Fixes

* **frontend:** refresh overview tab after task save and delete ([f8ddbda](https://github.com/RouHim/schweinehund/commit/f8ddbdafc53b9cb84a7bf9a3346b2ef49210c56c))
* **frontend:** resolve ID collision in overview tab edit/delete handlers ([39f6d31](https://github.com/RouHim/schweinehund/commit/39f6d319727fd3445298481ba26d263e4a4762d1))

# [1.9.0](https://github.com/RouHim/schweinehund/compare/v1.8.1...v1.9.0) (2026-02-14)


### Features

* decouple notifications from reset scheduler and fire at configured time ([e9f90d4](https://github.com/RouHim/schweinehund/commit/e9f90d4a49f774e0a57e13aea8710eb8cc0bd5cf))
* **main:** wire notification scheduler on startup ([36bd15f](https://github.com/RouHim/schweinehund/commit/36bd15f7e537095e8afda33a059679eacec78abd))

## [1.8.1](https://github.com/RouHim/schweinehund/compare/v1.8.0...v1.8.1) (2026-02-13)


### Bug Fixes

* **e2e:** clear pre-filled start date in empty-date hint test and fix CSS transform stacking ([10ae757](https://github.com/RouHim/schweinehund/commit/10ae757cb576b84779cde5d0f960b369f5f5bf76))
* **tests:** un-ignore server-unreachable test and add ntfy integration CI step ([93fc7b3](https://github.com/RouHim/schweinehund/commit/93fc7b31d8b582de308a0a2d4c2b580cdd0036ec))
* **ui:** polish header — full-width tabs, pill indicator, mascot outline ([cf50d1b](https://github.com/RouHim/schweinehund/commit/cf50d1bb0243114851c4952e0b2570c6a56a0280))

# [1.8.0](https://github.com/RouHim/schweinehund/compare/v1.7.0...v1.8.0) (2026-02-12)


### Features

* **frontend:** add start-date mismatch hint in task modal ([20e4021](https://github.com/RouHim/schweinehund/commit/20e402192be68787cb1ba6f0ea41c279d8d9c525))

# [1.7.0](https://github.com/RouHim/schweinehund/compare/v1.6.0...v1.7.0) (2026-02-12)


### Bug Fixes

* **calendar:** remove aspect-ratio and fix grid overflow for all viewports ([74154d3](https://github.com/RouHim/schweinehund/commit/74154d3c9ac41c15ed875873b54a2d46093f66d7))
* **ci:** align ntfy server for e2e and enforce rustfmt ([16ab2e7](https://github.com/RouHim/schweinehund/commit/16ab2e7772542f46eee9a5680c613c7ce71ac31a))
* **config:** add NTFY_SERVER to Playwright and CI configs to prevent hitting real ntfy.sh ([d057f4c](https://github.com/RouHim/schweinehund/commit/d057f4cc41060f7e471d348f2b0eb8ddda3b35d7))
* **db:** add busy_timeout and transaction to prevent SQLITE_BUSY on reset-all ([3204e09](https://github.com/RouHim/schweinehund/commit/3204e0997bcd2263346aa30cff4215337bf12760))
* **notifications:** remove quiet hours check that always suppressed scheduler notifications ([c5e9b65](https://github.com/RouHim/schweinehund/commit/c5e9b654ddf28b3d537e18f85c7c6c2445ba6a57))
* **ui:** center tab bar by moving justify-content to high-specificity PicoCSS override ([fbfb202](https://github.com/RouHim/schweinehund/commit/fbfb202e11e0dc287dd9edb67d1291e0c40cf1bb)), closes [hi#specificity](https://github.com/hi/issues/specificity)
* **ui:** make tab bar full-width for true centering ([589d461](https://github.com/RouHim/schweinehund/commit/589d4619f96347c62f8a7f78804920b022c245b5))
* **ui:** polish header — full-width tabs, pill indicator, mascot outline ([c6222a0](https://github.com/RouHim/schweinehund/commit/c6222a0bc34e7c64154847cac6826961f507ad77))
* **ui:** remove empty badge bubbles on mini-routine daily tasks ([41d2e82](https://github.com/RouHim/schweinehund/commit/41d2e82dea2323c23a7ba6dbf95609e9543a4d66))
* **ui:** replace mascot white glow with drop shadow ([3d5a313](https://github.com/RouHim/schweinehund/commit/3d5a31346445e95a35f9135a73daa3886866cf13))


### Features

* **calendar:** add day detail modal showing full task info on click ([f8ab193](https://github.com/RouHim/schweinehund/commit/f8ab19373d1126aebf391ff0f7c93fef312e0d1a)), closes [#fun-fact-modal](https://github.com/RouHim/schweinehund/issues/fun-fact-modal)

# [1.6.0](https://github.com/RouHim/schweinehund/compare/v1.5.0...v1.6.0) (2026-02-11)


### Features

* **db:** add get_tasks_for_month calendar query function ([b08421a](https://github.com/RouHim/schweinehund/commit/b08421ae37c729235f34e6578116eb0aa34511a8))
* **routes:** add GET /api/tasks/calendar endpoint ([75eaaf2](https://github.com/RouHim/schweinehund/commit/75eaaf24006777d968818550c25f204da0969cca))
* **ui:** add calendar tab and CSS grid layout ([c1fac5c](https://github.com/RouHim/schweinehund/commit/c1fac5cf47f9d7ca98dd764c2ce2674ddc952aaf))
* **ui:** implement calendar JavaScript logic ([72f8b81](https://github.com/RouHim/schweinehund/commit/72f8b815177011394316d8caf1ba8d282776974b))

# [1.5.0](https://github.com/RouHim/schweinehund/compare/v1.4.0...v1.5.0) (2026-02-11)


### Features

* **api:** accept user-provided start_date in task create/update endpoints ([3fabc94](https://github.com/RouHim/schweinehund/commit/3fabc94752066fc47076006558306d682743731a))
* **db:** add start_date filtering to hide future-dated tasks from today view ([bd491ae](https://github.com/RouHim/schweinehund/commit/bd491ae63a99ef08622d9562473c1d264ebd1ae7))
* **ui:** add start date picker to task modal with future-date badge ([3467501](https://github.com/RouHim/schweinehund/commit/3467501ed9767c08d1f02e69c27a740e920ef4e3))

# [1.4.0](https://github.com/RouHim/schweinehund/compare/v1.3.0...v1.4.0) (2026-02-11)


### Bug Fixes

* **db:** update SELECT queries to include interval_weeks and start_date columns ([04a7dd6](https://github.com/RouHim/schweinehund/commit/04a7dd6c5ae33aff6f00ba765bb7959280f9c3d9))
* **e2e:** add database reset to all test files for state isolation ([cf9bfd1](https://github.com/RouHim/schweinehund/commit/cf9bfd1cd0145abc4c65ef4363a3d00389fefc9f))
* **e2e:** expose handleDragReorder and attachTaskListeners on window ([b3a5db0](https://github.com/RouHim/schweinehund/commit/b3a5db0bb4badfedc926a887d2f63af5e25d604f))
* **e2e:** replace stale DOM locators with name-based selectors ([004640c](https://github.com/RouHim/schweinehund/commit/004640c60789aa544b5813e0a1b860ec0bad1dc8))
* **frontend:** add missing attachTaskListeners function and remove arrow reorder buttons ([150ce7d](https://github.com/RouHim/schweinehund/commit/150ce7d34689a2709012caafb9c9b08a709f0a86))
* **fun-fact:** restore popup trigger and stabilize e2e completion flow ([54bbdb3](https://github.com/RouHim/schweinehund/commit/54bbdb3d53bde18d32c52e08aac43bdf26aba31d))


### Features

* **api:** accept interval_weeks in task create/update with validation ([ca35973](https://github.com/RouHim/schweinehund/commit/ca35973914ce815b0b01d80b70450e5f5eb4572f))
* **api:** add full database reset endpoint for E2E test isolation ([3bf4914](https://github.com/RouHim/schweinehund/commit/3bf4914c6c85bad3b844345944523a462f551238))
* **api:** add GET /api/tasks/all endpoint for overview ([1fc70fc](https://github.com/RouHim/schweinehund/commit/1fc70fcf048f83a7975e4d7c8c96e5d5befa04b0))
* **db:** add interval_weeks and start_date columns to daily_tasks ([289e86f](https://github.com/RouHim/schweinehund/commit/289e86fbcaef8510c2d7040b2afef5c8f5324613))
* **db:** filter today's tasks by interval_weeks ([e72a9d7](https://github.com/RouHim/schweinehund/commit/e72a9d7ec886decdb287592db4dabdee576fa5f1))
* **frontend:** add drag-and-drop reorder for deep cleaning tasks ([ea3914e](https://github.com/RouHim/schweinehund/commit/ea3914ee2dea71700fe5984dd5da0ba866a0c112))
* **frontend:** vendor SortableJS for drag-and-drop support ([cca4dc9](https://github.com/RouHim/schweinehund/commit/cca4dc9b9d403471cbe5a7599e156a8be7803305))
* **scheduler:** make daily task reset interval-aware ([8a5d264](https://github.com/RouHim/schweinehund/commit/8a5d26472cc7ad41ba4f3f7c31e72d0b17106eb6))
* **ui:** add interval picker to daily task modal ([7467637](https://github.com/RouHim/schweinehund/commit/7467637e02003f3e6c3a8ded8d26fd031fb09b75))
* **ui:** add tab-bar navigation and all-tasks overview view ([ac13690](https://github.com/RouHim/schweinehund/commit/ac1369042ece30e4f10639168ee738f9b2589ac8))

# [1.3.0](https://github.com/RouHim/schweinehund/compare/v1.2.0...v1.3.0) (2026-02-09)


### Features

* **ui:** replace deep cleaning checkbox with 'Erledigt' rotation button ([ad2e3e7](https://github.com/RouHim/schweinehund/commit/ad2e3e7db32ba3e5ce5162578c0f8665243b3be6))

# [1.2.0](https://github.com/RouHim/schweinehund/compare/v1.1.4...v1.2.0) (2026-02-08)


### Features

* **i18n:** translate entire UI to German ([22ae294](https://github.com/RouHim/schweinehund/commit/22ae2945f0f5617efe0ada3e46cf247cd2704ecd))

## [1.1.4](https://github.com/RouHim/schweinehund/compare/v1.1.3...v1.1.4) (2026-02-07)


### Bug Fixes

* **container:** run as uid 1000 and embed debug static assets ([c17d1e7](https://github.com/RouHim/schweinehund/commit/c17d1e71c4b4656acc29c627f84ae42b6cd16de1))

## [1.1.3](https://github.com/RouHim/schweinehund/compare/v1.1.2...v1.1.3) (2026-02-07)


### Bug Fixes

* **ci:** pass musl binary via artifacts between release jobs ([0700da4](https://github.com/RouHim/schweinehund/commit/0700da47281a469884067c90f14892f46cca703b))

## [1.1.2](https://github.com/RouHim/schweinehund/compare/v1.1.1...v1.1.2) (2026-02-07)


### Bug Fixes

* **ci:** install gh before uploading release binary ([814739c](https://github.com/RouHim/schweinehund/commit/814739c9a29e8a164ce75110f61ad76ad14802da))

## [1.1.1](https://github.com/RouHim/schweinehund/compare/v1.1.0...v1.1.1) (2026-02-07)


### Bug Fixes

* **ci:** wire release outputs and artifact flow ([149a669](https://github.com/RouHim/schweinehund/commit/149a669ea29bc82375aca3a61b2c5948ce9534c9))

# [1.1.0](https://github.com/RouHim/schweinehund/compare/v1.0.0...v1.1.0) (2026-02-07)


### Bug Fixes

* add missing zone column to deep_cleaning_tasks and set completed_at on completion ([57b6970](https://github.com/RouHim/schweinehund/commit/57b697086389b8f577fb2f69f9f4a320783ff874))
* **api:** correct day-of-week mapping from 0-6 to 1-7 ([1573e4d](https://github.com/RouHim/schweinehund/commit/1573e4deec9191a7de3ace2ea1a3dfe77659ccf6))
* **ci:** avoid duplicate server startup in Playwright E2E ([607bbfc](https://github.com/RouHim/schweinehund/commit/607bbfcda4810c0397e735a8bf39ef4ba48c7e06))
* **ci:** isolate e2e notifications from production topic ([e372f7f](https://github.com/RouHim/schweinehund/commit/e372f7fbfb41a176aed4c2266f491e27276f9bf6))
* resolve test regressions and isolation issues ([d53a8be](https://github.com/RouHim/schweinehund/commit/d53a8bedef81a36700ff3eda85aff0a97c4cb5ee))
* **ui:** improve dialog contrast and refactor core features ([ef33452](https://github.com/RouHim/schweinehund/commit/ef3345283b08434d5ab0de43a5890da500f1476a))


### Features

* **api:** add CRUD endpoints for daily tasks ([eac5249](https://github.com/RouHim/schweinehund/commit/eac524990c7e1afb1b2dfdca5b28429cb444e619))
* **api:** implement REST endpoints for tasks and settings ([92ca06c](https://github.com/RouHim/schweinehund/commit/92ca06cc3d6ec9b53fdb976a6746323d979a96f6))
* **assets:** add rust-embed for static file serving ([62598a3](https://github.com/RouHim/schweinehund/commit/62598a37e60f95da939e7895d28844bb5149ec80))
* **branding:** add Schweinehund mascot and app icons ([9a347f3](https://github.com/RouHim/schweinehund/commit/9a347f337995719c5a18cf8698024a22048c368d)), closes [#FF7F66](https://github.com/RouHim/schweinehund/issues/FF7F66)
* **db:** add initial schema with seed data for cleaning tasks ([b63c698](https://github.com/RouHim/schweinehund/commit/b63c698a536a2d7112eb67d5a65d61a5a1ca03aa))
* **db:** implement task data access layer with sqlx ([580b82f](https://github.com/RouHim/schweinehund/commit/580b82fd9806a124eecb69d835fbf4da95def5c7))
* **init:** scaffold Schweinehund project with dependencies ([9264bee](https://github.com/RouHim/schweinehund/commit/9264bee4f2d511d49f023d2dfe1184c3028485fc))
* **notifications:** include task list and top deep cleaning in daily reminder ([108a3e7](https://github.com/RouHim/schweinehund/commit/108a3e7bcbefd4e280a8b769e3b03d06a607ad10))
* **notifications:** load .env at startup and add notify-status debug endpoint ([4d3469e](https://github.com/RouHim/schweinehund/commit/4d3469eeec283aaca73f1a832406f18395659b51))
* **ntfy:** add push notification integration ([5a0d57e](https://github.com/RouHim/schweinehund/commit/5a0d57e80c82754ad7024ab3fb27ac7e59cb88d2))
* **pwa:** add manifest and service worker for installability ([fb2717b](https://github.com/RouHim/schweinehund/commit/fb2717bb5f70f5481e7d0c82d8789ae1167f5fea))
* **scheduler:** add weekly reset with startup reconciliation ([e370774](https://github.com/RouHim/schweinehund/commit/e37077426f89473e9139ee9487b7c9677a941efa))
* **ui:** add fun-fact popup after completing all daily tasks ([fd8e844](https://github.com/RouHim/schweinehund/commit/fd8e844702b88479ff709e0a4d0763b34e05f6de))
* **ui:** add modal dialog component for task create/edit ([a976999](https://github.com/RouHim/schweinehund/commit/a97699908775c14d612b3101e2ea657a5485b770))
* **ui:** add task buttons in section headers ([9fbd4c6](https://github.com/RouHim/schweinehund/commit/9fbd4c6dd8d04af88eef01b3ad0dc453bcfdeceb))
* **ui:** add two-column desktop layout for wider screens ([53f9731](https://github.com/RouHim/schweinehund/commit/53f9731133b645878454c0653a1876337a5ffa45))
* **ui:** implement mobile-first task UI with Schweinehund theme ([0be024c](https://github.com/RouHim/schweinehund/commit/0be024c91fdcd738d5d427fc4dd084c26b99065c))
* **ui:** reorder completed daily tasks to bottom with dimmed styling ([9d35ed1](https://github.com/RouHim/schweinehund/commit/9d35ed1add2c614df2fd842948fdd4e19ac2e197))

# 1.0.0 (2026-02-07)


### Bug Fixes

* add missing zone column to deep_cleaning_tasks and set completed_at on completion ([57b6970](https://github.com/RouHim/schweinehund/commit/57b697086389b8f577fb2f69f9f4a320783ff874))
* **api:** correct day-of-week mapping from 0-6 to 1-7 ([1573e4d](https://github.com/RouHim/schweinehund/commit/1573e4deec9191a7de3ace2ea1a3dfe77659ccf6))
* **ci:** avoid duplicate server startup in Playwright E2E ([607bbfc](https://github.com/RouHim/schweinehund/commit/607bbfcda4810c0397e735a8bf39ef4ba48c7e06))
* **ci:** isolate e2e notifications from production topic ([e372f7f](https://github.com/RouHim/schweinehund/commit/e372f7fbfb41a176aed4c2266f491e27276f9bf6))
* resolve test regressions and isolation issues ([d53a8be](https://github.com/RouHim/schweinehund/commit/d53a8bedef81a36700ff3eda85aff0a97c4cb5ee))
* **ui:** improve dialog contrast and refactor core features ([ef33452](https://github.com/RouHim/schweinehund/commit/ef3345283b08434d5ab0de43a5890da500f1476a))


### Features

* **api:** add CRUD endpoints for daily tasks ([eac5249](https://github.com/RouHim/schweinehund/commit/eac524990c7e1afb1b2dfdca5b28429cb444e619))
* **api:** implement REST endpoints for tasks and settings ([92ca06c](https://github.com/RouHim/schweinehund/commit/92ca06cc3d6ec9b53fdb976a6746323d979a96f6))
* **assets:** add rust-embed for static file serving ([62598a3](https://github.com/RouHim/schweinehund/commit/62598a37e60f95da939e7895d28844bb5149ec80))
* **branding:** add Schweinehund mascot and app icons ([9a347f3](https://github.com/RouHim/schweinehund/commit/9a347f337995719c5a18cf8698024a22048c368d)), closes [#FF7F66](https://github.com/RouHim/schweinehund/issues/FF7F66)
* **db:** add initial schema with seed data for cleaning tasks ([b63c698](https://github.com/RouHim/schweinehund/commit/b63c698a536a2d7112eb67d5a65d61a5a1ca03aa))
* **db:** implement task data access layer with sqlx ([580b82f](https://github.com/RouHim/schweinehund/commit/580b82fd9806a124eecb69d835fbf4da95def5c7))
* **init:** scaffold Schweinehund project with dependencies ([9264bee](https://github.com/RouHim/schweinehund/commit/9264bee4f2d511d49f023d2dfe1184c3028485fc))
* **notifications:** include task list and top deep cleaning in daily reminder ([108a3e7](https://github.com/RouHim/schweinehund/commit/108a3e7bcbefd4e280a8b769e3b03d06a607ad10))
* **notifications:** load .env at startup and add notify-status debug endpoint ([4d3469e](https://github.com/RouHim/schweinehund/commit/4d3469eeec283aaca73f1a832406f18395659b51))
* **ntfy:** add push notification integration ([5a0d57e](https://github.com/RouHim/schweinehund/commit/5a0d57e80c82754ad7024ab3fb27ac7e59cb88d2))
* **pwa:** add manifest and service worker for installability ([fb2717b](https://github.com/RouHim/schweinehund/commit/fb2717bb5f70f5481e7d0c82d8789ae1167f5fea))
* **scheduler:** add weekly reset with startup reconciliation ([e370774](https://github.com/RouHim/schweinehund/commit/e37077426f89473e9139ee9487b7c9677a941efa))
* **ui:** add fun-fact popup after completing all daily tasks ([fd8e844](https://github.com/RouHim/schweinehund/commit/fd8e844702b88479ff709e0a4d0763b34e05f6de))
* **ui:** add modal dialog component for task create/edit ([a976999](https://github.com/RouHim/schweinehund/commit/a97699908775c14d612b3101e2ea657a5485b770))
* **ui:** add task buttons in section headers ([9fbd4c6](https://github.com/RouHim/schweinehund/commit/9fbd4c6dd8d04af88eef01b3ad0dc453bcfdeceb))
* **ui:** add two-column desktop layout for wider screens ([53f9731](https://github.com/RouHim/schweinehund/commit/53f9731133b645878454c0653a1876337a5ffa45))
* **ui:** implement mobile-first task UI with Schweinehund theme ([0be024c](https://github.com/RouHim/schweinehund/commit/0be024c91fdcd738d5d427fc4dd084c26b99065c))
* **ui:** reorder completed daily tasks to bottom with dimmed styling ([9d35ed1](https://github.com/RouHim/schweinehund/commit/9d35ed1add2c614df2fd842948fdd4e19ac2e197))
