# BlueBuild Template &nbsp; [![bluebuild build badge](https://github.com/blue-build/template/actions/workflows/build.yml/badge.svg)](https://github.com/blue-build/template/actions/workflows/build.yml)

See the [BlueBuild docs](https://blue-build.org/how-to/setup/) for quick setup instructions for setting up your own repository based on this template.

After setup, it is recommended you update this README to describe your custom image.

## Installation

On an existing bootc-managed system, [verify the image](#verification) before
switching to it:

```bash
sudo bootc switch ghcr.io/ajkavanagh/fw13pro-os-slim:latest
sudo systemctl reboot
```

After rebooting, run `bootc status` and confirm that the booted image is
`ghcr.io/ajkavanagh/fw13pro-os-slim:latest`.

## Updates

To download and stage an update manually, run `sudo bootc upgrade`. Reboot to
boot into the staged update.

The `latest` tag tracks the latest published build. The
[build recipe](recipes/recipe.yml) uses `ghcr.io/ublue-os/silverblue-main:latest`
as its base, so a new build can move to a newer Fedora major release.

## ISO

If build on Fedora Atomic, you can generate an offline ISO with the instructions available [here](https://blue-build.org/how-to/generate-iso/#_top). These ISOs cannot unfortunately be distributed on GitHub for free due to large sizes, so for public projects something else has to be used for hosting.

## Verification

These images are signed with [Sigstore's Cosign](https://github.com/sigstore/cosign).
From the directory containing this repository's [public key](./cosign.pub), run:

```bash
cosign verify --key cosign.pub ghcr.io/ajkavanagh/fw13pro-os-slim:latest
```

This verifies the image currently published at `:latest`. To require signature
verification on future pulls, the host must have a container signature policy
that trusts this image's signing key. With that policy in place, use
[`bootc switch --enforce-container-sigpolicy`](https://bootc-dev.github.io/bootc/man/bootc-switch.8.html)
with the same image reference.
