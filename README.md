# task-mesh-agent

Lightweight WebSocket task runner for ephemeral environments.

## Overview

Provides a lightweight, stateless container runtime with dual light and browser profiles for isolated automated command execution.

## Container Profiles

- `light`: Go runtime (`task-mesh`) + CLI utilities (`Dockerfile.light`)
- `browser`: Playwright Chromium + CLI utilities (`Dockerfile.browser`)

## Automation Workflows

- `.github/workflows/container-build.yml` (Container Build): Builds and publishes `ghcr.io/53bathtub-jpf/task-mesh-agent:light` and `:browser`
- `.github/workflows/sandbox-run.yml` (Sandbox Run): On-demand dispatch runner

## Local Development

```bash
make test
make build
```
