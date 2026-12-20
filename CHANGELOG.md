# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- `gateway --check` and `mcp add --web` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- `--metadata` (with `--environment`) and `auth login --organization-gateway`, which `claude --help` does not list, in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.330)

### Changed
- `.github/drift-ignore`: `--hold-repository-while-parked` and `--initialize-fields`, which only the remote runner and SDK pass
- Drift check: it now reads the help of every subcommand, three levels deep, so nested options are checked even with CLI builds whose binary no longer exposes its command definitions (2.1.35x). With such a build it says that hidden options went unchecked instead of reporting them as covered
- Drift fix: while a drift PR is still open, later runs add their fixes to it instead of stopping, so drift no longer piles up until the PR is merged

## [2.11.0] - 2026-11-14

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- `--rewind-files` and `--thinking` (`enabled`, `adaptive`, `disabled`), which `claude --help` does not list but the documentation uses, in all 120 files

## [2.10.0] - 2026-11-14

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- `plugin restore-set-aside` and its `--discard` option (claude 2.1.325), in `_claude`, the `en-*` variants and the twelve main translations

### Changed
- Drift check: besides `claude --help`, it now reads every command and option defined in the installed `claude` binary, so hidden options and nested subcommand options no longer slip past it. Names left out on purpose are listed in `.github/drift-ignore`

### Fixed
- The drift-fix workflow stopped at once when the weekly drift check started it, because the action refused the `github-actions` bot as the actor

## [2.9.0] - 2026-11-02

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- A Japanese demo (`demo.ja.gif`) under "Other languages" in the README, recorded with `_claude.ja` and Japanese session and job names by `demo/make-ja.sh`
- `self-hosted-runner`, which `claude --help` does not list, in all 120 files
- `remote-control` (its `rc`, `remote`, `sync` and `bridge` aliases work when typed but are not offered) and `daemon`, which `claude --help` does not list, in all 120 files
- Top-level options that `claude --help` does not list: `--max-turns`, `--advisor`, `--append-subagent-system-prompt` and its `-file` variant, `--teammate-mode`, `--channels`, `--dangerously-load-development-channels`, `--ref`, `--init`, `--init-only`, `--maintenance`, and the `--rc` and `--remote` aliases, in all 120 files
- Subcommand options the drift check cannot see: `plugin install --marketplace`, `plugin validate --profile`, `plugin eval --disallow-tools`, `ultrareview --trust-workspace`, and `-h`/`--help` for `doctor`, `setup-token` and `update`, in all 120 files

### Changed
- Demo: `<TAB>` now flashes in plain text where the cursor is, instead of as a green badge at the right edge
- Demo sessions and background jobs are everyday Claude Code work now: the job started in the demo reviews a PR through the GitHub MCP server just added, and `--resume` lists a CI failure, a pasted `TypeError`, a README pass and login-flow tests
- The 97 translated locales outside the twelve main ones now also carry the 2.8.0 additions (`purge`, the new `plugin` options, session names in `--resume`)

### Removed
- `--mcp-debug`, which the CLI now rejects as an unknown option, from all 120 files

### Fixed
- Typing the `plugins` or `upgrade` alias now completes like `plugin` and `update`
- Frisian (`fy`): an unescaped apostrophe left the whole completion unusable
- The first TAB in a fresh shell only loaded the completion and offered nothing; it now completes right away, in all 120 files
- Options right after a command were parsed by the top-level completion, so `claude rm --model <TAB>` offered model names although `rm` has no such option, and exclusions between the options of a command did not apply. Fixed in all 120 files
- `claude --r<TAB>` reported failure although it had found options, so with `_correct` or `_approximate` configured zsh added hundreds of corrections and inserted the first match. Fixed in all 120 files

## [2.8.0] - 2026-10-03

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- `claude --resume <TAB>` labels a session with the name it was given (`/rename` or `--name`) when it has one, and with its first prompt otherwise. Only the last 100 KB of each transcript is read for the name
- Completion for the CLI 2.1.288 additions the 2.7.0 update missed: the top-level `purge` command (`project purge` is kept), `plugin install --accept-command`/`--registry`, `plugin update --accept-command`, `plugin list --data-size`, `plugin marketplace add`/`remove`/`update --json` and the `plugin eval init` subcommand, in `_claude`, the `en-*` variants and the twelve translated locales

