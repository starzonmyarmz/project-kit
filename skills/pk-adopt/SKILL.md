---
name: pk-adopt
description: Bring an existing repo onto project-kit in a worktree - render the kit over it with the repo's own answers, keep its version, move its IDs to the convention, move its CLAUDE.md knowledge into AGENTS.md and DESIGN.md, drop starter files it never had, and hand back a reviewed diff. Only when the user types /pk-adopt.
argument-hint: [path to repo, default the current one]
disable-model-invocation: true
---

# /pk-adopt

Arguments: `$ARGUMENTS`, the repo to adopt (default: the current repo).

The kit lives at `${PROJECT_KIT:-$HOME/Code/project-kit}`. Read its `CONVENTIONS.md` and the "Adopting an existing project" section of its README before starting.

Adopting rewrites a lot of files. Work in a worktree on a branch, and never push or merge without a yes.

## 1. Read the repo

Record the answers the kit would have asked for, taken from what the repo already says:

| Answer | Where it comes from |
|---|---|
| `name` | the folder or GitHub repo name |
| `description` | `gh repo view --json description` |
| `display_name` | `bundler.toml` `name`, the app's display name, or the README title |
| `stack` | `bundler.toml` + nice-plug means `vst-plugin`; `Package.swift` with an app target means `swift-app`; an XcodeGen `project.yml` with an application target means `swift-app` with `xcodegen=true`; a Cargo app that depends on `bevy` means `rust-app`; a `pyproject.toml` with a `[project] version` means `python`; a Lua script with ReaPack headers (`-- @version`) inside a category folder means `reascript`, with that folder as `reapack_category`; otherwise `other` |
| `app_id` | always `com.iamdanielmarino.<name>`. Note the current `CLAP_ID` or bundle ID if it differs |
| `vst3_class_id` | always `<TypeName>DanielMarino`, cut or padded to 16. Note the current `VST3_CLASS_ID` if it differs |
| `public` | `gh repo view --json visibility` |
| `ships` | what `release.yml` does today. A Mac app nobody downloads, built and installed from source, is `["local"]`: no GitHub build, and releases carry notes only |
| `design_doc`, `voice_doc` | whether the repo has design or voice guidance (in its own file, or inside CLAUDE.md) |
| `sponsors` | `true` for public repos, unless the user doesn't want the Sponsor button there |
| `year` | the year of the first commit |
| `starter` | `false` (vst-plugin, swift-app, rust-app, python and reascript), so the kit's starter-only files (example engine, golden render and UI mock, or example app and test) are never added, now or on later updates |
| `xcodegen` | `true` if the app builds from an XcodeGen `project.yml` (swift-app only). The kit then keeps the version in its `MARKETING_VERSION` and builds with `xcodebuild`. The project, scheme and executable must be named `<TypeName>` |
| `goldens` | `false` if the plugin doesn't test against golden renders (vst-plugin only) |
| `screenshot` | `false` if the editor can't be screenshotted from a mock in a browser (vst-plugin only) |
**IDs move to the convention even when that breaks things.** If the repo's IDs differ, say exactly what will break:
- Plugins: hosts treat it as a new plugin, so saved projects need it added again.
- Mac apps: macOS forgets the app's permissions, Launch at Login and preferences.
- Rust apps: the same on macOS, and the Windows installer no longer finds the old install, so the user ends up with two.

The rendered `lib.rs` (or `Info.plist`) is protected, and an XcodeGen `project.yml` isn't the kit's at all, so change the IDs and a plugin's `VENDOR` ("Daniel Marino") there by hand, in a `fix(Plugin)!:` or `fix(App)!:` commit with a `BREAKING CHANGE:` footer. If a release was already out, add a changelog line for the people who have it installed. Before a first release, skip it.

Show the table to the user and get a yes before rendering.

## 2. Render in a worktree

```sh
git -C <repo> status --short     # stop if it isn't clean
git -C <repo> worktree add ../<name>-adopt -b chore/adopt-project-kit
copier copy --defaults --overwrite --vcs-ref HEAD -d name=... -d app_id=... (every answer) <kit> ../<name>-adopt
```

## 3. Repair what the first copy gets wrong

Work through `git status` and `git diff` in the worktree:

