# hermes-worker — custom sandbox image for Hermes Agent
# Replaces: nikolaik/python-nodejs:python3.11-nodejs20
#
# Usage:
#   terminal:
#     backend: docker
#     docker_image: "ghcr.io/zefiroconsultancy/hermes-worker:latest"

ARG THORNODE_IMAGE=registry.gitlab.com/thorchain/thornode:mainnet

# ── Stage 1: extract thornode binary + libs ──────────────────────────────
FROM ${THORNODE_IMAGE} AS thornode
# nothing to do — just need the files

# ── Stage 2: runtime ─────────────────────────────────────────────────────
FROM nikolaik/python-nodejs:python3.11-nodejs20

# Avoid interactive prompts
ENV DEBIAN_FRONTEND=noninteractive

# System deps
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates \
      ripgrep \
      git \
      curl \
    && rm -rf /var/lib/apt/lists/*

# uv (fast Python package manager)
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

# Beancount (v3) + beanquery (bean-query CLI, separate in v3)
RUN uv pip install --system --no-cache beancount beanquery

# THORNode CLI
COPY --from=thornode /usr/bin/thornode /usr/local/bin/thornode
COPY --from=thornode /usr/lib/libwasmvm.x86_64.so /usr/local/lib/libwasmvm.x86_64.so
RUN ldconfig

# Smoke test
RUN thornode version && python -c "import beancount; print('beancount ok')"
