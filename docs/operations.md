# Operations

## Install

```bash
sudo ./install.sh --account +31612345678 --device-name HomeOps-Signal --version 0.14.5 --sha256 SHA256
```

Use multi-account daemon mode by omitting `--account`:

```bash
sudo ./install.sh --no-link --version 0.14.5 --sha256 SHA256
```

In multi-account mode, JSON-RPC calls must include the `account` parameter.

## Pin a Release

```bash
sudo ./install.sh --version 0.14.5 --sha256 SHA256 --account +31612345678
```

Pinning is recommended when rebuilding production hosts because it avoids surprise changes from the latest upstream release.

## Preview Changes

Dry-run mode prints the selected install mode, package plan, files to write, bind address, verification mode, and hardening choices without requiring root or changing the system:

```bash
./install.sh --dry-run --account +31612345678 --version 0.14.5
```

## Artifact Verification

Missing verification inputs stop an install or upgrade before package or network operations. A default `--dry-run` still works without a checksum. The installer may bootstrap curl, CA certificates and util-linux before verifying the artifact. It verifies the artifact before installing the remaining packages or running a requested `--apt-upgrade`.

Use `--sha256` when you already have the expected release artifact digest:

```bash
sudo ./install.sh --version 0.14.5 --sha256 SHA256 --account +31612345678
```

Use `--checksum-url` when you publish or trust a checksum file containing the selected artifact name:

```bash
sudo ./install.sh --version 0.14.5 --checksum-url https://example.com/signal-cli-checksums.txt --account +31612345678
```

Unverified installs require an explicit unsafe opt-in:

```bash
sudo ./install.sh --verify none --allow-unverified-download --version 0.14.5 --account +31612345678
```

## JVM Mode

```bash
sudo ./install.sh --install-mode jvm --account +31612345678 --version 0.14.5 --sha256 SHA256
```

JVM mode requires Java 25. The installer tries to install `openjdk-25-jre-headless` or `openjdk-25-jre` from apt when Java 25 is missing.

## Service Files

The installer writes:

```text
/etc/default/signal-cli
/usr/local/sbin/signal-cli-daemon-start
/etc/systemd/system/signal-cli.service
/var/lib/signal-cli
```

The data directory contains linked-device state and should be treated as sensitive.

The generated daemon wrapper uses `--no-receive-stdout` to keep received message contents out of service stdout. The initial receive pass also discards message stdout while retaining stderr diagnostics. During a `--no-link` reinstall with an active daemon, the installer skips that pass to avoid competing for the account lock.

To apply these wrapper changes to an existing installation, rerun `install.sh` with `--no-link`, the same account, bind address, and hardening options, and a pinned version with its matching checksum. The binary-only upgrade script does not rewrite the wrapper.

## Install Recovery

The installer keeps private copies of the runtime configuration, wrapper and unit until it commits the installation. On failure or a handled interruption it restores those files and the previous binary link, reloads systemd if the unit changed, and attempts to return the service to its previous running state. It removes newly created service files if none existed before. If restoration fails, check the reported recovery directory and protect its contents.

The installer enables the service at boot only after the health check succeeds. A failed install does not undo package changes, host hardening already applied, service user creation or linked-device changes. Back up existing device state before relinking.

## Health Check

```bash
curl -i http://127.0.0.1:8080/api/v1/check
```

Automated health checks require HTTP 200 and an active `signal-cli.service`. They ignore curl configuration files, bypass proxies, reject redirects and probe loopback when the configured listener uses `0.0.0.0` or `[::]`. The installer leaves journal output out of its diagnostics. Review service logs privately, especially on hosts with older installations.

If the check fails:

```bash
systemctl status signal-cli --no-pager
journalctl -u signal-cli -n 100 --no-pager
```

## Restart

```bash
sudo systemctl restart signal-cli
```

## Upgrade signal-cli

Upgrade only changes the installed binary and symlink. It does not relink the Signal device or remove `/var/lib/signal-cli`.
The upgrade script is non-interactive apart from sudo/root escalation. It does not ask for the Signal account number, does not relink a device, and does not modify `/var/lib/signal-cli`.
Replacement artifacts are staged and validated under `/opt` before activation. If restart or health checking fails after activation, the script restores the previous binary and restarts the service; if automatic recovery cannot complete, it preserves the recovery files and prints their location.
When replacing a build with the same version and installation mode, keep the original artifact and checksum. After a successful replacement, reinstall that artifact to recover the earlier build. Both builds use the same path, so a version rollback cannot distinguish them.
For safe rollback, `/usr/local/bin/signal-cli` must be the installer-managed symlink. Install and upgrade refuse to overwrite a regular file at that path; move a manually installed executable aside before continuing.
Install, upgrade, rollback, and uninstall operations are serialized with a root-owned lifecycle lock under `/run`. A concurrent lifecycle command exits without changing the active installation.

Preview:

```bash
scripts/upgrade-signal-cli.sh --dry-run --version 0.14.6 --install-mode native --sha256 SHA256
```

Run:

```bash
sudo scripts/upgrade-signal-cli.sh --version 0.14.6 --install-mode native --sha256 SHA256
```

Skip service restart when you want to restart manually:

```bash
sudo scripts/upgrade-signal-cli.sh --version 0.14.6 --install-mode native --sha256 SHA256 --no-restart
```

## Roll Back signal-cli

Rollback switches `/usr/local/bin/signal-cli` back to an existing version under `/opt` and restarts the service. It does not delete any installed versions.
Rollback only switches the `/usr/local/bin/signal-cli` symlink to an already-installed version under `/opt`.

Preview:

```bash
scripts/rollback-signal-cli.sh --dry-run --to-version 0.14.5 --install-mode native
```

Run:

```bash
sudo scripts/rollback-signal-cli.sh --to-version 0.14.5 --install-mode native
```

## Reconfigure Bind Address

Edit:

```text
/etc/default/signal-cli
```

Then restart:

```bash
sudo systemctl restart signal-cli
```

Keep the bind address on localhost unless a separate authenticated transport protects access. Non-localhost binds require `--allow-public-bind` during install.

## Link Later

If installed with `--no-link`, rerun the installer without `--no-link` so it stops any existing daemon before provisioning and renders a terminal-safe QR code:

```bash
sudo ./install.sh --account +31612345678 --device-name HomeOps-Signal --version 0.14.5 --sha256 SHA256
```

Then scan the QR code from Signal on the primary phone. Do not scan a QR that renders as question marks; use the PNG path printed by the installer instead.

## Uninstall

Default uninstall removes the service, wrapper, and runtime config while preserving linked-device state and installed binaries:

```bash
sudo scripts/uninstall.sh --dry-run
sudo scripts/uninstall.sh
```

Explicit purge flags are available:

```bash
sudo scripts/uninstall.sh --purge-binaries
sudo scripts/uninstall.sh --purge-hardening
sudo scripts/uninstall.sh --purge-data --yes
```

`--purge-binaries` removes only install directories carrying valid installer ownership metadata and removes the active link only when it points to one of those directories. Unmarked legacy installs, unrelated `/opt/signal-cli-*` paths, and regular files at `/usr/local/bin/signal-cli` are preserved for manual review.

`--purge-hardening` removes the installer-created configuration files. It does not immediately undo policy already loaded by fail2ban or SSH, and current kernel sysctl values can remain until another configuration applies them or the host reboots.

Remove `/var/lib/signal-cli` only after confirming you no longer need the linked-device state.
