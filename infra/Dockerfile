FROM node:24-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
ENV VITE_DEMO_MODE=true
ARG SOURCE_SHA=unknown
RUN npm run build
RUN node -e "const fs = require('node:fs'); const commit = process.env.SOURCE_SHA; if (commit !== 'unknown' && !/^[a-f0-9]{40}$/.test(commit)) throw new Error('Invalid source SHA'); fs.writeFileSync('dist/build-info.json', JSON.stringify({ commit }));"

FROM nginx/nginx-unprivileged:1.30.7-alpine@sha256:0c53a1f2890c3526bfd201440f0fd3970e5b78f80630f58284aad0d34b5ec7bd
COPY infra/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
RUN nginx -t
EXPOSE 8080