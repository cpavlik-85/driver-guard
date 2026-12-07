# driver-guard

A tiny shell script for **Proxmox / Debian / Ubuntu boxes with DKMS drivers** (NVIDIA, xone, ZFS add-ons...).

Kernel updates rebuild DKMS drivers automatically, until one day they don't. Then the box reboots,
the GPU is gone, and your transcoding / AI / passthrough stops. driver-guard tells you **before** you reboot:

- **After a kernel install** (via `/etc/kernel/postinst.d`): rebuilds the DKMS modules for the new kernel
  and warns you if one is missing, so you know not to reboot yet.
- **After every boot** (systemd oneshot): checks that `nvidia-smi` works, that `nouveau` didn't grab the card,
  and that your modules are there. If not, it tries one `dkms autoinstall` and then warns you.

Warnings go to the system log and, optionally, to your phone via [ntfy](https://ntfy.sh).
It never reboots and never removes anything.

## Install

```sh
sudo install -m 755 driver-guard /usr/local/sbin/driver-guard
sudo install -m 755 zz-driver-guard /etc/kernel/postinst.d/zz-driver-guard
sudo install -m 644 driver-guard.conf.example /etc/default/driver-guard   # then edit it
sudo install -m 644 driver-guard.service /etc/systemd/system/
sudo systemctl enable driver-guard
```

Test: `sudo driver-guard kernel $(uname -r)` (silent when everything is fine) and `sudo BOOT_DELAY=0 driver-guard boot`.

## Why

After a kernel update on my Proxmox node, `nouveau` grabbed the GTX 1080 and the NVIDIA driver
was gone at boot: Jellyfin transcoding and the local AI stopped. This script would have warned me first.

## License

MIT
