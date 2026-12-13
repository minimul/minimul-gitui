# minimul-gitui

Dockerfile that builds [`gitui`](https://github.com/gitui-org/gitui) directly from its upstream `master` branch with vim-style keybindings baked in.

## Usage

Add the `dkgitui` bash function to `~/.bashrc` (adjust `$HOME/oss/gitui` to match the directory where you cloned this repo; `~/oss` depends on your local setup):

```bash
dkgitui() {
  if ! docker image inspect gitui:master >/dev/null 2>&1; then
    docker build -t gitui:master "$HOME/oss/gitui" || return 1
  fi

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

The function reuses the existing image and builds it only if missing. To explicitly rebuild with the latest upstream `master` (or changes to the Dockerfile), run:

```bash
docker build --no-cache -t gitui:master "$HOME/oss/gitui"
```
