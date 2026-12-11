# Governor releases

Download the Linux preview from [GitHub Releases](https://github.com/patryk-zielinski93/governor-releases/releases). Each
release contains the Governor archives (`linux-x64` and `linux-arm64`), their SHA-256 checksums, a
`manifest.json`, the standalone installer and a dependency audit. Releases from 0.0.0-preview.3 on
target Ubuntu 26.04 LTS (glibc 2.43) on x86_64 and, from the first release that lists both targets,
aarch64, and bundle their Node.js runtime; 0.0.0-preview.2 is the last release for Ubuntu 24.04.
Releases from 0.0.0-preview.2 on are immutable after publication. The `LATEST` file on this branch
names the newest published release, including previews.

## Install the preview

On Ubuntu 26.04 x86_64 or aarch64 with Bash, `curl` and `ca-certificates`, download the installer of
the newest release and run it:

```bash
set -e
version=$(curl -fsS https://raw.githubusercontent.com/patryk-zielinski93/governor-releases/main/LATEST)
curl --fail --location --remote-name \
  "https://github.com/patryk-zielinski93/governor-releases/releases/download/v$version/install.sh"

bash install.sh --governor-only
~/.local/bin/governor
```

Without `--version` the installer reads `LATEST`; pass `--version 0.0.0-preview.3` to install an
exact release. It selects the archive of the host's architecture from `uname -m` (`x86_64` or
`aarch64`; other hosts are refused), downloads that release's `manifest.json` and archive over
HTTPS, checks the archive's size and SHA-256 against the manifest before extracting it and activates
the release under `~/.local/share/governor/` with the stable command `~/.local/bin/governor`. In an
interactive terminal it offers a systemd user service; `--service` or `--no-service` choose
explicitly and `--yes` accepts the defaults. User data stays in `~/.governor/`. The launcher listens
on loopback by default. Install `curl` with `sudo apt install curl ca-certificates` when it is
missing.

Running the installer again upgrades to the newest release. Before an upgrade that applies new
database migrations it keeps one copy of the database. Other commands:

- `bash install.sh --rollback` returns to the previous release when it supports the database;
  `--rollback --restore-backup` restores the copy made before the upgrade and loses changes made
  since then.
- `bash install.sh --doctor` reports the installation and service state.
- `bash install.sh --uninstall` removes the releases, the command and the service, keeps
  `~/.governor/` and prints the commands that remove the remaining data.

## Install 0.0.0-preview.2 (Ubuntu 24.04)

```bash
set -e
version=0.0.0-preview.2
curl --fail --location --remote-name \
  "https://github.com/patryk-zielinski93/governor-releases/releases/download/v$version/install.sh"

launcher=$(bash install.sh --governor-only --version "$version")
"$launcher"
```

## Install 0.0.0-preview.1

The first preview has no manifest. Download its archive and checksum and use the installer's local
mode:

```bash
set -e
version=0.0.0-preview.1
archive="governor-linux-x64-$version.tar.gz"
base_url="https://github.com/patryk-zielinski93/governor-releases/releases/download/v$version"

curl --fail --location --remote-name "$base_url/$archive"
curl --fail --location --remote-name "$base_url/$archive.sha256"
curl --fail --location --remote-name "$base_url/install.sh"
sha256sum --check "$archive.sha256"
read -r digest _ < "$archive.sha256"

launcher=$(bash install.sh --governor-only --version "$version" --archive "$archive" --sha256 "$digest")
"$launcher"
```

## Install governor-vm

`governor-vm` creates the Governor development environment as a Lima virtual machine. Each release
publishes it as `governor-vm-<version>.tar.gz` with its `.sha256` file and a standalone
`install-governor-vm.sh`, under the same version and changelog as Governor. The installer needs
Bash, `curl` and `tar`, installs into `~/.local/share/governor-vm/` and `~/.local/bin/governor-vm`,
and never uses `sudo` or edits `PATH` or shell startup files. The archive digest is embedded in the
installer; it detects corruption and a mismatched download, not a malicious release.

```bash
set -e
version=$(curl -fsS https://raw.githubusercontent.com/patryk-zielinski93/governor-releases/main/LATEST)
curl --fail --location --remote-name \
  "https://github.com/patryk-zielinski93/governor-releases/releases/download/v$version/install-governor-vm.sh"
bash install-governor-vm.sh
```

Run the same commands again to update to the newest release; `governor-vm --version` prints the
installed version. `bash install-governor-vm.sh --uninstall` removes the wrapper and the installed
copies (the Lima instance is removed separately with `limactl delete governor`).

The [changelog](https://github.com/patryk-zielinski93/governor-releases/blob/main/CHANGELOG.md) lists the changes of every
release.
