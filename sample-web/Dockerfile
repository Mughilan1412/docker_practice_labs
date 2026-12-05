# Stage 1: Builder (uses cached alpine:latest)
FROM alpine:latest AS builder
WORKDIR /build
COPY . .
RUN ls -la /build > /build/site/context-files.txt && echo "Built at $(date -u)" > /build/site/build-info.txt

# Stage 2: Runtime (uses cached nginx:alpine)
FROM nginx:alpine
LABEL org.opencontainers.image.title="sample-web"

# Layer placed BEFORE changing ARG/ENV/COPY so rebuilds reuse this cached step
RUN echo "base-setup-complete" > /tmp/setup.txt

ARG APP_VERSION=1.0
ENV APP_VERSION=${APP_VERSION}

COPY --from=builder /build/site/ /usr/share/nginx/html/

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
