# Dockerfiles
Personal Dockerfiles repository

## Shared agent skills

Keep personal [Agent Skills](https://agentskills.io/specification) in
`~/.agents/skills/<name>/SKILL.md` on the host. This
[harness-agnostic location](https://agentskills.io/client-implementation/adding-skills-support)
lets you share skills while keeping each tool's login and settings separate.

The Docker and Dev Container examples mount the same directory read-only.
[Codex](codex/README.md#run), [OpenCode v1](opencode/README.md#agent-skills)
and [OpenCode v2](opencode2/README.md#agent-skills) look in `~/.agents/skills`.
[Claude Code](claude-code/README.md#run) looks in `~/.claude/skills`, so only
the container path changes.

Recreate existing containers to pick up the mount. You can then edit skills
on the host without rebuilding the images.

## Build & run example
It's possible to build an image from a remote Dockerfile location and run it.
Here is an example with the nfc-tools Dockerfile.

### Build
Build with cloning:
```
docker build -t nfc-tools https://github.com/AndreMiras/dockerfiles.git#main:nfc-tools
```
Build without cloning (won't work with `COPY` commands).
```
docker build -t nfc-tools https://rawgit.com/AndreMiras/dockerfiles/main/nfc-tools/Dockerfile
```

### Run
```
docker run -it --rm --privileged -v /dev/bus/usb:/dev/bus/usb nfc-tools
```
