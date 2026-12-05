## Usage
```bash
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply andrezz-b 
```
## Improvements
- Maintainer dot files https://github.com/twpayne/dotfiles/blob/master/home/.chezmoi.toml.tmpl
- Set up a test machine (VM/Docker) for fresh-machine bootstrap and fix what breaks, e.g. `gh` is not installed or authenticated yet when the scripts run `gh auth token`. See [docs/bootstrap-plan.md](docs/bootstrap-plan.md)
### Considerations
- GPG, only if there is a need (encryption, or a hard GPG requirement): back up keys to Bitwarden, set an expiry, separate work/personal keys. 
- Sync secrets from Bitwarden to the Linux keyring (`secret-tool`) only if a Linux secret is ever needed (none today)
