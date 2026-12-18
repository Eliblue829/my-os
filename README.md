# my-os

![Uploading image.png…]()


`upgrade`
```
sudo bootc upgrade
```
or
```
sudo bootc switch ghcr.io/eliblue829/my-os:latest
```

# Create an ISO image (Podman is required.)

standard: `/home/dani/.local/os-test/Containerfile.fedora`, `/home/dani/.local/os-test/config.toml`

`podman pull`
```
sudo podman pull ghcr.io/eliblue829/my-os:latest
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
  --type raw \
  --rootfs btrfs \
  --config /config.toml \
  ghcr.io/eliblue829/my-os:latest
```

```
sudo dd if=disk.raw of=/dev/sdX bs=4M status=progress conv=fsync
```
