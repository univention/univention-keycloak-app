.. SPDX-FileCopyrightText: 2022-2026 Univention GmbH
..
.. SPDX-License-Identifier: AGPL-3.0-only

.. _app-changelog:

*********
Changelog
*********

This changelog documents all notable changes to the :program:`Keycloak` app.
`Keep a Changelog <https://keepachangelog.com/en/1.0.0/>`_ is the format and
this project adheres to `Semantic Versioning
<https://semver.org/spec/v2.0.0.html>`_.

Please also consider the `upstream release notes
<https://www.keycloak.org/docs/latest/release_notes>`_.

Version 26.8.4-nubus1
=====================

Released: 28. Dec 2026

* Updated the base Docker image to incorporate the latest security patches.

* The app updates to :program:`Keycloak` version 26.8.4:
  https://www.keycloak.org/2026/12/keycloak-2684-released

* This version fixes the following CVEs:

  * :uv:cve:`2026-118425`
  * :uv:cve:`2026-28367`
  * :uv:cve:`2026-28368`
  * :uv:cve:`2026-28369`
  * :uv:cve:`2026-125652`
  * :uv:cve:`2026-133221`
  * :uv:cve:`2026-133220`
  * :uv:cve:`2026-133228`
  * :uv:cve:`2026-133224`
  * :uv:cve:`2026-133225`
  * :uv:cve:`2026-133537`
  * :uv:cve:`2026-133536`
  * :uv:cve:`2026-136703`
  * :uv:cve:`2026-137602`
  * :uv:cve:`2026-143801`
  * :uv:cve:`2026-135768`
  * :uv:cve:`2026-144906`
  * :uv:cve:`2026-148842`

Version 26.8.3-nubus1
=====================

Released: 16. Dec 2026

* The login page now marks up its areas with landmarks,
  so that screen reader users can jump directly to the login form.
  The cookie banner is now a modal dialog
  and no longer marks its text as the main content of the page.
  This fulfills the WCAG success criteria 1.3.1 *Info and Relationships*
  and 2.4.1 *Bypass Blocks*.

* The username field on the login page now always declares its input purpose,
  so that browsers and password managers can fill it in reliably.
  This fulfills the WCAG success criterion 1.3.5 *Identify Input Purpose*.

* The links below the login form no longer break within their text.

* The login card is now centered on narrow screens.

* Removed the environment variable ``JAVA_TOOL_OPTIONS=-XX:-UseBASE64Intrinsics``
  from the Keycloak image.
  The image now contains an OpenJDK version that fixes
  the Java4Shell vulnerability :uv:cve:`2026-114938`.
  If you set ``JAVA_TOOL_OPTIONS`` yourself to apply this mitigation,
  you can remove it.

* Updated the base Docker image to incorporate the latest security patches.

* The app updates to :program:`Keycloak` version 26.8.3:
  https://www.keycloak.org/2026/12/keycloak-2683-released

* This version fixes the following CVEs:

  * :uv:cve:`2026-18967`
  * :uv:cve:`2026-97176`
  * :uv:cve:`2026-105302`
  * :uv:cve:`2026-107604`
  * :uv:cve:`2026-109082`
  * :uv:cve:`2026-114438`
  * :uv:cve:`2026-116470`
  * :uv:cve:`2026-116468`
  * :uv:cve:`2026-117627`
  * :uv:cve:`2026-117859`
  * :uv:cve:`2026-117688`
  * :uv:cve:`2026-118030`
  * :uv:cve:`2026-118947`
  * :uv:cve:`2026-118959`
  * :uv:cve:`2026-119605`
  * :uv:cve:`2026-119210`
  * :uv:cve:`2026-119276`
  * :uv:cve:`2026-119281`
  * :uv:cve:`2026-119280`
  * :uv:cve:`2026-110261`
  * :uv:cve:`2026-110260`
  * :uv:cve:`2026-110257`
  * :uv:cve:`2026-110263`
  * :uv:cve:`2026-110258`
  * :uv:cve:`2026-107314`
  * :uv:cve:`2026-107315`
  * :uv:cve:`2026-119277`
  * :uv:cve:`2026-110879`
  * :uv:cve:`2026-118489`
  * :uv:cve:`2026-135100`
  * :uv:cve:`2026-133222`
  * :uv:cve:`2026-127227`
  * :uv:cve:`2026-133434`
  * :uv:cve:`2026-133431`
  * :uv:cve:`2026-133227`
  * :uv:cve:`2026-114461`
  * :uv:cve:`2026-112206`

