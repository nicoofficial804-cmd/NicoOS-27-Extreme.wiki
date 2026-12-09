# Download

The ISO is published on the NicoOS 27 Extreme SourceForge project:

- Project: https://sourceforge.net/projects/nicoos-27-extreme/
- Files: https://sourceforge.net/projects/nicoos-27-extreme/files/

Each build publishes one complete image, named
`NicoOS-27-Extreme-YYYY.MM.DD-x86_64.iso` (UTC build date), together with its
`.sha256` checksum and `.manifest` build metadata. There are no parts to join.

## Download

Pick the newest `.iso` in the Files section, or use `curl` (SourceForge
redirects to a nearby mirror):

```sh
iso="NicoOS-27-Extreme-YYYY.MM.DD-x86_64.iso"
base="https://sourceforge.net/projects/nicoos-27-extreme/files"
curl -fL -o "$iso" "$base/$iso/download"
curl -fL -o "$iso.sha256" "$base/$iso.sha256/download"
sha256sum -c "$iso.sha256"
```

On macOS replace `sha256sum` with `shasum -a 256 "$iso"`.

The `DOWNLOAD-FULL-ISO.sh` helper from the repository does the same thing and
works out the current filename from SourceForge:

```sh
curl -fLO https://raw.githubusercontent.com/nicoofficial804-cmd/NicoOS-27-Extreme/main/tools/download-full-iso.sh
chmod +x download-full-iso.sh
./download-full-iso.sh
```

## Verify

The downloaded ISO must match the SHA-256 published next to it:

```sh
sha256sum -c NicoOS-27-Extreme-YYYY.MM.DD-x86_64.iso.sha256
```

The `ISO1-stable` image published on SourceForge (build 2026.12.09) has SHA-256
`216109a93073243f35dec864c6c8bebafd55c6ef85984a3ad439634d1a5c3553`.

## Write to USB

```sh
# replace /dev/sdX with the USB device (check with lsblk)
sudo dd if=NicoOS-27-Extreme-YYYY.MM.DD-x86_64.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

On Windows use Rufus or balenaEtcher in DD mode. Writing erases the whole device.
