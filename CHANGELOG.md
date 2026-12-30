# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.3](https://github.com/renaudcepre/apte/compare/apte-v0.3.2...apte-v0.3.3) (2026-12-30)


### Features

* **evals:** check requires_expected before running the task ([#160](https://github.com/renaudcepre/apte/issues/160)) ([bf52a5a](https://github.com/renaudcepre/apte/commit/bf52a5a2b361b891c11460d0e3970d493de5e50b)), refs [#127](https://github.com/renaudcepre/apte/issues/127)
* **evals:** check requires_expected before running the task ([#162](https://github.com/renaudcepre/apte/issues/162)) ([5abbef3](https://github.com/renaudcepre/apte/commit/5abbef30e867fec4643f14a15225823c20b1f72a)), refs [#127](https://github.com/renaudcepre/apte/issues/127)
* **evals:** native repeat=N per case ([#163](https://github.com/renaudcepre/apte/issues/163)) ([225c454](https://github.com/renaudcepre/apte/commit/225c4540effbc40e0d5b950ead72ea686d1403c5)), refs [#157](https://github.com/renaudcepre/apte/issues/157)


### Bug Fixes

* **types:** satisfy mypy 2.5 no-any-return checks ([#164](https://github.com/renaudcepre/apte/issues/164)) ([49fe592](https://github.com/renaudcepre/apte/commit/49fe592f3337a5b7aeec7f6bc64366a5f9b02d9e))

## [0.3.2](https://github.com/renaudcepre/apte/compare/apte-v0.3.1...apte-v0.3.2) (2026-08-29)


### Performance Improvements

* **events:** run sync handlers inline, cache async-ness, fix soft-stop race ([#148](https://github.com/renaudcepre/apte/issues/148)) ([aedf9ff](https://github.com/renaudcepre/apte/commit/aedf9ffebb2056924c9066029b6ff05810a14bf5))


### Documentation

* add asciinema demo gif to README ([#150](https://github.com/renaudcepre/apte/issues/150)) ([ac31bdb](https://github.com/renaudcepre/apte/commit/ac31bdb9048642cc24114657ca26a339ad18c234))
* **seo:** make apte discoverable (sitemap, page titles, PyPI metadata) ([#153](https://github.com/renaudcepre/apte/issues/153)) ([048dcf4](https://github.com/renaudcepre/apte/commit/048dcf4379e471cd88798d49a85511493d0aa8c1))

## [0.3.1](https://github.com/renaudcepre/apte/compare/apte-v0.3.0...apte-v0.3.1) (2026-06-25)


### Bug Fixes

* **docs:** install from PyPI in README ([#141](https://github.com/renaudcepre/apte/issues/141)) ([17eb91b](https://github.com/renaudcepre/apte/commit/17eb91b00ecde6a013c14aab39471c15378b90f5))

## [0.3.0](https://github.com/renaudcepre/apte/compare/apte-v0.2.0...apte-v0.3.0) (2026-06-24)


### ⚠ BREAKING CHANGES

* **rename:** rename protest to apte ([#135](https://github.com/renaudcepre/apte/issues/135))
* **evals:** evaluator functions must declare a return annotation of bool or a dataclass, resolvable at runtime from module scope.

### Features

* **evals:** namespace dataclass scores per evaluator ([#115](https://github.com/renaudcepre/apte/issues/115)) ([3cec018](https://github.com/renaudcepre/apte/commit/3cec01870f903dd0497c15c10741968786643e76))


### Bug Fixes

* **assets:** replace vectorized protest wordmark with apte in logos ([#138](https://github.com/renaudcepre/apte/issues/138)) ([818fdef](https://github.com/renaudcepre/apte/commit/818fdef8744a4baa48f63383d93fb8e755f28749))
* **evals:** contains_expected and word_overlap raise when expected is None ([#123](https://github.com/renaudcepre/apte/issues/123)) ([8f740c6](https://github.com/renaudcepre/apte/commit/8f740c60e722c946170eccc875832beb3eaf5a22))
* **evals:** fail loud when an eval case has zero evaluators ([#122](https://github.com/renaudcepre/apte/issues/122)) ([63d5ea7](https://github.com/renaudcepre/apte/commit/63d5ea745206fc872bced4f1f86440f0c2f9d6e5))


### Miscellaneous Chores

* **rename:** rename protest to apte ([#135](https://github.com/renaudcepre/apte/issues/135)) ([b3ccd6f](https://github.com/renaudcepre/apte/commit/b3ccd6fc0a7b0fc96fe9b87b41877685974deabf))

## [0.2.0](https://github.com/renaudcepre/apte/compare/apte-v0.1.2...apte-v0.2.0) (2026-05-31)


### Features

* allow [@factory](https://github.com/factory) without parentheses when no arguments ([#111](https://github.com/renaudcepre/apte/issues/111)) ([6be96b5](https://github.com/renaudcepre/apte/commit/6be96b5808e98c1914966ff709a56dd44a7f440c))
* allow [@fixture](https://github.com/fixture) without parentheses when no arguments ([#102](https://github.com/renaudcepre/apte/issues/102)) ([c24b75d](https://github.com/renaudcepre/apte/commit/c24b75d27970f126027f6dc26a37a727a28741c7))
* **evals:** native eval system with judge, scoring, and short-circuit ([54d6037](https://github.com/renaudcepre/apte/commit/54d603747217b3a194aa07c8b839f5fdab7fe69f))


### Documentation

* lead README with the evals angle ([3bdeb71](https://github.com/renaudcepre/apte/commit/3bdeb71c8c5106a6efe2c74751be32245e43cd1e))


### Miscellaneous Chores

* release apte 0.2.0 ([56bafb8](https://github.com/renaudcepre/apte/commit/56bafb8eb82eba58e636e5ed67775f8efbac1b6d))

## [0.1.2](https://github.com/renaudcepre/apte/compare/apte-v0.1.1...apte-v0.1.2) (2026-03-24)


### Documentation

* fix mkdocs strict build and add docs validation to CI ([#87](https://github.com/renaudcepre/apte/issues/87)) ([9b172cd](https://github.com/renaudcepre/apte/commit/9b172cd633b5a8238c6ef0ba3f5469be6869ba2c))
* remove fixture scoping design document and simplify README ([#85](https://github.com/renaudcepre/apte/issues/85)) ([6900ade](https://github.com/renaudcepre/apte/commit/6900adef3c76c9eae70362bd11c4ecf58f2953d0))

## [0.1.1](https://github.com/renaudcepre/apte/compare/apte-v0.1.0...apte-v0.1.1) (2026-03-20)


### Features

* add `SuitePath` value object and integrate across codebase ([085b065](https://github.com/renaudcepre/apte/commit/085b065c49eadd83907363ca6885c02e820a95bf))
* add `tmp_path` fixture for temporary directory creation and cleanup ([35902ff](https://github.com/renaudcepre/apte/commit/35902ff7510698795511ce67197b5d792cd9ac1d))
* add `warns` context manager for testing warnings ([96e37b6](https://github.com/renaudcepre/apte/commit/96e37b6940eebe11fd0a9ddace7eeba57aec6914))
* add conditional test skipping with fixture support ([2d8d48f](https://github.com/renaudcepre/apte/commit/2d8d48fd6890df3d0a7c5971f2bebcb3bead2965))
* add CTRF JSON schema and subprocess output capture example ([0aaea22](https://github.com/renaudcepre/apte/commit/0aaea225bb385565d21af1f1981ca64d15651d95))
* add CustomFactory suite and custom factory implementation ([a66d715](https://github.com/renaudcepre/apte/commit/a66d7156b1a0e0263363d3ceaf398d9c679c609a))
* **cli, plugins:** add CTRF reporter and enhance help command ([7f63e87](https://github.com/renaudcepre/apte/commit/7f63e87f5217b013b98a7d3b16ea89915ed9989c))
* implement watchdog for clean exit on 3rd SIGINT and address deadlock scenarios ([18172ed](https://github.com/renaudcepre/apte/commit/18172ed21ed9786c0f63ec309d6678094d090f61))
* introduce `BarkPlugin` for vocal feedback on test failures ([f0eda38](https://github.com/renaudcepre/apte/commit/f0eda383a6c3b85b3de7d5a5a94e75ecc12a26ab))
* introduce Shell helper for async subprocess handling ([83e03e2](https://github.com/renaudcepre/apte/commit/83e03e2379640c0f27d8e260b3532bf24281ff05))
* introduce Shell helper for async subprocess handling ([227a2fd](https://github.com/renaudcepre/apte/commit/227a2fd4781c9b232af68757aff1bad636587f3e))
* **reporters:** add verbosity-based output control to ASCII and Rich reporters ([2df86b1](https://github.com/renaudcepre/apte/commit/2df86b1a295a0f7c96a740c1a7a553a458614843))
* **testing:** improve factory tracking and add intentional failure demo ([15abd20](https://github.com/renaudcepre/apte/commit/15abd20535bc9b775108fec5f08a2f3ed18d3ce6))
* **tests:** add comprehensive tests for unbound fixture tags and max_concurrency ([f2d5d79](https://github.com/renaudcepre/apte/commit/f2d5d79376eea291dc7574a24c1494e2b47a3c3a))


### Bug Fixes

* **di:** support `from __future__ import annotations` with From() params ([57624d8](https://github.com/renaudcepre/apte/commit/57624d8cf94ed81a7f28858b19e1e7211513b29e))
* **reporter:** remove Live mode from RichReporter ([7470cef](https://github.com/renaudcepre/apte/commit/7470cef343d0d5cfafe8f38a3bea7044525abc01))


### Documentation

* add async factory warning and side-effect import anti-pattern ([c759ebe](https://github.com/renaudcepre/apte/commit/c759ebeb168d199562c652d20d641c6de4218d70))
* add comprehensive guide for tags system ([f38db82](https://github.com/renaudcepre/apte/commit/f38db8260260919a4116115252c7330124f2fab4))
* add coverage section, project organization and FastAPI testing guides ([030ba36](https://github.com/renaudcepre/apte/commit/030ba3668ac792f8007e3332accdb6b045c09373))
* add documentation badge to README and adjust CLI help for quiet mode ([d2ae511](https://github.com/renaudcepre/apte/commit/d2ae5115c973369140e2cb2df06b5b3289e25e88))
* document architecture, decision journal, and filtering system ([54a0a09](https://github.com/renaudcepre/apte/commit/54a0a0988a3897a6f18f9d03d0e61eeb9560603d))
* improve clarity and consistency in README and core concept docs ([5e04e6e](https://github.com/renaudcepre/apte/commit/5e04e6e9cb87913252f645698406aab1e9985235))
* improve clarity in async testing and dependency injection guides ([643df01](https://github.com/renaudcepre/apte/commit/643df010af3525ad0b593c3dd0019dcfb7c92cbe))
* update documentation ([edb990b](https://github.com/renaudcepre/apte/commit/edb990b26d7516e4dc3b1ef0e78cc1eb65a731a1))
* update fixtures and factories documentation ([b4726d2](https://github.com/renaudcepre/apte/commit/b4726d2b5be4392864c887271e75d3926ba7ae1b))
* update installation instructions in README and installation guide ([83adb38](https://github.com/renaudcepre/apte/commit/83adb387a1d54ee380fbc3bd94fbc899751379c5))

## [0.1.0] - Unreleased

Initial public release.