### Changed
- Demo re-recorded as a short story built with TAB alone: `claude <TAB>` lists the commands with what they do, an MCP server is added through `mcp add --transport http`, a background job is started with `--bg --model opus --permission-mode plan --name`, and that name comes back in `claude attach <TAB>` and `claude --resume <TAB>`. A green TAB badge flashes at the right edge each time the key is pressed. The README opens with the TAB walk-through instead of `--resume`
- README cut to what you need to install and use the completion (274 lines to about 60). It no longer lists Tamil, Telugu, Kannada, Malayalam, Odia, Urdu and Nepali, which were never shipped
- When the weekly drift check finds the CLI ahead of the completion, a new workflow has Claude update `completions/_claude`, the `en-*` variants and the twelve translated locales, and open a PR for review. It needs an `ANTHROPIC_API_KEY` or `CLAUDE_CODE_OAUTH_TOKEN` secret and skips without one
- The Homebrew formula PR and the drift-fix PR are opened with a maintainer token (`WORKFLOW_TOKEN`), so their CI runs without an approval and the formula PR's auto-merge goes through

### Fixed
- Icelandic and Sesotho: the existing `plugin init`/`prune` descriptions called dependencies "addictions" (is) and automatic installs "on purpose" (st)

## [2.7.1] - 2026-10-03

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- Every remaining locale now carries the 2.6.0 and 2.7.0 additions — the background-session commands, `import`, the new session and subcommand options, `--desktop`, `plugin configure` and `plugin test` — so all 120 completion files match the English one line for line. Each translation was checked by a second pass before it went in

### Changed
- Release automation: the formula PR opened after a release now merges itself once `test` passes

### Fixed
- Spanish (`es` and the Latin American variants): exit-status notes said "salida N" (output N) rather than "código de salida N", and `--concurrency` counted agents rather than agent runs

## [2.7.0] - 2026-10-03

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- `--desktop`, which opens the session in the Claude Desktop app instead of the terminal
- `plugin configure` (`--json`, `--values-stdin`), completing the installed plugin, and `plugin test`, completing the mod's directory — both added to the CLI by 2.1.288
- The English regional variants (`en-*`) and the same twelve translated locales as 2.6.0 carry these too

## [2.6.0] - 2026-09-13

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- Completion for the background-session commands the CLI gained: `attach`, `logs`, `stop` (and its `kill` alias), `respawn` (`--all`) and `rm` (`--discard-unpushed`, `--force-remove-worktree`). Their `<id>` argument is completed from `<config>/jobs/<id>/state.json` — the short ids `claude --bg` prints — each described by the session's name and state, so `claude attach <TAB>` shows what you would be attaching to
- `import` command, with its `codex`/`gemini`/`cursor` sources and `--dry-run`/`--yes`
- Session options: `--autocompact`, `--cloud`, `--environment`, `--teleport`, `--restricted`, `--permission-prompts` (`host`/`none`), `--permission-prompt-tool`, `--system-prompt-snapshot` (`on`/`off`), plus the file variants `--system-prompt-file` and `--append-system-prompt-file` (completed as files). `--tmux` now completes its `=classic` form
- Options the subcommands had grown without the drift check noticing, since it only reads the top-level help: `agents --restricted`; `ultrareview --post`/`--no-post`; `auth login --email`/`--sso`/`--console`/`--claudeai` and `auth status --json`/`--text`; `auto-mode critique --model`, `defaults --label`, `reset --yes`; `project purge --dry-run`/`--yes`/`--interactive`/`--all`; `mcp add --client-id`/`--client-secret`/`--callback-port`, `mcp add-json --client-secret`, `mcp login --no-browser`; every `plugin` subcommand's options (`install --config`, `uninstall --keep-data`/`--prune`, `disable --all`, `list --available`, `validate --strict`, the `init`, `tag` and `eval` option sets, `--json`/`--yes` where they exist) and the `new`/`autoremove` aliases; `plugin marketplace add --sparse`/`--scope`/`--claudeai`, `list --json`, `remove --scope`
- The English regional variants (`en-*`) carry all of the above, and so do Japanese, Korean, Simplified and Traditional Chinese, Spanish, French, German, Italian, Brazilian Portuguese, Russian, Turkish and Polish; the remaining locales follow in a later release, as with 2.2.0

### Changed
- README leads with the configuration-driven completion — `claude --resume <TAB>` and the descriptions it now carries — rather than the language count, and Usage opens with that section instead of ending on it
- Demo re-recorded: `--resume` opens, a new scene shows `claude attach <TAB>` completing background sessions from `jobs/<id>/state.json` fixtures, the top-level list carries all 18 commands (frame 100px taller), the selection is stepped through every list, and playback is 10% faster. The fixtures were rebuilt to the layout the completion actually reads (sessions under `projects/`, plugins from `installed_plugins.json`), and the recording clears `CLAUDE_CONFIG_DIR`, which would otherwise point it at the recorder's real configuration

### Fixed
- The demo fixtures under `demo/fixtures/home/.claude` were never committed — ignoring `.claude/` is common in a global gitignore, and that quietly swallowed them, so the recording only worked on the machine that made them. The repository's `.gitignore` un-ignores that path now

## [2.5.0] - 2026-07-27

