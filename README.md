# DiffDeck Action

[![Marketplace](https://img.shields.io/badge/GitHub%20Marketplace-DiffDeck-purple?logo=github)](https://github.com/marketplace/actions/diffdeck)
[![Release](https://img.shields.io/github/v/release/diffdeck/diffdeck-action)](https://github.com/diffdeck/diffdeck-action/releases)
[![License: MIT](https://img.shields.io/github/license/diffdeck/diffdeck-action)](./LICENSE)

**Visual review for Storybook.** Every pull request gets its stories screenshotted and
diffed against the baseline, with a hosted review page and a GitHub check. Playwright
recordings can be uploaded alongside. Powered by
[DiffDeck](https://diffdeck.ai/?utm_source=github&utm_medium=readme&utm_campaign=diffdeck-action).

## Quick start

1. Add your DiffDeck project token (shown when you add a repository in
   [DiffDeck](https://diffdeck.ai/?utm_source=github&utm_medium=readme&utm_campaign=diffdeck-action))
   as a repository secret named `DIFFDECK_TOKEN`.
2. Add Playwright as a devDependency (`npm i -D playwright`).
3. Add a workflow:

```yaml
name: DiffDeck
on: [push, pull_request]

jobs:
  diffdeck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npm run build-storybook -- --output-dir storybook-static --webpack-stats-json
      - uses: diffdeck/diffdeck-action@v1
        with:
          token: ${{ secrets.DIFFDECK_TOKEN }}
```

---

This GitHub Action renders + uploads **Storybook screenshots** and uploads
**Playwright recordings** to [DiffDeck](https://diffdeck.ai) for hosted visual
review and screenshot diffs.

It is a **thin wrapper** around the [`@diffdeckai/cli`](https://www.npmjs.com/package/@diffdeckai/cli)
npm package: it fills branch/commit metadata from the GitHub context, runs the CLI
via `npx`, and surfaces the resulting DiffDeck URL as an action output. All upload
logic lives in the CLI — this action implements none of it.

## Modes

The `command` input selects what to do (default **`auto`**):

| `command`    | CLI command            | What it does                                                                                     |
| ------------ | ---------------------- | ------------------------------------------------------------------------------------------------ |
| `auto`       | _(detected)_           | Runs every applicable mode: a **recording** when `video` is set, and a **screenshot** pass when the Storybook `dir` exists. |
| `screenshot` | `screenshot-storybook` | Renders every story **in CI** (six variants) + render-check, then uploads the screenshots + build. A story that fails to render fails the job. |
| `storybook`  | `upload-storybook`     | Uploads the built Storybook only; the server renders the screenshots.                            |
| `recording`  | `upload-recording`     | Uploads a single Playwright recording (video + test metadata).                                   |

> **Screenshot mode needs Playwright** in your project — add it as a devDependency
> (`npm i -D playwright`). The action runs `playwright install chromium` for you (unless
> `install-browsers: false`) and caches the download between runs. It does **not** run
> `--with-deps` by default (GitHub-hosted runners already have the system libraries, and
> the apt install is slow); set `install-deps: true` if your runner needs them.

## Usage

Add your DiffDeck **project token** (shown when you add a repository in DiffDeck) as
a repository secret named `DIFFDECK_TOKEN`.

### Screenshot a Storybook in CI (recommended)

```yaml
name: DiffDeck Storybook
on: [push, pull_request]

jobs:
  diffdeck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0 # so commit metadata is available
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npm run build-storybook -- --output-dir storybook-static --webpack-stats-json=storybook-static
      - uses: diffdeck/diffdeck-action@v1
        with:
          # command: auto  # the default — a Storybook dir present ⇒ screenshot mode
          token: ${{ secrets.DIFFDECK_TOKEN }}
          dir: storybook-static
```

### Incremental rendering (TurboSnap)

In `screenshot` mode the action renders only the stories affected by files
changed since the baseline build, and the server carries the rest forward — so a
typical PR renders a handful of stories instead of the whole library. It kicks in
automatically when two things are present:

- **`fetch-depth: 0`** on `actions/checkout` (already in the example above) — so
  the CLI can `git diff` the baseline commit against `HEAD`. On a shallow clone
  the CLI now tries to fetch just the baseline commit on demand, so incremental
  often works even without this; `fetch-depth: 0` is the reliable guarantee.
- **`--webpack-stats-json`** when building Storybook — so `preview-stats.json`
  (the module graph) lands in the build dir:

  ```yaml
        - run: npm run build-storybook -- --output-dir storybook-static --webpack-stats-json
  ```

Screenshot runs automatically restore and save dependency graphs and browser traces using GitHub Actions cache. This includes `auto` mode when the Storybook directory exists. The archive is scoped to the DiffDeck host, product, build directory and runner platform. Each run attempt gets a fresh key so new traces can be saved across lockfile changes. The CLI uses the trace for its exact baseline build ID.

Screenshot capture continues if the cache service or local trace directory is unavailable. A cold or evicted trace triggers a full capture. A CLI version with `--trace-cache` support can also use a warm trace to scope dependency upgrades. Set `cache-traces: false` to opt out, or `full: true` to force a fresh capture and warm the cache.

### Upload a Storybook build (server renders)

```yaml
      - uses: diffdeck/diffdeck-action@v1
        with:
          command: storybook
          token: ${{ secrets.DIFFDECK_TOKEN }}
          dir: storybook-static
```

### Upload a Playwright recording

```yaml
      - uses: diffdeck/diffdeck-action@v1
        with:
          command: recording
          token: ${{ secrets.DIFFDECK_TOKEN }}
          video: test-results/home.webm
          test: "Home page renders"
          file: "tests/home.spec.ts"
          status: passed
```

> For a whole Playwright run, the [`@diffdeckai/playwright-reporter`](https://www.npmjs.com/package/@diffdeckai/playwright-reporter)
> is the better fit — it uploads every recording with metadata automatically. Use
> this action's `recording` mode for one-off single-video uploads.

### Monorepos: multiple products per repo

A single repository can hold several independently reviewed DiffDeck **products**. Give each
one a key with the `product` input; each product gets its own baselines, build numbers,
capture settings and GitHub check (`DiffDeck / Visual review (<key>)`). The same project token
covers every product in the repo, and products are created automatically on their first
upload. Leave `product` empty to use the repo's default product (existing setups are
unaffected).

```yaml
jobs:
  visual:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        include:
          - product: web-app
            path: apps/web
          - product: admin
            path: apps/admin
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci
      - run: npm run build-storybook --workspace ${{ matrix.path }}
      - uses: diffdeck/diffdeck-action@v1
        with:
          token: ${{ secrets.DIFFDECK_TOKEN }}
          product: ${{ matrix.product }}
          dir: ${{ matrix.path }}/storybook-static
```

For recordings, a sidecar's `product` field overrides the input per video.

### Using the URL output

```yaml
      - uses: diffdeck/diffdeck-action@v1
        id: diffdeck
        with:
          token: ${{ secrets.DIFFDECK_TOKEN }}
          dir: storybook-static
      - run: echo "Review at ${{ steps.diffdeck.outputs.url }}"
```

## Inputs

| Input              | Required | Default                                | Description                                                                                     |
| ------------------ | -------- | -------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `command`          | no       | `auto`                                 | `auto`, `screenshot`, `storybook`, or `recording`.                                              |
| `token`            | yes      | —                                      | DiffDeck project token. Use a repository secret (e.g. `${{ secrets.DIFFDECK_TOKEN }}`).         |
| `dir`              | no       | `storybook-static`                     | Built Storybook static directory (for `screenshot`/`storybook`).                                |
| `video`            | no       | —                                      | Recorded Playwright video file (for `recording`).                                               |
| `videos`           | no       | —                                      | Multiple recordings for `recording` mode: a directory (searched recursively for `.webm`/`.mp4`/`.mov`/`.mkv`, e.g. `test-results`) or a glob. One upload per video. |
| `product`          | no       | —                                      | Monorepo product key (e.g. `web-app`) — see [Monorepos](#monorepos-multiple-products-per-repo). Empty = the repo's default product. |
| `host`             | no       | _(CLI default — `https://diffdeck.ai`)_| DiffDeck base URL. Set only for self-hosted / non-default deployments.                          |
| `branch`           | no       | `github.head_ref \|\| github.ref_name` | Branch the upload is for.                                                                        |
| `commit`           | no       | `github.sha`                           | Commit SHA the upload is for.                                                                    |
| `message`          | no       | _(commit subject line)_                | Commit message for Storybook builds.                                                             |
| `default-branch`   | no       | `github.event.repository.default_branch` | Repository default branch. Persisted server-side so PR/feature-branch builds resolve their baseline against it. |
| `pr-number`        | no       | `github.event.pull_request.number`     | Pull request number the build is for. Persisted server-side so the build deep-links straight to the exact PR (else a branch-filtered PR search). |
| `install-browsers` | no       | `true`                                 | In `screenshot` mode, run `playwright install chromium` first.                                   |
| `install-deps`     | no       | `false`                                | Also install system libs (`--with-deps`). Slow; usually unneeded on GitHub-hosted runners.       |
| `cache-browsers`   | no       | `true`                                 | Cache `~/.cache/ms-playwright` between runs (screenshot mode).                                    |
| `cache-traces`     | no       | `true` | Cache screenshot traces between runs. |
| `concurrency`      | no       | _(CLI default — ~3× CPU, capped 4–16)_ | Parallel render workers.                                                                         |
| `locale`           | no       | _(CLI default — `en-US`)_              | Browser locale for rendering.                                                                    |
| `timezone`         | no       | _(CLI default — `UTC`)_                | Browser timezone for rendering.                                                                  |
| `settle`           | no       | _(CLI default — `500`)_                | Milliseconds to wait after each story renders before screenshotting.                             |
| `full`             | no       | `false`                                | Force a full render (disable incremental/TurboSnap scoping).                                     |
| `stats`            | no       | _(`<dir>/preview-stats.json`)_         | Webpack stats JSON for incremental scoping.                                                      |
| `global`           | no       | —                                      | Comma-separated regexes of extra paths that force a full render (added to the built-in globals: lockfiles, `.storybook/`, tailwind/postcss config). |
| `global-exclude`   | no       | —                                      | Comma-separated regexes of paths exempt from the global rule, scoped through the module graph instead (e.g. `(^|/)\.storybook/mocks/`). |
| `test`             | no       | —                                      | Recording: test title.                                                                           |
| `file`             | no       | —                                      | Recording: test file path.                                                                       |
| `test-id`          | no       | —                                      | Recording: stable test identifier.                                                              |
| `status`           | no       | —                                      | Recording: test status (`passed`, `failed`, …).                                                 |
| `duration`         | no       | —                                      | Recording: test duration in milliseconds.                                                        |
| `retries`          | no       | —                                      | Recording: number of retries.                                                                    |
| `metadata`         | no       | —                                      | Recording: extra metadata as a JSON string.                                                      |
| `cli-version`      | no       | `latest`                               | Version (npm dist-tag or semver) of `@diffdeckai/cli` to run.                                    |

## Outputs

| Output | Description                                                          |
| ------ | ------------------------------------------------------------------- |
| `url`  | URL of the uploaded build / recording on DiffDeck (parsed from CLI). |

## Caching

- **Playwright browsers** (`~/.cache/ms-playwright`) are cached between runs in `screenshot` mode (`cache-browsers`, default `true`).
- **Screenshot traces** (dependency graph and browser traces) are saved in GitHub Actions cache, scoped to the DiffDeck host, product, build directory and runner platform (`cache-traces`, default `true`). A cold or evicted cache just triggers a full capture; set `full: true` to force one and re-warm the cache.

## Release notes (next tag)

- Marketplace listing: shorter `description`, README rewritten with quick start, badge and complete input table (`videos`, `global`, `global-exclude` were undocumented).

## Links

[diffdeck.ai](https://diffdeck.ai/?utm_source=github&utm_medium=readme&utm_campaign=diffdeck-action) · [CLI](https://www.npmjs.com/package/@diffdeckai/cli) · [Playwright reporter](https://www.npmjs.com/package/@diffdeckai/playwright-reporter)

## How it works

The action runs (roughly):

```bash
# screenshot (the auto default when a Storybook dir is present)
DIFFDECK_TOKEN=<token> \
  npx @diffdeckai/cli@<cli-version> screenshot-storybook --dir <dir> --branch <branch> --commit <commit> [--message <msg>] [--host <host>]

# storybook (server renders)
DIFFDECK_TOKEN=<token> \
  npx @diffdeckai/cli@<cli-version> upload-storybook --dir <dir> --branch <branch> --commit <commit> [--message <msg>] [--host <host>]

# recording
DIFFDECK_TOKEN=<token> \
  npx @diffdeckai/cli@<cli-version> upload-recording --video <video> --branch <branch> --commit <commit> [metadata…] [--host <host>]
```

The token is passed to the CLI via the `DIFFDECK_TOKEN` environment variable (never
on the command line); the CLI sends it to DiffDeck as the `X-UI-Review-Token`
request header. The action captures the CLI's output and exposes the review URL it
prints as the `url` output.

## License

[MIT](./LICENSE)
