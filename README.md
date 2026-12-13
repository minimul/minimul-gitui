# minimul-gitui

Dockerfile that builds [`gitui`](https://github.com/gitui-org/gitui) directly from its upstream `master` branch with vim-style keybindings baked in.

## Usage

Add the `dkgitui` bash function to `~/.bashrc` (adjust `$HOME/oss/gitui` to match the directory where you cloned this repo; `~/oss` depends on your local setup):

```bash
dkgitui() {
  docker build -t gitui:master "$HOME/oss/gitui" || return 1

  local ssh_args=()
  if [[ -n "$SSH_AUTH_SOCK" ]]; then
    ssh_args=(-v "$SSH_AUTH_SOCK:/ssh-agent" -e SSH_AUTH_SOCK=/ssh-agent)
  fi

  docker run --rm -it \
    -v "$(pwd):/repo" \
    -v "$HOME/.ssh:/root/.ssh:ro" \
    -v "$HOME/.gitconfig:/root/.gitconfig:ro" \
    "${ssh_args[@]}" \
    gitui:master "$@"
}
```
