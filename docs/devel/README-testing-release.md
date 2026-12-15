
[TOC]

Some internal notes about testing/app release and test setups.

# Tests

All tests with browsers should happen in a new private browser window. This ensures that no cookies or old sessions are present.

All tests have to happen using actual hostnames with correct and verfifyable certificates. The involved services rely on and test for signed and trusted certificates.

All tests have to pass before releasing a new version of the keycloak app.


## Unit test in the container

We have unit test for the univention-ldap-mapper. These are executed during the image build.

## ucs-test-keycloak and Jenkins jobs

The product tests are ucs-test-keycloak scenarios on Jenkins VMs,
in the Jenkins folder of each UCS version (`UCS-<X.Y>/UCS-<version>`),
one run per scenario:

* [Keycloak Branch Tests](https://jenkins2022.knut.univention.de/job/UCS-5.2/job/UCS-5.2-8/view/Branch%20tests/job/Keycloak%20Branch%20Tests/):
  a keycloak-app branch (`KEYCLOAK_BRANCH`), i.e. its branch apt repo
  and its test App Center version `0.0.0-<branch-slug>`.
* [Keycloak Product Tests](https://jenkins2022.knut.univention.de/job/UCS-5.2/job/UCS-5.2-8/job/Keycloak%20Product%20Tests/):
  an App Center version (`APPVERSION`, default: `999.0.0-staging`, the `main` build).
  A Jenkins timer runs it every morning.

## Jenkins tests in GitLab CI

GitLab CI starts these Jenkins jobs with the
[jenkins-tests component](https://git.knut.univention.de/univention/dev/tooling/ci-components/-/blob/main/templates/jenkins-tests/README.md) of ci-components,
waits for the build and reports it:
JUnit results in the pipeline's **Tests** tab and the MR test widget,
a per-scenario summary with Jenkins links in the job log.

| GitLab job | Pipeline | Jenkins job | Start |
|---|---|---|---|
| `keycloak-branch-tests: [<ucs version>]` | merge request | Keycloak Branch Tests | `UCS_VERSION`: automatic after `update_appcenter`; other UCS versions: manual |
| `keycloak-product-tests-release: [<ucs version>]` | release tag | Keycloak Product Tests for the tag's App Center version | manual |
| `keycloak-product-tests: [$UCS_VERSION]` | `SCHEDULED_TASK=keycloak-product-tests` | Keycloak Product Tests | schedule: reports the timer build; **Run pipeline**: new build |

* None of these jobs blocks a merge request or a release.
* Jenkins UNSTABLE (test failures): the job passes with a warning.
  FAILURE or ABORTED: the job fails (allowed to fail in merge requests and on tags).
* Cancelling the GitLab job stops its Jenkins build.
* Each Jenkins job runs one build at a time;
  further GitLab jobs wait in their resource group ("waiting for resource").
* The UCS versions are `ucs_versions` in `.gitlab-ci/jenkins-branch-tests.yml`,
  see [Bumping the UCS Version](README-debian-package.md#bumping-the-ucs-version).

### Run the product tests

**Build > Pipelines > Run pipeline** on `main`, with `SCHEDULED_TASK=keycloak-product-tests`.
The form shows the optional variables (empty: the Jenkins default):

* `APPVERSION`: App Center version, e.g. `26.8.2-nubus1`
* `SCENARIOS`: comma separated scenarios, e.g. `keycloak-mixed,no-keycloak`
* `SCOPE`: ucs.git branch of the scenarios
* `UCS_VERSION`: another UCS version, e.g. `5.3-0`

The pipeline runs only this job.

### Nightly report

A pipeline schedule on `main` reports the build of the Jenkins timer
and fails if that build is older than 20 hours, i.e. the timer did not run.
**Build > Pipeline schedules**: cron `30 11 * * *` (Europe/Berlin),
variable `SCHEDULED_TASK=keycloak-product-tests`.

## Manuall testing

* add here what we have to test manually

# Pipelines

## image_build

Builds the keycloak image and pushes it in our local gitlabe registry.
The name of the image if `gitregistry.knut.univention.de/univention/dev/projects/keycloak/keycloak-app/keycloak:$NAME_OF_BRANCH`
or `gitregistry.knut.univention.de/univention/dev/projects/keycloak/keycloak-app/keycloak:latest` for the `main` branch.

The idea is that every MR has its own image and QA can use this
to setup an environment for testing.

The app in the test appcenter always uses the image from the `main` branch.

Before releasing a new version the image has to be transferred to our external
registry (see docker-job). In this process the image of the app is changed to
e.g. `docker.software-univention.de/keycloak-keycloak:19.0.2-ucs1`.

# Test Environments

## Manual
The latest version on the test appcenter will always point to the "main" branch
image. If you want to setup keycloak with an image of your merge request:
* `univention-app update`
* change the image name in the latest compose file in the local cache, e.g. `/var/cache/univention-appcenter/appcenter-test.software-univention.de/5.0/keycloak_20230201094428.compose`
* install the app
* if the app is already installed, run `univention-app configure keycloak`

## Configure system to use keycloak
```
# activate SSO login portal tile
udm portals/entry modify --dn "cn=login-saml,cn=entry,cn=portals,cn=univention,$(ucr get ldap/base)" --set activated=TRUE

# set umc idp server to keycloak (default is still simplesamlphp)
ucr set umc/saml/idp-server="https://ucs-sso-ng.$(ucr get domainname)/realms/ucs/protocol/saml/descriptor"
service slapd restart
```

## Via jenkins job

Or use the https://jenkins2022.knut.univention.de/job/UCS-5.2/job/UCS-5.2-8/view/Personal%20environments/job/UcsKeycloakEnvironment/ Jenkins job
to create a test environment (primary + keycloak and backup + keycloak). The docker image for the keycloak app can be changed via
the `KEYCLOAK_IMAGE` parameter.

To find out the IPs of your two systems, you have to consult the console output of the Jenkins job and find lines like
```sh
10:01:12 [primary] Requesting IPv4 address..
10:01:12 [primary] Requesting IPv4 address: done (MAC=52:54:00:5d:8a:29  IPv4=10.207.183.251)
[...]
10:01:15 [backup1] Requesting IPv4 address..
10:01:16 [backup1] Requesting IPv4 address: done (MAC=52:54:00:cb:d4:2b  IPv4=10.207.183.252)
```

Then add the following to your `/etc/hosts`:
```
10.207.63.20 master.ucs.test
10.207.63.21 backup.ucs.test
10.207.63.20 ucs-sso-ng.ucs.test
# 10.207.63.21 ucs-sso-ng.ucs.test # if we want to test keycloak on the backup
```

# Maintenance and release of the Keycloak UCS app, Keycloak for N4K and the documentation

## Release for UCS

Releases are driven by GitLab CI. Pushing a **protected `vX.Y.Z` tag** (or
**`vX.Y.Z-nubusN`** to re-release the same Keycloak version with a new App Center
revision) on `main` builds and publishes the image, creates the App Center
version and, after a manual confirmation, promotes it to the **production** App
Center, then announces it and creates a GitLab release.

> The old `update-appcenter-test.sh` script,
> the `docker-update` Jenkins job and the manual `omar` steps are **no longer used**.

The App Center files now live in `appcenter/` as templates: the `Version` is
injected from the tag (`ini.jinja` → `Version = {{ APP_VERSION }}`), and the
`compose` image keeps the readable `:<version>` tag and appends the content
digest to pin the exact image
(`artifacts.software-univention.de/{nubus,nubus-dev}/images/keycloak:<version>@sha256:...`;
tag only when no image is built in the pipeline).
`KEYCLOAK_VERSION` in `.gitlab-ci.yml` is still needed: it is the upstream
Keycloak version the image is built from.

> `UCS_VERSION` is **not** part of this release process;
> it sets the aptly pre-release suffix for the separate `univention-keycloak` Debian package
> and the UCS version of the Jenkins tests.

### Make your changes

1. [ ] Implement changes and write documentation on a feature branch with an MR against `main`.
1. [ ] If you are updating Keycloak, bump `KEYCLOAK_VERSION` in `.gitlab-ci.yml` to the new upstream version (the release tag below should match it).
1. [ ] Update `docs/keycloak-app/changelog.rst`
1. [ ] If the changes require special action from the user, document that in `appcenter/README_UPDATE_EN` and `appcenter/README_UPDATE_DE`.

### Test your changes

1. [ ] To test the app from the App Center, run the manual **`create_app_version`** job on your MR pipeline.
   It creates a temporary test version `0.0.0-<branch-slug>` in the **test** App Center
   (pointing at the `nubus-dev` image built for your branch) and `update_appcenter` uploads the app files.
   The `<branch-slug>` is the same slug the branch package repository uses (see [README-debian-package.md](README-debian-package.md)),
   so the branch name is all you need to install both.
   Install/test it on a test UCS. The version is removed automatically when the MR is closed/merged (or after 3 days).
1. [ ] After `update_appcenter`, `keycloak-branch-tests: [<UCS_VERSION>]` runs the Jenkins branch tests of your branch
   (see [Jenkins tests in GitLab CI](#jenkins-tests-in-gitlab-ci)).
   Start the other UCS versions with their play buttons.
   Check the results in the MR test widget.
    * for manual testing [create personal keycloak env job](https://jenkins2022.knut.univention.de/job/UCS-5.2/job/UCS-5.2-8/view/Personal%20environments/job/UcsKeycloakEnvironment/).
1. [ ] Once tests are green and QA approved the MR, merge into `main` and wait for the pipeline. The `main` pipeline keeps the `999.0.0-staging` App Center version up to date.
1. [ ] Wait for the nightly product test report, or [run the product tests](#run-the-product-tests).

### Release the app
1. [ ] Check the [keycloak product tests](https://jenkins2022.knut.univention.de/job/UCS-5.2/job/UCS-5.2-8/job/Keycloak%20Product%20Tests/) are green.
1. [ ] Make sure `KEYCLOAK_VERSION` in `.gitlab-ci.yml` is the version you are releasing and that `main` is at the commit you want to release. The release pipeline fails fast if the tag's `X.Y.Z` does not match `KEYCLOAK_VERSION`.
1. [ ] Create and push a **protected** `vX.Y.Z` tag on the `main` commit, matching the version (e.g. `v26.6.2`). To re-release the same Keycloak version with a new App Center revision, use a `-nubusN` suffix (`v26.6.2-nubus1`, `v26.6.2-nubus2`, ...):
   ```
   git tag -a v26.6.2-nubus1 -m "Keycloak app 26.6.2-nubus1"
   git push origin v26.6.2-nubus1
   ```
1. [ ] The tag pipeline automatically builds and pushes the image to the public `nubus` registry, creates App Center version `X.Y.Z` (or `X.Y.Z-nubusN`) and uploads it to the **test** App Center.
1. [ ] Verify the version in the Provider Portal.
1. [ ] Optionally run the manual **`keycloak-product-tests-release`** jobs in the tag pipeline: the product tests of this App Center version.
1. [ ] Trigger the manual **`do_release`** job in the tag pipeline to promote the app to the **production** App Center (it runs the `copy_from_appcenter.test.sh` + `update_mirror.sh` steps on `omar` for you - no manual SSH needed). Confirm the manual **`check_release`** job when prompted.
1. [ ] The `create_gitlab_release` job creates the GitLab release, and `send_mail` / `send_chat_message` announce it to `app-announcement@univention.de` and the `#keycloak` channel automatically.
1. [ ] Update the keycloak version strings in the [security scan job](https://jenkins2022.knut.univention.de/job/UCS-5.2/job/Apps/job/keycloak/job/AppAutotestSecurityMonitoring/configure). (Version number in General -> String Parameter -> STARTING_VERSION -> Default Value and in the description box below)

## Release for N4K

1. [ ] Create a release notes entry for the upcoming release. If the Keycloak
   version has changed, include any relevant CVEs from the Keycloak changelog.
   ```
   * Upgrade Keycloak to version 26.7.2.
     This includes fixes for the following security findings:

     * :uv:cve:`2026-45292`
     * :uv:cve:`2026-14613`
     * :uv:cve:`2026-59888`
     * :uv:cve:`2026-15945`
     * :uv:cve:`2026-17048`
     * :uv:cve:`2026-15571`
     * :uv:cve:`2026-18963`
   ```
1. [ ] Follow [these instructions](https://univention.gitpages.knut.univention.de/dev/internal/dev-handbook/work-env/nubus-chart-bump.html) to release Keycloak for N4K.

## Release the documentation

This section is about the involved steps for releasing documentation for the Keycloak app.

### Minor and patch releases

A protected release tag publishes the documentation automatically. No manual step is necessary.
The tag pipeline runs `docs-pipeline-config`, triggers the `docs-pipeline` child pipeline, and the
child job `docs-create-production-merge-request` opens a merge request in
[docs.univention.de](https://git.knut.univention.de/univention/dev/docs/docs.univention.de).
The pipeline in the `docs.univention.de` repository does the merge and the deployment.

To verify a release:

1. [ ] In GitLab, open the pipeline of the release tag in the Keycloak repo.
1. [ ] Open the `docs-pipeline` child pipeline.
1. [ ] Check that `docs-create-production-merge-request` is present and successful.

To publish documentation without a release tag, use the `main` branch:

1. [ ] In GitLab, navigate to the Keycloak repo -> `main` branch, navigate to the pipeline of your commit.
   If the commit does not change the documentation, start a new pipeline for `main` with **Run pipeline**.
1. [ ] Trigger the `docs-pipeline-config` job manually, then open the `docs-pipeline` child pipeline.
1. [ ] In the child pipeline, trigger the `docs-merge-to-one-artifact` job manually.

   The `docs-create-production-merge-request` job then runs and creates the merge request.

### Major releases

For documentation updates of the Keycloak app for major releases,
use the following steps:

1. [ ] Create a feature branch and merge request for the documentation in the `keycloak-app` repository.
1. [ ] In `./gitlab-ci.yml`, set the `DOC_TARGET_VERSION` to the new major release version, for example `27.x`.
   The variable ensures the correct output path and creates a complete new document.
1. [ ] In `docs/keycloak-app/changelog.rst`, remove all the version entries for the previous major version
   and add the first entry for the new major version.
1. [ ] If the documentation content has changes for the new major version,
       ensure that the content changes are recorded in `docs/keycloak-app/docs-changelog.rst`.
1. [ ] Merge and let the pipeline generate the MR for [docs.univention.de](https://git.knut.univention.de/univention/dev/docs/docs.univention.de) through the manual trigger in main pipeline in Keycloak repo.
1. [ ] Find your MR in the [docs.univention.de repository](https://git.knut.univention.de/univention/dev/docs/docs.univention.de/-/merge_requests) and **cancel the auto-merge**
   to manually update the `latest` symlink.

   To find your MR,
   you can also navigate down the `docs-create-production-merge-request: docs.univention.de` child pipelines
   where you manually triggered the merge request,
   look for the `create merge request` job,
   scroll down the job log for the link of the MR.

   1. [ ] Checkout the feature branch of the MR from the `docs.univention.de` repository.
   1. [ ] Navigate to the `keycloak-app/` directory.
   1. [ ] Update the symlink to link to the new Keycloak major version, for example `ln -sfn 27.x latest`.
   1. [ ] Commit the symlink update to the feature branch and push it for the merge request.

1. [ ] Update [dev/docs/docs-overview-pages](https://git.knut.univention.de/univention/dev/docs/docs-overview-pages) to add the navigation tile for the new major version.
   See [this example MR](https://git.knut.univention.de/univention/dev/docs/docs-overview-pages/-/merge_requests/100/diffs).

   1. Create a feature branch.
   1. Add the new document for the Keycloak major version to the intersphinx mapping in `navigation/conf.py`.
      Consider the difference to the example, only the major version.
   1. `cd navigation`.
   1. Add the new major version to `navigation/docs/keycloak-app.rst`
   1. Update translation files with `make docker-gettext` and `make docker-update-po`.
   1. Update the affected PO files.
   1. Commit the translation update.

# Documentation

For local documentation builds, see [Build Sphinx documents locally](https://hutten.knut.univention.de/mediawiki/index.php/Build_Sphinx_documents_locally).

## Local build

```
docker run -ti --rm -v "$PWD:/project" -w /project -u $UID --network=host --pull=always docker-registry.knut.univention.de/knut/sphinx-base:latest make -C docs/keycloak-app clean livehtml
```

# AD hoc

* Presentation `Keycloak and SPI extensions in Phoenix ` from Ferenc Géczi on
  https://hutten.knut.univention.de/mediawiki/index.php/Uttuusch

# Configuration tricks

## Import SimpleSAMLPHP signing certificate pair to Keycloak
It is possible to import the signing key and certificate from `SimpleSAMLPHP` into `Keycloak`.
* Copy the private key and the certificate from the UCS *Primary Directory* (Private key: `/etc/simplesamlphp/ucs-sso.ucs test-idp-certificate.key`, Certificate: `/etc/simplesamlphp/ucs-sso.ucs.test-idp-certificate.crt`)
* Import the copied private key and the certificate to `Keycloak` via the `Keycloak Admin Console` as described in https://www.keycloak.org/docs/latest/server_admin/#adding-an-existing-keypair-and-certificate
* Make sure to *enable* and *activate* the private key and set the priority to a value greater than ``100``.
* *Disable* and *deactivate* the standard key `rsa-generated`.
* Verify that `Keycloak` uses the imported key for signatures. Check the `SAML IDP` metadata in
`https://{$KEYCLOAK_FQDN}/realms/ucs/protocol/saml/descriptor` and verify that the `<ds:KeyName>` is the key ID (`kid`) of the imported key in the `Keycloak Admin Console`.

## Change app settings file on-the-fly

Goal is to test new app settings on an existing UCS, by just changing the
`*.settings` file in the app cache.

```
ucr set appcenter/umc/update/always=false
ucr set update/check/cron/enabled='no'
ucr set update/check/boot/enabled='no'

edit/vi /var/cache/univention-appcenter/appcenter-test.software-univention.de/5.0/keycloak_20230705184402.settings

rm /var/cache/univention-appcenter/appcenter-test.software-univention.de/5.0/.apps.en.json
rm /var/cache/univention-appcenter/appcenter-test.software-univention.de/5.0/.apps.de.json
rm /var/cache/univention-appcenter/umc-query.json
service univention-management-console-server restart

-> login to UMC and check app settings (disable js cache)
```