Version 26.8.2-nubus1
=====================

Released: 18. Nov 2026

* Added the environment variable ``JAVA_TOOL_OPTIONS=-XX:-UseBASE64Intrinsics``
  to the Keycloak image as a temporary mitigation
  for the Java4Shell vulnerability :uv:cve:`2026-114938`.
  For more information, see our help article
  `Keycloak remote code execution vulnerability CVE-2026-114938 (Java4Shell)
  <https://help.univention.com/t/keycloak-remote-code-execution-vulnerability-cve-2026-114938-java4shell/25938>`__.

* Updated the base Docker image to incorporate the latest security patches.

* The app updates to :program:`Keycloak` version 26.8.2:
  https://www.keycloak.org/docs/26.8.2/release_notes/

* This version fixes the following CVEs:

  * :uv:cve:`2026-92358`
  * :uv:cve:`2026-105305`
  * :uv:cve:`2026-107623`
  * :uv:cve:`2026-107889`
  * :uv:cve:`2026-111497`
  * :uv:cve:`2026-112201`
  * :uv:cve:`2026-112208`
  * :uv:cve:`2026-110932`
  * :uv:cve:`2026-107123`
  * :uv:cve:`2026-107124`
  * :uv:cve:`2026-107602`
  * :uv:cve:`2026-110931`
  * :uv:cve:`2026-97367`
  * :uv:cve:`2026-97174`
  * :uv:cve:`2026-114232`
  * :uv:cve:`2026-97847`
  * :uv:cve:`2026-96547`
  * :uv:cve:`2026-96457`
  * :uv:cve:`2026-96460`
  * :uv:cve:`2026-97848`
  * :uv:cve:`2026-109081`
  * :uv:cve:`2026-93998`
  * :uv:cve:`2026-96453`
  * :uv:cve:`2026-92857`
  * :uv:cve:`2026-103112`
  * :uv:cve:`2026-97175`
  * :uv:cve:`2026-96447`
  * :uv:cve:`2026-82965`
  * :uv:cve:`2026-96448`
  * :uv:cve:`2026-92855`
  * :uv:cve:`2026-92856`
  * :uv:cve:`2026-19688`
  * :uv:cve:`2026-117691`

Version 26.8.1-nubus3
=====================

Released: 11. Nov 2026

* Improved the handling of UCS account states in the LDAP user federation.
  This includes more consistent evaluation, more specific error messages on
  the login page, and better logging of rejected logins.

* Updated the base Docker image to incorporate the latest security patches.


Version 26.8.1-nubus1
=====================

Released: 26. Oct 2026

* **Keycloak: Audience mappers for OIDC clients**
  Keycloak 26.8.1 silently ignores OIDC audience mappers
  that use the ``Included Client Audience`` setting
  with a value that does not match the client ID of an existing
  and enabled Keycloak client.

  Make sure you have updated to UCS 5.2-7 errata level 638
  or UCS 5.0-10 errata level 1503
  to get the necessary tooling before updating the Keycloak app.

  Before updating to this app version,
  check all OIDC clients for broken audience mappers
  on the UCS system by running the following command:

  .. code-block:: console

     /usr/share/univention-keycloak/fix-audience-mappers --dry-run

  If the dry run reports broken audience mappers,
  repair them by running the same command without the ``--dry-run`` flag
  before starting the update.

  For more information, see https://help.univention.com/t/25737.

* The app updates to :program:`Keycloak` version 26.8.1:
  https://www.keycloak.org/docs/26.8.1/release_notes/

* This version fixes the following CVEs:

  * :uv:cve:`2026-16103`
  * :uv:cve:`2026-18206`
  * :uv:cve:`2026-18203`
  * :uv:cve:`2026-18207`
  * :uv:cve:`2026-18208`
  * :uv:cve:`2026-18211`
  * :uv:cve:`2026-18217`
  * :uv:cve:`2025-66021`
  * :uv:cve:`2026-89298`
  * :uv:cve:`2026-88770`
  * :uv:cve:`2026-84939`
  * :uv:cve:`2026-8798`
  * :uv:cve:`2026-13505`
  * :uv:cve:`2026-93999`
  * :uv:cve:`2026-15943`
  * :uv:cve:`2026-18569`
  * :uv:cve:`2026-82968`
  * :uv:cve:`2026-94001`
  * :uv:cve:`2026-94000`
  * :uv:cve:`2026-94218`
  * :uv:cve:`2026-94215`
  * :uv:cve:`2026-94213`
  * :uv:cve:`2026-94217`
  * :uv:cve:`2026-96446`
  * :uv:cve:`2026-96445`
  * :uv:cve:`2026-97177`
  * :uv:cve:`2026-95503`
  * :uv:cve:`2026-97311`
  * :uv:cve:`2026-97846`
  * :uv:cve:`2026-101333`
  * :uv:cve:`2026-91777`
  * :uv:cve:`2026-103884`
  * :uv:cve:`2026-107121`

