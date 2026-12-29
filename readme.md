# mdev

Linux local VM environment manager. Requires Python 3.11+, `cp`, and an executable
VM launcher. mdev does not build an OS, manage SDKs, download packages, or run
feature-specific guest tests.

## Everyday use

```sh
mdev create default --image out/images/system/disk.img --runner scripts/runner.sh
mdev list
mdev doctor default
mdev run default                  # Foreground, console also recorded
```

For a background VM:

```sh
mdev start default
mdev show default
mdev logs default --follow
mdev stop default
```

- [Managing VMs, guest disks and configuration](docs/instances.md)
- [Launcher contract and integration tests](docs/launcher.md)
