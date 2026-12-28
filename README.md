# hk-config

Shared [hk](https://github.com/jdx/hk) presets and Pkl helpers for the ray-manaloto projects. Our own trimmed copy of [risu729/hk-config](https://github.com/risu729/hk-config) (MIT), not a chain to it.

Design goal: **strict linters** (warnings as errors, stale suppressions reported, pedantic
modes where available) with **opt-in** step selection. hk selects files; each tool enforces
quality via CLI flags and its own config file.

For how to extend the catalog, see upstream's [AGENTS.md](https://github.com/risu729/hk-config/blob/main/AGENTS.md).

## Usage

Use hk 2.18.0 or newer (`presets.pkl` sets `min_hk_version`). Replace `<version>` with an
hk-config release tag or commit.

`presets.pkl` and `helpers.pkl` load hk's schema through `hk:/Config.pkl` and `hk:/Builtins.pkl`,
which the running hk serves from its own binary, so the schema follows the installed hk and no hk
version is pinned in these files.

If your `hk.pkl` imports hk's modules itself, use the same `hk:` URIs: a `package://` import gives a
different `Config` type and the steps from this preset fail to type-check against it.

```pkl
import "hk:/Builtins.pkl" // only if you reference Builtins.* yourself
```

pkl-lsp 0.9.0 and older can't resolve `hk:` imports, so editor completion and type checking stop
working for these files; keep a `package://` pin in your own imports if you need the LSP. Plain
`pkl eval` needs `--external-module-reader hk='hk read'` (hk 2.16's `pkl` builtin passes it
automatically) or a `PklProject` that registers `hk read`.

```pkl
amends "https://raw.githubusercontent.com/ray-manaloto/hk-config/<version>/presets.pkl"
import "https://raw.githubusercontent.com/ray-manaloto/hk-config/<version>/helpers.pkl"

steps = helpers.pick(new Listing {
  "github-actions"
  "tombi-format"
  "oxfmt"
})
```

Unknown step names fail at eval time.

`presets.pkl` sets `min_hk_version` only. Assign `steps = helpers.pick(...)` to use hk's
implicit `check`, `fix`, and `pre-commit` hooks. `check` checks files; `fix` fixes without
staging; `pre-commit` fixes and stages selected files while stashing unstaged changes.
Use explicit hooks to customize these defaults, or `helpers.standardHooks(...)` to
build them from picked steps.

`pick()` accepts **group keys** (whole group) or **step keys** (one step from inside a group).
When `oxfmt` is picked with formatters (`tombi`, `yaml`, `rumdl`, or their `*-format` steps), conflicting
paths are auto-excluded from oxfmt.

#### Pick a whole group

```pkl
helpers.pick(new Listing { "hk" })  // hk-validate, pkl, pkl-format
```

#### Pick specific steps only

```pkl
helpers.pick(new Listing {
  "hk-validate"   // not pkl / pkl-format
  "arbitre"  // not the whole github-actions group
})
```

### Examples

- [dotfiles/hk.pkl](https://github.com/risu729/dotfiles/blob/main/hk.pkl)
- [biwa/hk.pkl](https://github.com/risu729/biwa/blob/main/hk.pkl)

### Catalog keys

#### Groups

| Key | Steps |
| --- | --- |
| `github-actions` | `arbitre`, `pinact`, `ghalint`, `ghalint-action`, `zizmor` |
| `shell` | `shfmt`, `shellcheck` |
| `rust` | `clippy`, `rustfmt`, `cargo-deny` |
| `bun` | `bun-fmt`, `bun-check`, `bun-test` |
| `cpp` | `clang-format`, `clang-format-config`, `clang-tidy`, `cppcheck` |
| `cmake` | `gersemi` |
| `vcpkg-security` | `vcpkg-baseline`, `osv-scanner`, `vcpkg-osv` |
| `tombi` | `tombi`, `tombi-format` |
| `rumdl` | `rumdl`, `rumdl-format` |
| `yaml` | `yamllint`, `yamlfmt` |
| `mise` | `mise-fmt`, `mise-tasks` |
| `hygiene` | `newlines`, `trailing-whitespace`, `mixed-line-ending`, `byte-order-marker`, `fix-smart-quotes`, `check-merge-conflict`, `check-case-conflict`, `check-symlinks`, `destroyed-symlinks`, `forbid-submodules`, `check-shebang-scripts-are-executable`, `check-executables-have-shebangs` |
| `hk` | `hk-validate`, `pkl`, `pkl-format` |

#### Steps

All pickable step keys and the **mise tools** to install for each (`hk install --mise`).

| Step | mise tools |
| --- | --- |
| `arbitre` | `arbitre`, `shellcheck` |
| `pinact` | `pinact` |
| `ghalint` | `ghalint` |
| `ghalint-action` | `ghalint` |
| `zizmor` | `zizmor` |
| `gh-actions-lock` | `github:github/gh-actions-lock` |
| `shfmt` | `shfmt` |
| `shellcheck` | `shellcheck` |
| `clippy` | `cargo` |
| `rustfmt` | `cargo` |
| `cargo-deny` | `cargo-deny` |
| `bun-fmt` | `bun` |
| `bun-check` | `bun` |
| `bun-test` | `bun` |
| `clang-format` | environment LLVM 23 (`clang-format`) |
| `clang-format-config` | `cmp` (POSIX) |
| `clang-tidy` | environment LLVM 23 (`clang-tidy`), `jq` |
| `cppcheck` | environment `cppcheck` (Tier 2, report-only) |
| `gersemi` | `pypi:gersemi` |
| `vcpkg-baseline` | `jq` |
| `osv-scanner` | `osv-scanner` |
| `vcpkg-osv` | `osv-scanner` (Tier 2, report-only) |
| `mise-fmt` | `mise` |
| `mise-tasks` | `mise` |
| `hk-validate` | `hk` |
| `pkl` | `pkl` |
| `pkl-format` | `pkl` |
| `newlines` | `hk` |
| `trailing-whitespace` | `hk` |
| `mixed-line-ending` | `hk` |
| `byte-order-marker` | `hk` |
| `fix-smart-quotes` | `hk` |
| `check-merge-conflict` | `hk` |
| `check-case-conflict` | `hk` |
| `check-symlinks` | `hk` |
| `destroyed-symlinks` | `hk` |
| `forbid-submodules` | `hk` |
| `check-shebang-scripts-are-executable` | `hk` |
| `check-executables-have-shebangs` | `hk` |
| `oxlint` | `oxlint` |
| `oxfmt` | `oxfmt` |
| `tombi` | `tombi` |
| `tombi-format` | `tombi` |
| `rumdl` | `rumdl` |
| `rumdl-format` | `rumdl` |
| `typos` | `typos` |
| `yamllint` | `yamllint` |
| `yamlfmt` | `yamlfmt` |
| `hadolint` | `hadolint` |
| `lychee` | `lychee` |
| `betterleaks` | `betterleaks` |
| `tsc` | `npm:typescript` |
| `agnix` | `github:agent-sh/agnix` |
| `script-reuse` | `jscpd` (and `python3` 3.9 or newer) |

Step options, override reasons, and CLI flags live in [`helpers.pkl`](helpers.pkl).

### C++, CMake, and vcpkg security (`cpp`, `cmake`, `vcpkg-security`)

- **Shared `.clang-format` with zero drift:** The single canonical style lives in
  [`.clang-format`](.clang-format) (`BasedOnStyle: Google` + `DerivePointerAlignment: false`).
  `clang-format` passes `--style={BasedOnStyle: Google, DerivePointerAlignment: false}` directly
  using the environment's LLVM 23 `clang-format` (never a per-repo `uv` venv), so consumer repos
  do not need a local `.clang-format` copy. If a repository keeps a `.clang-format` or
  `_clang-format` (for example for external IDE contributors), `clang-format-config` verifies it
  matches the canonical file byte-for-byte and fails on any drift.
- **`clang-tidy` requires a compile database:** `clang-tidy` runs the environment's LLVM 23
  `clang-tidy` against `compile_commands.json` (checked in order: `$CLANG_TIDY_BUILD_DIR`,
  `./compile_commands.json`, `build/clang23-debug/`, `build/debug/`, `build/`). It watches both
  sources and headers: source-only edits check the changed translation units directly, while
  header edits expand to the project's translation units from `compile_commands.json` so
  header-only changes are never skipped. When no compile database exists or the file is
  empty/invalid JSON, the step fails closed with a clear message and never passes silently. When
  a repository has no root `.clang-tidy`, the step applies the shared modern C++26, low-level,
  `-fno-exceptions` profile in [`.clang-tidy`](.clang-tidy) (checking project headers via
  `HeaderFilterRegex` while excluding `build/` and `vcpkg_installed/` via
  `ExcludeHeaderFilterRegex`).
- **`vcpkg-baseline` pins all dependencies:** `vcpkg-baseline` validates both root `dependencies`
  and `features.*.dependencies` across `vcpkg.json` and `vcpkg-configuration.json`, accepting
  `default-registry: null` when pinned `registries` (`packages` exact or prefix `*` patterns)
  cover every external dependency and failing closed on uncovered or unpinned entries.
- **Offline vs live step tests:** `mise run test` (`tests/hk.pkl`) is offline-safe; live
  `api.osv.dev` SPDX CVE detection runs via `mise run test:online` (`tests/online.pkl`).
- **Tier 1 vs Tier 2 (`cs:D19`):** `clang-format`, `clang-format-config`, `clang-tidy`,
  `gersemi`, `vcpkg-baseline`, and `osv-scanner` are Tier 1 (fail the hook). `cppcheck` and
  `vcpkg-osv` set `allow_failure = true` (Tier 2, report-only): `cppcheck 2.21` lacks C++20/26
  module and P2996 reflection parsing, and `osv-scanner 2.8.1` lacks a `vcpkg.json` extractor
  (`google/osv-scalibr#1003`). `vcpkg-osv` intentionally omits `--allow-no-lockfiles` so it never
  passes silently and is ready to promote to Tier 1 once upstream adds `vcpkg.json` extraction.
- **CMake formatting (`gersemi`):** `cmake` uses `gersemi` (`0.30+`, Rust-core wheels) instead of
  `cmakefmt` because `cmakefmt 2.4.0` misformats real `cpp-core` and `shipkit` CMake files
  (corrupting aligned option-table comments, exploding boolean `if(...)` expressions to one token
  per line with mismatched parenthesized indentation, and splitting `COMMAND` flags). `ports/**`
  is excluded by default to preserve vcpkg overlay port ABI hashes.
- **No `cpplint`:** Retired in favor of `clang-format` + `clang-tidy`.

### GitHub Actions linting

The `arbitre` step (hk's `Builtins.arbitre`, amended) runs the `pedantic` profile to check workflow syntax,
expressions, security, and policy, including current GitHub runner labels. Every
reported severity fails the check (`--strict-exit`). It is check-only and preserves
the strict shellcheck options. The `github-actions` group also runs `zizmor --pedantic`
for security audits, with `pinact` before the ghalint and zizmor steps.

### One-off scripts and copies (`script-reuse`)

The step compares the commits since the merge base with `origin/main` and fails when they add

- a script with more than 25 lines of code that uses no library file,
- a function that a library file already holds: the same name and at least 60 % of the same words. Functions under
  20 words and those named `main`, `usage`, `_parser` or `build_parser` are not compared,
- a block of six or more lines and at least 40 tokens that already stands in another script (found by
  [jscpd](https://github.com/kucherenko/jscpd)). Fewer tokens are mostly import lines.

What main already holds is never reported, and code that only moves is not new. A good reason goes into the last
paragraph of a commit message and needs nobody's approval: `Reuse-Justification: <reason>`.

It reads the pushed commits (elsewhere the end of hk's range, else `HEAD`), so put it in `pre-push` and fetch
`origin/main` first. A script is an executable file with a shebang or a `.sh`, `.bash`, `.py` or `.mjs` file; a Python
module that can't be run may be longer. A library file without a suffix counts when it begins with `#!` or
`# shellcheck`, executable or not. Set these in the step's `env` where the defaults don't fit:

| Variable | Default |
| --- | --- |
| `SCRIPT_REUSE_LIBRARY` | regular expression for library files: a `lib` or `libs` folder |
| `SCRIPT_REUSE_SKIP` | regular expression for files to ignore: folders of tests, fixtures, vendored and generated code and docs, and the test files `test_*.py`, `*_test.py`, `*.test.mjs`, `*.test.ts` and `selftest.mjs`, unless `SCRIPT_REUSE_LIBRARY` matches them |
| `SCRIPT_REUSE_BASE` | `origin/main` |

```pkl
local picked = helpers.pick(new Listing { "script-reuse" })

hooks {
  ["pre-push"] {
    steps = (picked) {
      ["script-reuse"] = (picked["script-reuse"]) {
        env { ["SCRIPT_REUSE_LIBRARY"] = "^tools/shared/" }
      }
    }
  }
}
```

### Migrating from 2.x (jactionlint renamed to arbitre)

jdx's `jactionlint` was renamed `arbitre`; the 3.0 preset follows it and requires hk 2.18.0 or newer
with `arbitre` 3.1.0 on PATH.

- Replace the step key `"jactionlint"` with `"arbitre"` in `helpers.pick(...)`. Picking the
  `github-actions` group needs no change. Picking `"jactionlint"` now fails at eval with a message
  naming the new key; that guard is removed in 4.0.
- Drop `jactionlint` from your mise tools and install `arbitre`.
- Secret scans: use `betterleaks` from this catalog (hk's builtin runs `betterleaks fs`, since
  betterleaks 2 removed `dir`) instead of a hand-written `betterleaks dir ...` step.

### Repo-specific overrides

```pkl
amends "https://raw.githubusercontent.com/ray-manaloto/hk-config/<version>/presets.pkl"
import "https://raw.githubusercontent.com/ray-manaloto/hk-config/<version>/helpers.pkl"

steps = (helpers.pick(new Listing {
  "tombi-format"
  "oxfmt"
  "tsc"
})) {
  ["tsc-api"] = (helpers.lintSteps()["tsc"]) {
    workspace_indicator = "tsconfig.api.json"
  }
}
```

`hk-validate` watches `hk.pkl`, `hk.local.pkl`, `.config/hk.pkl`, and
`.config/hk.local.pkl`. Extend its `glob` for additional preset files. When amending this
custom step, repeat `check = "hk validate"` until the [evaluator inheritance bug](https://github.com/risu729/hk-config/issues/124)
is fixed.

### Profiles (`flaky`)

The `lychee` step sets `profiles = List("flaky")`, so it is skipped unless you pass
`--profile flaky` (or `mise run check --flaky` / `--lint --flaky`).

```toml
# tasks.toml
[check]
usage = '''
flag "--lint" help="Run hk check instead of fix"
flag "--flaky" help="Also enable hk flaky profile (lychee)"
'''
run = """
hk \
  {% if usage.flaky %}--profile flaky {% endif %}\
  {% if usage.lint %}check{% else %}fix{% endif %} \
  --all --no-progress --no-fail-fast
"""
description = "Run hk linters and formatters."
```

```yaml
# .github/workflows/ci.yml
jobs:
  lint:
    steps:
      - name: Run check
        if: github.event_name != 'schedule'
        run: mise run check --lint
        env:
          GITHUB_TOKEN: ${{ github.token }}

      - name: Run flaky check
        if: github.event_name == 'schedule'
        run: mise run check --lint --flaky
        env:
          GITHUB_TOKEN: ${{ github.token }}
```

### Hook behavior

- `hk fix` leaves changes unstaged by default. Use `--stage` or hook-level `stage = true`
  when staging is intended; a step's `stage` patterns only filter what gets staged.
- `check_first` defaults to `false`. Set it explicitly for a slow fixer that benefits
  from a probe. Diff probes still run in fix mode; list probes also run when staging fixes.
- Picking `hygiene` rejects destroyed symlinks, submodules, and shebang scripts
  without executable permissions. Pick individual checks if a repo intentionally allows these.
- `helpers.cleanGitEnvSteps(picked)` sets hk 2.16's `clean_git_env` on every step, so hk clears
  git's repository-local environment (`GIT_DIR`, `GIT_INDEX_FILE`, ...) before running it. Use it
  for steps that create scratch git repositories or run git-fixture tests instead of embedding
  `unset $(git rev-parse --local-env-vars)` in the step command. Off by default: steps that inspect
  the real index keep git's environment.
- `betterleaks` scans working-tree files by default. Pre-push steps amend it with
  `scan = "commits"` to scan pushed commits instead (refs come from the hook).
- `gh-actions-lock` is standalone, not part of the `github-actions` group: it fails until the repo
  has an `actions.lock`, so only pick it once you adopt the lockfile.
- Avoid `local steps` when amending the schema; use a distinct name such as `workerSteps`
  until the [evaluator name-resolution bug](https://github.com/risu729/hk-config/issues/124) is fixed.

### Updating

Extend [`renovate-config`](https://github.com/ray-manaloto/renovate-config) in your repo — it bumps
`presets.pkl` and `helpers.pkl` URL tags in `hk.pkl`. hk's own schema needs no bump: it comes from
the installed hk, so updating hk (for example the mise pin) updates it.

## Layout

| File | Purpose |
|------|---------|
| `presets.pkl` | `min_hk_version` (no hooks) |
| `helpers.pkl` | `lintSteps()`, `pick()`, `standardHooks()` |
| `reuse.pkl` | the `script-reuse` step |
| `.clang-format` | Canonical shared C++ formatting style |
| `.clang-tidy` | Canonical shared C++26 low-level `-fno-exceptions` tidy profile |
| `hk.pkl` | In-repo dogfood |

## License

MIT, see [LICENSE](LICENSE). Derived from risu729/hk-config.