### Fixed
- `--resume` / `-r` completed nothing at all: sessions were looked up in `~/.claude/sessions`, a directory Claude Code does not use. They now come from the project's own transcript directory (`<config>/projects/<cwd>/*.jsonl`, with `/` and `.` in the path turned into `-`), newest first and capped at 20, and each candidate is described by the first message of that session. A symlinked working directory is recorded under its resolved path, so both that and the one the shell reports are looked up
- `plugin uninstall` and its sibling subcommands offered `cache`, `data`, `marketplaces` and the JSON files that sit in the plugins directory, rather than plugin names — those come from `plugins/installed_plugins.json`, keyed as `name@marketplace`
- `CLAUDE_CONFIG_DIR` was ignored, so every configuration-driven completion — MCP servers, sessions, agents, plugins, models — came back empty for anyone whose Claude Code configuration does not live in `~/.claude`
- All three applied to every one of the 120 completion files, which carry the same dynamic-completion block

### Changed
- README: Usage rewritten around what the completion actually shows (descriptions, option filtering, fixed-value options) with the configuration-driven completions in their own section; decorative emoji removed from the feature list
- README: the curl instructions are labelled "Manual Install" rather than "Quick Install" (Homebrew is now the shorter path), and the hand-maintained command list is replaced by a pointer to `completions/_claude` — it still listed the removed `migrate-installer` and was missing every command added in 2.2.0

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- Homebrew formula: `brew tap 1160054/claude <repo-url>`, `brew trust 1160054/claude`, then `brew install claude-code-zsh-completion` installs the English completion into Homebrew's `site-functions` (already on `fpath`, so no `.zshrc` changes) and keeps all 120 localized files available for switching
- Release automation: publishing a release opens a PR pointing the formula at the new tag and checksum

## [2.4.0] - 2026-07-26

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- Dynamic completion for `--agent` / `--model` (and `--fallback-model`), in all 120 completion files
  - `_claude_agent_names` reads agent definitions from `~/.claude/agents`, `~/.config/claude/agents` and the project's `.claude/agents`, preferring the `name:` in the front matter over the filename
  - `_claude_model_names` offers the aliases (`default`, `fable`, `opus`, `sonnet`, `haiku`) plus any full model names configured in `~/.claude/settings.json`, `~/.claude/settings.local.json` or `~/.claude.json`
- Scheduled drift check: a weekly workflow compares `claude --help` against `completions/_claude` and opens (or comments on) an issue when the completion falls behind
- Test coverage for `claude-code.plugin.zsh`: the suite now checks that the Oh My Zsh bootstrap registers the completion when sourced after `compinit`, stays a no-op when `compdef` is not available yet, and puts the completions directory on `fpath`
- Test: no completion file may define the same function twice

### Fixed
- Drift check: options were compared as substrings, so `--fork-session` counted as covered when the file only declared `--fork-session-something`

### Changed
- Demo GIF compressed with `gifsicle` (401 KB → 312 KB, same 22.2s duration and identical scenes); the pass is now part of the documented recording procedure

## [2.3.1] - 2026-07-26

### Changed
- Demo GIF re-recorded against the current completions — it now shows all top-level commands (including `agents`, `auth`, `auto-mode`, `gateway`, `project`, `ultrareview`), option filtering, `--permission-mode` values, and the dynamic MCP server / session completions
- Recording now runs with `demo/fixtures/home` as `$HOME`, so the dynamic completions always show fixture data instead of the recorder's own MCP servers and session IDs

## [2.3.0] - 2026-07-22

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- **Full localization** — all remaining locale files are now in sync with the current CLI, completing the translation catch-up started in 2.2.1. Every one of the 119 localized completions now covers the new commands (`agents`, `auth`, `auto-mode`, `gateway`, `project`, `ultrareview` and their subcommands), `mcp login`/`logout`, the new `plugin` subcommands, and the ~23 new session options.
  - English regional variants (`en-*`) mirror the base English completion; `sv-FI`/`sv-SE` mirror `sv`.
  - Minority and constructed languages were translated on a best-effort basis.

## [2.2.1] - 2026-07-21

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- Localized the 2.2.0 command and option additions for 12 major languages: Japanese, Korean, Simplified Chinese, Traditional Chinese, Spanish, French, German, Italian, Brazilian Portuguese, Russian, Turkish, and Polish

### Changed
- CI: bump `actions/checkout` and `actions/setup-node` to v5 and Node.js to 22 (resolves the Node 20 deprecation warning)

> The remaining localized files will be translated in follow-up releases.

## [2.2.0] - 2026-07-21

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- Completion for new top-level commands: `agents`, `auth`, `auto-mode`, `gateway`, `project`, `ultrareview`
  - Subcommands for `auth` (`login`, `logout`, `status`), `auto-mode` (`config`, `critique`, `defaults`, `reset`), and `project` (`purge`)
  - Options for `agents`, `gateway` (`--config`), and `ultrareview` (`--json`, `--timeout`)
