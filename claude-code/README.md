# Claude Code

## Build

Use the same release for Anthropic's dev container and the Claude Code CLI.

```sh
VERSION=2.1.358
docker build \
  --no-cache \
  --build-arg CLAUDE_CODE_VERSION="$VERSION" \
  --tag "claude-code-dev:$VERSION" \
  --tag claude-code-dev:latest \
  "https://github.com/anthropics/claude-code.git#v${VERSION}:.devcontainer"
docker run --rm "claude-code-dev:$VERSION" claude --version
```

## Run

The host directory `~/.agents/skills` is
[shared across harnesses](../README.md#shared-agent-skills). Claude Code looks
for personal skills in `~/.claude/skills`, so the examples mount the shared
directory there, read-only. Omit this mount to use only your Claude skills.

Prepare the host directories and settings file before the first run.

```sh
mkdir -p ~/.claude/agents ~/.claude/skills ~/.agents/skills
if [ ! -e ~/.claude.json ]; then
  (umask 077; set -C; echo '{}' > ~/.claude.json)
fi
```

Run from the project directory.

```sh
docker run -it --rm \
  --volume "$(pwd):$(pwd)" \
  --volume ~/.claude:/home/node/.claude \
  --volume ~/.agents/skills:/home/node/.claude/skills:ro \
  --volume ~/.claude.json:/home/node/.claude.json \
  --volume ~/.gitconfig:/home/node/.gitconfig:ro \
  --volume ~/.config/gh:/home/node/.config/gh:ro \
  --workdir "$(pwd)" \
  --env DISABLE_AUTOUPDATER=1 \
  --cap-add=NET_ADMIN \
  --cap-add=NET_RAW \
  --user node \
  claude-code-dev:latest claude
```

Keep the project at its real path. Claude stores history and memory per path, so
projects all mounted at `/workspace` would share them.

The shared mount hides existing `~/.claude/skills` entries in the container.
To use both sets, change its destination to `/opt/shared/.claude/skills` and
start `claude --add-dir /opt/shared`.

## Leverage Dev Container CLI

```sh
npx @devcontainers/cli up --workspace-folder . --remove-existing-container
npx @devcontainers/cli exec --workspace-folder . claude
```

Then the `.devcontainer/devcontainer.json` could be:
```json
{
  "name": "Claude Code with Host Tools",
  "image": "claude-code-dev:latest",
  "remoteEnv": {
    "DISABLE_AUTOUPDATER": "1",
    "NPM_CONFIG_PREFIX": "",
    "NVM_DIR": "/home/node/.nvm"
  },
  "mounts": [
    "source=${localEnv:HOME}/.claude,target=/home/node/.claude,type=bind",
    "source=${localEnv:HOME}/.agents/skills,target=/home/node/.claude/skills,type=bind,readonly",
    "source=${localEnv:HOME}/.claude.json,target=/home/node/.claude.json,type=bind",
    "source=${localEnv:HOME}/.gitconfig,target=/home/node/.gitconfig,type=bind,readonly",
    "source=${localEnv:HOME}/.config/gh,target=/home/node/.config/gh,type=bind,readonly"
  ],
  "workspaceFolder": "${localWorkspaceFolder}",
  "workspaceMount": "source=${localWorkspaceFolder},target=${localWorkspaceFolder},type=bind",
  "capAdd": [
    "NET_ADMIN",
    "NET_RAW"
  ],
  "remoteUser": "node",
  "postCreateCommand": "curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash",
  "postStartCommand": "unset NPM_CONFIG_PREFIX && . ~/.nvm/nvm.sh && nvm install 24 && nvm alias default 24 && echo '. ~/.nvm/nvm.sh' >> ~/.bashrc"
}
```
