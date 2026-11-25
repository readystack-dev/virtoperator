# virt-operator: ReadyStack build kit

The offline build kit for the Docker image `readystack/virtoperator:v1.9.1-CE-debian12-r2`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v1.9.1-CE-debian12-r2](https://github.com/readystack-dev/virtoperator/releases/tag/v1.9.1-CE-debian12-r2)
- Image: [`docker.io/readystack/virtoperator:v1.9.1-CE-debian12-r2`](https://hub.docker.com/r/readystack/virtoperator/tags), manifest digest `sha256:be9ccc3a11c3ebcf9701ce573df96a8140dd7d4d41be5d747bde72729ea3fe78`
- Product page: https://readystack.dev/products/virtoperator
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=virtoperator

virt-operator is distributed under its upstream licence (Apache-2.0); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v1.9.1-CE-debian12-r2 release](https://github.com/readystack-dev/virtoperator/releases/tag/v1.9.1-CE-debian12-r2): `ReadyStack-virtoperator-v1.9.1-CE-debian12-r2.tar.gz` (1.1 GB), SHA-256 `aca268af49dd7522357bc4b16469abf19430d00a1a084983ab5063bc45f0ca7f`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-virtoperator-v1.9.1-CE-debian12-r2.rebuild.json.sigstore ReadyStack-virtoperator-v1.9.1-CE-debian12-r2.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-virtoperator-v1.9.1-CE-debian12-r2.tar.gz
cd v1.9.1-CE-debian12-r2
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-virtoperator-v1.9.1-CE-debian12-r2.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/virtoperator/recipe. The complete kit is the release download. Each release is a tag here.
