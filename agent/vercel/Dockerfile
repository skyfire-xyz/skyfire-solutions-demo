# Pin base image to same version as MCP servers
FROM node:24.22.1-alpine3.24 AS base

# Pinned Doppler CLI (static binary), copied into the runner stage
FROM dopplerhq/cli:3.76.5 AS doppler

# Stage 1: Install dependencies
FROM base AS deps
WORKDIR /app
COPY package.json yarn.lock ./
RUN yarn install --frozen-lockfile

# Stage 2: Build the application
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN yarn build

# Stage 3: Production server
FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
# Doppler CLI, so Render can run the service as `doppler run -- <start command>`
COPY --from=doppler /bin/doppler /usr/local/bin/doppler

EXPOSE 3000
CMD ["node", "server.js"]