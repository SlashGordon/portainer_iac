# CloudCLI UI (github.com/siteboon/claudecodeui) with the Claude Code CLI, for claudecodeui.yml.
# Upstream only publishes Docker Sandbox templates (sbx microVMs), no image for a plain
# Docker host, so the stack builds this one. Bump the two versions to update.
FROM node:22-trixie-slim

ARG CLOUDCLI_VERSION=1.37.12
ARG CLAUDE_CODE_VERSION=2.1.337

# git/ssh for the projects, ripgrep for Claude's search, build tools for native npm modules
# (node-pty, better-sqlite3, bcrypt here; whatever the projects need later).
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates curl git openssh-client less procps jq ripgrep sqlite3 unzip \
      build-essential python3 \
 && rm -rf /var/lib/apt/lists/*

RUN npm install -g --no-audit --no-fund \
      "@cloudcli-ai/cloudcli@${CLOUDCLI_VERSION}" \
      "@anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}" \
 && npm cache clean --force \
 && corepack enable \
 && cloudcli version \
 && claude --version \
 && mkdir -p /workspaces \
 && chown node:node /workspaces

# Runs as the image's `node` user (uid 1000): Claude Code refuses to skip permission
# prompts as root, and files it writes into the mounted projects belong to uid 1000.
USER node
ENV HOME=/home/node \
    HOST=0.0.0.0 \
    SERVER_PORT=3001 \
    WORKSPACES_ROOT=/workspaces
WORKDIR /workspaces

EXPOSE 3001
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
  CMD curl -fsS -o /dev/null http://127.0.0.1:3001/ || exit 1

CMD ["cloudcli", "start"]
