# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Consuming repositories reference a **moving major tag** such as `@v1`, which
advances with every backward-compatible change. This file is how you find out
what moved. See
[ADR-0006](docs/decisions/0006-version-with-moving-major-tags.md).

## [Unreleased]

## [1.7.0] - 2026-12-14

### Added

- `docs-zensical.yml` reusable workflow: builds a Zensical site with
  `build-zensical` and deploys it to GitHub Pages, the way `docs-pandoc.yml`
  does for Pandoc. Pull requests build but do not deploy. Using
  `build-zensical` and `deploy-site` alone uploads the site but never
  publishes it, because the deploy needs a job of its own.

### Fixed

- `deploy-site`’s description pointed at a `pages-deploy.yml` that does not
  exist. It now points at the deploy jobs in `docs-pandoc.yml` and
  `docs-zensical.yml`.
- The README’s “Building the pipeline yourself” example now includes the
  deploy job it needs to publish anything.

## [1.6.1] - 2026-11-20

### Changed

- `self-release.yml` and the example caller of `release.yml` offer `patch`,
  `minor`, and `major` as a menu instead of a text field.

## [1.6.0] - 2026-11-20

### Added

- `release.yml` reusable workflow: release a new version from one input,
  `major`, `minor`, `patch`, or a version such as `1.4.0`. It commits
  “Release X.Y.Z”, tags `vX.Y.Z`, and pushes both together, or opens a draft
  GitHub release with `draft-release`. With `major-tag`, it also moves the
  major tag, such as `v1`, to the release. Dry run by default.
- `self-release.yml`: this repository releases itself from
  **Actions → Release**, through `release.yml` with `major-tag` on.
- `prepare-release` action and `bin/prepare-release.sh`: set the new version
  in `pyproject.toml`, `setup.cfg`, `__version__`, `uv.lock`,
  `codemeta.json` (with `datePublished`), and `CITATION.cff` (with
  `date-released`), wherever they carry one, and turn the `[Unreleased]`
  section of `CHANGELOG.md` into the version’s section. Refuses files that
  disagree, a version not greater than the current one or the latest tag,
  and an empty `[Unreleased]`, and writes nothing unless every check passes.
- `test/test-prepare-release.sh` and `test/fixture-release`, run in CI and
  runnable locally, including under macOS’s bash 3.2.
- [ADR-0010](docs/decisions/0010-release-from-one-input.md), recording why a
  release is its own commit, made from one input.

## [1.5.0] - 2026-11-02

### Added

- `build-python-dist` action and `bin/build-python-dist.sh`: check that a
  Python package’s version in `pyproject.toml` or `setup.cfg` agrees with
  `__version__`, `codemeta.json`, `CITATION.cff`, and optionally the release
  tag; build the sdist and wheel with pinned `build`; run
  `twine check --strict`; and upload `dist/` as an artifact. It fails on an
  empty `dist/` and on built files whose version differs from the source’s.
- `python-tests.yml` reusable workflow: pytest across a list of Python
  versions, with inputs for the requirements file, pytest arguments, and extra
  environment variables such as `TZ`.
- A README section with a consumer’s `publish.yml`: the shared build job plus
  the repository’s own PyPI publish job.
- [ADR-0009](docs/decisions/0009-keep-pypi-publishing-in-the-calling-repository.md),
  recording why the PyPI upload stays in each repository: Trusted Publishing
  does not work from a reusable workflow, and `pypa/gh-action-pypi-publish` is
  unsupported in a composite action.

## [1.4.0] - 2026-09-10

### Removed

- `create-release`'s `notes-file` input, and `--notes-file` from
  `bin/create-release.sh`. Notes are written when the draft is published: the
  release editor is a real text area with a preview, in front of the draft
  being reviewed, and whoever passes notes in is the same person about to open
  it. Passing them in also means collecting them in a `workflow_dispatch`
  input, which is a single-line box showing barely a phrase.

  **Released as a minor by exception.** Removing an input is a major change by
  [ADR-0006](docs/decisions/0006-version-with-moving-major-tags.md). This
  input shipped in 1.3.0 earlier the same day, and the only consumer of the
  action is changing in lockstep to stop passing it, so no caller breaks. The
  exception holds while these actions are in heavy development and have no
  outside users; once they do, the rule applies as written.

## [1.3.0] - 2026-09-10

### Added

- `create-release` action and `bin/create-release.sh`: tag a commit and open a
  **draft** GitHub release with artifacts attached. Publishing stays a human
  act. It refuses to run if the tag or release already exists, and fails on an
  artifact that is missing or zero bytes.

