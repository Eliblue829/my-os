# my-os

`podman pull`
```
sudo podman pull quay.io/dani618/fedora:latest
```
`podman run` (mkdir -p output)
```
sudo podman run --rm -it --privileged \
  --pull=newer \
  --security-opt label=type:unconfined_t \
  -v $(pwd)/output:/output \
  -v /var/lib/containers/storage:/var/lib/containers/storage \
  -v $(pwd)/.local/os-test/config.toml:/config.toml \
  ghcr.io/osbuild/bootc-image-builder:latest \
  --type anaconda-iso \
  --rootfs btrfs \
  --config /config.toml \
  quay.io/dani618/fedora:latest
```
