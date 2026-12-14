# Dotfiles (chezmoi)

Source of truth for two machines: a macOS **work** Mac (LEGO) and a Linux **personal** machine. This directory is the chezmoi source (`~/.local/share/chezmoi`). Edit here, never the rendered files in `$HOME`, except for the tracked agent configs below.

## Work vs personal
- `.is_work` (a `promptBoolOnce` in `.chezmoi.toml.tmpl`) decides. Gate work-only content with `{{ if .is_work }}` or `.chezmoiignore`.
- `.chezmoiignore` also keeps `README.md`, `AGENTS.md`, `CLAUDE.md`, `scripts/` and `docs/` out of `$HOME`, and the OS-specific `.chezmoiscripts/<os>/` of the other OS.

## Secrets
- Bitwarden is the source (folder `Work/LEGO/Secrets`, item name == env var name). Never write a secret value into this repo or a rendered file.
- macOS: `.chezmoiscripts/darwin/run_onchange_after_sync-secrets.sh.tmpl` copies Bitwarden -> Keychain. `dot_zshenv.tmpl` reads them with `get-secret NAME`. GitHub tokens come from `gh auth token`, not a PAT.
- Shell files: `~/.zshenv` (secrets, helpers, `uu`, SSH agent, EDITOR), `~/.zprofile` (PATH, mise shims), `~/.zshrc` (interactive only). Keep it that way.

## Agent setup (work)
Follows the Atlas `atlas-harness-setup` skill (`LEGO/atlas-agora`). Verify with its `references/check.zsh`.
- Tools via mise: `dot_config/mise/config.toml.tmpl` (claude, codex, opencode, pi, gh, jq; `minimum_release_age = "3d"`).
- `private_dot_claude/modify_settings.json.tmpl` only **adds missing keys** to `~/.claude/settings.json` (Claude Code rewrites it too). Model IDs live in the live file, not here.
- Tracked plain files (not templates, so `chezmoi re-add` works): `dot_codex/` and `dot_pi/`. The OpenCode config is `dot_config/opencode/opencode.jsonc.tmpl`: update checks are shared, while its provider/model config is gated by `.is_work`. The `lego-update-ai-models-chezmoi` skill (`dot_agents/skills/`) owns model updates; sync OpenCode model changes into the template without removing the work-only condition.
- Upstream skills are installed by `.chezmoiscripts/run_onchange_after_install-skills.sh.tmpl`; only own skills live in `dot_agents/skills/`.

## Working here
- Use `chezmoi status <path>` or `chezmoi managed` to inspect. Plain `chezmoi diff`/`status` evaluates every template and may prompt for the Bitwarden master password (`bw` unlock is `auto`).
- Check a template: `chezmoi execute-template --init < file.tmpl | zsh -n` (or `bash -n`).
- Apply by path, e.g. `chezmoi apply ~/.zshenv`, while testing.
- `dot_ssh/config.tmpl` differs from the live `~/.ssh/config` (IdentityAgent vs IdentityFile). Do not apply it blindly.
- Commit style: conventional (`feat:`, `fix:`, `chore:`). Do not commit unless asked.