Version 26.7.4-nubus3
=====================

Released: 6. Oct 2026

* This app version allows administrators to pass any Keycloak option as an
  environment variable to the Keycloak container by setting UCR variables in the
  form of :samp:`keycloak/environment/{ENV_VAR_NAME}={VALUE}`. For more
  information, see :ref:`additional-settings`.


Version 26.7.4-nubus2
=====================

Released: 29. Sep 2026

* Security Update: Updated the base Docker image to incorporate the latest
  security patches. No functional changes were made to the application.


Version 26.7.4-nubus1
=====================

Released: 24. Sep 2026

* The app updates to :program:`Keycloak` version 26.7.4:
  https://www.keycloak.org/docs/26.7.4/release_notes/

* This version fixes the following CVEs:

  * :uv:cve:`2026-90997`
  * :uv:cve:`2026-79651`
  * :uv:cve:`2026-74909`
  * :uv:cve:`2026-19607`
  * :uv:cve:`2026-17526`
  * :uv:cve:`2026-18212`


Version 26.7.3-nubus1
=====================

Released: 16. Sep 2026

* The app updates to :program:`Keycloak` version 26.7.3:
  https://www.keycloak.org/docs/26.7.3/release_notes/

* This version fixes the following CVEs:

  * :uv:cve:`2026-35563`
  * :uv:cve:`2026-16093`
  * :uv:cve:`2026-16072`
  * :uv:cve:`2026-16108`
  * :uv:cve:`2026-16105`
  * :uv:cve:`2026-16089`
  * :uv:cve:`2026-16104`
  * :uv:cve:`2026-16106`
  * :uv:cve:`2026-17059`
  * :uv:cve:`2026-18218`
  * :uv:cve:`2026-18215`
  * :uv:cve:`2026-18201`
  * :uv:cve:`2026-18209`
  * :uv:cve:`2026-18214`
  * :uv:cve:`2026-18571`
  * :uv:cve:`2026-18572`
  * :uv:cve:`2026-18573`
  * :uv:cve:`2026-18570`
  * :uv:cve:`2026-19729`
  * :uv:cve:`2026-79652`


Version 26.7.2-nubus1
=====================

Released: 25. Aug 2026

* The app updates to :program:`Keycloak` version 26.7.2:
  https://www.keycloak.org/docs/26.7.2/release_notes/

* This version fixes the following CVEs:

  * :uv:cve:`2026-45292`
  * :uv:cve:`2026-14613`
  * :uv:cve:`2026-59888`
  * :uv:cve:`2026-59889`
  * :uv:cve:`2026-15945`
  * :uv:cve:`2026-17048`
  * :uv:cve:`2026-15571`
  * :uv:cve:`2026-18963`
  * :uv:cve:`2026-9793`
  * :uv:cve:`2026-4629`
  * :uv:cve:`2026-14209`
  * :uv:cve:`2026-14614`
  * :uv:cve:`2026-14615`
  * :uv:cve:`2026-15573`
  * :uv:cve:`2026-15572`
  * :uv:cve:`2026-16100`
  * :uv:cve:`2026-16442`
  * :uv:cve:`2026-16443`
  * :uv:cve:`2026-16071`
  * :uv:cve:`2026-16102`

Version 26.7.0-nubus1
=====================

Released: 19. Aug 2026

* Both, the UCS app and Kubernetes deployments, now support the configuration
  of the :program:`Keycloak` metrics endpoint,
  see :ref:`use-case-metrics-monitoring`.

* This version of the UCS app introduces app setting
  :envvar:`keycloak/java/opts/append` to configure the value of
  ``JAVA_OPTS_APPEND`` in the :program:`Keycloak` container.

* This version of the UCS app introduces app setting
  :envvar:`keycloak/deploy/resources/limits/memory` to configure
  the memory limit for the :program:`Keycloak` container. The default
  is ``3g``. We strongly recommend adjusting this value based on your
  available hardware.

