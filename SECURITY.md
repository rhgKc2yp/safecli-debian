# Security

## Isolation

Use the launcher rather than a plain `podman run`: the launcher applies the isolation settings.

All profiles run under rootless Podman with dropped capabilities, no new privileges and private PID, IPC and UTS namespaces. No host home directory, SSH agent, display or Podman socket is shared.

- `strict`: read-only root filesystem.
- `usb`: read-only root filesystem, with access to one explicitly allowed device.
- `nested`: writable root filesystem and an unconfined seccomp filter.

Networking is enabled by default and may reach the local network. Set `NETWORK=none` when creating an offline sandbox. Programs can access everything in their own persistent `/work` volume. Use a fresh sandbox for unrelated or untrusted tools.

Containers share the host kernel. Use a VM for higher-risk software.

## Image updates

Images are built from Debian sid (unstable) and normally refreshed about every three days. Sid has no separate stable-style security update feed; checking for pending package upgrades is not a vulnerability audit. Candidates are scanned on amd64 and arm64 before release. Scans block promotion for fixable HIGH and CRITICAL vulnerabilities, except for a narrowly verified false positive involving pip's bundled setuptools SBOM (CVE-2025-47273). Unfixed or undetected vulnerabilities may remain. A failed build or scan leaves the previous image available.

Pull a new image and recreate your container to update it. See [Update](README.md#update).

## Verification

Published image digests are signed with Cosign and have GitHub build provenance. Use the digest from the [publishing workflow](https://github.com/rhgKc2yp/safecli-debian/actions/workflows/publish-ghcr.yml).

```sh
IMAGE='ghcr.io/rhgkc2yp/safecli-debian-strict@sha256:<digest>'

cosign verify "$IMAGE" \
  --certificate-identity 'https://github.com/rhgKc2yp/safecli-debian/.github/workflows/publish-ghcr.yml@refs/heads/main' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'

gh attestation verify "oci://$IMAGE" -R rhgKc2yp/safecli-debian
```

For images published from a version tag, use the corresponding `@refs/tags/vX.Y.Z` workflow identity. Full per-architecture SPDX SBOMs and Trivy scan reports are available as workflow artifacts for 30 days. The full SBOM files have separate provenance attestations; an image-bound digest manifest records their SHA-256 hashes.

Registry cleanup normally removes old image versions after seven days, including old version tags and their signatures. The `latest` image is preserved, and cleanup is skipped if it is missing, ambiguous or stale. Keep a separate copy of the image and verification artifacts if you need to retain a specific digest.

## Reporting vulnerabilities

Report security issues privately through [GitHub](https://github.com/rhgKc2yp/safecli-debian/security) if private vulnerability reporting is enabled, or contact the maintainer privately.
