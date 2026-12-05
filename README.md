## Usage
```bash
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply andrezz-b 
```
## Improvements
- Maintainer dot files https://github.com/twpayne/dotfiles/blob/master/home/.chezmoi.toml.tmpl
- bw-cli-install fails after updating github PAT (the template tries to find the latest version using the old PAT from the env of the shell which starts the process)
- Set up a test machine (VM/Docker) for fresh-machine bootstrap and fix what breaks, e.g. `gh` is not installed or authenticated yet when the scripts run `gh auth token`
- Sync secrets from Bitwarden to the Linux keyring (`secret-tool`) only if a Linux secret is ever needed (none today)
- Add short `echo` messages to the chezmoi scripts saying what is happening, especially before steps that prompt for a password (sudo, Bitwarden), so it is clear what and why you are typing it
- Merge the repeated `{{ if not .is_work }}` blocks in `.chezmoiignore`
- Remove hard-coded paths (texlive 2026 in `dot_zprofile.tmpl`, mise shim path in `dot_zshenv.tmpl`) and the commented-out blocks in `.chezmoiexternal.toml.tmpl`
## Migration: CLI tools moved to mise
One-off cleanup after pulling the change that moves neovim, oh-my-posh, tmux, eza, bat, fzf, fd, ripgrep and lazygit to mise.
### Linux
- [ ] `chezmoi apply`, then `mise install` if it did not already run
- [ ] `rm ~/.local/bin/nvim` (old AppImage, shadows the mise nvim)
- [ ] Remove the old oh-my-posh: `rm ~/.local/bin/oh-my-posh`
- [ ] `rm ~/.local/share/zsh/completions/_{bat,fd,rg}` if they are stale, then `chezmoi apply` regenerates them
- [ ] Optional: `sudo apt remove libfuse2t64` (or `libfuse2`), only needed for the AppImage
- [ ] Open a new shell and check `which nvim oh-my-posh` points to `~/.local/share/mise/shims`
### macOS
- [ ] `brew uninstall neovim oh-my-posh tmux eza bat fzf fd ripgrep lazygit` (also `brew untap jandedobbeleer/oh-my-posh`)
- [ ] `chezmoi apply` (installs the tools with mise and regenerates completions)
- [ ] `hash -r` or open a new shell and check `which nvim tmux oh-my-posh` points to `~/.local/share/mise/shims`
- [ ] Run `scripts/check-packages.sh`
### Long Term
- Move to GPG
  - Gitconfig signing key for all machines (mac currentlly using some gpg)
  - bitwarden app ssh socket - kinda a pain to install on linux
