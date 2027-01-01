# Building locally

You can use the published images without building anything. To build or customize your own images, you'll need the same Linux and rootless Podman setup described in the [README](../README.md#quick-start).

Clone the repository if you haven't already:

```sh
git clone https://github.com/rhgKc2yp/safecli-debian.git
cd safecli-debian
```

## Build

Build the profile you need. These commands refresh the base image and rebuild without cached layers:

```sh
podman build --pull=always --no-cache -f Containerfile.strict -t localhost/safecli-debian-strict:latest .
podman build --pull=always --no-cache -f Containerfile.usb -t localhost/safecli-debian-usb:latest .
podman build --pull=always --no-cache -f Containerfile.nested -t localhost/safecli-debian-nested:latest .
```

All three use the shared [toolchain installation script](../scripts/install-cli-toolchain.sh). Debian sid packages are upgraded during the build; the uv CLI is downloaded from PyPI. Builds need network access and can fail during Debian sid package transitions.

## Run

Select the local image prefix when launching your sandbox:

```sh
IMAGE_PREFIX=localhost/safecli-debian ./safecli.sh strict local-demo
```

Use a new sandbox name when switching images, or remove the old container while keeping its named volume. Rebuilding an image does not update existing containers.

For USB, nested and offline usage, see [Choose a profile](../README.md#choose-a-profile).
