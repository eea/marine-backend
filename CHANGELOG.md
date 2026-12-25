# Changelog


## [6.1.7-9](https://github.com/eea/marine-backend/releases/tag/6.1.7-9) - 2026-12-25T02:01:30Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-5 ~ 6.1.7-6 

##### eeacms/plone-backend:[6.1.7-6](https://github.com/eea/plone-backend/releases/tag/6.1.7-6)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.7 ~ 1.8


## [6.1.7-8](https://github.com/eea/marine-backend/releases/tag/6.1.7-8) - 2026-12-23T19:49:02Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-4 ~ 6.1.7-5 

##### eeacms/plone-backend:[6.1.7-5](https://github.com/eea/plone-backend/releases/tag/6.1.7-5)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.4 ~ 1.5

* Fix: Replace ``pkg_resources`` with ``importlib.metadata`` in ``@system``
 endpoint for Python 3.13 / setuptools compatibility.
 [avoinea]
* Change: Bump ``betterleaks-action`` to ``v0.3.0``.
 [avoinea]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.5 ~ 9.0

* Breaking: Remove legacy captcha browser views and REST API endpoints and add
 upgrade step to clean up legacy captcha registry records.
 [jladage, avoinea]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.3 ~ 14.4

* Bug fix: working copies of folderish content get a complete "Initial
 version". Reverting a working copy to it no longer empties it and no longer
 makes Apply fail with "Unauthorized" - refs #311249
 [dobri1408]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 14.0 ~ 15.0

* Breaking: Move Flourish visualization browser views and FTI to ``eea.website.policy``.
  [jladage, avoinea]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.3 ~ 14.4

* Bug fix: working copies of folderish content get a complete "Initial
  version". Reverting a working copy to it no longer empties it and no longer
  makes Apply fail with "Unauthorized" - refs #311249
  [dobri1408]


## [6.1.7-7](https://github.com/eea/marine-backend/releases/tag/6.1.7-7) - 2026-12-23T02:34:05Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-3 ~ 6.1.7-4 

##### eeacms/plone-backend:[6.1.7-4](https://github.com/eea/plone-backend/releases/tag/6.1.7-4)
###### Internal

