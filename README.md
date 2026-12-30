<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/97e35ca6-573f-4d13-bf89-2c843e6f8cf3" />

## Upgrade
```bash
sudo bootc upgrade
```

## Create an iso image (그냥 실버블루 iso 쓰면 편하게 설치할 수 있어요. 이유를 모르겠는데 anaconda가 안돼요. tty로 설치 가능한데.. 복잡해요.)

standard: `/home/dani/.local/os-test/config.toml`

`podman pull`
```bash
sudo podman pull ghcr.io/eliblue829/my-os:latest
```
`podman run` (mkdir -p output)
```bash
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
## Create a raw image
```bash
sudo podman run --rm -it --privileged \
  --pull=newer \
  --security-opt label=type:unconfined_t \
  -v $(pwd)/output:/output \
  -v /var/lib/containers/storage:/var/lib/containers/storage \
  -v /var/home/dani/.local/os-test/config.toml:/config.toml \
  ghcr.io/osbuild/bootc-image-builder:latest \
  --type raw \
  --rootfs btrfs \
  --config /config.toml \
  localhost/my-os:latest
```

## Install to SSD via Bootable USB
> **주의:** 실행 전 반드시 `lsblk` 명령어로 대상 디스크(`/dev/sdX` 또는 `/dev/nvme0n1`)를 정확히 확인하세요.

1. **RAW 이미지를 USB에 굽기** (호스트 PC에서 실행)
```bash
sudo dd if=/var/home/dani/output/image/disk.raw of=/dev/sdX bs=4M status=progress conv=fsync
```

2. **USB로 부팅 후 SSD에 OS 설치하기** (라이브 환경에서 실행)
```bash
sudo bootc install to-disk --via-loopback --wipe --filesystem btrfs /dev/sdX
```

## Build and Install Locally
1. Build the image locally
```bash
sudo podman build -t my-os -f /var/home/dani/.local/os-test/Containerfile.my-os
```
2. Switch to the custom image (First time only)
```bash
sudo bootc switch --transport containers-storage localhost/my-os:latest
```
3. Upgrade the system
```bash
sudo bootc upgrade
```