### Changed

- `publish-to-s3`'s `dry-run` description now says "dry run". It described the
  behavior without naming it, so anyone scanning for the term — including in a
  `workflow_dispatch` checkbox, where GitHub shows only the description — did
  not find it.

## [1.2.0] - 2026-09-02

### Added

- The Pandoc theme's own CSS and JS now live here, in `pandoc/css` and
  `pandoc/js`, and are copied into every site `build-pandoc` builds. A
  published site serves them itself instead of fetching them from another
  project's CDN. See
  [ADR-0008](docs/decisions/0008-ship-the-themes-assets-with-the-site.md).
- `build-pandoc` inputs `extra-css` and `extra-js`: files a project ships with
  its site and loads *after* the theme's. For CSS that is enough to restyle
  anything the theme does, because later rules win, so no project needs a copy
  of a theme file.
- `build-pandoc` input `site-base`, the URL prefix those assets are served
  under. Defaults to `/<repo>/`; set it to `/` for a site at a domain root.

### Changed

- The shared template no longer fetches `site.css`, `code-blocks.css` or
  `copyToClipboard.js` by absolute URL. Those had made every documentation site
  depend on `CL-web-components` publishing to S3 and on
  `caltechlibrary.github.io` acting as an asset host; the S3 copies were
  thirteen months stale. `footer-global.js` and the Caltech Library logo keep
  their CDN URLs, because sites outside this build system embed them.
- **If you use the shared template and your site is served at a domain root,
  set `site-base: /`.** The default is `/<repo>/`, which is correct for a
  GitHub Pages project site. Left wrong, the theme's stylesheets 404 and the
  site loses its styling.
- Documented which repeated values in examples must match and which are
  coincidental: a build action's `output` and `deploy-site`'s `path` must be
  the same directory, while `prefix` and the path in `public-base-url` need
  not correspond.
- Documented that `public-base-url` is independent of `bucket` and `prefix`.
  A bucket name need not resemble the hostname in front of it, and a
  CloudFront behavior can serve a prefix under a different path; the only
  requirement is that the URL serves the same relative structure.

## [1.1.0] - 2026-09-01

### Added

- `publish-to-s3` action: uploads built assets to S3 and invalidates the
  matching CloudFront paths, authenticating with OIDC so no long-lived AWS
  keys are required. Replaces per-repository `publish_to_s3.bash` and
  `invalidate_cdn.bash` scripts.
- `public-base-url` input on `publish-to-s3`. The job summary links every
  published file, and after a real publish one of them is fetched to confirm
  it is readable — an object uploaded without an ACL its bucket requires
  otherwise succeeds and is silently unreadable. S3 website endpoints serve no
  directory listing, so the files have to be named individually.
- `CHANGELOG.md`, following
  [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and a release
  procedure in `CONTRIBUTING.md`.
- [ADR-0007](docs/decisions/0007-publish-without-destroying-what-you-did-not-create.md),
  recording why publishing touches only what it published: copy rather than
  sync with delete, no ACL by default, explicit content types, and invalidation
  scoped to the prefix. Each looks like an oversight to a reader assuming a
  dedicated bucket, and each is destructive if "corrected".

## [1.0.0] - 2026-08-31

### Added

- `build-pandoc`, `build-zensical` and `build-sphinx` actions, one per
  documentation generator. Only the build step differs between them; see
  [ADR-0003](docs/decisions/0003-one-build-action-per-generator.md).
- `index-site` action, building a Pagefind index over already-built HTML, so
  it works with any generator.
- `deploy-site` action, which refuses to publish a build containing no HTML or
  no `index.html` before uploading it as a Pages artifact.
- `docs-pandoc.yml` reusable workflow, wrapping the common build, index and
  deploy sequence.
- The shared Caltech Pandoc theme in `pandoc/`, overridable per project.
- Architecture decision records in `docs/decisions/`.

[Unreleased]: https://github.com/caltechlibrary/workflows/compare/v1.7.0...HEAD
[1.7.0]: https://github.com/caltechlibrary/workflows/compare/v1.6.1...v1.7.0
[1.6.1]: https://github.com/caltechlibrary/workflows/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/caltechlibrary/workflows/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/caltechlibrary/workflows/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/caltechlibrary/workflows/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/caltechlibrary/workflows/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/caltechlibrary/workflows/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/caltechlibrary/workflows/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/caltechlibrary/workflows/releases/tag/v1.0.0
