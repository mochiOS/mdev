# Launcher contract and integration tests

## Launcher contract

The launcher receives `MDEV_IMAGE` (the private raw disk) and `MDEV_RUNTIME_DIR`
(the VM's runtime directory). It must preserve that directory, use the supplied
disk, remain in the foreground and keep its emulator/helpers in its process group.
It must not daemonize them into other sessions or close the inherited lifecycle
lock before its emulator exits. Launchers are **trusted local executable code**,
not sandboxed packages. mdev never runs scripts found inside an input image.

mdev captures stdout/stderr and supervises the whole launcher process group.
Interrupts are forwarded; helpers left behind by an exited launcher are terminated.
The leader remains unreaped until group cleanup so its process-group number cannot
be reused by an unrelated process during cleanup.

`stop` asks the live supervisor to send SIGTERM, waits up to 10 seconds, then uses
SIGKILL if necessary. Change the grace period with `--timeout`; `--force` requests
SIGKILL immediately. **This terminates the emulator, not a guest OS shutdown**;
shut down from inside the guest first when filesystem consistency matters.

Control uses a per-user Linux abstract Unix socket with kernel peer-credential
checks. It supports status/stop only. No command signals a PID loaded from a
state file. Per-VM locks prevent duplicate launches, configuration changes and
removal while active. The lock is also inherited by the launcher. If a supervisor
is forcibly killed while a launcher survives, commands fail safely rather than
signal a recorded PID; inspect the local processes manually. Abstract sockets
work with long store paths and disappear automatically on close.

## mochiOS integration

`mmake bootstrap` installs the checkout-backed command. `mmake run` builds its
image using the current OS graph and starts a named environment via mdev;
`mmake run-existing` skips the build. Existing VM settings are preserved. The
mochiOS launcher owns Secure Boot, hardware and display policy; mdev does not.

## Tests

```sh
python3 -m unittest discover -s tests -v
```

Tests cover lifecycle races, locking, persistent/fresh disks, authenticated
control, stale-PID safety, forced stops, descendant cleanup, backend failures,
logs, configuration and a real QEMU/TCG launch when QEMU is installed. They use
private tiny test images, never physical disks. Unix socket access is required.