1. **Version.** Put the source of truth back to the last `v*` tag's version, e.g. `Cargo.toml`'s `version` (then `cargo update --workspace`). The kit starts new projects at 0.0.0. Without a tag, use the version on `HEAD`. If `HEAD` is ahead of the tag, an old bump-after-every-change rule moved it without a release: say so, and give both versions in the adoption commit's body. Keeping it would make the next release skip a number.
2. **Starter files the repo never had.** With `starter=false` the kit leaves out its starter-only files. If any other new, untracked file isn't wanted, don't just delete it: `copier update` will add it back. Make it conditional in the kit instead.
3. **CLAUDE.md knowledge.** The old CLAUDE.md (`git show HEAD:CLAUDE.md`) is now `@AGENTS.md`. Move everything specific to this project into the rendered AGENTS.md:
   - layout → Layout
   - lessons and gotchas → Invariants and footguns, under the stack's own sections
   - sound, design and controls notes → DESIGN.md's "This plugin" section, or Principles where they differ.
   Drop what the kit's text already says, and old rules the conventions replace (bump-after-every-change, plain commit messages, `bump.sh`). Nothing project-specific may be lost. List anything you left out and why.
4. **Protected files that need a kit feature.** Make the smallest change in files the kit won't overwrite. For a plugin's dev versions, `PAGE.version` in `lib.rs` becomes the `option_env!("PLUGIN_VERSION")` match from the kit.
5. **Scripts the kit replaces.** Remove `scripts/bump.sh` and anything else the kit's `scripts/release` supersedes. If the old `install.sh` did more than install the plugin (e.g. build a standalone app), move that part to `scripts/install-extra.sh`, which the kit's `install.sh` runs and never overwrites. The README is protected, so by hand, move its build, test and release sections into the kit's CONTRIBUTING.md, keeping what's specific to the project, and make them describe `scripts/release`, the changelog check and the `-dev+<sha>` installs.
6. **README opening.** Also by hand, put its first lines in CONVENTIONS' order: `# Name` (with the app icon in the heading, if there is one), then the `description` answer word for word as the one-liner, then the screenshot. Keep the old opening paragraph as the pitch below the screenshot, minus what the one-liner now says.
7. **CHANGELOG.** The kit creates an empty one. If the repo has tags, offer to seed one version section per tag from its GitHub release notes (`gh release view vX.Y.Z --json body`), rewritten in user-facing words.

## 4. Check it

Run the stack's checks, the same ones `pk-new-project` lists, plus `scripts/release --dry-run`.

For a Python repo, the kit adds `tests/test_version.py`, which fails while `__version__` is a literal: switch it to `importlib.metadata.version(...)` in a `fix:` commit with a changelog line, since `--version` was wrong for anyone who had it installed. `uvx ruff format .` and `uvx ruff check --fix .` then get the same formatting-commit treatment as `cargo fmt` below.

For a Rust repo, `cargo fmt --all` will reflow hand-wrapped code under the kit's `rustfmt.toml`. Do that as its own commit after the adoption commit, then add that commit's hash to `.git-blame-ignore-revs` (with a comment saying what it was) in a third commit.

## 5. Commit and hand over

Commits on `chore/adopt-project-kit`:
1. `chore: adopt project-kit`. The body lists what was carried over from CLAUDE.md, what was dropped, and every deliberate difference from the kit.
2. `style: format with the kit's rustfmt settings` (if needed).
3. `chore: ignore the formatting commit in blame` (if needed).

Show the user the diff stat and the summary, then ask whether to:
- fast-forward `main` and push;
- leave the branch for them;
- or throw it away (`git worktree remove`, `git branch -D`).

If the repo's history predates Conventional Commits, `scripts/release` finds nothing to bump from. Tell the user that its first release after adopting needs an explicit version, e.g. `scripts/release 0.1.1` to ship the current one. After that, commits decide.

After merging, offer to normalize the GitHub metadata. This is outward-facing, so ask first:
- `gh repo edit --add-topic vibe-coded`, removing `vibecode` and `vibecoded`;
- set the description to the README one-liner;
- `gh repo edit --enable-wiki=false --enable-projects=false`, after checking the wiki has no pages worth keeping;
- `gh repo edit --delete-branch-on-merge`;
- with `sponsors`, turn on the Sponsorships setting with the GraphQL call in `/pk-new-project`.
