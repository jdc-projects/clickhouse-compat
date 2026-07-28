# Stage 1 - fetch the official ClickHouse "compat" binary (plain x86-64 / SSE2
# baseline) and verify it against a sha256 pinned in the workflow. The compat
# build is the only way to run modern ClickHouse on CPUs without AVX2 (e.g. Intel
# Ivy Bridge / Xeon E5 v2). It is explicitly NOT recommended or supported by
# upstream - see the repo README for details and references.
FROM alpine:3.20 AS fetch
ARG CLICKHOUSE_COMPAT_URL=https://builds.clickhouse.com/master/amd64compat/clickhouse
ARG CLICKHOUSE_COMPAT_SHA256
RUN apk add --no-cache curl \
 && curl -fsSL "$CLICKHOUSE_COMPAT_URL" -o /clickhouse \
 && printf '%s  /clickhouse\n' "$CLICKHOUSE_COMPAT_SHA256" | sha256sum -c - \
 && chmod +x /clickhouse

# Stage 2 - the official clickhouse-server image with its AVX2 (x86-64-v3)
# binary replaced by the compat binary. Every clickhouse-* command (server,
# client, keeper, extract-from-config, ...) is a symlink to /usr/bin/clickhouse,
# so a single swap covers all of them.
FROM clickhouse/clickhouse-server:head
ARG CLICKHOUSE_COMPAT_URL
LABEL org.opencontainers.image.title="clickhouse-compat" \
      org.opencontainers.image.description="ClickHouse official compat (x86-64/SSE2) build for non-AVX2 CPUs - see README for caveats" \
      org.opencontainers.image.source="${CLICKHOUSE_COMPAT_URL}"
COPY --from=fetch /clickhouse /usr/bin/clickhouse
RUN chmod +x /usr/bin/clickhouse
