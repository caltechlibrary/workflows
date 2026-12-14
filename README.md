# Caltech Library shared workflows

Reusable GitHub Actions workflows, the composite actions behind them, and the
shell scripts those actions run.

A repository **references** this logic rather than copying it. A fix made here
reaches every repository on its next run, and no file is ever written into your
working tree.

## The shape

Documentation generators disagree about a lot, but they all turn a source
directory into a directory of HTML. So the pipeline splits exactly there:

```
build (per generator)  →  index (optional)  →  deploy (shared)
```

Only the first step varies. That is what makes changing generators a contained
decision instead of a rewrite.

| Action | What it does |
| --- | --- |
| `build-pandoc` | Markdown → HTML with Pandoc and the shared Caltech theme |
| `build-zensical` | Markdown → HTML with [Zensical](https://zensical.org/) |
| `build-sphinx` | Sphinx, using the project's own documentation requirements |
| `index-site` | Pagefind search index over built HTML — works with any generator |
| `deploy-site` | Checks the build produced a real site, uploads it for Pages |
| `publish-to-s3` | Uploads built assets to S3 over OIDC and invalidates CloudFront |
| `create-release` | Tags a commit and opens a draft GitHub release with artifacts |
| `build-python-dist` | Checks a Python package’s versions agree, builds and checks its sdist and wheel |
| `prepare-release` | Sets a new version, or a major, minor, or patch bump, in every file that records one, and dates the changelog |

For documentation there are two reusable workflows that build and deploy in
one call: `docs-pandoc.yml` (see [Quick start](#quick-start)) and
`docs-zensical.yml` (see [Zensical](#zensical)).

For Python packages there is also `python-tests.yml`, a reusable workflow that
runs pytest across Python versions. See [Python packages](#python-packages).
And `release.yml` releases a new version from one input; see
[Releasing](#releasing).

Adding a generator means one new `build-*` action; nothing downstream changes.

## Quick start

Put your Markdown in `docs/`, then add `.github/workflows/docs.yml`:

```yaml
name: Docs

on:
  push:
    branches: [main]
  pull_request:

jobs:
  docs:
    uses: caltechlibrary/workflows/.github/workflows/docs-pandoc.yml@v1
    permissions:
      contents: read
      pages: write
      id-token: write
```

Then set **Settings → Pages → Source** to *GitHub Actions*. Nothing is
published until an admin does that.

`docs/README.md` becomes the site's `index.html`. Pull requests build the site
but do not deploy it.

### Inputs for `docs-pandoc.yml`

| Name | Default | What it does |
| --- | --- | --- |
| `docs-dir` | `docs` | Directory holding the Markdown sources |
| `extra-sources` | — | Markdown outside `docs-dir` to render too, one path or glob per line |
| `include` | — | Files or directories to copy into the site verbatim, one per line |
| `template` | shared theme | Pandoc template; point at a file in your repo to override |
| `lua-filters` | shared filters | One path per line. **Replaces** the defaults rather than adding to them |
| `site-base` | `/<repo>/` | URL prefix the site is served under. Set it to `/` for a domain root |
| `extra-css` | — | Stylesheets shipped and loaded **after** the theme's, one per line |
| `extra-js` | — | Scripts shipped and loaded after the theme's, one per line |
| `index-from` | `README` | Basename whose page becomes `index.html` |
| `pre-build` | — | Shell command to run before rendering, e.g. `deno task build` |
| `pagefind` | `true` | Build a Pagefind search index |
| `runs-on` | `ubuntu-latest` | Runner label |

## Building the pipeline yourself

The reusable workflow is a convenience. When you need control over the steps —
a toolchain to install first, a different generator, your own deploy target —
assemble the actions in your own job and keep everything you are not changing:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-node@v6          # whatever your build needs
      - run: npm run build

      - uses: caltechlibrary/workflows/.github/actions/build-zensical@v1
      - uses: caltechlibrary/workflows/.github/actions/deploy-site@v1

  # deploy-site only uploads the site. Publishing it takes a job of its own,
  # because actions/deploy-pages needs a job-level environment and
  # permissions, which a composite action cannot declare. Without this job
  # the build succeeds and nothing is ever published.
  deploy:
    needs: build
    if: github.event_name != 'pull_request'
    runs-on: ubuntu-latest
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v5
```

Dropping the shared workflow and writing your own job is a normal, supported
choice. It is better than growing an input for every special case until the
shared thing serves nobody well.

### Sphinx

`build-sphinx` installs from your project's own requirements file and builds
with `sphinx-build`. Dependencies stay yours — Sphinx is sensitive to extension
and theme versions, so nothing is pinned centrally:

```yaml
- uses: caltechlibrary/workflows/.github/actions/build-sphinx@v1
  with:
    requirements: requirements-dev.txt
    python-version: "3.11"
- uses: caltechlibrary/workflows/.github/actions/deploy-site@v1
```

Add the same `deploy` job as above to publish it.

Two things it does differently from the hand-written Sphinx workflows in the
org. `setup-python`'s built-in `cache: pip` replaces the upgrade-pip /
pip-cache-dir / `actions/cache` sequence those carry. And the build writes
straight to the output directory rather than `docs/_build/html`, so build
output never lands in the source tree.

If you are moving off `peaceiris/actions-gh-pages`, `deploy-site` puts you on
the Pages artifact flow and the `gh-pages` branch stops being needed.

### Zensical

For a Zensical site, `docs-zensical.yml` does the build and the deploy in one
call, the way `docs-pandoc.yml` does for Pandoc. Add
`.github/workflows/docs.yml`:

```yaml
name: Docs

on:
  push:
    branches: [main]
  pull_request:

jobs:
  docs:
    uses: caltechlibrary/workflows/.github/workflows/docs-zensical.yml@v1
    permissions:
      contents: read
      pages: write
      id-token: write
```

Then set **Settings → Pages → Source** to *GitHub Actions*. Pull requests build
the site but do not deploy it.

#### Inputs for `docs-zensical.yml`

| Name | Default | What it does |
| --- | --- | --- |
| `config` | auto | `zensical.toml` or `mkdocs.yml` |
| `site-dir` | `site` | Where Zensical writes the site; change only if your config overrides the default |
| `clean` | `true` | Clear the build cache first |
| `strict` | `false` | Abort the build on warnings |
| `zensical-version` | pinned by `build-zensical` | Raise deliberately; Zensical is pre-1.0 and ships every few days |
| `python-version` | `3.x` | Python used to install Zensical |
| `pre-build` | — | Shell command to run before building, e.g. `npm run build` |
| `runs-on` | `ubuntu-latest` | Runner label |

To assemble the steps yourself instead, see
[Building the pipeline yourself](#building-the-pipeline-yourself); remember the
`deploy` job.

`build-zensical` reads `zensical.toml` **or** `mkdocs.yml`, so a project coming
from MkDocs can point it at the config it already has. Zensical ships its own
search, so `index-site` is unnecessary.

The version is pinned by default, and you should raise it deliberately.
Zensical is pre-1.0 and releasing every few days; an unpinned install means
absorbing a release nobody chose.

Note that Zensical writes directory-style URLs — `second/index.html`, not
`second.html`. Links between pages differ from the Pandoc output, which matters
if you are migrating an existing site.

## Python packages

Two pieces: `python-tests.yml` runs a package’s tests, and `build-python-dist`
builds what gets uploaded to PyPI. The upload itself stays in your own
workflow, for reasons explained below.

### Tests

Add `.github/workflows/tests.yml`:

```yaml
name: Tests

on:
  push:
    branches: [main]
  pull_request:

jobs:
  tests:
    uses: caltechlibrary/workflows/.github/workflows/python-tests.yml@v1
    with:
      python-versions: '["3.11", "3.12", "3.13"]'
      requirements: requirements-dev.txt
      pytest-args: -v tests/
      env: |
        TZ=America/Los_Angeles
```

`python-versions` has no default. Which versions a package supports is the
package’s decision, and a shared default would go stale for every repository
at once.

`env` is for what a test suite assumes about its surroundings. Some suites in
the org assume US Pacific time, and pass on a laptop in California and fail on
a runner in UTC until `TZ` is set.

#### Inputs for `python-tests.yml`

| Name | Default | What it does |
| --- | --- | --- |
| `python-versions` | — | JSON list of versions, one job each (required) |
| `requirements` | — | Pip requirements file with the test dependencies. Must include pytest |
| `install-project` | `true` | Run `pip install -e .` after the requirements |
| `pytest-args` | — | Arguments for pytest, e.g. `-v --cov=mypkg tests/` |
| `env` | — | Extra environment variables, one `NAME=value` per line |
| `working-directory` | `.` | Directory holding the project |
| `runs-on` | `ubuntu-latest` | Runner label |

### Publishing to PyPI

Add `.github/workflows/publish.yml`:

```yaml
name: Publish to PyPI

on:
  release:
    types: [published]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false

      - uses: caltechlibrary/workflows/.github/actions/build-python-dist@v1
        with:
          tag: ${{ github.event_name == 'release' && github.event.release.tag_name || '' }}

  publish:
    if: github.event_name == 'release'
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: pypi
      url: https://pypi.org/project/mypkg/
    permissions:
      id-token: write
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: dist
          path: dist/

      - uses: pypa/gh-action-pypi-publish@release/v1
```

Publishing a GitHub release builds the package and uploads it to PyPI. Running
the workflow by hand (**Run workflow** on the Actions page) builds and checks it
without uploading anything, which is a way to find a problem before you tag.

The build fails before anything is uploaded if the version in `pyproject.toml`
(or `setup.cfg`) disagrees with `__version__`, `codemeta.json`,
`CITATION.cff`, or the release tag, or if `twine check --strict` rejects the
result.

Before the first release, register the repository as a
[trusted publisher](https://docs.pypi.org/trusted-publishers/) on the PyPI
project. **Three values there must match this file**: the repository, the
workflow filename (`publish.yml`), and the environment name (`pypi`). Rename
either here and the upload is refused. By contrast, the job names `build` and
`publish` are yours to choose; only `needs:` has to agree with them.

**The artifact name must match too.** `build-python-dist` uploads to an
artifact called `dist` by default and the publish job downloads `dist`. Change
`artifact-name` on one and change the download on the other.

#### Why the publish job is not shared

Everything else in this repository is shared, so the publish job looks like
something that should be. It cannot be:

- **Trusted Publishing does not work from a reusable workflow.** PyPI does not
  support it, and `pypa/gh-action-pypi-publish` says so in its README.
- **`pypa/gh-action-pypi-publish` is unsupported inside a composite action.**
  Its README asks for the upload to run in a job of its own, so that the one
  job able to mint an OIDC token runs nothing but the upload.
- **The alternative is an API token** stored in every repository, which is
  what Trusted Publishing exists to remove.

So the checks and the build — the part worth sharing, and the part that fails
quietly when copied — are shared, and the fifteen lines that hold the
credential stay with the repository that owns the PyPI project. See
[ADR-0009](docs/decisions/0009-keep-pypi-publishing-in-the-calling-repository.md).

## Releasing

`release.yml` releases a new version from one input: `major`, `minor`,
`patch`, or a version such as `1.4.0`. It sets that version in every file
that records one, turns the changelog’s `[Unreleased]` section into the
version’s section, commits that as “Release X.Y.Z”, tags it `vX.Y.Z`, and
pushes the commit and the tag together.

Add `.github/workflows/release.yml`:

```yaml
name: Release
run-name: Release ${{ inputs.bump }}${{ inputs.dry-run && ' (dry run)' || '' }}

on:
  workflow_dispatch:
    inputs:
      bump:
        description: "patch: fixes / minor: new features / major: breaking changes"
        type: choice
        options: [patch, minor, major]
        default: patch
        required: true
      dry-run:
        description: Dry run. Show the changes, and push nothing.
        type: boolean
        default: true

permissions:
  contents: read

jobs:
  release:
    uses: caltechlibrary/workflows/.github/workflows/release.yml@v1
    permissions:
      contents: write
    with:
      version: ${{ inputs.bump }}
      dry-run: ${{ inputs.dry-run }}
```

Then release from **Actions → Release → Run workflow** on the default branch,
picking `patch`, `minor`, or `major` from the menu. The `version` input of
`release.yml` also takes a version such as `1.4.0`; to release one, make the
caller’s input `type: string` instead of `type: choice`. (A reusable
workflow’s own inputs can’t be choices, so the menu belongs in the caller.)
A dry run, the default, shows the diff and the release notes in the job
summary and pushes nothing.

Between releases, add entries under `## [Unreleased]` in `CHANGELOG.md` as
you go ([Keep a Changelog](https://keepachangelog.com/en/1.1.0/)). A release
with nothing there is refused, so the changelog can’t fall behind the tags.

These files are updated wherever they carry a version, and skipped where
they don’t:

| File | What changes |
| --- | --- |
| `CHANGELOG.md` | `[Unreleased]` becomes `## [X.Y.Z] - DATE` under a new, empty `[Unreleased]`; the compare links at the bottom are updated if present. Required |
| `pyproject.toml` | `[project]` `version`, when it is a literal |
| `setup.cfg` | `[metadata]` `version`, when it is a literal |
| `__init__.py` | `__version__` in `<package>/` or `src/<package>/` |
| `uv.lock` | the project’s own `[[package]]` `version` |
| `codemeta.json` | `version`, and `datePublished`, added if absent |
| `CITATION.cff` | `version` and `date-released` |

The current version is read from those files, which must agree, and the new
one must be greater than it and than every existing `vX.Y.Z` tag. The date is
today in Pasadena; set `timezone` to change that.

#### Inputs for `release.yml`

| Name | Default | What it does |
| --- | --- | --- |
| `version` | — | `major`, `minor`, `patch`, or a version such as `1.4.0` (required) |
| `dry-run` | `true` | Show the changes and the release notes, and push nothing |
| `draft-release` | `false` | Open a draft GitHub release, with the changelog section as its notes, instead of pushing the tag. Publishing the draft creates the tag |
| `major-tag` | `false` | Also move the major tag, such as `v1`, to the release, creating it for a new major version. Not with `draft-release` |
| `timezone` | `America/Los_Angeles` | Time zone that decides the release date |
| `runs-on` | `ubuntu-latest` | Runner label |

And one optional secret, `token`, to push with in place of the workflow’s own.

**A repository that consumers reference by major tag**, as they reference
this one at `@v1`, sets `major-tag: true`, and each release moves that tag to
itself. This repository releases itself that way, with `self-release.yml`.

**A protected default branch** has to let the workflow push to it, or be given
a `token` that can.

**A tag pushed with the workflow’s own token starts no other workflows.**
GitHub doesn’t run workflows for events caused by `GITHUB_TOKEN`. A
repository that builds or publishes on a new tag needs `draft-release` (a
person publishing the draft is an ordinary event) or a `token` from a
GitHub App. PyPI publishing on `release: published`, as in
[Publishing to PyPI](#publishing-to-pypi), works with `draft-release`.

Releasing is a separate commit from the changes it releases; see
[ADR-0010](docs/decisions/0010-release-from-one-input.md).

## Action reference

Every build action writes a directory of static HTML to `output` with an
`index.html` at its root. That is the only thing the rest of the pipeline
depends on, which is why swapping generators is a one-action change.

**A build action's `output` and `deploy-site`'s `path` must be the same
directory.** Both default to `_site`, so the coupling is invisible until you
change one — change the other too. By contrast, `prefix` and the path in
`public-base-url` need not correspond at all; they match in some deployments by
coincidence.

### `build-pandoc`

| Input | Default | |
| --- | --- | --- |
| `docs-dir` | `docs` | Markdown sources |
| `output` | `_site` | Where the site is written |
| `extra-sources` | — | Markdown outside `docs-dir`, one path or glob per line |
| `include` | — | Files or directories copied in verbatim, one per line |
| `template` | shared theme | Pandoc template; point at your own file to override |
| `lua-filters` | shared filters | One per line. **Replaces** the defaults |
| `site-base` | `/<repo>/` | URL prefix the site is served under. Set it to `/` for a domain root |
| `extra-css` | — | Stylesheets shipped and loaded **after** the theme's, one per line |
| `extra-js` | — | Scripts shipped and loaded after the theme's, one per line |
| `index-from` | `README` | Basename that becomes `index.html` |
| `search` | `false` | Add a Search item to the nav — set it when you also run `index-site` |
| `project` | repository name | Shown in the page title |
| `repo-url` | this repository | Link in the theme's nav |
| `pandoc-version` | `3.8.2.1` | Pinned so a Pandoc release cannot change published output |

#### Customizing the theme

The theme's stylesheets and scripts live in `pandoc/css` and `pandoc/js` here,
and are copied into every site this action builds. A published site serves them
itself; it does not fetch them from anywhere else. Updating them for everyone is
a change here plus a move of `v1`.

To change how a site looks, **add** rather than replace:

```yaml
- uses: caltechlibrary/workflows/.github/actions/build-pandoc@v1
  with:
    extra-css: pandoc/css/my-project.css
```

Your file ships alongside the theme's and loads after them, so a rule in it
beats the theme's rule for the same selector. That is enough to restyle
anything the theme does without copying a theme file into your repository —
and a copy you do not have is a copy that cannot fall behind.

Naming your file the same as a theme file replaces it instead. That works,
but it is a fork; prefer a new name.

`site-base` prefixes the URLs of both. It defaults to `/<repo>/`, where GitHub
Pages puts a project site. A site served at a domain root sets `site-base: /`.
Running `bin/build-pandoc.sh` by hand with no `--site-base` emits relative URLs,
so the output opens correctly straight from disk.

For a page structure the theme does not offer, `template` still points Pandoc at
your own file. That opts you out of future changes to the shared template, which
is the trade you are making.

### `build-zensical`

| Input | Default | |
| --- | --- | --- |
| `output` | `_site` | Where the site ends up |
| `site-dir` | `site` | Where Zensical writes it; change only if your config overrides the default |
| `config` | auto | `zensical.toml` or `mkdocs.yml` |
| `clean` | `true` | Clear the build cache first |
| `strict` | `false` | Abort on warnings |
| `zensical-version` | pinned | Raise deliberately; Zensical is pre-1.0 and ships every few days |
| `python-version` | `3.x` | Python used to install it |

### `build-sphinx`

| Input | Default | |
| --- | --- | --- |
| `docs-dir` | `docs` | Directory holding `conf.py` |
| `output` | `_site` | Where the site is written |
| `requirements` | — | Pip requirements file with your documentation dependencies |
| `packages` | — | Extra pip packages, one per line, if you have no requirements file |
| `python-version` | `3.12` | Pin it — Sphinx extensions drop old versions without ceremony |
| `builder` | `html` | Sphinx builder |
| `strict` | `false` | Treat warnings as errors (`-W`) |

Set `requirements` or `packages`; the action fails early if neither is given,
rather than at `sphinx-build` with a confusing error.

### `index-site`

| Input | Default | |
| --- | --- | --- |
| `site` | `_site` | The built site to index |
| `exclude-selectors` | `nav`, `header`, `footer` | CSS kept out of the index, one per line |
| `pagefind-version` | `1.5.2` | Pinned |

Skip this for generators with their own search.

### `publish-to-s3`

Authenticates with OIDC, so no long-lived AWS keys exist anywhere. The calling
job must declare `permissions: id-token: write` — a composite action cannot.

The role's trust policy has to name the **calling repository's** subject claim.
That claim is repo-specific, so a role that works for one repository will not
work for another until an entry is added.

| Input | Default | |
| --- | --- | --- |
| `role-to-assume` | — | ARN of the role to assume via OIDC |
| `aws-region` | `us-west-2` | |
| `bucket` | — | S3 bucket name |
| `prefix` | — | Key prefix within the bucket. Leave empty to publish to the bucket root |
| `sources` | `dist`, `css` | Directories to upload, one per line. `dist` uploads to the prefix root |
| `distribution-id` | — | CloudFront distribution to invalidate; omit to skip |
| `acl` | `none` | AWS recommends ACLs disabled. Set to `public-read` for a legacy bucket with no policy |
| `public-base-url` | — | Public URL serving the published objects. When set, the summary links every published file and one is fetched afterwards to confirm it is readable |
| `dry-run` | `false` | Dry run. Show what would be uploaded and invalidated, and change nothing |

Run it with `dry-run: true` first. It refuses to publish an empty or missing
source directory, because a build that "succeeds" into nothing would otherwise
leave the CDN serving stale objects with no signal.

Content types are set explicitly per extension rather than left to the CLI's
guess, which omits the charset and can differ between CLI versions — otherwise
what the CDN serves could change for files nobody edited.

`public-base-url` is given whole rather than built from `bucket` and `prefix`,
because neither determines it. A bucket name need not resemble the hostname in
front of it, and a CloudFront behavior or function can serve a prefix under a
different path. The only requirement is that the URL serves the same relative
structure the prefix does — `prefix: assets` published to a distribution that
maps `/static/*` to it would set `public-base-url` ending in `/static/`.

The `acl` default follows AWS's recommendation: ACLs disabled, access granted
by bucket policy. A bucket still in legacy `ObjectWriter` mode with no policy
needs `acl: public-read` — without it, objects upload successfully and are
unreadable. Setting `public-base-url` catches that: after a real publish one
file is fetched, and a 403 fails the job.

With no `prefix`, files go to the bucket root and the invalidation covers the
whole distribution — correct when the bucket belongs to one project, wrong when
it is shared. The script says so when it happens.

S3 website endpoints serve no directory listing — a URL ending in `/` returns
404 rather than an index — so the summary names each published file instead of
linking a parent directory. Set `public-base-url` to turn those into links.

It uses `aws s3 cp`, **not `sync --delete`**. Buckets often hold objects the
publishing repository does not manage, and a delete-enabled sync would remove
them with nothing to put them back. See
[ADR-0007](docs/decisions/0007-publish-without-destroying-what-you-did-not-create.md).

### `deploy-site`

| Input | Default | |
| --- | --- | --- |
| `path` | `_site` | The built site |
| `require-index` | `true` | Fail if there is no `index.html` at the root |

It refuses to publish a build with no HTML, or no index page. A generator that
"succeeds" into an empty directory would otherwise deploy a 404 over a working
site.

The deploy itself is not in this action: `actions/deploy-pages` needs a
job-level `environment:`, which a composite action cannot declare. Put it in
your own deploy job, or use a `docs-*.yml` reusable workflow.

### `build-python-dist`

| Input | Default | |
| --- | --- | --- |
| `project-dir` | `.` | Directory holding `pyproject.toml` or `setup.cfg`. `dist/` is written inside it |
| `tag` | — | Release tag the version must match, `v1.2.3` or `1.2.3`. Empty skips the check |
| `init-file` | found from the package name | File holding `__version__`, relative to `project-dir` |
| `python-version` | `3.12` | Python used to build |
| `artifact-name` | `dist` | Artifact holding the sdist and wheel. Your publish job must download the same name |

The version is read from `pyproject.toml`’s `[project]` table, or from
`setup.cfg`’s `[metadata]` section when `pyproject.toml` has none. Each of
these that exists must agree with it:

- `__version__` in `<package>/__init__.py` or `src/<package>/__init__.py`
- `"version"` in `codemeta.json` (trailing commas are tolerated)
- `version:` in `CITATION.cff`
- `setup.cfg`, when the version came from `pyproject.toml`
- the release tag, when `tag` is set

A file that is absent, or holds no literal version, is listed in the log as not
checked rather than failing the build. A version that is entirely dynamic —
computed by the build backend — fails, because there is nothing to compare
before building.

After building, the version in the built filenames is compared too, which
catches a build backend that took its version from somewhere else. `build` and
`twine` are pinned in the action. Stale sdists and wheels in `dist/` are
removed first, so an earlier version cannot ride along to PyPI.

### `create-release`

| Input | Default | |
| --- | --- | --- |
| `tag` | — | Tag to create, e.g. `v1.2.3` (required) |
| `title` | the tag | Release title |
| `target` | `HEAD` | Commit to tag |
| `artifacts` | — | Files to attach, one path per line |
| `generate-notes` | `true` | Include GitHub's commit-derived notes |
| `dry-run` | `false` | Dry run. Show what would be created, and change nothing |
| `token` | `github.token` | Token `gh` authenticates with |

**Always a draft.** Publishing stays a human act: someone reads the notes,
checks the artifacts, and presses the button. Nothing here publishes, and
nothing here decides a version — the caller has already bumped whatever holds
it and committed that.

**Notes are written when the draft is published.** The draft opens with
GitHub's generated commit list; whoever publishes it adds prose above that in
the release editor.

`target` matters when the release follows a metadata regeneration. Tag the
commit that has the regenerated files, not the one that only bumped the
version, or the archive ships metadata describing the previous release.

It refuses to run if the tag or the release already exists, and it fails on an
artifact that is missing or zero bytes — a release whose files are empty looks
fine until someone downloads one.

### `prepare-release`

| Input | Default | |
| --- | --- | --- |
| `version` | — | `major`, `minor`, or `patch`, or a version such as `1.4.0` (required) |
| `project-dir` | `.` | Directory holding the project |
| `date` | today in `timezone` | Release date, `YYYY-MM-DD` |
| `timezone` | `America/Los_Angeles` | Time zone that decides today’s date |
| `notes-file` | — | Also write the new changelog section’s body here, for release notes |

Outputs `previous`, `version`, and `tag`. It edits the working tree and
nothing else, so a job can run it, look at `git diff`, and decide what to
commit. Nothing is written unless every check passes. See
[Releasing](#releasing) for the files it updates and the checks it makes.

## Adding a generator

One new action; nothing downstream changes. The contract every builder
satisfies is short, and the three existing ones are deliberately different from
each other so there is a close model to copy. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## Running it on your own machine

The actions are thin wrappers around the scripts in `bin/`, which take no
GitHub context. Clone this repository once and put `bin/` on your `PATH`:

```sh
git clone https://github.com/caltechlibrary/workflows ~/cl-workflows
export PATH="$PATH:$HOME/cl-workflows/bin"
```

Then, from any project:

```sh
build-pandoc.sh --docs-dir docs      # or build-zensical.sh, build-sphinx.sh
index-site.sh --site _site           # optional
open _site/index.html
```

These are the same files CI runs, not reimplementations of them — so a local
preview cannot disagree with what gets published. They are not automatically
the same *version*: CI uses the tag your workflow pins, while your clone is
whatever you last pulled. `git -C ~/cl-workflows checkout v1` if that matters.

Every script takes `--help`.

You need [Pandoc](https://pandoc.org/) for `build-pandoc.sh`,
[Zensical](https://zensical.org/) for `build-zensical.sh`, your project's
documentation requirements for `build-sphinx.sh`, and
[Pagefind](https://pagefind.app/) for `index-site.sh`. `create-release.sh`
needs the [`gh` CLI](https://cli.github.com/), already authenticated as
yourself; `publish-to-s3.sh` needs the AWS CLI and whatever profile you
normally use. `build-python-dist.sh` needs `build` and `twine` installed for
the Python it runs (`python3`, or set `PYTHON`):

```sh
python3 -m pip install build twine
build-python-dist.sh --tag v1.2.3    # checks versions, builds into dist/
```

`prepare-release.sh` needs `jq`, and runs on the bash 3.2 macOS ships. It
makes the same edits a release would, so `git diff` previews one and
`git checkout .` undoes it:

```sh
prepare-release.sh minor
```

## Versioning

Changes are recorded in [CHANGELOG.md](CHANGELOG.md), following
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Because `@v1` moves,
that file is how you find out what moved.

Reference a **major tag**:

```yaml
uses: caltechlibrary/workflows/.github/workflows/docs-pandoc.yml@v1
```

`v1` moves as fixes and backward-compatible changes ship, so you get them
without doing anything. A breaking change becomes `v2`, which you opt into
deliberately. Pin `@v1.2.3` or a commit SHA if you need to freeze.

Do not reference `@main`. It has no compatibility contract, and a change here
would reach you unannounced.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the contract a build action has to
satisfy, a walkthrough of adding a generator, and the conventions this
repository keeps. The reasoning behind those conventions is recorded as
architecture decision records in [`docs/decisions/`](docs/decisions/).

`.github/workflows/ci.yml` runs on every change: `shellcheck` over the scripts,
`actionlint` over the workflows, a build per generator against its fixture, a
Python package build and test run against theirs, a release preparation
against its fixture (`test/test-prepare-release.sh`, which also runs
locally), the `deploy-site` guards, and a check that the reusable workflows
have not drifted from the current major tag.

## Known limitations

The shared Pandoc theme renders a minimal nav — Home, Search, and the
repository link. Projects wanting more override `template` with their own copy,
which reintroduces the drift this repository exists to prevent.