Version 26.7.0
===============

Released: 15. Jul 2026

* The app updates to :program:`Keycloak` version 26.7.0:
  https://www.keycloak.org/docs/26.7.0/release_notes/

* The interim back-port of the LDAP user-federation connection-reuse fix,
  added in the previous release, is now included in upstream
  :program:`Keycloak`, so the downstream patch was removed with no change
  in behavior.

* This version fixes the following CVEs:

  * :uv:cve:`2026-9796`
  * :uv:cve:`2026-9689`
  * :uv:cve:`2026-9798`
  * :uv:cve:`2026-11986`
  * :uv:cve:`2026-9099`
  * :uv:cve:`2026-9083`
  * :uv:cve:`2026-9086`
  * :uv:cve:`2026-9705`
  * :uv:cve:`2026-9795`
  * :uv:cve:`2026-9799`
  * :uv:cve:`2026-9800`
  * :uv:cve:`2026-11800`

Version 26.6.3-ucs2
=====================

Released: 25. Jun 2026

* The app's container image is now pulled from
  ``artifacts.software-univention.de`` instead of ``docker.software-univention.de``.
  Operators who restrict outbound traffic with a firewall or proxy must, before upgrading,
  allow both ``artifacts.software-univention.de`` and ``s3.de-west-1.psmanaged.com``:
  the registry answers image blob downloads with an HTTP 307 redirect to the
  latter (its S3 backing storage), so pulls fail if only the registry host is
  reachable. See `Allowing artifacts.software-univention.de in firewalls and
  proxies <https://help.univention.com/t/allowing-artifacts-software-univention-de-in-firewalls-and-proxies/25333>`__
  for guidance.

* The published :program:`Keycloak` container images now ship supply chain
  security metadata: a Cosign signature, a Software Bill of Materials (SBOM),
  and Vulnerability Exploitability eXchange (VEX) information. See the Nubus
  Kubernetes operation guide on `supply chain security
  <https://docs.software-univention.de/nubus-kubernetes-operation/1.x/en/supply-chain-security.html>`__
  for how to consume and process it:

  * `Verify container images
    <https://docs.software-univention.de/nubus-kubernetes-operation/1.x/en/supply-chain-security.html#verify-container-images>`__
  * `View SBOM information
    <https://docs.software-univention.de/nubus-kubernetes-operation/1.x/en/supply-chain-security.html#view-sbom-information>`__
  * `View VEX information
    <https://docs.software-univention.de/nubus-kubernetes-operation/1.x/en/supply-chain-security.html#view-vex-information>`__

* Fixed a regression in the LDAP user federation that flooded the LDAP server
  with ``BIND`` requests. Since :program:`Keycloak` 26.6.0, the federation
  service-account connection re-authenticated on every operation instead of
  reusing a single pooled, already-bound connection, so each login of an
  LDAP-backed user triggered several additional binds and could overload the
  LDAP server. The service account now binds once and reuses the pooled
  connection. This affects only Nubus for Kubernetes deployments, which connect
  to LDAP with connection pooling enabled and without StartTLS. Traditional UCS
  deployments use StartTLS without pooling and aren't affected. Back-ported from
  upstream
  `keycloak/keycloak#50201 <https://github.com/keycloak/keycloak/issues/50201>`_.

Version 26.6.3-ucs1
===================

Released: 11. Jun 2026

* Fixed determination of account lock status during authentication.
  Login failures caused by locked accounts are now correctly identified when
  the account lock bit is set in ``krb5KDCFlags``, regardless of other flag values.

* The app updates to :program:`Keycloak` version 26.6.3:
  https://www.keycloak.org/docs/26.6.3/release_notes/

* This version fixes the following CVEs:

  * :uv:cve:`2026-4800`
  * :uv:cve:`2026-4874`
  * :uv:cve:`2026-37977`
  * :uv:cve:`2026-7500`
  * :uv:cve:`2026-42581`
  * :uv:cve:`2026-8922`
  * :uv:cve:`2026-8830`
  * :uv:cve:`2026-9088`
  * :uv:cve:`2026-9087`
  * :uv:cve:`2026-9802`
  * :uv:cve:`2026-9794`
  * :uv:cve:`2026-9791`
  * :uv:cve:`2026-0707`
  * :uv:cve:`2026-9801`
  * :uv:cve:`2026-9803`
  * :uv:cve:`2026-9704`
  * :uv:cve:`2026-9792`

