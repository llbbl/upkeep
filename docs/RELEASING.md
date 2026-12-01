# Releasing

Releases are **automated**. Merging a PR into `main` triggers the
[`auto-release`](../.github/workflows/auto-release.yml) workflow, which derives the
next version from the commit messages, bumps every version-bearing file,
builds all five platform binaries, pushes a tag, and publishes a GitHub Release.

You do not normally run any release command by hand.

## PR title convention

Write the title as `type: summary` or `type(scope): summary`. Use one of
`feat`, `fix`, `docs`, `perf`, `refactor`, `test`, `ci`, `chore`, or
`style`. A scope names the affected component and must contain text if
present. Follow the colon with a space and a nonblank summary suitable for
the release notes. The `PR title` check applies to Dependabot PRs too.

| PR title | Effect when released on its own |
|---|---|
| `fix(cli): handle empty input` | Patch, listed under Bug Fixes |
| `feat(cli): add summary` | Minor, listed under Features |
| `fix(cli)!: require a target` | Minor with a breaking-change warning |
| `chore(deps): bump oven/bun to 1.4.4` | Patch, listed under Miscellaneous |

Place `!` immediately before the colon to mark a deliberate breaking change.
Reserve `chore(release)` for the version-bump bot. A push whose **head**
message starts with `chore(release):` skips the release jobs.

### Squash merge settings

Under **Settings → General → Pull Requests**, enable **Allow squash merging**,
select **Pull request title** as the default commit message, and disable
**Allow merge commits** and **Allow rebase merging**. Use squash even for a
one-commit PR. At merge time, keep the reviewed title as the subject and the
body blank. GitHub may append a PR number to the subject, which preserves the
release type.

Squashing keeps intermediate branch commits out of the release history. A
blank body also keeps a branch commit's breaking footer from turning a
`fix:` into a minor release. The title check validates PR metadata. The
release reads the actual merge message, including any edits in the merge dialog.

## How the version is chosen

The workflow reads every commit since the last tag and applies conventional-commit
rules:

| Commits since last tag | Bump |
|---|---|
| Any `type!:` / `type(scope)!:` subject or `BREAKING CHANGE:` / `BREAKING-CHANGE:` footer | minor, with a warning per breaking commit |
| Any `feat:` or `feat(scope):` | minor |
| Anything else | patch |

Automation never bumps the major version. A major release is a human decision:
first remove the `block-major-tags` repository ruleset, then use `just bump-major`
as described below. Both tags must be valid and have equal major versions before
the version job updates files; the release job repeats that check before creating
or pushing a tag.

If several PRs land before the next successful tag, the strongest bump in the
whole range wins. For example, a `fix:` and a `feat:` together produce one
minor release. git-cliff groups each included squash commit under its type and
omits the bot's version-bump commit.

## What the workflow does

1. **version** — computes the next version, runs `just set-version X.Y.Z`,
   verifies with `just typecheck` and `just test`, then commits
   `chore(release): bump version to vX.Y.Z` and pushes the version bump commit.
2. **build** — compiles the binary for `linux-x64`, `linux-arm64`, `darwin-x64`,
   `darwin-arm64`, and `windows-x64` on matching runners.
3. **release** — packages each Unix binary as
   `upkeep_<version>_<os>_<arch>.tar.gz` (with the binary named `upkeep` inside),
   ships Windows as a raw `.exe`, writes `checksums.txt`, checks the major version,
   creates and pushes an annotated tag, generates the changelog with git-cliff,
   and creates the GitHub Release.

The Homebrew tap (`llbbl/tap`) consumes `checksums.txt` to render per-platform
`url` + `sha256`, so the archive naming and the checksums file are part of the
public contract — changing either will break `brew install llbbl/tap/upkeep`.

## Version-bearing files

A release must update **all** of these in lockstep. Both `just set-version` and
`just update-all-versions` write every one of them:

- `package.json`
- `src/cli/index.ts` (the `VERSION` constant)
- `skills/audit/SKILL.md`, `skills/deps/SKILL.md`, `skills/quality/SKILL.md`, `skills/trim/SKILL.md` (frontmatter)
- `.claude-plugin/plugin.json`
- `.claude-plugin/marketplace.json` (`metadata.version`)

Check them at any time:

```bash
just show-versions
```

If you add another file that carries the version, add it to `update-all-versions`,
`set-version`, and `show-versions` in the [`justfile`](../justfile), **and** to the
`git add` list in both `commit-version` and the workflow's "Commit and tag" step.
Missing any one of those is how a file silently drifts out of sync.

## Manual release (escape hatch)

Only needed if the workflow is broken or you are releasing from a machine on
purpose, or when a human chooses a major release. Before using `just bump-major`,
remove the `block-major-tags` repository ruleset. From a clean `main`:

```bash
just bump-patch   # 0.4.0 -> 0.4.1
just bump-minor   # 0.4.0 -> 0.5.0
just bump-major   # 0.4.0 -> 1.0.0
```

Each bumps `package.json`, syncs every file above, commits, and creates the tag.
Then:

```bash
git push origin main --tags
```

To set an exact version instead of bumping:

```bash
just set-version 1.2.3
```

> **Note:** `set-version` uses GNU `sed -i` and is intended for the Linux CI
> runner. `update-all-versions` (used by the `bump-*` recipes) uses BSD `sed -i ''`
> for macOS. Use the `bump-*` recipes locally on a Mac.

## Verifying a release

```bash
gh release view vX.Y.Z
```

Expect five binaries plus `checksums.txt`. Confirm the tap still resolves:

```bash
brew update && brew info llbbl/tap/upkeep
```
