ARG NODE_IMAGE=node:26-slim@sha256:a74d637856659a6f5bb7e8e815a0c9c0be1901711ae0d0279c1e8a53e8d0c27e

FROM ${NODE_IMAGE} AS base
# Node.js no longer ships Corepack, so pnpm comes from its own image
# (https://pnpm.io/docker), tagged with the version that `devEngines` pins,
# because `pmOnFail: ignore` keeps pnpm from switching to it.
COPY --from=ghcr.io/pnpm/pnpm:12.30.1@sha256:3124aecab7198bf53e203bad0cb9bb21e07840bffaad6482737bc7ec28c4a448 /opt/pnpm /opt/pnpm
RUN for bin in pnpm pn pnpx pnx; do ln -s "/opt/pnpm/$bin" "/usr/local/bin/$bin"; done
WORKDIR /app

FROM base AS prune
COPY . .
# The version that `pnpm-lock.yaml` resolves for the root's `turbo`, so the
# prune is reproducible.
RUN pnpm dlx turbo@2.11.17 prune @ankaa/server --docker

FROM base AS install
COPY --from=prune /app/out/json/ .
# `--filter-prod` leaves out the workspace packages that the server reaches
# only through devDependencies, such as `@ankaa/eslint`, whose own
# dependencies `--prod` alone would install (https://pnpm.io/filtering).
RUN pnpm install --frozen-lockfile --prod --filter-prod "@ankaa/server..."
COPY --from=prune /app/out/full/ .

FROM ${NODE_IMAGE}
WORKDIR /app
COPY --from=install /app .
USER node
CMD ["node", "apps/server/src/server.ts"]
