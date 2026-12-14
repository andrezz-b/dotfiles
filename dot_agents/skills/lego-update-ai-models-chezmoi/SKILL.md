---
name: lego-update-ai-models-chezmoi
description: Run the upstream lego-update-ai-models skill on a machine whose dotfiles are managed by chezmoi (~/.local/share/chezmoi), then sync the changed files back into chezmoi. Use instead of lego-update-ai-models when the user asks to update the gateway models.
disable-model-invocation: true
---

# Update AI models (chezmoi edition)

Read `../lego-update-ai-models/SKILL.md` and follow it completely. This skill only adds the caveats below, which win where they conflict with it.

## Caveats on this machine

- **Shell files are chezmoi-owned.** `~/.zshenv`, `~/.zprofile`, `~/.zshrc` and `~/.npmrc` are rendered from templates. Never edit them. The upstream step for `ANTHROPIC_DEFAULT_*` in `~/.zshenv` is obsolete: skip it, the model IDs live in `~/.claude/settings.json` `env`.
- **`~/.claude/settings.json` is merge-managed.** chezmoi's `modify_settings.json.tmpl` only adds missing keys (gateway connection, marketplaces). Edit the live file as the upstream skill says. Never copy model IDs into the modify script.
- **Secrets stay out.** Keys come from `AMG_API_KEY` (Keychain, filled from Bitwarden). If a target file would get a literal key, stop and ask.

## After the upstream skill is done

1. List what changed: `chezmoi status`.
2. For each tracked target the upstream skill edited, sync it back with `chezmoi re-add <file>`. Tracked plain-file targets: `~/.codex/config.toml`, `~/.pi/agent/models.json`, and `~/.pi/agent/settings.json`. Skip any that `chezmoi managed` does not list. `~/.config/opencode/opencode.jsonc` is rendered from `dot_config/opencode/opencode.jsonc.tmpl`; manually carry OpenCode model/provider changes into that template and preserve its `.is_work` condition. Never re-add the rendered OpenCode config.
3. Show `git -C ~/.local/share/chezmoi diff --stat`. Do not commit; the user does that.

Done when `chezmoi status` shows no drift for those files.