- ci(betterleaks): use the shared EEA action and add a weekly history audit - [valentinab25 - [`a936721`](https://github.com/eea/plone-backend/commit/a9367219cf93758c8e87a1cc483427b1724c104f)]

### Internal

- ci(betterleaks): use the shared EEA action and add a weekly history audit - [valentinab25 -  [`bcfcb8e`](https://github.com/eea/marine-backend/commit/bcfcb8e380c448f508647fcaae39c2d9af9d745d)]

## [6.1.7-6](https://github.com/eea/marine-backend/releases/tag/6.1.7-6) - 2026-12-22T19:33:37Z

### Internal

- chore: build and push amd64+arm64 images from Jenkins on one agent

One docker agent for the whole job, no Rancher 1 upgrade stage, and the
devel image (when DEVEL_IMAGE is set) pushed multi-arch as :latest.

The GitHub Actions arm64 image workflow is removed: Jenkins builds both architectures. - [valentinab25 -  [`fe9c5a3`](https://github.com/eea/marine-backend/commit/fe9c5a30f1ecaa819807b078b6c01f4f30129862)]

## [6.1.7-5](https://github.com/eea/marine-backend/releases/tag/6.1.7-5) - 2026-12-18T01:04:24Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 13.0 ~ 14.0

* Fix: Move the ``eea-dataconnector-virtual-ids`` ZCML feature into
  ``meta.zcml`` (included from ``configure.zcml``), reject non-dict/empty/
  multi-statement parsed SQL with ``ValueError`` across connector execution
  and distinct refresh, use unqualified column names on outer ``UNION``
  ``WHERE`` filters, and warn on undeclared stored filters during distinct
  refresh - refs #310349
  [eea]
* Fix: Match numeric cells against string candidates via canonical number text
  in ``queryfilter`` (and format integral floats as integers in
  ``distinct_column_values``), return empty results on CSV virtual pages when
  the pinned ID column is absent, wrap ``GROUP BY``/``HAVING`` and guard empty
  SQL in ``_build_distinct_sql``, apply stored non-ID filters during distinct
  value queries, log dropped pinned-ID overrides, omit upstream endpoint URLs
  from public ``BadGateway``/``GatewayTimeout`` messages, and declare the
  ``eea-dataconnector-virtual-ids`` ZCML feature - refs #310349
  [eea]
* Feature: Merge stored ``data_query`` presets with request filters on virtual
  containers and virtual pages (contexts with ``virtual_id_parameter``):
  ``@connector-data`` endpoints drop the container's ID default while keeping
  other stored presets, request filters add or replace by index except the
  pinned virtual ID on virtual pages, and page expansions keep all stored
  filters including the ID default. Note for IED: this changes stored-filter
  handling on the ``facility`` virtual container while leaving non-virtual
  connector pages unchanged - refs #310349
  [eea]
* Fix: Omit the empty ``data`` placeholder from unexpanded ``connector-data``
  component responses (return ``@id``, ``path``, and ``payload`` only) so
  ``volto-datablocks`` does not cache an empty result and suppress its own
  fetch - refs #310349
  [eea]
* Fix: Pin the virtual page's own ``virtual_id_parameter`` row in canonical
  ``data_query`` (dropping request filters for that index) for both Discodata
  and CSV/file providers so callers can add filters without replacing or
  removing the virtual ID - refs #310349
  [eea]
* Feature: Add public ``distinct_column_values`` helper in
  ``eea.api.dataconnector.adapter`` to fetch paged distinct column values from
  a connector's SQL reusing Discodata timeouts and circuit breakers -
  refs #310349
  [eea]
* Feature: Treat a virtual container's ``virtual_id_parameter`` as an
  implicitly declared parameter for SQL filtering and the ``@connector-data``
  cache key (with explicit ``table*param`` declarations winning), and require
  it on virtual pages while keeping it optional on the container itself -
  refs #310349
  [eea]
* Fix: Allow-list ``@connector-data`` request parameters per provider type
  (declared ``parameters``, ``p``, ``nrOfHits``, and conditional
  ``db_version`` for Discodata; CSV header columns, ``p``, and ``nrOfHits``
  for File/CSV) for execution, cache key, and echoed ``payload``, normalize
  the cache key independently of the echoed payload, and log a one-time
  warning per provider path and parameter name when a dropped Discodata name
  matches a result column - refs #310348
  [razvanMiu]
* Change: Discodata providers with no declared ``parameters`` no longer
  filter by URL or request-body names - refs #310348
  [razvanMiu]
* Change: An undeclared request name that matches a result column no longer
  filters rows - refs #310348
  [razvanMiu]
* Fix: Typed ``name:float`` filters now apply, and parameter names containing
  ``float`` are no longer mangled - refs #310348
  [razvanMiu]
* Fix: File/CSV providers now paginate from URL ``p`` and ``nrOfHits``
  parameters - refs #310348
  [razvanMiu]
* Change: The echoed ``payload`` omits names that are not allowed, except
  ``db_version`` which is always echoed (the client's valid value or
  ``latest``), as before this release. Until ``eea/volto-datablocks#167``
  ships, SSR preload misses (one extra POST per datablock, same backend cache
  entry, no extra Discodata load) for visitors whose URL carries an unallowed
  name and for blocks whose config form carries an undeclared name - refs
  #310348
  [razvanMiu]
* Change: ``extra_conditions`` is no longer accepted from requests (no
  released frontend sent it) - refs #310348
  [razvanMiu]
* Change: The connector's stored ``data_query`` (editor-saved filter) now also
  applies on the classic ``@@provided_data`` table and the
  ``@@download-provider-data`` xlsx export, so they match what the charts
  show - refs #310348
  [razvanMiu]
* Fix: ``db_version`` is accepted only as a single identifier token (letters,
  digits, underscore); non-string, repeated, and other invalid values no
  longer answer 500 and fall back to ``latest`` - refs #310348
  [razvanMiu]
* Fix: Discodata requests use a 5.0s connect and 30.0s read timeout, tuned by
  ``DISCODATA_CONNECT_TIMEOUT``, ``DISCODATA_READ_TIMEOUT`` and
  ``DISCODATA_TIMEOUT``; failures answer 502 and timeouts answer 504 instead
  of returning empty data - refs #310184
  [razvanMiu]
* Fix: A SQL error answered with ``{"errors": ...}`` is logged as a warning and
  cached as empty results - refs #310184
  [razvanMiu]
* Change: provider ``results`` is always an object keyed by column and ``{}``
  when empty - refs #310184
  [razvanMiu]
* Fix: Discodata transport failures and HTTP 5xx answers open a per-endpoint or
  per-statement circuit breaker for 15.0 seconds, tuned by
  ``DISCODATA_CIRCUIT_COOLDOWN`` (``0`` disables them), so one slow statement
  cannot exhaust every connector - refs #310184
  [razvanMiu]


## [6.1.7-4](https://github.com/eea/marine-backend/releases/tag/6.1.7-4) - 2026-12-17T01:29:11Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-2 ~ 6.1.7-3 

##### eeacms/plone-backend:[6.1.7-3](https://github.com/eea/plone-backend/releases/tag/6.1.7-3)
###### Internal

- chore: build and push amd64+arm64 images from Jenkins

Jenkins builds with buildx, tests the amd64 image, then pushes one
multi-arch tag (latest on master, the git tag on tags) reusing the
tested amd64 layers. The GitHub Actions arm64 workflow is removed. - [valentinab25 - [`141d9a2`](https://github.com/eea/plone-backend/commit/141d9a2b8273bce1ceb6ea222324c4a3176e05c1)]
- chore: drop QEMU install from Jenkinsfile, the agent registers it - [valentinab25 - [`63ad1a3`](https://github.com/eea/plone-backend/commit/63ad1a3a149ceb2ccc5f9503c808575405933b58)]


## [6.1.7-3](https://github.com/eea/marine-backend/releases/tag/6.1.7-3) - 2026-12-16T10:12:22Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.7-1 ~ 6.1.7-2 

##### eeacms/plone-backend:[6.1.7-2](https://github.com/eea/plone-backend/releases/tag/6.1.7-2)
###### Internal

- chore(docker): disable runtime zope.i18n .mo compilation for read-only rootfs (#15) - [Alin Voinea - [`292b5cc`](https://github.com/eea/plone-backend/commit/292b5ccf57fd36842edc2e52883dfade80b16452)]


## [6.1.7-1](https://github.com/eea/marine-backend/releases/tag/6.1.7-1) - 2026-12-15T16:43:39Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.6-3 ~ 6.1.7-1 

##### eeacms/plone-backend:[6.1.7-1](https://github.com/eea/plone-backend/releases/tag/6.1.7-1)
###### Plone

###### Upgrade 6.1.6 ~ 6.1.7 

* Plone [6.1.7](https://plone.org/download/releases/6.1.7)

###### Internal

- Upgrade Plone backend to 6.1.7

Base image plone/plone-backend:6.1.7, fixing the 20261215 security
advisories. Verified on the built image: Products.CMFPlone 6.1.7,
Products.CMFEditions 4.0.8, Products.CMFDiffTool 4.0.6, AccessControl 7.9.

Full container test suite: 11/11 passed on the built image. - [Alin Voinea - [`8be5647`](https://github.com/eea/plone-backend/commit/8be5647b877122a3cb9646e60c710f04e9b49546)]


## [6.1.6-6](https://github.com/eea/marine-backend/releases/tag/6.1.6-6) - 2026-12-15T14:50:43Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.6-2 ~ 6.1.6-3 

##### eeacms/plone-backend:[6.1.6-3](https://github.com/eea/plone-backend/releases/tag/6.1.6-3)
###### Internal

- ci(jenkins): build, test and push plone-backend image to Docker Hub from Jenkins

On master push eeacms/plone-backend:latest, on tag builds push the git tag,
only after the tests pass. - [valentinab25 - [`627f99c`](https://github.com/eea/plone-backend/commit/627f99c9670813c5c7da9e77f9cd34de414d2a02)]

### Dependency updates

#### Removed packages

##### [eea.api.visualizationutils](https://pypi.org/project/eea.api.visualizationutils/#changelog): 1.4

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 12.0

### Internal

- ci(jenkins): build, test and push marine-backend image to Docker Hub from Jenkins

On master push eeacms/marine-backend:latest, on tag builds push the git tag,
only after the tests pass. - [valentinab25 -  [`071970d`](https://github.com/eea/marine-backend/commit/071970da57f002895b3660fbd0872cec9bcdae56)]
- Change package references to Git URLs

Updated package references to use Git URLs for visualizationutils and wise.msfd. - [Laszlo Cseh -  [`cc14c0b`](https://github.com/eea/marine-backend/commit/cc14c0b9ef3725614e3f0ff35716b7ba889093b1)]

## [6.1.6-4](https://github.com/eea/marine-backend/releases/tag/6.1.6-4) - 2026-12-09T14:15:21Z

### Internal

- chore: add release_docker.yml - [Laszlo Cseh -  [`abd5179`](https://github.com/eea/marine-backend/commit/abd5179f402a0a2c21596c21ab94cae6df1e0bfb)]

## [6.1.6-3](https://github.com/eea/marine-backend/releases/tag/6.1.6-3) - 2026-11-12T00:52:41Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.6-1 ~ 6.1.6-2 

##### eeacms/plone-backend:[6.1.6-2](https://github.com/eea/plone-backend/releases/tag/6.1.6-2)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.2 ~ 14.3

* Change: Support composed image metadata and alt provenance in image blocks - refs #305021
 [razvanMiu]


## [6.1.6-1](https://github.com/eea/marine-backend/releases/tag/6.1.6-1) - 2026-11-10T20:22:30Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.5-1 ~ 6.1.6-1 

##### eeacms/plone-backend:[6.1.6-1](https://github.com/eea/plone-backend/releases/tag/6.1.6-1)
###### Plone

###### Upgrade 6.1.5 ~ 6.1.6 

* Plone [6.1.6](https://plone.org/download/releases/6.1.6)

###### Internal

- Upgrade Plone backend to 6.1.6

Base image plone/plone-backend:6.1.6, fixing the 20261110 remote code
execution advisory. Verified on the built image: Products.CMFPlone 6.1.6,
Products.CMFEditions 4.0.7, Products.MimetypesRegistry 3.0.2,
plone.batching 2.0.8, plone.restapi 9.15.8 -- the versions named in the
advisory -- plus AccessControl 7.3 -> 7.7 and RestrictedPython 8.3 -> 9.0,
whose guarded_sorted/guarded_tuple/guarded_bytes keep bytes/sorted/tuple/zip
available to restricted code.

No conflicts between constraints.txt and the 6.1.6 dist constraints.
Full container test suite: 11/11 passed on the built image.

Held back on purpose:
- collective.taxonomy==3.1.8dev1 (collective/collective.taxonomy#172 open) - [Alin Voinea - [`3134e39`](https://github.com/eea/plone-backend/commit/3134e39fd2f1e59a0f9b56c1f5484485cd619f50)]


## [6.1.5-1](https://github.com/eea/marine-backend/releases/tag/6.1.5-1) - 2026-10-30T11:56:43Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-24 ~ 6.1.5-1 

##### eeacms/plone-backend:[6.1.5-1](https://github.com/eea/plone-backend/releases/tag/6.1.5-1)
###### Plone

###### Upgrade 6.1.4 ~ 6.1.5 

* Plone [6.1.5](https://plone.org/download/releases/6.1.5)

###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.15 ~ 1.16

###### [dnspython](https://pypi.org/project/dnspython/#changelog): 2.8.0 ~ 2.9.1

###### [eventlet](https://pypi.org/project/eventlet/#changelog): 0.41.0 ~ 0.41.3

###### [greenlet](https://pypi.org/project/greenlet/#changelog): 3.5.0 ~ 3.5.6

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.5.0 ~ 3.6.0

###### [pyasn1](https://pypi.org/project/pyasn1/#changelog): 0.6.3 ~ 0.6.5

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.5 ~ 3.4.8

###### [requests-futures](https://pypi.org/project/requests-futures/#changelog): 1.0.2 ~ 1.1.0

###### [sentry-sdk](https://pypi.org/project/sentry-sdk/#changelog): 2.58.0 ~ 2.73.0

###### Internal

- Upgrade Plone backend to 6.1.5 (#14)

* Upgrade Plone backend to 6.1.5

Base image plone/plone-backend:6.1.5 (last maintenance release of the 6.1 series).

Drop the explicit Products.isurlinportal==3.1.0 install: Plone 6.1.5 already
ships 3.1.0 (verified on the built image), so the security fix from the
20260302 advisory now comes from the base image.

* Upgrade picked pins

Patch/minor bumps within the same major:
python-ldap 3.4.5 -> 3.4.8, collective.exportimport 1.15 -> 1.16,
amqp 5.3.1 -> 5.4.1, dnspython 2.8.0 -> 2.9.1, eventlet 0.41.0 -> 0.41.3,
greenlet 3.5.0 -> 3.5.6, ijson 3.5.0 -> 3.6.0, pyasn1 0.6.3 -> 0.6.5,
requests-futures 1.0.2 -> 1.1.0, sentry-sdk 2.58.0 -> 2.73.0.

Held back on purpose:
- elasticsearch 8.x / elastic-transport 8.x (9.x requires an ES 9 server)
- yafowil stack 4.x (must be upgraded together with pas.plugins.*)
- collective.taxonomy==3.1.8dev1 (collective/collective.taxonomy#172 still open) - [Alin Voinea - [`d2f7142`](https://github.com/eea/plone-backend/commit/d2f71424773f0fc57d1e42a25df7c26e4a40536b)]


## [6.1.4-55](https://github.com/eea/marine-backend/releases/tag/6.1.4-55) - 2026-10-30T01:01:38Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-23 ~ 6.1.4-24 

##### eeacms/plone-backend:[6.1.4-24](https://github.com/eea/plone-backend/releases/tag/6.1.4-24)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.1 ~ 14.2

* Feature: enrich serialized internal Image blocks with the permission-safe
 live Image title, lazily classify legacy alt provenance, and remove the
 transient title again during deserialization (issue #305021).
 [razvanMiu]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.1 ~ 14.2

* Feature: enrich serialized internal Image blocks with the permission-safe
  live Image title, lazily classify legacy alt provenance, and remove the
  transient title again during deserialization (issue #305021).
  [razvanMiu]


## [6.1.4-54](https://github.com/eea/marine-backend/releases/tag/6.1.4-54) - 2026-10-27T20:31:39Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 11.9 ~ 12.0


## [6.1.4-53](https://github.com/eea/marine-backend/releases/tag/6.1.4-53) - 2026-10-02T01:30:18Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-21 ~ 6.1.4-23 

##### eeacms/plone-backend:[6.1.4-23](https://github.com/eea/plone-backend/releases/tag/6.1.4-23)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 14.0 ~ 14.1

* Change: Add children sort_order and sort_on for given portal_types to sort
 [nileshgulia1]
##### eeacms/plone-backend:[6.1.4-22](https://github.com/eea/plone-backend/releases/tag/6.1.4-22)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.9 ~ 14.0

* Change: Revert to no subsite logo behavior, not needed 
 [tedw87]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.9 ~ 14.1

* Change: Add children sort_order and sort_on for given portal_types to sort
  [nileshgulia1]

* Change: Revert to no subsite logo behavior, not needed 
  [tedw87]


## [6.1.4-52](https://github.com/eea/marine-backend/releases/tag/6.1.4-52) - 2026-09-30T00:28:59Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-20 ~ 6.1.4-21 

##### eeacms/plone-backend:[6.1.4-21](https://github.com/eea/plone-backend/releases/tag/6.1.4-21)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.8 ~ 13.9

* Change: Release - Restore subsite expansion adapter for subsite_logo_main
 [tedw87]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.8 ~ 13.9

* Change: Release - Restore subsite expansion adapter for subsite_logo_main
  [tedw87]


## [6.1.4-51](https://github.com/eea/marine-backend/releases/tag/6.1.4-51) - 2026-09-26T23:56:40Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-19 ~ 6.1.4-20 

##### eeacms/plone-backend:[6.1.4-20](https://github.com/eea/plone-backend/releases/tag/6.1.4-20)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.7 ~ 13.8

* Change: Add Subsite Behaviour, Expose main logo setting in Subsite REST response
 [tedw87]
* Feature: Add support for sort_on and sort_order through portal_actions
 [nileshgulia1]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.7 ~ 13.8

* Change: Add Subsite Behaviour, Expose main logo setting in Subsite REST response
  [tedw87]
* Feature: Add support for sort_on and sort_order through portal_actions
  [nileshgulia1]


## [6.1.4-50](https://github.com/eea/marine-backend/releases/tag/6.1.4-50) - 2026-09-19T00:02:12Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-18 ~ 6.1.4-19 

##### eeacms/plone-backend:[6.1.4-19](https://github.com/eea/plone-backend/releases/tag/6.1.4-19)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.4 ~ 6.5

* Fix: Load Publication type values in listing block selection criteria.
 Include an upgrade step to enable vocabulary fetching on existing sites.
 [refs #305522]

### Dependency updates

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.4 ~ 6.5

* Fix: Load Publication type values in listing block selection criteria.
  Include an upgrade step to enable vocabulary fetching on existing sites.
  [refs #305522]


## [6.1.4-49](https://github.com/eea/marine-backend/releases/tag/6.1.4-49) - 2026-09-11T23:59:59Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 11.8 ~ 11.9


## [6.1.4-48](https://github.com/eea/marine-backend/releases/tag/6.1.4-48) - 2026-09-11T00:01:22Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 11.6 ~ 11.8


## [6.1.4-47](https://github.com/eea/marine-backend/releases/tag/6.1.4-47) - 2026-09-10T00:00:33Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 11.5 ~ 11.6


## [6.1.4-46](https://github.com/eea/marine-backend/releases/tag/6.1.4-46) - 2026-09-08T23:55:47Z

### Dependency updates

#### New packages

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 11.5


## [6.1.4-45](https://github.com/eea/marine-backend/releases/tag/6.1.4-45) - 2026-09-03T00:07:53Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 11.3 ~ 11.4


## [6.1.4-44](https://github.com/eea/marine-backend/releases/tag/6.1.4-44) - 2026-08-28T00:01:30Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 11.2 ~ 11.3


## [6.1.4-42](https://github.com/eea/marine-backend/releases/tag/6.1.4-42) - 2026-08-22T00:09:58Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 11.0 ~ 11.1


## [6.1.4-41](https://github.com/eea/marine-backend/releases/tag/6.1.4-41) - 2026-08-20T23:59:12Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-16 ~ 6.1.4-18 

##### eeacms/plone-backend:[6.1.4-18](https://github.com/eea/plone-backend/releases/tag/6.1.4-18)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.6 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
 and Memcached.
 [razvanMiu]
##### eeacms/plone-backend:[6.1.4-17](https://github.com/eea/plone-backend/releases/tag/6.1.4-17)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.4 ~ 13.6

* Change: Release Move @siblings endpoint from eea.restapi to eea.volto.policy (#123)
 [avoinea]

* Change: Own the global ``plone.memoize`` cache chooser and its Redis,
 Memcached, and RAM backends.
 [razvanMiu]

###### New packages

###### [redis](https://pypi.org/project/redis/#changelog): 8.1.0

###### Internal

- Add redis==8.1.0 - [Alin Voinea - [`b3f4401`](https://github.com/eea/plone-backend/commit/b3f4401bf365e811a648ceaadade2426eda60049)]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.9 ~ 13.0

* Fix: Invalidate memoized connector data when provider content changes; TTL
  continues to bound staleness of external data sources.
  [razvanMiu]
* Fix: normalize empty connector-data responses and validate virtual-page
  preload envelopes.
  [razvanMiu]
* Change: document connector payload as public SSR request identity metadata.
  [razvanMiu]
* Change: Move the global ``plone.memoize`` cache policy to
  ``eea.volto.policy``.
  [razvanMiu]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.4 ~ 13.7

* Fix: Apply ``CACHE_TTL`` consistently to the RAM fallback as well as Redis
  and Memcached.
  [razvanMiu]

* Change: Release Move @siblings endpoint from eea.restapi to eea.volto.policy (#123)
  [avoinea]

* Change: Own the global ``plone.memoize`` cache chooser and its Redis,
  Memcached, and RAM backends.
  [razvanMiu]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 10.9 ~ 11.0

#### Removed packages

##### [eea.restapi](https://pypi.org/project/eea.restapi/#changelog): 2.9

### Internal

- Update requirements by removing eea.restapi

Removed 'eea.restapi' from the requirements. - [Laszlo Cseh -  [`d1a2106`](https://github.com/eea/marine-backend/commit/d1a2106ac9fbe34d94246c9dba29bb4e07928b0b)]
- Remove eea.restapi from constraints.txt

Removed eea.restapi package from constraints. - [Laszlo Cseh -  [`c8e6007`](https://github.com/eea/marine-backend/commit/c8e6007166f792fa9ca04c134e661f5bd985b222)]

## [6.1.4-40](https://github.com/eea/marine-backend/releases/tag/6.1.4-40) - 2026-08-14T23:58:49Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 10.8 ~ 10.9


## [6.1.4-39](https://github.com/eea/marine-backend/releases/tag/6.1.4-39) - 2026-08-12T00:02:09Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 10.7 ~ 10.8


## [6.1.4-38](https://github.com/eea/marine-backend/releases/tag/6.1.4-38) - 2026-08-11T00:13:19Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 10.6 ~ 10.7


## [6.1.4-37](https://github.com/eea/marine-backend/releases/tag/6.1.4-37) - 2026-08-09T00:05:07Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-14 ~ 6.1.4-16 

##### eeacms/plone-backend:[6.1.4-16](https://github.com/eea/plone-backend/releases/tag/6.1.4-16)
###### Internal

- fix: arm64 image builds on github actions - [Alin Voinea - [`35cd2ff`](https://github.com/eea/plone-backend/commit/35cd2ff11bafcc6b19b5fb2425903f94acbee89b)]
##### eeacms/plone-backend:[6.1.4-15](https://github.com/eea/plone-backend/releases/tag/6.1.4-15)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.3 ~ 6.4

* Change: Release
 [dobri1408]

### Dependency updates

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.3 ~ 6.4

* Change: Release
  [dobri1408]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 10.4 ~ 10.6


## [6.1.4-36](https://github.com/eea/marine-backend/releases/tag/6.1.4-36) - 2026-08-07T00:04:49Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-13 ~ 6.1.4-14 

##### eeacms/plone-backend:[6.1.4-14](https://github.com/eea/plone-backend/releases/tag/6.1.4-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.3 ~ 13.4

* Fix: Override ``@@download`` view to return 404 instead of TypeError (500)
 when the content type has no primary file field.
 [avoinea - refs #306552]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.3 ~ 13.4

* Fix: Override ``@@download`` view to return 404 instead of TypeError (500)
  when the content type has no primary file field.
  [avoinea - refs #306552]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 10.3 ~ 10.4


## [6.1.4-32](https://github.com/eea/marine-backend/releases/tag/6.1.4-32) - 2026-07-24T00:07:45Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 9.9 ~ 10.0


## [6.1.4-31](https://github.com/eea/marine-backend/releases/tag/6.1.4-31) - 2026-07-22T00:03:44Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 9.8 ~ 9.9


## [6.1.4-27](https://github.com/eea/marine-backend/releases/tag/6.1.4-27) - 2026-07-15T00:41:34Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-11 ~ 6.1.4-12 

##### eeacms/plone-backend:[6.1.4-12](https://github.com/eea/plone-backend/releases/tag/6.1.4-12)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.1 ~ 6.2

* Change: Replace the generated Publication type taxonomy field with the
 dedicated ``publication_type`` behavior and migrate its catalog and
 search configuration.
 [dobri1408]

### Dependency updates

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.1 ~ 6.2

* Change: Replace the generated Publication type taxonomy field with the
  dedicated ``publication_type`` behavior and migrate its catalog and
  search configuration.
  [dobri1408]

### Internal

- fix: Add betterleaks github action - refs #304517 - [dobri1408 -  [`5f11b7d`](https://github.com/eea/marine-backend/commit/5f11b7d998fc8b763862322726fc2a7f1befebcb)]

## [6.1.4-26](https://github.com/eea/marine-backend/releases/tag/6.1.4-26) - 2026-07-14T01:22:07Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-10 ~ 6.1.4-11 

##### eeacms/plone-backend:[6.1.4-11](https://github.com/eea/plone-backend/releases/tag/6.1.4-11)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.3 ~ 1.4

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.6 ~ 1.7

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.4 ~ 3.5

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.7 ~ 1.8

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.0 ~ 6.1

* Feature: Add the Publication type taxonomy, search configuration,
 content-type behavior activation and CSV content migration report.
 [refs #305522]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 4.0 ~ 4.1

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.4 ~ 8.5

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.3 ~ 1.4

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.1 ~ 3.2

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.2 ~ 13.3

* Change: fix: SonarQube report - refs #305404
 [avoinea]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.5 ~ 1.6

* Change: fix: SonarQube report - refs #305404
 [avoinea]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.8 ~ 12.9

* Change: fix: SonarQube report - refs #305404
  [avoinea]

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 6.0 ~ 6.1

* Feature: Add the Publication type taxonomy, search configuration,
  content-type behavior activation and CSV content migration report.
  [refs #305522]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.4 ~ 2.5

* Change: fix: SonarQube report - refs #305404
  [avoinea]

##### [eea.progress.workflow](https://github.com/eea/eea.progress.workflow/releases): 3.2 ~ 3.3

* Change: fix: SonarQube report - refs #305404
  [avoinea]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.2 ~ 13.3

* Change: fix: SonarQube report - refs #305404
  [avoinea]


## [6.1.4-25](https://github.com/eea/marine-backend/releases/tag/6.1.4-25) - 2026-07-11T23:54:43Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-9 ~ 6.1.4-10 

##### eeacms/plone-backend:[6.1.4-10](https://github.com/eea/plone-backend/releases/tag/6.1.4-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.1 ~ 13.2

* Fix: Delegate to collective.exportimport's image serializers when one of its
 export markers is present on the request.
 [claudiaifrim - refs #304938]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.1 ~ 13.2

* Fix: Delegate to collective.exportimport's image serializers when one of its
  export markers is present on the request.
  [claudiaifrim - refs #304938]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 9.3 ~ 9.4


## [6.1.4-24](https://github.com/eea/marine-backend/releases/tag/6.1.4-24) - 2026-07-08T00:05:35Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-8 ~ 6.1.4-9 

##### eeacms/plone-backend:[6.1.4-9](https://github.com/eea/plone-backend/releases/tag/6.1.4-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.0 ~ 13.1

* Fix: Normalize internal backend URLs (e.g. backend:8080) saved in volto blocks
 by SSR to avoid broken links. Add unit tests for URL normalizer.
 [razvanMiu - refs #305419]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 13.0 ~ 13.1

* Fix: Normalize internal backend URLs (e.g. backend:8080) saved in volto blocks
  by SSR to avoid broken links. Add unit tests for URL normalizer.
  [razvanMiu - refs #305419]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 9.2 ~ 9.3


## [6.1.4-23](https://github.com/eea/marine-backend/releases/tag/6.1.4-23) - 2026-07-05T01:19:08Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-7 ~ 6.1.4-8 

##### eeacms/plone-backend:[6.1.4-8](https://github.com/eea/plone-backend/releases/tag/6.1.4-8)
###### Internal

- use postgres 14 - [valentinab25 - [`a94bc84`](https://github.com/eea/plone-backend/commit/a94bc84848c3928f235c3667030b8041a20a06be)]


## [6.1.4-21](https://github.com/eea/marine-backend/releases/tag/6.1.4-21) - 2026-06-25T23:57:18Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-6 ~ 6.1.4-7 

##### eeacms/plone-backend:[6.1.4-7](https://github.com/eea/plone-backend/releases/tag/6.1.4-7)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.5 ~ 6.0

* Feature: Add IGeoCoverageField marker interface on geo_coverage field
 for scoped serializer adapter registration in eea.volto.policy
 [avoinea - refs #296992]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 3.0 ~ 4.0

* Feature: Add grouped geographic coverage helper methos
 [tedw87 - refs #296992]
* Change: Drop Python 2.7 and Plone 4 support.
 [avoinea - refs #296992]
* Fix: Replace lossy latin-1 encoding with explicit PATH_SEPARATOR stripping
 in taxonomy value normalization
 [avoinea - refs #296992]
* Feature: Add RAM caching (plone.memoize) to geotags, biotags and country
 mappings taxonomy parsing
 [avoinea - refs #296992]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.7 ~ 13.0

* Feature: Scope geo_coverage serializer to IGeoCoverageField marker interface
 instead of all JSON fields. Add eea.geolocation as explicit dependency.
 [avoinea - refs #296992]
* Feature: Serialize grouped geographic coverage
 [tedw87 - refs #296992]

### Dependency updates

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.5 ~ 6.0

* Feature: Add IGeoCoverageField marker interface on geo_coverage field
  for scoped serializer adapter registration in eea.volto.policy
  [avoinea - refs #296992]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.7 ~ 13.0

* Feature: Scope geo_coverage serializer to IGeoCoverageField marker interface
  instead of all JSON fields. Add eea.geolocation as explicit dependency.
  [avoinea - refs #296992]
* Feature: Serialize grouped geographic coverage
  [tedw87 - refs #296992]


## [6.1.4-20](https://github.com/eea/marine-backend/releases/tag/6.1.4-20) - 2026-06-24T17:24:03Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 8.9 ~ 9.0


## [6.1.4-19](https://github.com/eea/marine-backend/releases/tag/6.1.4-19) - 2026-06-18T01:07:41Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-5 ~ 6.1.4-6 

##### eeacms/plone-backend:[6.1.4-6](https://github.com/eea/plone-backend/releases/tag/6.1.4-6)
###### Dependency updates

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.8 ~ 3.0

* New: Add EEA40 member states group (EEA38 + Ukraine + Moldova) to
 geotags taxonomy. Includes upgrade step for existing sites and
 updated VDEX profile for new installations.
 [avoinea - refs #304772]


## [6.1.4-14](https://github.com/eea/marine-backend/releases/tag/6.1.4-14) - 2026-06-10T00:11:20Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.7 ~ 12.8

* Fix: return 404 from ``@connector-data`` for content without a connector
  data provider instead of raising ``ValueError``
  [dobri1408]


## [6.1.4-13](https://github.com/eea/marine-backend/releases/tag/6.1.4-13) - 2026-06-04T10:10:20Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-4 ~ 6.1.4-5 

##### eeacms/plone-backend:[6.1.4-5](https://github.com/eea/plone-backend/releases/tag/6.1.4-5)
###### Internal

- Add zodbpack configuration for RelStorage - [dobri1408 - [`16651a2`](https://github.com/eea/plone-backend/commit/16651a2e6890173e965330b89f4540232c9febed)]
- Add zodbpack.conf to Dockerfile - [dobri1408 - [`1cdbfc6`](https://github.com/eea/plone-backend/commit/1cdbfc61b64b485227f3e2bb290b7c5d065da760)]


## [6.1.4-10](https://github.com/eea/marine-backend/releases/tag/6.1.4-10) - 2026-06-02T23:51:52Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 8.1 ~ 8.2


## [6.1.4-9](https://github.com/eea/marine-backend/releases/tag/6.1.4-9) - 2026-05-28T23:57:00Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 8.0 ~ 8.1


## [6.1.4-8](https://github.com/eea/marine-backend/releases/tag/6.1.4-8) - 2026-05-27T23:55:39Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-3 ~ 6.1.4-4 

##### eeacms/plone-backend:[6.1.4-4](https://github.com/eea/plone-backend/releases/tag/6.1.4-4)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
 [dobri1408]

### Dependency updates

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.3 ~ 2.4

* Change: Implement eea.genai.summary customization
  [razvanMiu]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.6 ~ 12.7

* Fix: Override Plone search RSS template to use feed item title property
  [dobri1408]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 7.9 ~ 8.0


## [6.1.4-7](https://github.com/eea/marine-backend/releases/tag/6.1.4-7) - 2026-05-22T00:30:58Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-2 ~ 6.1.4-3 

##### eeacms/plone-backend:[6.1.4-3](https://github.com/eea/plone-backend/releases/tag/6.1.4-3)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.4 ~ 12.6

* Fix: Restore Plone 5.2 / Plone 6 compatibility for Scripts/Styles viewlets
 (try scripts/styles modules, fall back to resource)
 [valipod]

* Fix: Point Scripts/Styles viewlets to their split modules (.scripts/.styles)
 [valipod]

###### Internal

- undo Release eea.volto.policy 12.5 - [valentinab25 - [`64cbda6`](https://github.com/eea/plone-backend/commit/64cbda678c004c2ed6a14b29fab9dc69b075d59f)]

### Dependency updates

##### [eea.progress.workflow](https://github.com/eea/eea.progress.workflow/releases): 3.1 ~ 3.2

* Change: Add integration tests for @workflow.progress REST API views
  [avoinea]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.4 ~ 12.6

* Fix: Restore Plone 5.2 / Plone 6 compatibility for Scripts/Styles viewlets
  (try scripts/styles modules, fall back to resource)
  [valipod]

* Fix: Point Scripts/Styles viewlets to their split modules (.scripts/.styles)
  [valipod]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 7.8 ~ 7.9


## [6.1.4-6](https://github.com/eea/marine-backend/releases/tag/6.1.4-6) - 2026-05-15T23:37:21Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 7.7 ~ 7.8


## [6.1.4-5](https://github.com/eea/marine-backend/releases/tag/6.1.4-5) - 2026-05-11T23:37:29Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 7.6 ~ 7.7


## [6.1.4-4](https://github.com/eea/marine-backend/releases/tag/6.1.4-4) - 2026-05-08T23:37:19Z

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.6 ~ 12.7

* Fix: list index out of range
  [avoinea - sentry #420262]


## [6.1.4-3](https://github.com/eea/marine-backend/releases/tag/6.1.4-3) - 2026-05-06T23:35:20Z

### Dependency updates

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 7.5 ~ 7.6


## [6.1.4-2](https://github.com/eea/marine-backend/releases/tag/6.1.4-2) - 2026-04-29T15:42:06Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.4-1 ~ 6.1.4-2 

##### eeacms/plone-backend:[6.1.4-2](https://github.com/eea/plone-backend/releases/tag/6.1.4-2)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.3 ~ 12.4

* Change: Cleanup printf - TeaserBlockSerializerBase._process_data called
 [avoinea]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.3 ~ 12.4

* Change: Cleanup printf - TeaserBlockSerializerBase._process_data called
  [avoinea]


## [6.1.4-1](https://github.com/eea/marine-backend/releases/tag/6.1.4-1) - 2026-04-29T09:11:30Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-21 ~ 6.1.4-1 

##### eeacms/plone-backend:[6.1.4-1](https://github.com/eea/plone-backend/releases/tag/6.1.4-1)
###### Plone

###### Upgrade 6.1.3 ~ 6.1.4 

* Plone [6.1.4](https://plone.org/download/releases/6.1.4)

###### Dependency updates

###### [eventlet](https://pypi.org/project/eventlet/#changelog): 0.40.3 ~ 0.41.0

###### [greenlet](https://pypi.org/project/greenlet/#changelog): 3.2.4 ~ 3.5.0

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0.post0 ~ 3.5.0

###### [odict](https://pypi.org/project/odict/#changelog): 1.9.0 ~ 2.0.0

###### [plumber](https://pypi.org/project/plumber/#changelog): 1.7 ~ 2.0.0

###### New packages

###### [authomatic](https://pypi.org/project/authomatic/#changelog): 1.3.0

###### [bda-cache](https://pypi.org/project/bda-cache/#changelog): 1.3.0

###### [hurry-filesize](https://pypi.org/project/hurry-filesize/#changelog): 0.9

###### [node-ext-ldap](https://pypi.org/project/node-ext-ldap/#changelog): 2.0.0

###### [node-ext-ugm](https://pypi.org/project/node-ext-ugm/#changelog): 2.0.0

###### [pyasn1](https://pypi.org/project/pyasn1/#changelog): 0.6.3

###### [pyyaml](https://pypi.org/project/pyyaml/#changelog): 6.0.3

###### [sentry-sdk](https://pypi.org/project/sentry-sdk/#changelog): 2.58.0

###### [yafowil-bootstrap](https://pypi.org/project/yafowil-bootstrap/#changelog): 2.0.0a2

###### [yafowil-plone](https://pypi.org/project/yafowil-plone/#changelog): 5.0.0

###### [yafowil-widget-array](https://pypi.org/project/yafowil-widget-array/#changelog): 1.8

###### [yafowil-widget-dict](https://pypi.org/project/yafowil-widget-dict/#changelog): 1.9

###### [yafowil-yaml](https://pypi.org/project/yafowil-yaml/#changelog): 2.1

###### [z3c-jbot](https://pypi.org/project/z3c-jbot/#changelog): 3.1

###### Removed packages

###### [Authomatic](https://pypi.org/project/Authomatic/#changelog): 1.3.0

###### [bda.cache](https://pypi.org/project/bda.cache/#changelog): 1.3.0

###### [five.globalrequest](https://pypi.org/project/five.globalrequest/#changelog): 99.1

###### [hurry.filesize](https://pypi.org/project/hurry.filesize/#changelog): 0.9

###### [node.ext.ldap](https://pypi.org/project/node.ext.ldap/#changelog): 1.2

###### [node.ext.ugm](https://pypi.org/project/node.ext.ugm/#changelog): 1.1

###### [plone.synchronize](https://pypi.org/project/plone.synchronize/#changelog): 1.0.4

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.45.0

###### [yafowil.bootstrap](https://pypi.org/project/yafowil.bootstrap/#changelog): 2.0.0a2

###### [yafowil.plone](https://pypi.org/project/yafowil.plone/#changelog): 5.0.0

###### [yafowil.widget.array](https://pypi.org/project/yafowil.widget.array/#changelog): 1.7

###### [yafowil.widget.dict](https://pypi.org/project/yafowil.widget.dict/#changelog): 1.8

###### [yafowil.yaml](https://pypi.org/project/yafowil.yaml/#changelog): 2.0

###### Internal

- Upgrade Plone backend to 6.1.4 (#13)

* Upgrade Plone backend to 6.1.4

* fix resolutionimpossible

* Upgrade picked pins

---------

Co-authored-by: Alin Voinea <contact@avoinea.com> - [Teodor Voicu - [`b931d07`](https://github.com/eea/plone-backend/commit/b931d07f32827423ddcd971d45579b8f931ccd77)]
- fix: tests - [Alin Voinea - [`29aa349`](https://github.com/eea/plone-backend/commit/29aa3491676062d1733d692dcd4c189aff5d37c0)]
- CHANGELOG.md - [valentinab25 - [`c956dcd`](https://github.com/eea/plone-backend/commit/c956dcdc2b2c4e16b7533164bca11c74cfa848f8)]
- chore: Fix calculate version, remove wrong docs - [valentinab25 - [`20d7419`](https://github.com/eea/plone-backend/commit/20d74190e6c9475c2529be39b1371e7b857d8979)]


## [6.1.3-25](https://github.com/eea/marine-backend/releases/tag/6.1.3-25) - 2026-04-22T00:30:04Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-20 ~ 6.1.3-21 

##### eeacms/plone-backend:[6.1.3-21](https://github.com/eea/plone-backend/releases/tag/6.1.3-21)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.2 ~ 12.3

* Change: Rename header settings control panel and add @layout-blocks-duplicates endpoint
 [razvanMiu]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.2 ~ 12.3

* Change: Rename header settings control panel and add @layout-blocks-duplicates endpoint
  [razvanMiu]


## [6.1.3-24](https://github.com/eea/marine-backend/releases/tag/6.1.3-24) - 2026-04-18T23:35:00Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-20 

##### eeacms/plone-backend:[6.1.3-20](https://github.com/eea/plone-backend/releases/tag/6.1.3-20)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.1 ~ 12.2

* Change: update default registry
 [razvanMiu]
##### eeacms/plone-backend:[6.1.3-19](https://github.com/eea/plone-backend/releases/tag/6.1.3-19)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.0 ~ 12.1

* Change: Change header defaults
 [razvanMiu]
##### eeacms/plone-backend:[6.1.3-18](https://github.com/eea/plone-backend/releases/tag/6.1.3-18)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.4 ~ 5.5

* Change: Add unit tests for seq_strip and tuplize functions
 [avoinea]
##### eeacms/plone-backend:[6.1.3-17](https://github.com/eea/plone-backend/releases/tag/6.1.3-17)
###### Dependency updates

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.3 ~ 3.4

* Change: Add unit tests for serializer blocks logic
 [avoinea]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.5 ~ 1.7

* Change: Add unit tests for isTrue function
 [avoinea]

* Change: Add unit tests for isTrue function
 [avoinea]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.7 ~ 2.8

* Change: feat: Add integration tests for @geolocation REST API views
 [avoinea]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.3 ~ 8.4

* Change: Add integration tests for captchakey and CaptchaVerify
 [avoinea]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.4 ~ 12.0
##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.5 ~ 12.6

* Change: Add unit tests for queryparser and queryfilter modules
  [avoinea]

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.4 ~ 5.5

* Change: Add unit tests for seq_strip and tuplize functions
  [avoinea]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.2 ~ 2.3

* Change: Add unit tests for utils, io_csv, and io_json modules
  [avoinea]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 12.2

* Change: update default registry
  [razvanMiu]

* Change: Change header defaults
  [razvanMiu]



* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.5

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]
- docs: fix Changelog - [valentinab25 -  [`0ce7734`](https://github.com/eea/marine-backend/commit/0ce7734b9761d1ef88538f24a2dad90817698b13)]

## [6.1.3-23](https://github.com/eea/marine-backend/releases/tag/6.1.3-23) - 2026-04-18T00:41:00Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-20 

##### eeacms/plone-backend:[6.1.3-20](https://github.com/eea/plone-backend/releases/tag/6.1.3-20)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.1 ~ 12.2

* Change: update default registry
 [razvanMiu]
##### eeacms/plone-backend:[6.1.3-19](https://github.com/eea/plone-backend/releases/tag/6.1.3-19)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.0 ~ 12.1

* Change: Change header defaults
 [razvanMiu]
##### eeacms/plone-backend:[6.1.3-18](https://github.com/eea/plone-backend/releases/tag/6.1.3-18)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.4 ~ 5.5

* Change: Add unit tests for seq_strip and tuplize functions
 [avoinea]
##### eeacms/plone-backend:[6.1.3-17](https://github.com/eea/plone-backend/releases/tag/6.1.3-17)
###### Dependency updates

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.3 ~ 3.4

* Change: Add unit tests for serializer blocks logic
 [avoinea]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.5 ~ 1.7

* Change: Add unit tests for isTrue function
 [avoinea]

* Change: Add unit tests for isTrue function
 [avoinea]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.7 ~ 2.8

* Change: feat: Add integration tests for @geolocation REST API views
 [avoinea]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.3 ~ 8.4

* Change: Add integration tests for captchakey and CaptchaVerify
 [avoinea]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.4 ~ 12.0
##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.5 ~ 12.6

* Change: Add unit tests for queryparser and queryfilter modules
  [avoinea]

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.4 ~ 5.5

* Change: Add unit tests for seq_strip and tuplize functions
  [avoinea]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.2 ~ 2.3

* Change: Add unit tests for utils, io_csv, and io_json modules
  [avoinea]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 12.2

* Change: update default registry
  [razvanMiu]

* Change: Change header defaults
  [razvanMiu]



* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.5

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]
- docs: fix Changelog - [valentinab25 -  [`0ce7734`](https://github.com/eea/marine-backend/commit/0ce7734b9761d1ef88538f24a2dad90817698b13)]

## [6.1.3-22](https://github.com/eea/marine-backend/releases/tag/6.1.3-22) - 2026-04-17T00:39:17Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-19 

##### eeacms/plone-backend:[6.1.3-19](https://github.com/eea/plone-backend/releases/tag/6.1.3-19)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 12.0 ~ 12.1

* Change: Change header defaults
 [razvanMiu]
##### eeacms/plone-backend:[6.1.3-18](https://github.com/eea/plone-backend/releases/tag/6.1.3-18)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.4 ~ 5.5

* Change: Add unit tests for seq_strip and tuplize functions
 [avoinea]
##### eeacms/plone-backend:[6.1.3-17](https://github.com/eea/plone-backend/releases/tag/6.1.3-17)
###### Dependency updates

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.3 ~ 3.4

* Change: Add unit tests for serializer blocks logic
 [avoinea]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.5 ~ 1.7

* Change: Add unit tests for isTrue function
 [avoinea]

* Change: Add unit tests for isTrue function
 [avoinea]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.7 ~ 2.8

* Change: feat: Add integration tests for @geolocation REST API views
 [avoinea]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.3 ~ 8.4

* Change: Add integration tests for captchakey and CaptchaVerify
 [avoinea]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.4 ~ 12.0
##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.5 ~ 12.6

* Change: Add unit tests for queryparser and queryfilter modules
  [avoinea]

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.4 ~ 5.5

* Change: Add unit tests for seq_strip and tuplize functions
  [avoinea]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.2 ~ 2.3

* Change: Add unit tests for utils, io_csv, and io_json modules
  [avoinea]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 12.1

* Change: Change header defaults
  [razvanMiu]



* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.5

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]
- docs: fix Changelog - [valentinab25 -  [`0ce7734`](https://github.com/eea/marine-backend/commit/0ce7734b9761d1ef88538f24a2dad90817698b13)]

## [6.1.3-21](https://github.com/eea/marine-backend/releases/tag/6.1.3-21) - 2026-04-16T00:39:06Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-18 

##### eeacms/plone-backend:[6.1.3-18](https://github.com/eea/plone-backend/releases/tag/6.1.3-18)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.4 ~ 5.5

* Change: Add unit tests for seq_strip and tuplize functions
 [avoinea]
##### eeacms/plone-backend:[6.1.3-17](https://github.com/eea/plone-backend/releases/tag/6.1.3-17)
###### Dependency updates

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.3 ~ 3.4

* Change: Add unit tests for serializer blocks logic
 [avoinea]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.5 ~ 1.7

* Change: Add unit tests for isTrue function
 [avoinea]

* Change: Add unit tests for isTrue function
 [avoinea]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.7 ~ 2.8

* Change: feat: Add integration tests for @geolocation REST API views
 [avoinea]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.3 ~ 8.4

* Change: Add integration tests for captchakey and CaptchaVerify
 [avoinea]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.4 ~ 12.0
##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.5 ~ 12.6

* Change: Add unit tests for queryparser and queryfilter modules
  [avoinea]

##### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.4 ~ 5.5

* Change: Add unit tests for seq_strip and tuplize functions
  [avoinea]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.2 ~ 2.3

* Change: Add unit tests for utils, io_csv, and io_json modules
  [avoinea]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 12.0



* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.5

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]
- docs: fix Changelog - [valentinab25 -  [`0ce7734`](https://github.com/eea/marine-backend/commit/0ce7734b9761d1ef88538f24a2dad90817698b13)]

## [6.1.3-20](https://github.com/eea/marine-backend/releases/tag/6.1.3-20) - 2026-04-15T00:38:28Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-17 

##### eeacms/plone-backend:[6.1.3-17](https://github.com/eea/plone-backend/releases/tag/6.1.3-17)
###### Dependency updates

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.3 ~ 3.4

* Change: Add unit tests for serializer blocks logic
 [avoinea]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.5 ~ 1.7

* Change: Add unit tests for isTrue function
 [avoinea]

* Change: Add unit tests for isTrue function
 [avoinea]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.7 ~ 2.8

* Change: feat: Add integration tests for @geolocation REST API views
 [avoinea]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.3 ~ 8.4

* Change: Add integration tests for captchakey and CaptchaVerify
 [avoinea]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.4 ~ 12.0
##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.api.dataconnector](https://github.com/eea/eea.api.dataconnector/releases): 12.5 ~ 12.6

* Change: Add unit tests for queryparser and queryfilter modules
  [avoinea]

##### [eea.plotly](https://github.com/eea/eea.plotly/releases): 2.2 ~ 2.3

* Change: Add unit tests for utils, io_csv, and io_json modules
  [avoinea]

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 12.0



* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.5

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-19](https://github.com/eea/marine-backend/releases/tag/6.1.3-19) - 2026-04-13T23:37:39Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.4

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-18](https://github.com/eea/marine-backend/releases/tag/6.1.3-18) - 2026-04-12T23:39:00Z


## [6.1.3-17](https://github.com/eea/marine-backend/releases/tag/6.1.3-17) - 2026-04-11T23:35:28Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.4

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-16](https://github.com/eea/marine-backend/releases/tag/6.1.3-16) - 2026-04-10T23:35:52Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.4

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-15](https://github.com/eea/marine-backend/releases/tag/6.1.3-15) - 2026-04-09T23:40:20Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.4

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-14](https://github.com/eea/marine-backend/releases/tag/6.1.3-14) - 2026-04-08T23:35:18Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.4

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-13](https://github.com/eea/marine-backend/releases/tag/6.1.3-13) - 2026-04-07T23:35:41Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.4

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-12](https://github.com/eea/marine-backend/releases/tag/6.1.3-12) - 2026-04-06T23:39:13Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.4

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-11](https://github.com/eea/marine-backend/releases/tag/6.1.3-11) - 2026-04-06T09:59:32Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.4

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-10](https://github.com/eea/marine-backend/releases/tag/6.1.3-10) - 2026-04-05T23:40:04Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.4

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-9](https://github.com/eea/marine-backend/releases/tag/6.1.3-9) - 2026-04-04T23:35:15Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.4

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-8](https://github.com/eea/marine-backend/releases/tag/6.1.3-8) - 2026-04-03T23:34:22Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.4

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-7](https://github.com/eea/marine-backend/releases/tag/6.1.3-7) - 2026-04-02T23:36:02Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.4

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-6](https://github.com/eea/marine-backend/releases/tag/6.1.3-6) - 2026-04-01T23:34:49Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.3

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-5](https://github.com/eea/marine-backend/releases/tag/6.1.3-5) - 2026-04-01T16:36:24Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.3

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-4](https://github.com/eea/marine-backend/releases/tag/6.1.3-4) - 2026-04-01T11:30:49Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.3

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]
- Use freshwater-marine tests - [valentinab25 -  [`4f52ba0`](https://github.com/eea/marine-backend/commit/4f52ba0974e8ffd942aaab5f2acb3b96b6edb755)]
- increase PLONE_TEST_SLEEP=10 in tests - [nileshgulia1 -  [`5635ef3`](https://github.com/eea/marine-backend/commit/5635ef3ea496b7ea8e05e78749082f4ec1394cf8)]
- fix(tests): set plone_test_retries to 20 - [nileshgulia1 -  [`05fbf65`](https://github.com/eea/marine-backend/commit/05fbf65706e2565454f0ddf654dd0f1a9e2b50d0)]
- move plone-site to bottom - [nileshgulia1 -  [`2369571`](https://github.com/eea/marine-backend/commit/2369571ab30e4d34d2fb4cdced7fd4f6ac00a103)]
- fix: tests plone-zeoclient - [nileshgulia1 -  [`bdcb9bf`](https://github.com/eea/marine-backend/commit/bdcb9bf8e2c7d43e0e50dca8d598006fa5dab3f1)]
- fix: plone-site test,the only one that fails - [nileshgulia1 -  [`173950a`](https://github.com/eea/marine-backend/commit/173950a03cf002f4f8cc7f8f29df6a2a1584cddf)]
- fix(tests): add more timeout to plone-site - [nileshgulia1 -  [`acdb592`](https://github.com/eea/marine-backend/commit/acdb592da2fb00ade5da54b20b284a8dbc868cd6)]

## [6.1.3-3](https://github.com/eea/marine-backend/releases/tag/6.1.3-3) - 2026-03-31T11:58:57Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

* Fix: Override titles on cards when target is selected
  [tedw87 - refs #298262]

##### [wise.msfd](https://pypi.org/project/wise.msfd/#changelog): 6.9 ~ 7.2

### Internal

- Update develop/Dockerfile - [laszlocseh -  [`01f8187`](https://github.com/eea/marine-backend/commit/01f8187a2a6bd1ef6946ea15494689f9385f8edb)]
- Merge branch 'master' into develop - [Claudia Ifrim -  [`044efc8`](https://github.com/eea/marine-backend/commit/044efc87f59e14758c5dea4cdafc1c302cdc0375)]
- Update Release script in Jenkinsfile - [Laszlo Cseh -  [`f9c944b`](https://github.com/eea/marine-backend/commit/f9c944bee9476ef625df196ffce67514842d5f46)]
- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
- chore: [JENKINSFILE] add automated nightly release pipeline - [valentinab25 -  [`66a2d5f`](https://github.com/eea/marine-backend/commit/66a2d5f109bd89f0ea3f8a60c9b00965fe7fc220)]

## [6.1.3-2](https://github.com/eea/marine-backend/releases/tag/6.1.3-2) - 2026-03-31T11:53:10Z

### Plone

#### Upgrade [eeacms/plone-backend](https://github.com/eea/plone-backend): 6.1.3-2 ~ 6.1.3-16 

##### eeacms/plone-backend:[6.1.3-16](https://github.com/eea/plone-backend/releases/tag/6.1.3-16)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
 [dobri1408]
##### eeacms/plone-backend:[6.1.3-15](https://github.com/eea/plone-backend/releases/tag/6.1.3-15)
###### Dependency updates

###### [collective.taxonomy](https://pypi.org/project/collective.taxonomy/#changelog): 3.1.7 ~ 3.1.8dev1

###### Internal

- Patch release collective.taxonomy 3.1.8dev1 - refs #285635 - [Alin Voinea - [`4b2a920`](https://github.com/eea/plone-backend/commit/4b2a9206481b84bf70fed0b9c830ce63ad35b78d)]
##### eeacms/plone-backend:[6.1.3-14](https://github.com/eea/plone-backend/releases/tag/6.1.3-14)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.2 ~ 11.3

* Fix: Override titles on cards when target is selected
 [tedw87 - refs #298262]
##### eeacms/plone-backend:[6.1.3-13](https://github.com/eea/plone-backend/releases/tag/6.1.3-13)
###### Dependency updates

###### [eea.coremetadata](https://github.com/eea/eea.coremetadata/releases): 5.3 ~ 5.4

* Bug fix: Lang support for taxonomies
 [dobri1408 - refs #282886]
##### eeacms/plone-backend:[6.1.3-12](https://github.com/eea/plone-backend/releases/tag/6.1.3-12)
###### Dependency updates

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.7
##### eeacms/plone-backend:[6.1.3-11](https://github.com/eea/plone-backend/releases/tag/6.1.3-11)
###### Dependency updates

###### Downgrades 

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.6 ~ 1.5

###### Internal

- Revert pas.plugins.eea to previous version - [Teodor - [`c6f89e2`](https://github.com/eea/plone-backend/commit/c6f89e2c0e0e8e71cf5250791c38f84f3cf54a6a)]
##### eeacms/plone-backend:[6.1.3-10](https://github.com/eea/plone-backend/releases/tag/6.1.3-10)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.1 ~ 11.2

* Fix: Index image scales with relative_path to context
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-9](https://github.com/eea/plone-backend/releases/tag/6.1.3-9)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.0 ~ 11.1

* Fix: Handle NoInteraction during inherited field lookup in indexing
 [avoinea - refs #295495]
##### eeacms/plone-backend:[6.1.3-8](https://github.com/eea/plone-backend/releases/tag/6.1.3-8)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 10.0 ~ 11.0

* Feature: Inheritable fields, for example inherit preview_image from parent if context doesn't have a preview_image
 [razvanMiu - refs #295495]
##### eeacms/plone-backend:[6.1.3-7](https://github.com/eea/plone-backend/releases/tag/6.1.3-7)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.3 ~ 10.0

###### What's Changed
* Advanced restricted block by @tedw87 in https://github.com/eea/eea.volto.policy/pull/88
* Release 10.0 by @avoinea in https://github.com/eea/eea.volto.policy/pull/89


**Full Changelog**: https://github.com/eea/eea.volto.policy/compare/9.3...10.0

###### Internal

- Release eea.volto.policy 10.0 - [Alin Voinea - [`505df34`](https://github.com/eea/plone-backend/commit/505df34459a3c50cf98ad63cdc4a6abe6f6c9c70)]
##### eeacms/plone-backend:[6.1.3-6](https://github.com/eea/plone-backend/releases/tag/6.1.3-6)
###### Dependency updates

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.2 ~ 9.3

* Fix: migration script to handle missing catalog entries for images
 [ichim-david refs #254622]

###### [pas.plugins.eea](https://pypi.org/project/pas.plugins.eea/#changelog): 1.5 ~ 1.6

###### Internal

- test: updated tests for 6.1.3 - refs #288125 - [Calin Vlad - [`e9884de`](https://github.com/eea/plone-backend/commit/e9884dec97f6ec1175052ca460927b0d01bff824)]
##### eeacms/plone-backend:[6.1.3-5](https://github.com/eea/plone-backend/releases/tag/6.1.3-5)
###### Dependency updates

###### [collective.exportimport](https://pypi.org/project/collective.exportimport/#changelog): 1.12 ~ 1.15

###### [pas.plugins.authomatic](https://pypi.org/project/pas.plugins.authomatic/#changelog): 2.0.0rc3 ~ 2.0.0

###### [pas.plugins.ldap](https://pypi.org/project/pas.plugins.ldap/#changelog): 1.8.3 ~ 1.8.4

###### [python-ldap](https://pypi.org/project/python-ldap/#changelog): 3.4.4 ~ 3.4.5

###### [sentry.sdk](https://pypi.org/project/sentry.sdk/#changelog): 2.42.1 ~ 2.45.0

###### Downgrades 

###### [ijson](https://pypi.org/project/ijson/#changelog): 3.4.0 ~ 3.4.0.post0

###### Removed packages

###### [PyYAML](https://pypi.org/project/PyYAML/#changelog): 6.0.2

###### [z3c.jbot](https://pypi.org/project/z3c.jbot/#changelog): 3.1

###### Internal

- Upgrade packages pins to the latest minor release - [Alin Voinea - [`515577d`](https://github.com/eea/plone-backend/commit/515577d355a2250e58d8f7765a9155106aad6c8b)]
- fix: Remove duplicate package pins - [Alin Voinea - [`24ea3ac`](https://github.com/eea/plone-backend/commit/24ea3acd606241cbc509278248ff2304f911adf0)]
##### eeacms/plone-backend:[6.1.3-4](https://github.com/eea/plone-backend/releases/tag/6.1.3-4)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.2 ~ 1.3

* Change: Release
 [avoinea]

###### [eea.api.glossary](https://pypi.org/project/eea.api.glossary/#changelog): 1.5 ~ 1.6

###### [eea.api.layout](https://github.com/eea/eea.api.layout/releases): 3.2 ~ 3.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.banner](https://github.com/eea/eea.banner/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.geolocation](https://github.com/eea/eea.geolocation/releases): 2.6 ~ 2.7

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.kitkat](https://github.com/eea/eea.kitkat/releases): 8.2 ~ 8.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.schema.slate](https://github.com/eea/eea.schema.slate/releases): 1.2 ~ 1.3

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.sentry](https://github.com/eea/eea.sentry/releases): 3.0 ~ 3.1

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 9.1 ~ 9.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### [eea.zotero](https://github.com/eea/eea.zotero/releases): 1.4 ~ 1.5

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

###### Internal

- fix: Plone upgrades steps from 6.0.15 to 6.1.3 - refs #288125 - [Alin Voinea - [`33ab97d`](https://github.com/eea/plone-backend/commit/33ab97d0ea7aa73347273e1f512e488efb27db37)]
##### eeacms/plone-backend:[6.1.3-3](https://github.com/eea/plone-backend/releases/tag/6.1.3-3)
###### Dependency updates

###### [eea.api.controlpanel](https://github.com/eea/eea.api.controlpanel/releases): 1.1 ~ 1.2

* Change: Replace Python linting to ruff
 [mihaidobrescu1111 = refs #286821]
* Change: Add plone6 tests
 [mihaidobrescu1111 = refs #293593]

### Dependency updates

##### [eea.volto.policy](https://github.com/eea/eea.volto.policy/releases): 11.3 ~ 11.4

* Change: (FIX): Fix 404 page when parent is private refs #284281
  [dobri1408]

### Internal

- Upgrade to Plone 6.1.3-16 - [Nilesh -  [`20491ef`](https://github.com/eea/marine-backend/commit/20491efaf61888050278474979d5656dff58f33f)]
- Merge branch 'master' into develop - [Nilesh -  [`71d7c4a`](https://github.com/eea/marine-backend/commit/71d7c4ace6c3f510f088be41f3680d696e0c861f)]
- Update calculate_next_release.sh - [valentinab25 -  [`d43f3fe`](https://github.com/eea/marine-backend/commit/d43f3fee4b6748a37359d7803076b178f5edae34)]