Version 26.6.2-ucs1
===================

Released: 3. Jun 2026

* Fixed an issue where Let's Encrypt certificate renewal failed with a 403
  error because Apache denied access to the ACME challenge directory.

* Fixed an issue where the join script failed to copy the Keycloak database
  secret when the database runs on the same host and password-based SSH
  authentication is disabled.

* Fixed the join script to correctly register UMC SAML service providers for
  UCS nodes that belong to a different DNS zone than the primary domain.

* The app updates to :program:`Keycloak` version 26.6.2:
  https://www.keycloak.org/docs/26.6.2/release_notes/

* This version fixes the following CVEs:

  * :uv:cve:`2026-33871`
  * :uv:cve:`2026-33870`
  * :uv:cve:`2026-4628`
  * :uv:cve:`2026-37980`
  * :uv:cve:`2026-5588`
  * :uv:cve:`2026-6856`
  * :uv:cve:`2026-7307`
  * :uv:cve:`2026-7504`
  * :uv:cve:`2026-7571`
  * :uv:cve:`2026-7507`
  * :uv:cve:`2026-37982`
  * :uv:cve:`2026-37979`
  * :uv:cve:`2026-37978`
  * :uv:cve:`2026-4630`
  * :uv:cve:`2026-37981`


Version 26.6.1-ucs1
===================

Released: 22. Apr 2026

* The app updates to :program:`Keycloak` version 26.6.1:
  https://www.keycloak.org/docs/26.6.1/release_notes/

* The container base image has been updated to include the latest security updates.

* This version fixes the following CVEs:

  * :uv:cve:`2025-14083`
  * :uv:cve:`2026-1002`
  * :uv:cve:`2026-3429`
  * :uv:cve:`2026-3872`
  * :uv:cve:`2026-4282`
  * :uv:cve:`2026-4325`
  * :uv:cve:`2026-4366`
  * :uv:cve:`2026-4633`
  * :uv:cve:`2026-4634`
  * :uv:cve:`2026-4636`

Version 26.5.6-ucs2
===================

Released: 27. Mar 2026

* Version 26.5.6-ucs1 mistakenly contained an older Keycloak version.

* The app updates to :program:`Keycloak` version 26.5.6:
  https://www.keycloak.org/docs/26.5.6/release_notes.

* This version fixes the following CVEs:

  * :uv:cve:`2025-14082`
  * :uv:cve:`2025-14777`
  * :uv:cve:`2026-1035`
  * :uv:cve:`2026-1180`
  * :uv:cve:`2026-2366`
  * :uv:cve:`2026-3121`
  * :uv:cve:`2026-3190`
  * :uv:cve:`2026-3911`

Version 26.5.6-ucs1
===================

Released: 25. Mar 2026

* The app updates to :program:`Keycloak` version 26.5.6:
  https://www.keycloak.org/docs/26.5.6/release_notes

* This version fixes the following CVEs:

  * :uv:cve:`2025-14082`
  * :uv:cve:`2025-14777`
  * :uv:cve:`2026-1035`
  * :uv:cve:`2026-1180`
  * :uv:cve:`2026-2366`
  * :uv:cve:`2026-3121`
  * :uv:cve:`2026-3190`
  * :uv:cve:`2026-3911`

Version 26.5.5-ucs1
===================

Released: 10. Mar 2026

* The app updates to :program:`Keycloak` version 26.5.5:

  * https://www.keycloak.org/docs/26.5.5/release_notes
  * https://www.keycloak.org/2026/03/keycloak-2655-released

* This release of the :program:`Keycloak` app includes log level settings for
  JBoss Logging |SPI| audit events.

* This version fixes the following CVEs:

  * :uv:cve:`2026-2092`
  * :uv:cve:`2026-2603`
  * :uv:cve:`2026-3009`
  * :uv:cve:`2026-3047`

Version 26.5.4-ucs1
===================

Released: 2. Mar 2026

* The app updates to :program:`Keycloak` version 26.5.4:

  * https://www.keycloak.org/docs/26.5.4/release_notes
  * https://www.keycloak.org/2026/02/keycloak-2654-released

* This version fixes the following CVES:

  * :uv:cve:`2025-5416`
  * :uv:cve:`2026-0707`
  * :uv:cve:`2026-1190`
  * :uv:cve:`2026-2575`
  * :uv:cve:`2026-2733`


Version 26.5.3-ucs1
===================

Released: 11. Feb 2026

