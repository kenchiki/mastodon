ARG RUBY_VERSION=4.0.10
ARG NODE_VERSION=26.13

FROM node:${NODE_VERSION}-trixie-slim AS node
FROM ruby:${RUBY_VERSION}-slim-trixie

COPY --from=node /usr/local/bin/ /usr/local/bin/
COPY --from=node /usr/local/lib/ /usr/local/lib/

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
      build-essential ca-certificates curl ffmpeg git libgmp-dev libicu-dev \
      libidn-dev libpq-dev libssl-dev libvips42t64 libyaml-dev pkg-config \
      shared-mime-info tzdata zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace/mastodon
