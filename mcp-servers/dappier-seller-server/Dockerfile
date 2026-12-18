# syntax=docker/dockerfile:1
FROM --platform=linux/amd64 node:24.22.1-alpine3.24 as build

WORKDIR /app
ARG NPM_TOKEN
ENV NPM_TOKEN=$NPM_TOKEN
COPY package.json yarn.lock .npmrc ./
RUN yarn install --frozen-lockfile
COPY tsconfig.json tsconfig.json
COPY src src
COPY lib lib

RUN yarn tsc
RUN yarn install --prod --frozen-lockfile

# Pinned Doppler CLI (static binary), copied into the final stage
FROM --platform=linux/amd64 dopplerhq/cli:3.76.5 AS doppler

FROM --platform=linux/amd64 node:24.22.1-alpine3.24


RUN apk add --no-cache tini
# Tini is now available at /sbin/tini
# Render.com overrides entrypoint
ENTRYPOINT ["/sbin/tini", "--"]

# Doppler CLI, so Render can run the service as `doppler run -- <start command>`
COPY --from=doppler /bin/doppler /usr/local/bin/doppler

EXPOSE 4000


# Copy built files
ENV NODE_ENV=production
ENV APP_ENV=qa
ARG GIT_COMMIT
ENV GIT_COMMIT=$GIT_COMMIT
WORKDIR /app
COPY package.json .
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/build ./build
COPY --from=build --chown=node:node /app/tsconfig.json ./tsconfig.json
COPY --from=build --chown=node:node /app/lib ./lib

USER node

CMD ["yarn", "start"]