* The app updates to :program:`Keycloak` version 26.5.3:

  * https://www.keycloak.org/docs/26.5.3/release_notes
  * https://www.keycloak.org/2026/02/keycloak-2653-released

* This version fixes an issue where, in some environments, the Apache
  configuration used for Keycloak interfered with Let’s Encrypt certificate
  validation (ACME HTTP-01 challenges) by incorrectly redirecting required HTTP
  requests.

* This version fixes the following CVEs:

  * :uv:cve:`2025-14778`
  * :uv:cve:`2026-1486`
  * :uv:cve:`2026-1529`
  * :uv:cve:`2026-1609`

Version 26.5.2-ucs2
===================

Released: 30. Jan 2026

* The app updates to :program:`Keycloak` version 26.5.2:

  * https://www.keycloak.org/docs/26.5.2/release_notes
  * https://www.keycloak.org/2026/01/keycloak-2652-released

* This version fixes the following CVEs:

  * :uv:cve:`2025-14082`
  * :uv:cve:`2025-14559`
  * :uv:cve:`2025-66560`
  * :uv:cve:`2025-67735`


Version 26.4.7-ucs1
===================

Released: 10. Dec 2025

* The app updates to :program:`Keycloak` version 26.4.7:

  * https://www.keycloak.org/docs/26.4.7/release_notes
  * https://www.keycloak.org/2025/12/keycloak-2647-released

* This version fixes :uv:cve:`2025-13467`.


Version 26.4.4-ucs1
===================

Released: 18. Nov 2025

* The app updates to :program:`Keycloak` version 26.4.4:

  * https://www.keycloak.org/docs/26.4.4/release_notes
  * https://www.keycloak.org/2025/11/keycloak-2644-released

* This version fixes a bug where LDAP federated users with capital
  letters in their usernames experienced login problems.


Version 26.4.2-ucs1
===================

Released: 05. Nov 2025

* The app updates to :program:`Keycloak` version 26.4.2:

  * https://www.keycloak.org/docs/26.4.2/release_notes
  * https://www.keycloak.org/2025/10/keycloak-2642-released

* This version fixes the following CVEs:

  * :uv:cve:`2025-7962`
  * :uv:cve:`2025-11419`
  * :uv:cve:`2025-11429`
  * :uv:cve:`2025-48924`

Version 26.3.5-ucs1
===================

Released: 14. Oct 2025

* This version updates the ACL that control the access
  to the database password.

* The app updates to :program:`Keycloak` version 26.3.5:

  * https://www.keycloak.org/docs/26.3.5/release_notes
  * https://www.keycloak.org/2025/09/keycloak-2635-released

* This version fixes the following CVEs:

  * :uv:cve:`2025-58056`
  * :uv:cve:`2025-58057`

Version 26.3.3-ucs1
===================

Released: 15. Sep 2025

* The app updates to :program:`Keycloak` version 26.3.3
  (https://www.keycloak.org/docs/26.3.3/release_notes).
  (https://www.keycloak.org/2025/08/keycloak-2633-released).

* This version fixes :uv:cve:`2025-8419`.

Version 26.3.1-ucs1
===================

Released: 14. Aug 2025

* The app updates to :program:`Keycloak` version 26.3.1:

  * https://www.keycloak.org/docs/26.3.1/release_notes
  * https://www.keycloak.org/2025/07/keycloak-2631-released

* This version fixes the following CVEs:

  * :uv:cve:`2025-7365`
  * :uv:cve:`2025-7784`

Version 26.2.5-ucs1
===================

Released: 19. June 2025

* The app updates to :program:`Keycloak` version 26.2.5:

  * https://www.keycloak.org/docs/26.2.0/release_notes
  * https://www.keycloak.org/docs/26.2.5/release_notes

Version 26.1.4-ucs2
===================

Released: 08. May 2025

* This release of the :program:`Keycloak` app includes again the |SPI| extension for so
  called ad-hoc provisioning.

Version 26.1.4-ucs1
===================

Released: 22. April 2025

* The app updates to :program:`Keycloak` version 26.1.4.

* This version of Keycloak requires higher versions for the database backends:

  * At least version 12 for PostgreSQL.

  * At least version 10.0.4 for MariaDB.

* In the configuration for the LDAP federation Keycloak no longer allows
  ``connectionPooling=true`` together with ``startTLS=true``. The default in
  UCS is now ``connectionPooling=false`` and ``startTLS=true``.
