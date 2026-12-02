# Zed registry prep

Checked 2026-12-02. This is notes for a later submission. It does not publish the extension, and it does not open a pull request against [zed-industries/extensions](https://github.com/zed-industries/extensions).

Sources:

- [Publishing overview](https://zed.dev/docs/extensions/publishing/overview)
- [Prerequisites](https://zed.dev/docs/extensions/publishing/prerequisites)
- [License requirements](https://zed.dev/docs/extensions/publishing/license-requirements)
- [Publishing guide](https://zed.dev/docs/extensions/publishing/publishing-guide)
- [Updating an extension](https://zed.dev/docs/extensions/publishing/updating-and-maintenance)
- [FAQ](https://zed.dev/docs/extensions/publishing/faq)
- [Developing extensions](https://zed.dev/docs/extensions/developing-extensions)
- [Languages](https://zed.dev/docs/extensions/languages) and [snippets](https://zed.dev/docs/extensions/snippets)
- [Themes](https://zed.dev/docs/extensions/themes)
- [extensions README](https://github.com/zed-industries/extensions/blob/main/README.md) and [CONTRIBUTING](https://github.com/zed-industries/extensions/blob/main/CONTRIBUTING.md)
- [AI policy](https://github.com/zed-industries/extensions/blob/main/AI_POLICY.md)
- Registry CI: [ci.yml](https://github.com/zed-industries/extensions/blob/main/.github/workflows/ci.yml), [package-extensions.js](https://github.com/zed-industries/extensions/blob/main/src/package-extensions.js), [validation.js](https://github.com/zed-industries/extensions/blob/main/src/lib/validation.js)
- Packager: [extension_cli](https://github.com/zed-industries/zed/blob/main/crates/extension_cli/src/main.rs) and [extension_builder.rs](https://github.com/zed-industries/zed/blob/main/crates/extension/src/extension_builder.rs)

## Requirements

**Id.** Unique. Lowercase letters, numbers, and hyphens. It must not contain `zed` or `extension` (the CI rejects an id that starts with `zed-`, ends with `-zed`, or contains `extension`). A language extension's id should be similar to the language it adds. After the first publish, the id cannot change. Renaming means a new listing, and a pull request that both adds and removes an id is rejected.

**Name.** Required, non-empty. It must not start with `Zed `, end with ` Zed`, or contain the word `extension`. The description must be longer than the name. At least one author. `repository` must be a URL with a host. `schema_version` must be `1` when set. `version` must be `major.minor.patch` with no leading zeros, prefix, or suffix. An update must not decrease the version. The `extensions.toml` version must match `extension.toml` at the pinned commit.

**License.** A file whose name starts with `LICENSE` or `LICENCE` (any case) must sit in the extension directory. MIT is accepted, and the text in `LICENSE` matches the MIT check. The license covers the extension code, not petcat, VICE, XEMU, or etherload.

**Grammar.** Every language needs a grammar named in that extension's `extension.toml`. The fields are `repository`, `rev` (a commit SHA; `commit` is an alias), and optional `path` when the grammar is not the repo root. Zed runs `git fetch --depth 1 origin <rev>` and compiles `src/parser.c`. The rev has to stay reachable from a public branch. Highlight queries come from the extension commit, and the parser comes from `rev`, so those two trees have to agree. A separate grammar repo is allowed. It is not required.

**Themes.** A theme extension provides themes and nothing else, and its id should end in `-theme`. The packager exits with `extension must not provide other features along with themes` when themes are combined with languages, grammars, or snippets. Theme JSON uses the [v0.2.0 schema](https://zed.dev/schema/themes/v0.2.0.json). `themes/*.json` is picked up from the directory even when `extension.toml` also lists it.

**Snippets.** Language snippets are allowed inside a language extension. Scope is the file name: the language name in lowercase, so `commodore basic.json` is Commodore BASIC and `basic65.json` is BASIC65. `snippets.json` is global. These two files are language-scoped.

**Tasks and installer.** `languages/*/tasks.json` is a normal language file. The packager parses it and puts it in the archive. Tasks run when a person invokes them. They are not an install step. `mega65zed-install.sh`, `scripts/`, examples, and `mega65-zed.png` are not copied into the archive. The installer edits shell rc files only when someone runs it. That is outside the extension API rule about not writing outside Zed's extension directory. No archive size cap showed up in the registry CI or the packager. Git LFS is rejected.

**What the registry runs.** On a pull request it checks out submodules, requires an accepted license, builds with the `zed-extension` binary pinned in `ci.yml` (`ZED_EXTENSION_CLI_SHA`, `9ee3c503a4bbbc6b4a0f8a789acca4871d773223` on 2026-12-02), checks that the id and version match, rejects a version decrease, requires `extensions.toml` to change (Danger), and fails if `extensions.toml` or `.gitmodules` are unsorted or if a submodule uses Git LFS. Submodules must be `https://` and live at `extensions/<id>`. One extension per pull request, at most three open pull requests, and a reply within three weeks. Fork to a personal account so staff can push fixes. That repo's AI policy says autonomous agents must not open or discuss those pull requests.

## Checklist

**Passed**

- `schema_version = 1`, name, description longer than the name, author, and repository URL.
- Version `0.7.0` is plain `major.minor.patch`. Nothing is published yet, so there is no bump to make.
- Id `mega65` is lowercase, has no `zed` or `extension`, and is not in `extensions.toml` on main. `commodore-basic` is also free. No `basic`, `c64`, `cbm`, or `commodore` listing was there on 2026-12-02.
- Display name `Commodore BASIC` passes the name rules.
- `LICENSE` is MIT at the extension root.
- Both languages set `grammar = "commodore_basic"`. They are two dialects of one language, which the language rules allow.
- Grammar `rev` is a full SHA. Grammar sources match that commit. The packager cloned it and compiled the wasm.
- Snippet file names match the language names. No global `snippets.json`.
- No Rust code, no language server binary, no icon theme, no slash commands, no Git LFS.
- User-facing text is English.
- `./scripts/check-grammar.sh` and `./scripts/test-tools.sh` passed on Linux x86_64.
- With themes removed in a throwaway copy, the registry CLI packaged languages, the grammar, and snippets (`archive.tar.gz` is about 10 KB and includes both `tasks.json` files).
- `themes/cbm-machines.json` packaged on its own. The family name `CBM machines` loaded.

**Fixed in this PR**

- The README used to say the layout already matches a registry extension. It now points here. The tree as committed still fails the packager, because themes are mixed with the language.
- The macOS tool job was already red on PR #1. The test set `PATH` to a fake directory plus `/usr/bin:/bin` and left it there, so the installer could not see the runner's `7z`. `cbm_seven_zip` now uses the same known directories as the other tools, and the installer step of the test keeps the original `PATH`.

**Open**

- The real tree does not package. Themes have to be split or dropped before a registry pull request will build. See decisions.
- The description lists petcat, VICE, XEMU, and etherload. Those tools are not in the archive. A reviewer may ask for wording that says the tasks call tools the person already installed. Optional. This PR leaves the description.
- Nobody installed this folder as a Zed dev extension on this machine. Zed's prerequisite is to test highlighting and snippets in Zed at the commit you submit.
- A green macOS CI run on this branch is the confirmation of the 7-Zip lookup fix. It was not re-run on a Mac from this machine.

## Decisions

These are not done in this PR.

**1. Extension id**

- Keep `mega65`. It passes the mechanical rules, and a dev install with that id replaces an older local mega65 extension. It names the machine. The language rule asks for an id close to the language, and the id is permanent once published.
- Change it to `commodore-basic` before the first submission. Same mechanical rules, closer to the language and the display name. An old `mega65` dev extension would stay installed beside it.

Recommendation: `commodore-basic`, before the first publish. Do it in a follow-up after you say so.

**2. Themes**

- Split `themes/cbm-machines.json` into a theme-only extension whose id ends in `-theme`, and take themes out of this extension. That is a second registry pull request. Both throwaway packages succeeded.
- Drop the themes from the published extension and keep them for local use.
- Submit them together. The packager fails, so registry CI fails.

Recommendation: split. This extension stays language, grammar, and snippets. Publish the colors as their own extension if you want them in the registry.

**3. Grammar repository**

- Keep it in this repo with `repository`, `rev`, and `path`. That is what the packager compiled.
- Move `grammars/tree-sitter-commodore-basic` to its own public repo, with an accepted license, and point `repository` there.

Recommendation: keep it here. Move it only if another editor should use the grammar without cloning this extension. When the grammar sources change, set `rev` to a full SHA that is still on a public branch, and make sure the queries in the extension commit match that parser.

**4. Display name**

- Keep `Commodore BASIC`.
- Pick another name that still passes the name rules and stays close to the language.

Recommendation: keep `Commodore BASIC`.

## Submit later

Do this only after you say so. Do not open it from an agent. [AI_POLICY.md](https://github.com/zed-industries/extensions/blob/main/AI_POLICY.md) says autonomous agents must not contribute to `zed-industries/extensions`, and that you write the pull request text yourself.

1. Settle the decisions above. The theme split is the one that makes the packager succeed. If you change the id, change it in `extension.toml` before you pin the submodule, and use that id as the submodule directory.
2. Put the commit you will submit on a public branch of `stevencombs/mega65-zed`. It must not be a detached commit. If you squash-merge, the old grammar SHA can disappear. After that, set `rev` to a SHA that is still reachable and still contains `grammars/tree-sitter-commodore-basic`, then push. Leave version `0.7.0` unless you want the first published version to be something else. On later updates, bump `major.minor.patch` and do not go backwards.
3. In Zed, install that commit as a dev extension and check highlighting and snippets for `.bas`, `.b65`, and `.m65`.
4. Fork `zed-industries/extensions` to your personal GitHub account. Clone the fork, then `git submodule init` and `git submodule update`.
5. From the fork:

   ```sh
   git submodule add https://github.com/stevencombs/mega65-zed.git extensions/<id>
   ```

   Use `https://`, not `git@github.com`. Check the submodule out at the commit from step 2. If the theme extension is a second repo, add that in a separate pull request.

6. Add one entry to `extensions.toml`. `version` must equal `extension.toml` at that commit:

   ```toml
   [<id>]
   submodule = "extensions/<id>"
   version = "0.7.0"
   ```

7. Run `pnpm sort-extensions`.
8. Open one pull request to `zed-industries/extensions`. One extension only. You may have at most three open pull requests there. Reply to maintainers within three weeks. Do not tag or GitHub-release this repo. The registry publishes when that pull request merges.
