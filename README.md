<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/97e35ca6-573f-4d13-bf89-2c843e6f8cf3" />

## Upgrade
```
sudo bootc upgrade
```
or
```
sudo bootc switch ghcr.io/eliblue829/my-os:latest
```

## Create an iso image (그냥 실버블루 iso 쓰면 편하게 설치할 수 있어요. 이유를 모르겠는데 anaconda가 안돼요. tty로 설치 가능한데.. 복잡해요.)

standard: `/home/dani/.local/os-test/config.toml`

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
  -v /var/home/dani/.local/os-test/config.toml:/config.toml \
  ghcr.io/osbuild/bootc-image-builder:latest \
  --type anaconda-iso \
  --rootfs btrfs \
  --config /config.toml \
  localhost/my-os:latest
```

```
sudo dd if=/var/home/dani/output/image/disk.raw of=/dev/sdX bs=4M status=progress conv=fsync
```

## Build and Install Locally
1. Build the image locally
```
sudo podman build -t my-os -f /var/home/dani/.local/os-test/Containerfile.my-os
```
2. Switch to the custom image (First time only)
```
sudo bootc switch --transport containers-storage localhost/my-os:latest
```
3. Upgrade the system
```
sudo bootc upgrade
```