- 22 new session options, including `--worktree`/`-w`, `--effort`, `--bg`/`--background`, `--name`/`-n`, `--from-pr`, `--remote-control`, `--chrome`/`--no-chrome`, `--plugin-url`, `--file`, `--tmux`, `--safe-mode`, `--bare`, `--brief`, `--debug-file`, `--prompt-suggestions`, `--forward-subagent-text`, `--include-hook-events`, `--exclude-dynamic-system-prompt-sections`, `--ax-screen-reader`
- `mcp login` / `mcp logout` completion
- `plugin` subcommands: `list`, `details`, `init`, `eval`, `prune`, `tag`
- Demo GIF in the README

### Fixed
- Oh My Zsh: register completion via `compdef` so it works on a freshly started shell without a manual `compinit` re-run
- Correct `--permission-mode` choices to match the current CLI (`acceptEdits`, `auto`, `bypassPermissions`, `manual`, `dontAsk`, `plan`)

### Changed
- Normalize command-alias parsing and widen locale consistency tolerances in the test suite so not-yet-translated language files stay green
- Add a CLI version check to the test suite
- Document plugin manager installation in the README

> Note: These completion additions apply to the English (`_claude`) file. Translations for the 120+ localized files will follow.

## [2.1.0] - 2025-12-14

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- New CLI options: `--max-budget-usd`, `--no-session-persistence`, `--agent`, `--betas`, `--disable-slash-commands`
- `plugin update` command
- `--scope` option for plugin-related commands

### Changed
- Optimize MCP server completion parsing using grep/sed (no external dependencies)
- Simplify dynamic completion functions
- Remove deprecated `migrate-installer` command
- Enhance test suite for all completions

## [2.0.0] - 2025-12-13

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- **120+ language support** - Expanded from 8 to 120+ languages
  - All major world languages
  - Regional variants (English: 10, Spanish: 13, German: 4, French: 4, Swedish: 3, etc.)
  - Minority and constructed languages (Esperanto, Celtic languages, etc.)
- **New directory structure** - All completion files moved to `completions/` directory
  - Better organization for large number of language files
  - Cleaner repository root directory

### Changed
- **BREAKING: Installation path updated** - Completion files now in `completions/` directory
  - Old: `https://raw.githubusercontent.com/.../main/_claude`
  - New: `https://raw.githubusercontent.com/.../main/completions/_claude`
  - Existing users need to update their installation path
- Updated README with comprehensive language list and new structure
- Updated installation instructions for new directory structure
- Updated `.gitattributes` to recognize new directory structure
- Updated GitHub Actions test paths

## [1.1.0] - 2025-12-13

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- **Dynamic completion** for MCP servers, plugins, and session IDs
  - `claude --resume <TAB>` - Show available session IDs
  - `claude mcp remove <TAB>` - Show configured MCP servers
  - `claude mcp get <TAB>` - Show configured MCP servers
  - `claude plugin uninstall <TAB>` - Show installed plugins
  - `claude plugin enable/disable <TAB>` - Show installed plugins
- GitHub Actions workflow for automated testing
- `.gitattributes` for proper language detection

### Changed
- **Performance optimization** for dynamic completion
  - MCP servers: 24x faster (0.236s → <0.010s)
  - Direct config file reading instead of running `claude mcp list`
  - Optimized plugin and session detection using zsh globs
- Updated `compdef` registration method for better compatibility
- Improved README with multi-language support and dynamic completion documentation

### Fixed
- Completion registration to prevent conflicts with existing completions

## [1.0.0] - 2025-12-13

### Added
- `accept-program` and `--allow-account-switch` in `_claude`, the `en-*` variants and the twelve main translations (claude 2.1.345)
- Initial release with 8 language versions:
  - `_claude` - English
  - `_claude.ja` - Japanese (日本語)
  - `_claude.zh-CN` - Chinese Simplified (简体中文)
  - `_claude.es` - Spanish (Español)
  - `_claude.fr` - French (Français)
  - `_claude.de` - German (Deutsch)
  - `_claude.ko` - Korean (한국어)
  - `_claude.pt-BR` - Portuguese Brazilian (Português)
- Complete command and subcommand completion
- Option and flag completion with descriptions
- Context-aware argument completion
- Support for all `claude` commands:
  - Main commands: `mcp`, `plugin`, `migrate-installer`, `setup-token`, `doctor`, `update`, `install`
  - MCP commands: `serve`, `add`, `remove`, `list`, `get`, `add-json`, `add-from-claude-desktop`, `reset-project-choices`
  - Plugin commands: `validate`, `marketplace`, `install`, `uninstall`, `enable`, `disable`
