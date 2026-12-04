FROM mcr.microsoft.com/devcontainers/base:trixie

RUN apt-get update && apt-get install -y --no-install-recommends \
    curl git ca-certificates build-essential \
    gh jq ripgrep fd-find fzf unzip \
    python3 python3-venv python3-pip pipx \
    && rm -rf /var/lib/apt/lists/*

ARG NODE_VERSION
RUN curl -fsSL https://deb.nodesource.com/setup_${NODE_VERSION}.x | bash - && \
    apt-get install -y nodejs && \
    rm -rf /var/lib/apt/lists/*

RUN npm install -g @openai/codex && codex --version

COPY bin/git /usr/local/bin/git
RUN chmod +x /usr/local/bin/git

# A new volume takes its owner and content from these dirs
COPY codex-config.toml /home/vscode/.codex/config.toml
RUN mkdir -p /home/vscode/.claude /home/vscode/.codex && \
    chown -R vscode:vscode /home/vscode/.claude /home/vscode/.codex

# Install as vscode, so that Claude Code can update itself
USER vscode
ENV PATH="/home/vscode/.local/bin:${PATH}"
RUN curl -fsSL https://claude.ai/install.sh | bash

WORKDIR /workspace
