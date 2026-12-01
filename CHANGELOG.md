# Changelog 

## [0.2.0] 2026-12-01
### Changed
 - python: requires >=3.12,<4 (dropped 3.11); test matrix 3.12, 3.13, 3.14
 - deps: major: nzshm-common 0.10→0.11, nzshm-model 0.15→0.16, toshi-hazard-post 0.8→0.9

## [0.1.6] 2026-11-13
### Changed
 - deps: major: toshi-hazard-post 0.7.4→0.8.0 (minimum raised to 0.8.0; THPHazardLoader ported to new data API), pyarrow 24→26, argon2-cffi-bindings, backrefs, multidict, pillow, pymdown-extensions, smart-open, watchdog, wcmatch (incl. security fixes: multidict, pillow, soupsieve), filelock 3.29→4.2 (security fixes)
 - deps: minor upgrades (88 pkgs, incl. security fixes: anyio, certifi, graphql-core, jupyter-server, jupyterlab, mistune, mkdocs-material, pip, tornado, urllib3, uv, virtualenv); widened cartopy constraint to `<0.27.0`
 - deps: patch upgrades (35 pkgs, incl. security fixes: msgpack, nbconvert)
 - age cutoff: exempt nshm-toshi-client
 - removed safety dev dependency and `safety scan` from tox audit (pip-audit remains); unblocks filelock 4
 - toshi-hazard-post minimum version 0.7.4 to allow unregistered branches.
 - updated README.md

### Added
 - pyside6 to optional interactive dependency

## [0.1.5] 2026-07-16

### Changed
 - deps: patch (2 pkgs: matplotlib-inline, python-discovery), minor (numpy 2.0→2.4); skipped: safety-schemas (pinned by safety==3.8.1), pydantic-core/typer (pinned by toshi-hazard-post/safety); no major-bucket packages outstanding
 - deps: patch upgrades (22 pkgs, incl. security fixes: authlib, pip, soupsieve, tornado, uv)
 - deps: minor upgrades (60 pkgs, incl. security fixes: bleach, idna, jupyter-server, jupyterlab, mistune, msgpack, nltk, pillow, urllib3); widened cartopy constraint to `<0.26.0`
 - deps: major upgrades: mypy 1.20→2.2, numpy 1.26→2.0 (widened to `<3`), pandas 2.3→3.0 (widened to `<4`), toshi-hazard-post 0.7.1→0.7.3, numba/llvmlite (unblocked by numpy 2.x), cryptography (security fix GHSA-537c-gmf6-5ccf), lxml, pymdown-extensions (security fix GHSA-62q4-447f-wv8h), rpds-py, smart-open, tzdata
 - deps: matplotlib held at 3.10.9 and constrained to `<3.11.0` — 3.11 changes plot rendering enough to break image-comparison baselines

## [0.1.4] 2026-05-06

### Changed
 - Migrate from Poetry to uv; replace flake8/black/isort with ruff
 - hatch-vcs for versioning
 - gate releases requiring update to CHANGELOG
 - git hook requiring update to CHANGELOG

 ### Removed
 - bump2version

## [0.1.3] 2026-03-30

### Changed
 - latest toshi-hazard-store version
 - reinstated windows build in GHA test suite

## [0.1.2] 2026-03-27

### Changed
 - latest nzshm-common and nzshm-model versions
 - unpinned nzshm-common, nzshm-model, and toshi-hazard-store dependencies
 - updated setup.cfg to be compatible with latest tox

## [0.1.1] 2026-01-21

### Added
 - audit environment for tox

### Changed
 - update dependencies for new advisories

## [0.1.0] 2025-10-17

### Changed
 - Migrated pyproject.toml to PEP 508 as per poetry v2.2 docs.
 - Ensure CI/CD workflows use minimum install footprints

### Added
- Plotting functions for hazard maps.
- Plotting functions for disaggregations.
- Plotting functions for hazard curves and UHS.
- Load hazard grids (used for hazard maps) from DynamoDB version of toshi-hazard-store (to be deprecated).
- Load disaggregations from DynamoDB version of toshi-hazard-store (to be deprecated).
- Load disaggregations from OpenQuake csv output.
- Load hazard curves from DynamoDB version of toshi-hazard-store (to be deprecated).
- Load hazard curves from Arrow version of toshi-hazard-store.
- Load hazard curves from OpenQuake csv output.
- Create hazard curves from user-defined hazard model.