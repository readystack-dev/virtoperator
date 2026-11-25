# virt-operator: ReadyStack build kit

The offline build kit for the Docker image `readystack/virtoperator:v1.9.1-CE-debian12-r2`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v1.9.1-CE-debian12-r2](https://github.com/readystack-dev/virtoperator/releases/tag/v1.9.1-CE-debian12-r2)
- Image: [`docker.io/readystack/virtoperator:v1.9.1-CE-debian12-r2`](https://hub.docker.com/r/readystack/virtoperator/tags), manifest digest `sha256:be9ccc3a11c3ebcf9701ce573df96a8140dd7d4d41be5d747bde72729ea3fe78`
- Product page: https://readystack.dev/products/virtoperator
- Source and build recipe: https://readystack.dev/products/virtoperator/recipe
- Build trail: https://readystack.dev/products/virtoperator/trail/v1.9.1-CE-debian12-r2
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=virtoperator

## The image

virt-operator installs, configures and upgrades KubeVirt: it reads the KubeVirt custom resource and deploys virt-api, virt-controller, virt-exportproxy and virt-handler (with the images named in its environment), and keeps them at the declared version.

## Who uses virt-operator and why

Kubernetes cluster administrators who run virtual machines in their clusters with KubeVirt.

virt-operator installs KubeVirt and manages the lifecycle of its core components: it deploys them when a KubeVirt resource is created and rolls out new versions when that resource or the operator is updated.

A typical use: An administrator adds virtual machine support to a cluster by applying the operator and then a KubeVirt resource, and virt-operator deploys the rest of KubeVirt. Later, an upgrade is a change to that resource, and virt-operator rolls out the new version while existing virtual machines keep running.

From the upstream project's own description: https://kubevirt.io/user-guide/cluster_admin/installation/, https://kubevirt.io/user-guide/cluster_admin/updating_and_deletion/, https://github.com/kubevirt/kubevirt/blob/main/docs/components.md.

## This release

- Docker Scout policy grade at release: **A** (94%), graded 2026-11-08 with `docker scout policy` (CLI 1.26.0, docker-default configuration).
  - Docker Scout counts 3 packages with copyleft licences (GPL, LGPL), all of them operating-system packages (it counts only packages whose licence it can read; the SBOM lists every component).
- Signed with ReadyStack's release key (fingerprint `04daa92344a52dbc`): https://readystack.dev/keys/cosign.pub.
- Runs as a non-root user (`1001`).
- Attestations on the image: an SPDX SBOM and SLSA provenance v1.
- Rebuilt from this kit with network egress blocked on 2026-11-08; the rebuilt image digest is the published one.
- Base: Debian 12.

The current grade, measured again every day, is on https://readystack.dev/products/virtoperator.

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

— ReadyStack · https://readystack.dev
