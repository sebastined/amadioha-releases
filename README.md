# Amadioha releases

Amadioha is a security operations platform: agents and container monitors feed
a detection engine with SigmaHQ rules, IP reputation enriches what it finds, and
one console shows alerts, hosts, image scans and exploited CVEs in one place.

This repository holds the install files for each release. The source code is
not public.

## What a release contains

| File | What it is |
|---|---|
| `amadioha-<version>.tar.gz` | The install bundle: `install.sh`, the compose file, the agents for Linux, macOS, Windows, containers and Kubernetes, and the install guide (`INSTALL.md`) |
| `SHA256SUMS` | The bundle's checksum |
| `amadioha-soc` `.deb` and `.rpm` | The server as a package, for Ubuntu, Debian and the RHEL family (Rocky, Alma, RHEL, Fedora) |
| `amadioha-agent` `.deb` and `.rpm` | The Linux agent that sends a host's logs and metrics to the server |
| `SHA256SUMS-packages` | The packages' checksums |
| `amadioha-install-native.sh` | From 1.0.0-rc.5: installs Amadioha without Docker, from the packages below, after checking their signature |
| `amadioha-soc-indexer`, `-manager`, `-dashboard` `.deb` and `.rpm` | From 1.0.0-rc.5: the server as native packages (systemd services, no Docker), per architecture |
| `SHA256SUMS-native-<arch>` | The native packages' checksums |
| `amadioha-agent-<version>.tgz` | The agent's Helm chart, for Kubernetes |
| `*.sigstore.json`, `cosign.pub` | Signatures of the checksum files, and the key to check them with (below) |

Releases marked *Pre-release* are release candidates. A release candidate's
packages carry its version with a dot: for `v1.0.0-rc.3` the bundle is
`amadioha-1.0.0-rc.3.tar.gz` and the Ubuntu package
`amadioha-soc_1.0.0.rc.3_all.deb`.

## Install

You need a Linux host with Docker Engine and Compose v2 (from
[Docker's repositories](https://docs.docker.com/engine/install/)), and at least
2 vCPU, 4 GB of memory and 40 GB of disk.

With the bundle:

```sh
version=1.0.0
base=https://github.com/sebastined/amadioha-releases/releases/download/v$version
curl -fsSLO "$base/amadioha-$version.tar.gz"
curl -fsSLO "$base/SHA256SUMS"
sha256sum -c --ignore-missing SHA256SUMS
tar xzf "amadioha-$version.tar.gz" && cd "amadioha-$version"
./install.sh --admin-email you@example.com
```

Or with a package, on Ubuntu or Debian:

```sh
curl -fsSLO "$base/amadioha-soc_${version}_all.deb" && sudo apt install "./amadioha-soc_${version}_all.deb"
sudo amadioha-soc-setup --admin-email you@example.com
```

and on the RHEL family:

```sh
curl -fsSLO "$base/amadioha-soc-$version-1.noarch.rpm" && sudo dnf install "./amadioha-soc-$version-1.noarch.rpm"
sudo amadioha-soc-setup --admin-email you@example.com
```

Without Docker (from 1.0.0-rc.5), on Ubuntu 22.04, 24.04 or 26.04, Debian 12
or 13, or RHEL 9 or 10 and its rebuilds:

```sh
curl -fsSLO "$base/amadioha-install-native.sh"
sudo bash amadioha-install-native.sh --admin-email you@example.com
```

It checks the release's signature and each vendor's repository key before it
installs anything.

`install.sh` generates every secret, creates the first admin and prints how to
sign in. `INSTALL.md` in the bundle covers TLS for agents, single sign-on,
upgrades and backups.

## Kubernetes

Two Helm charts, from `oci://ghcr.io/sebastined/charts` (from 1.0.0-rc.4):
`amadioha` runs the platform (either edition) and `amadioha-agent` runs the
agent on every node. Make the secrets once with `kubernetes/make-secrets.sh`
from the bundle, then:

```sh
helm install amadioha oci://ghcr.io/sebastined/charts/amadioha \
  --namespace amadioha --version "$version"
```

Each chart's README, shown on Artifact Hub, covers the steps and settings;
`kubernetes/amadioha.yaml` in the bundle is the chart rendered, for
`kubectl apply` without Helm.

## Images

The containers come from the GitHub Container Registry (`ghcr.io/sebastined`)
and, as a mirror, Docker Hub (`docker.io/sebastined`). Every image is signed
with [cosign](https://docs.sigstore.dev/), so you can check one before
running it. Releases are signed with Amadioha's key, whose public half is
`cosign.pub` in this repository:

```sh
cosign verify --key cosign.pub ghcr.io/sebastined/amadioha-soc-manager:1.0.0
```

Each release's checksum files have a signature beside them
(`SHA256SUMS.sigstore.json`):

```sh
cosign verify-blob --key cosign.pub --bundle SHA256SUMS.sigstore.json SHA256SUMS
```

## Licence

From 1.0.0-rc.5, the standalone edition, the agents and the charts are free
to use, including to monitor other organisations as a service, under the
Amadioha Free Use License 2.0 (`LICENSE`, also in `licenses/`). The MSP
edition is paid, under the Amadioha MSP License 1.0
(`licenses/Amadioha-MSP-License-1.0.txt`); see
[licensing](https://amadioha.ikenga.ng/licensing). Releases up to rc.4 were
published under the Amadioha Free Use License 1.0. Amadioha is owned and
licensed by Ogasabi Nig Ltd. It includes third-party software under its own licences
(`THIRD_PARTY_NOTICES.md`).
