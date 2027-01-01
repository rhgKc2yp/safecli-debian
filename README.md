# safecli-debian

Run unfamiliar command-line tools in a rootless Podman container instead of installing them on your host. Includes common CLI tools and development runtimes from Debian sid, with a choice of isolation profiles.

Linux · amd64 / arm64

## Quick start

You'll need Git, rootless Podman, cgroup v2, user namespaces and `pasta` (usually provided by the `passt` package).

Run these commands on your Linux host as a regular user, not with `sudo`. No local image build is needed.

```sh
git clone https://github.com/rhgKc2yp/safecli-debian.git
cd safecli-debian
podman pull ghcr.io/rhgkc2yp/safecli-debian-strict:latest
export IMAGE_PREFIX=ghcr.io/rhgkc2yp/safecli-debian
./safecli.sh strict demo
```

If your host shell is fish, use `set -gx IMAGE_PREFIX ghcr.io/rhgkc2yp/safecli-debian` instead of `export`.

You're now in a fish shell inside the `demo` sandbox. Try `python --version` or `node --version`. Type `exit` to return to the host.

To run a command without opening a shell:

```sh
./safecli.sh strict demo python --version
```

The same profile and name reopen an existing sandbox with its files and installed tools. Choose a different name for a separate workspace.

## Choose a profile

| Profile | Use when | Memory | PID limit |
| --- | --- | ---: | ---: |
| `strict` | Ordinary CLI tools; read-only root filesystem | 1.5 GiB | 192 |
| `usb` | A tool needs one USB, serial or hidraw device | 1.5 GiB | 192 |
| `nested` | A tool needs Bubblewrap; writable root filesystem and unconfined seccomp | 3 GiB | 384 |

Start with `strict`. The other profiles reduce isolation. All three are limited to two CPUs.

Networking is enabled by default. To create a sandbox without networking:

```sh
NETWORK=none ./safecli.sh strict offline
```

For USB access, pull the USB image and specify the device on your host (requires crun and device access permissions):

```sh
podman pull ghcr.io/rhgkc2yp/safecli-debian-usb:latest
USB_DEVICE=/dev/ttyUSB0 ./safecli.sh usb serial
```

For tools that need nested user namespaces:

```sh
podman pull ghcr.io/rhgkc2yp/safecli-debian-nested:latest
./safecli.sh nested sandbox
```

Nested sandbox support depends on your host's kernel and security policy.

## What's included

- Fish (default shell), Bash and Nano
- Git, SSH client, curl, wget, jq, ripgrep and archive tools
- Node.js, npm and Corepack (pnpm and Yarn shims)
- Python 3, pip, venv, virtualenv, pipx and uv
- Rust, Cargo, Go, GCC, Make and CMake

Package versions follow Debian sid; uv is installed from PyPI. Corepack may download pnpm or Yarn on first use.

## Files and tools

The sandbox's home directory is `/work`, backed by a dedicated Podman volume. Your host home directory is not mounted.

Copy a local file into your sandbox or retrieve a result from it (on the host):

```sh
podman cp ./my-tool safecli-strict-demo:/work/my-tool
./safecli.sh strict demo /work/my-tool --help
podman cp safecli-strict-demo:/work/output.txt ./output.txt
```

System directories in `strict` and `usb` are read-only. Install additional tools inside the sandbox under `/work`:

```sh
npm install -g typescript

python -m venv /work/venv
/work/venv/bin/pip install httpie

cargo install just
go install golang.org/x/tools/cmd/goimports@latest
```

The npm, pipx, Cargo and Go user bin directories are on `PATH`. To activate the Python environment in fish, run `source /work/venv/bin/activate.fish`. Recreate the venv if an image update changes the Python major/minor version.

If a tool needs to execute temporary files, use a location under `/work` rather than the non-executable `/tmp` in `strict` and `usb`:

```fish
mkdir -p /work/tmp
set -gx TMPDIR /work/tmp
```

## Manage sandboxes

Exiting a shell leaves the container running.

```sh
podman ps -a
podman stop safecli-strict-demo
./safecli.sh strict demo
```

### Update

Pull the latest image and recreate the container. Restarting alone does not apply image updates.

```sh
podman pull ghcr.io/rhgkc2yp/safecli-debian-strict:latest
podman stop safecli-strict-demo
podman rm safecli-strict-demo
./safecli.sh strict demo
```

The `/work` volume is kept. Networking, USB device selection and image selection are fixed when a container is created. Use a new name or recreate the container to change them.

### Delete

Remove the container as above, then remove its volume **only if you no longer need its files**:

```sh
podman volume rm safecli-vol-strict-demo
```

## Reference

```text
./safecli.sh {strict|usb|nested} NAME [COMMAND [ARG...]]
```

| Variable | Purpose |
| --- | --- |
| `IMAGE_PREFIX` | Use `ghcr.io/rhgkc2yp/safecli-debian` for the published images |
| `IMAGE_TAG` | Image tag (default: `latest`) |
| `IMAGE` | Exact image reference (overrides prefix and tag) |
| `NETWORK` | `pasta` (default), `slirp4netns` or `none` |
| `USB_DEVICE` | Device path when creating a USB sandbox |

Set `IMAGE_PREFIX` again in each new host terminal. The launcher does not pull images automatically.

If `/work` is not writable, remove and recreate the container while keeping its named volume.

Want to build your own image? See [Building locally](docs/build.md).

## Security

Containers share the host kernel. No host home directory, SSH agent, display or Podman socket is shared, but programs can access everything in their own `/work` volume and reach the local network by default. Keep secrets out of the sandbox and use a VM for high-risk software.

See [SECURITY.md](SECURITY.md) for isolation details, image verification and updates.

## License

[MIT](LICENSE). Bundled software remains under its upstream licenses; see [third-party notices](THIRD_PARTY_NOTICES.md).
