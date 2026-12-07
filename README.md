# Governor releases

Download the Linux x86_64 preview from [GitHub Releases](https://github.com/patryk-zielinski93/governor-releases/releases).
Each release contains the Governor archive, its SHA-256 checksum, the standalone installer and a
dependency audit. The preview targets Ubuntu 24.04 x86_64 and bundles its Node.js runtime.

## Install the preview

Run these commands in an empty download directory on Ubuntu 24.04 x86_64 with Bash, curl and
GNU coreutils.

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

The installer writes a versioned release under `~/.local/share/governor/releases/`. Installation as
a regular user preserves existing releases and user data. The launcher listens on loopback by
default.
