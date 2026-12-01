## Usage
```bash
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply andrezz-b 
```
## Improvements
- Maintainer dot files https://github.com/twpayne/dotfiles/blob/master/home/.chezmoi.toml.tmpl
- mise completions for external stuff
- bw-cli-install fails after updating github PAT (the template tries to find the latest version using the old PAT from the env of the shell which starts the process)
- Replace the `Secret-GitHubAPIPAT` Bitwarden lookups in the Linux scripts with `gh auth token` (also avoids Bitwarden unlock prompts on every apply, since script templates are rendered each time)
- Install the remaining CLI tools (neovim, oh-my-posh, tmux, eza, bat, fzf, fd, ripgrep, lazygit) with mise on macOS too, instead of brew, and drop the nvim AppImage and the completion externals
- Sync secrets from Bitwarden to the Linux keyring (`secret-tool`), like the macOS Keychain script
- Merge the repeated `{{ if not .is_work }}` blocks in `.chezmoiignore`
- Remove hard-coded paths (texlive 2026 in `dot_zprofile.tmpl`, mise shim path in `dot_zshenv.tmpl`) and the commented-out blocks in `.chezmoiexternal.toml.tmpl`
### Long Term
- Move to GPG
  - Gitconfig signing key for all machines (mac currentlly using some gpg)
  - bitwarden app ssh socket - kinda a pain to install on linux
