# Fresh machine bootstrap plan

Goal: `sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply andrezz-b` works on a fresh machine, and there is a test setup to prove it.

## Problem

chezmoi renders every template, including script templates, before it runs any `run_before_` script. On a fresh machine:

- `darwin/run_onchange_after_sync-secrets.sh.tmpl` calls `bitwarden "item" ...` while the target state is built, before `run_once_before_00-install-bw-cli` and `01-bw-login` have run, so `bw` is missing or logged out.
- `00-install-bw-cli` calls `gitHubReleases` at render time. Without a token GitHub allows 60 requests an hour, which repeated test runs hit.
- Scripts that use `gh` run before `gh` is installed or authenticated.

## Phase 1: Fix the bootstrap order

1. Add a `read-source-state.pre` hook in `.chezmoi.toml.tmpl` that calls a new, untemplated `.install-password-manager.sh` in the source dir. It runs before any template is rendered and:
   - exits right away when `bw` is installed and logged in (it runs on every chezmoi command)
   - otherwise downloads the latest bw CLI to `~/.local/bin` with plain `curl`
   - sets the server to `vault.bitwarden.eu` and logs in: `bw login --apikey` when `BW_CLIENTID`/`BW_CLIENTSECRET` are set, interactive `bw login` (with 2FA) otherwise
2. Remove `run_once_before_00-install-bw-cli` and `run_once_before_01-bw-login`.
3. Only render `darwin/run_onchange_after_sync-secrets.sh.tmpl` when `is_work`, so Linux personal never calls the `bitwarden` template function.

## Phase 2: Bitwarden desktop app on Linux

The official `.deb` (`https://bitwarden.com/download/?app=desktop&platform=linux&variant=deb`, redirects to the GitHub release) supports the SSH agent. Per the [SSH agent docs](https://bitwarden.com/help/ssh-agent/) its socket is `~/.bitwarden-ssh-agent.sock`, which `dot_zshenv.tmpl` already checks. No flatpak or snap needed.

4. Rewrite the Linux branch of `run_once_after_install-bitwarden-app.sh.tmpl`:
   - install the `.deb` with `sudo apt install ./bitwarden.deb` by default; keep flatpak/snap only as "already installed" detection
   - skip with a hint when there is no TTY or `$DISPLAY`, or when `CHEZMOI_SKIP_GUI=1` (the current `read -p` prompts hang otherwise)
   - fix the setup hint to the current menu: Settings → Enable SSH agent
5. The `.deb` does not self-update: add a "newer Bitwarden desktop release → reinstall the `.deb`" step to `uu` on Linux.

## Phase 3: Manual `gh` bootstrap script

6. Add `scripts/gh-login.sh` (kept out of `$HOME` by `.chezmoiignore`), run by hand:
   - installs `gh` (`mise use -g gh` if mise exists, else the release tarball into `~/.local/bin`)
   - runs `gh auth login --web -h github.com --git-protocol ssh` (device code flow, works from a VM; open the URL on the host)
   - tells you to run `chezmoi apply` so the skipped steps run
7. Every script that uses `gh` skips with a hint instead of failing, like `run_onchange_after_install-skills.sh.tmpl`.
8. Document the fresh-machine sequence in the README: one-liner → `scripts/gh-login.sh` → `chezmoi apply`.

## Phase 4: Docker for fast iteration

9. `scripts/test/Dockerfile`: `ubuntu:24.04`, non-root user with passwordless sudo, `curl`, `git`, `tmux`, `ca-certificates`.
10. `scripts/test/run.sh`:
    - mounts the repo read-only at `/src`
    - passes `GITHUB_TOKEN="$(gh auth token)"` and the throwaway account's `BW_CLIENTID`, `BW_CLIENTSECRET`, `BW_PASSWORD` from a gitignored `scripts/test/.env`
    - sets `CHEZMOI_SKIP_GUI=1`
    - runs `chezmoi init --apply --source /src --promptBool is_work=false` inside `tmux`, so an agent can drive it with `send-keys`/`capture-pane` and a human can `docker exec -it <ctr> tmux attach` for prompts
    - a `--work` variant with `is_work=true` exercises the secrets path against the dummy vault
11. `scripts/test/check.sh` assertions:
    - a second `chezmoi apply` is a no-op
    - `zsh -i -c exit` runs cleanly
    - `mise ls` lists the expected tools
    - `bw status` is not `unauthenticated`
12. Throwaway Bitwarden account on `vault.bitwarden.eu` (created by hand): folder `Work/LEGO/Secrets` with dummy items named like the real env vars, plus an API key. The real vault never touches a test machine.

## Phase 5: Full e2e run in a VM

13. Desktop VM (the Bitwarden app and its SSH agent need a GUI): GNOME Boxes, virt-manager or quickemu with a Pop!_OS 24.04 ISO. Enable `openssh-server` so checks can run over ssh. Snapshot right after the OS install.
14. Run:
    - the README one-liner against GitHub, throwaway account, real interactive 2FA
    - `scripts/gh-login.sh`, then `chezmoi apply`
    - install the Bitwarden `.deb`, enable the SSH agent
    - verify `ssh-add -L` lists keys, `chsh` changed the shell, fonts and kitty are installed

## Phase 6 (optional): macOS

15. On the work Mac, if policy allows: [tart](https://tart.run) with `ghcr.io/cirruslabs/macos-sequoia-vanilla`, the one-liner with `is_work=true` and the throwaway vault, driven over `ssh admin@$(tart ip <vm>)`.

## Wrap-up

16. Remove the test-machine item from the README "Improvements" list.

## Open decisions

- Should a personal Linux machine log in to the bw CLI at all? It needs no secrets today. Skipping the hook on `!is_work` makes the Linux bootstrap free of passwords and 2FA. Leaning towards skipping.
- VM tool: GNOME Boxes (simplest on Pop!_OS) or virt-manager (more scriptable).
