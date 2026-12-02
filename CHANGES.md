# Changelog

## [2.4.3](https://github.com/ZeitOnline/zeit.nightwatch/compare/2.4.2...2.4.3) (2026-12-02)


### Bug Fixes

* **requests:** redact cookie values that contain commas or spaces ([66c2f72](https://github.com/ZeitOnline/zeit.nightwatch/commit/66c2f72d0a281933db33e27e647ac71a98606fcb))
* **requests:** redact credentials in logged URLs and headers ([42befd4](https://github.com/ZeitOnline/zeit.nightwatch/commit/42befd4e21543987ec19190cc86ae2655ff4c78a))

## [2.4.2](https://github.com/ZeitOnline/zeit.nightwatch/compare/2.4.1...2.4.2) (2026-11-17)


### Bug Fixes

* **gcs:** upload with the content type guessed from the target name ([dc1cb42](https://github.com/ZeitOnline/zeit.nightwatch/commit/dc1cb42460febd192b6599c65867ea8d57cd8403))

## [2.4.1](https://github.com/ZeitOnline/zeit.nightwatch/compare/2.4.0...2.4.1) (2026-10-29)


### Maintenance

* convert the README to Markdown ([9b47a09](https://github.com/ZeitOnline/zeit.nightwatch/commit/9b47a09156479bf57651c07b5b2d78d2d2e2dbc8))
* **deps:** lock file maintenance (uv) ([c1a46ab](https://github.com/ZeitOnline/zeit.nightwatch/commit/c1a46ab25cac4c6f1fac7183488e1ff4b06a36ce))
* release with Release Please via the shared pypi-release workflow ([f3de578](https://github.com/ZeitOnline/zeit.nightwatch/commit/f3de578b827d07eb66345388eebb25392753c7a4))
* release with Release Please via the shared pypi-release workflow ([772454e](https://github.com/ZeitOnline/zeit.nightwatch/commit/772454e5f336bc2e7224dc2907915c3c1fe2d2e0))

## 2.4.0 (2026-10-29)

- Support pytest 9.2: set log format via the commandline option instead of the deprecated config.inicfg (pytest-inicfg)

## 2.3.2 (2025-04-11)

- Correctly determine prometheus job name from environment variables (prometheus)

## 2.3.1 (2025-04-08)

- Also wait for return_url redirect after playwright sso login (ssowait)

## 2.3.0 (2025-04-03)

- Wait for /konto redirect after playwright sso login (ssowait)

## 2.2.0 (2024-12-13)

- Record prometheus metric on setup/teardown failure (prometheus)

## 2.1.0 (2024-12-13)

- Set project label and job name automatically from k8s namespace environment variable (prometheus)

## 2.0.0 (2024-12-13)

- Breaking change: Projects have to set base_url via a fixture now, setting nightwatch_config\["selenium"\] was removed due to unreliability (playwright)
- Remove selenium support (selenium)

## 1.10.0 (2024-12-13)

- Add our own `gcs-upload` helper script, since gsutil does not support gcloud auth anymore

## 1.9.2 (2024-12-12)

- Add infrastructure support for generating HTML reports and upload them to GCS

## 1.9.1 (2024-06-04)

- Apply convenience playwright Page.sso_login monkeypatch at import-time

## 1.9.0 (2024-06-04)

- Support keycloak for SSO

## 1.8.0 (2024-05-13)

- Also log HTTP response body, not just headers.

## 1.7.1 (2023-12-13)

- Don't try to json report if no argument was given

## 1.7.0 (2023-12-08)

- Implement `--json-report=-` for line-based output

## 1.6.0 (2022-12-16)

- Support playwright

## 1.5.1 (2022-06-24)

- Use non-deprecated selenium API

## 1.5.0 (2022-03-25)

- Support `selenium-wire` in addition to `selenium`

## 1.4.2 (2022-02-21)

- ZO-712: Set referer explicitly during sso_login, required for csrf validation

## 1.4.1 (2021-10-27)

- Include tests & setup in tarball to support `devpi test`

## 1.4.0 (2021-10-26)

- Add patch to requests

## 1.3.3 (2021-04-01)

- Support contains instead of equals for `find_link`

## 1.3.2 (2021-02-18)

- Record skipped tests as passed to prometheus, not failed

## 1.3.1 (2021-02-17)

- Handle same metric name (and testname only as label) correctly

## 1.3.0 (2021-02-17)

- Allow to configure the test browsers via a config fixture

## 1.2.0 (2021-02-17)

- Add convenience `nightwatch` fixture and toplevel API
- Add first test & fix package setup

## 1.1.0 (2021-02-12)

- Include prometheus functionality here, to fix pushgateway bug and support sending the test name as a label.
- Declare namespace package properly

## 1.0.0 (2021-02-11)

- Initial release
