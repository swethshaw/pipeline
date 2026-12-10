# Multi-stage image: build the React app with Node 22, then serve it with nginx's stable 1.30 branch.
# Why these versions: Node 20 and nginx 1.25 are end-of-life and get no more security fixes.
# Build context is the repository root: docker build -f app/Dockerfile .
# ─── Stage 1: Build ───────────────────────────────────────────────────────────
FROM node:22-alpine AS builder

WORKDIR /app

# Reach into the frontend folder to get package files
COPY frontend/package.json frontend/package-lock.json* ./
# npm ci installs exactly what package-lock.json pins, so image builds are reproducible.
RUN npm ci --legacy-peer-deps

# Reach into the frontend folder to get the source code
COPY frontend/ .
RUN npm run build

# ─── Stage 2: Serve with Nginx ─────────────────────────────────────────────────
FROM nginx:1.30-alpine

# Copy built assets
COPY --from=builder /app/build /usr/share/nginx/html

# Grab nginx.conf from the ROOT directory
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Expose port
EXPOSE 80

# Healthcheck. 127.0.0.1, not localhost: localhost resolves to IPv6 here and nginx listens on IPv4 only.
HEALTHCHECK --interval=15s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -qO- http://127.0.0.1:80/health || exit 1

CMD ["nginx", "-g", "daemon off;"]