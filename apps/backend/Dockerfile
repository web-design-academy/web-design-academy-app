FROM node:22-alpine AS deps

RUN apk add --no-cache python3 make g++
RUN npm install -g pnpm

WORKDIR /workspace

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY apps/backend/package.json ./apps/backend/
COPY apps/frontend/package.json ./apps/frontend/
COPY packages/visual-editor/package.json ./packages/visual-editor/
COPY packages/visual-preview/package.json ./packages/visual-preview/
COPY packages/ui-styles/package.json ./packages/ui-styles/

COPY apps/backend/src ./apps/backend/src
RUN pnpm --filter @wda/backend deploy --legacy --prod --frozen-lockfile /runtime

FROM node:22-alpine

WORKDIR /app

COPY --from=deps /runtime/package.json ./package.json
COPY --from=deps /runtime/node_modules ./node_modules
COPY --from=deps /runtime/src ./src
RUN mkdir -p storage lessons

# npm/npx/corepack are not needed at runtime; npm bundles its own dependencies
# (e.g. cross-spawn CVE-2026-137199), which would otherwise show up in image scans
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
    /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack

ENV NODE_ENV=production
ENV PORT=3000

EXPOSE 3000

CMD ["node", "src/server.js"]
