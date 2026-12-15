# Working with Devcontainers

Devcontainers are an easy way to run code inside a docker container during development. This is very advisable, because most code in your projects likely was not written by you, and could contain security risks when run as your (probably privileged) user on your machine.

Additionally, due to the rise of AI-assisted development, it is very advisable to run any AI agent inside a fully sandboxed environment, where they can't accidentally read and send contents of personal files or credentials used to run the app to the LLM provider or elsewhere on the internet.

## Background

This repo features two devcontainers:
- `dev--{repo}`: for human development and to run the app (`npm run dev`).
- `ai--{repo}`: for AI tools, not intended to run the app.

Both bind-mount the repo into `/workspace` (changes persist on the host).

### Env Files

- Dev env file: `~/code-envs/{repo}.env` (auto-created if missing).
- File is empty by default; add required secrets there.
- AI container gets no env file.
- Keeping env files outside the repo keeps them out of the `/workspace` bind mount.
- Another folder: set `DEVCONTAINER_ENV_DIR` to a path relative to your home folder, e.g. `export DEVCONTAINER_ENV_DIR=.config/envs` in your shell profile. The IDE reads it at its start, so restart the IDE after a change.

### AI Container

- Claude Code updates itself. Codex updates on every container start.
- `git` is read-only: a wrapper lets only reading commands through. It guards against mistakes; it is no security boundary.
- `.devcontainer/` and `.git/` are read-only: code from them runs on the host (`initializeCommand`, git hooks and config). The container gets no SSH key or git credentials.
- No ports are forwarded, not even detected ones.

### Getting Started (Development)

- Clone this repo
- Open it in an IDE that supports devcontainers (VS Code, WebStorm…)
- Ensure Docker is running
- Open the dev container (`.devcontainer/dev`)
- Inside the container: `npm run dev`

### Extensions

- Extensions are container-scoped (`devcontainer.json` for the opened container).
- AI extensions run only in `ai--{repo}`.

### Ports

- Dev container forwards `3000` (`npm run dev`, `nrd`, `npm run preview`).
- AI container forwards no app ports.

### Tech

This application's boilerplate was created with the following command (generated on https://vike.dev/new):
```sh
npm create vike@latest --- --react --tailwindcss --shadcn-ui --biome --shadcnUi
```

See more information about Vike on [Vike's website](https://vike.dev/start).

This application is only for demonstrative purposes, to show how to use devcontainers.
