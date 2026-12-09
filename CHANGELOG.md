# podman-login Changelog

## v2.0.1

### CI & Infrastructure
- Add workflow to rebuild bundle on Dependabot PRs. [#65](https://github.com/redhat-actions/podman-login/pull/65) (via [#97](https://github.com/redhat-actions/podman-login/pull/97))
- Add workflow to auto-approve and auto-merge Dependabot PRs. [#95](https://github.com/redhat-actions/podman-login/pull/95)
- Change Dependabot schedule from weekly to monthly.
- Remove unnecessary `apt-get upgrade` from CI install script. [#112](https://github.com/redhat-actions/podman-login/issues/112)

### Dependency Updates
- Bump `@aws-sdk/client-ecr` from 3.1094 to 3.1179. [#83](https://github.com/redhat-actions/podman-login/pull/83), [#90](https://github.com/redhat-actions/podman-login/pull/90), [#94](https://github.com/redhat-actions/podman-login/pull/94), [#100](https://github.com/redhat-actions/podman-login/pull/100), [#104](https://github.com/redhat-actions/podman-login/pull/104), [#108](https://github.com/redhat-actions/podman-login/pull/108)
- Bump `cross-spawn` from 7.0.6 to 7.1.2. [#112](https://github.com/redhat-actions/podman-login/pull/112)
- Bump `undici` from 6.27.0 to 6.29.1. [#97](https://github.com/redhat-actions/podman-login/pull/97), [#102](https://github.com/redhat-actions/podman-login/pull/102)
- Bump `minimatch` from 11.0.5 to 11.0.10. [#111](https://github.com/redhat-actions/podman-login/pull/111)
- Bump `js-yaml` from 5.4.1 to 5.5.0. [#86](https://github.com/redhat-actions/podman-login/pull/86)
- Bump `eslint` from 10.8.0 to 10.16.0. [#91](https://github.com/redhat-actions/podman-login/pull/91), [#98](https://github.com/redhat-actions/podman-login/pull/98), [#105](https://github.com/redhat-actions/podman-login/pull/105), [#110](https://github.com/redhat-actions/podman-login/pull/110)
- Bump `typescript-eslint` from 8.65.0 to 8.74.0. [#88](https://github.com/redhat-actions/podman-login/pull/88), [#92](https://github.com/redhat-actions/podman-login/pull/92), [#101](https://github.com/redhat-actions/podman-login/pull/101), [#103](https://github.com/redhat-actions/podman-login/pull/103), [#107](https://github.com/redhat-actions/podman-login/pull/107)
- Bump `@types/node` from 26.1.2 to 26.6.11. [#87](https://github.com/redhat-actions/podman-login/pull/87), [#93](https://github.com/redhat-actions/podman-login/pull/93), [#99](https://github.com/redhat-actions/podman-login/pull/99), [#106](https://github.com/redhat-actions/podman-login/pull/106), [#109](https://github.com/redhat-actions/podman-login/pull/109)
- Bump `@redhat-actions/action-io-generator` from 1.5.0 to 1.6.0. [#89](https://github.com/redhat-actions/podman-login/pull/89)
- Bump `@vercel/ncc` from 0.44.1 to 0.45.0. [#65](https://github.com/redhat-actions/podman-login/pull/65)

## v2.0

### Breaking Changes
- Upgrade `@actions/core` 1.x to 3.x, `@actions/exec` 1.x to 3.x, `@actions/io` 1.x to 3.x
- Auth file path is now detected from podman's `--verbose` output instead of being hardcoded. The fallback path is used only if detection fails.
- Registry input is now automatically lowercased to comply with OCI spec

### Bug Fixes
- Fix `registryLogout()` not cleaning up Docker config credentials in the post step ([#36](https://github.com/redhat-actions/podman-login/issues/36))
- Fix auth file path mismatch with podman 5.x which changed from `/tmp/podman-run-<uid>` to `/tmp/storage-run-<uid>` ([#47](https://github.com/redhat-actions/podman-login/issues/47))
- Fix ENOENT error when `~/.docker` directory does not exist ([#42](https://github.com/redhat-actions/podman-login/issues/42))

### Features
- Add `tls_verify` input to skip TLS certificate verification for self-signed registries
- Support AWS OIDC temporary credentials for ECR login via `AWS_SESSION_TOKEN` ([#37](https://github.com/redhat-actions/podman-login/issues/37))
- Automatically lowercase registry input to prevent OCI naming errors ([#44](https://github.com/redhat-actions/podman-login/issues/44))

### Dependency Upgrades
- TypeScript 5.x to 6.0.3
- ESLint 8 (EOL) to 10 with flat config
- `@aws-sdk/client-ecr` 3.535 to 3.1094
- `@vercel/ncc` 0.38 to 0.44
- Remove unused `@aws-sdk/util-base64`
- Resolve all npm audit vulnerabilities

### CI & Infrastructure
- Upgrade `actions/checkout` v6 to v7, `actions/setup-node` v6 to v7
- Add workflow-level `permissions: contents: read`
- Add concurrency groups to cancel redundant CI runs
- Pin `runs-on` to `ubuntu-24.04`
- Add Dependabot for npm and GitHub Actions updates
- Add SECURITY.md
- Enable secret scanning and push protection
- Remove deprecated CRDA vulnerability scan workflow

## v1.8
- Update action to run on Node24. https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/

## v1.7
- Update action to run on Node20.https://github.blog/changelog/2023-09-22-github-actions-transitioning-from-node-16-to-node-20/

## v1.6
- Update action/core dependency to 1.10.0

## v1.5
- Update action to run on Node16. https://github.blog/changelog/2022-05-20-actions-can-now-run-in-a-node-js-16-runtime/

## v1.4
- Add ability to login to AWS ECR repositories. More details at https://github.com/redhat-actions/podman-login/issues/23

## v1.3
- Add support to provide custom auth file path instead of using default ones set by podman. More details [here](https://github.com/redhat-actions/podman-login/issues/19).
- Add `--verbose` flag in the login command that will give more detailed output.

## v1.2
- Add ability to pull image from docker after login. https://github.com/redhat-actions/podman-login/issues/15

## v1.1
- Set environment variable `REGISTRY_AUTH_FILE` with the generated auth file to work with buildah

## v1
- Initial Release
