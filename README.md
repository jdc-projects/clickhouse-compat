# clickhouse-compat

Patched [ClickHouse](https://clickhouse.com) Docker image that swaps the
official image's AVX2 (`x86-64-v3`) binary for upstream's **compat**
(plain `x86-64` / SSE2-baseline) build, so ClickHouse can run on **CPUs without
AVX2** (e.g. Intel Ivy Bridge / Xeon E5-**v2**).

> ## ⚠️ This relies on an officially UNSUPPORTED build of ClickHouse
>
> Use only if you have no AVX2-capable hardware. The compat build is provided by
> ClickHouse on a **best-effort basis only**, is **not officially supported**, is
> **not tested with the same intensity** as the normal build, **may be
> arbitrarily buggy**, and is **not published through production channels**
> (deb/rpm/Docker). Read the maintainers' own words:
>
> - *"It is generally a bad idea to rely on compat builds. They have always been provided on a best-effort basis, they are not officially supported (because not tested with the same intensity as normal builds), and they may be arbitrarily buggy."* — ClickHouse maintainer [@rschu1ze](https://github.com/rschu1ze), [issue #109740 comment](https://github.com/ClickHouse/ClickHouse/issues/109740#issuecomment-4923284563)
> - *"For production usage, we recommend deb/rpm packages or ClickHouse Docker images — these come without support for compat builds."* — [@rschu1ze](https://github.com/rschu1ze), [issue #109740 comment](https://github.com/ClickHouse/ClickHouse/issues/109740#issuecomment-4923410460)
>
> Background on the AVX2 requirement: ClickHouse raised its default x86 build
> target from `x86-64-v2` (SSE4.2) to `x86-64-v3` (AVX2/FMA/BMI) in
> [PR #105019](https://github.com/ClickHouse/ClickHouse/pull/105019). On a
> non-AVX2 CPU the official binary crashes with `Illegal instruction` — see
> [issue #109079](https://github.com/ClickHouse/ClickHouse/issues/109079) (the
> exact crash this image works around). There is **no runtime flag** to disable
> AVX2; it is compile-time. The hardware cutoff is **Haswell / Xeon E5 v3
> (2013)**.
>
> **If you can run AVX2-capable hardware, use the official
> `clickhouse/clickhouse-server` image instead.** This image exists solely for
> hosts that physically cannot run it.

## How it works

ClickHouse is a single multi-call binary: every `clickhouse-*` command
(`server`, `client`, `keeper`, `extract-from-config`, …) is a symlink to
`/usr/bin/clickhouse`. This image:

1. `FROM clickhouse/clickhouse-server:head` (official image — keeps its
   entrypoint, config layout, user, dirs).
2. Downloads the official compat binary from
   `https://builds.clickhouse.com/master/amd64compat/clickhouse` and **verifies
   it against a pinned sha256**.
3. Overwrites `/usr/bin/clickhouse` with the compat binary — every symlink now
   resolves to the SSE2 build.

Nothing else in the image is changed.

## Versioning / pinning (source-controlled)

ClickHouse publishes compat binaries **only for the rolling `master` branch** —
there are no versioned compat builds (versioned URLs return 403) and no compat
Docker image. We therefore pin by the **sha256 of the master compat binary**,
stored as `CLICKHOUSE_COMPAT_SHA256` in the workflow:

- Every build re-downloads the binary and **fails loudly if its digest no longer
  matches the pin** (i.e. ClickHouse `master` has moved).
- Updating ClickHouse = fetch the new binary, compute its sha256, update
  `CLICKHOUSE_COMPAT_SHA256`, commit to `trunk` → push triggers a rebuild.
- The `validate` job captures and records the human-readable version
  (`clickhouse server --version`) as an image label.

So each published image is reproducible and tied to a specific ClickHouse
commit, identified by digest.

## Image

Published to GitHub Container Registry:

```
ghcr.io/jdc-projects/clickhouse-compat
```

Tags:

```
compat-<compat-binary-sha256-prefix>-img-<patch-version>
latest
```

For example:

```
ghcr.io/jdc-projects/clickhouse-compat:compat-2c267f1f2f48-img-1.0.0
ghcr.io/jdc-projects/clickhouse-compat:latest
```

## Building

The `Create and publish a ClickHouse compat Docker image` workflow builds and
pushes to GHCR on push to `trunk` (and manual dispatch).

To build locally:

```sh
docker build \
  --build-arg CLICKHOUSE_COMPAT_URL=https://builds.clickhouse.com/master/amd64compat/clickhouse \
  --build-arg CLICKHOUSE_COMPAT_SHA256=$(curl -fsSL https://builds.clickhouse.com/master/amd64compat/clickhouse | shasum -a 256 | awk '{print $1}') \
  -t clickhouse-compat:test \
  docker
```

## Licensing

ClickHouse is Apache-2.0 licensed; so is this wrapper. See [LICENSE](LICENSE).
The compat binary inside the image is downloaded unmodified from ClickHouse's
build server. This project is not affiliated with or endorsed by ClickHouse.
