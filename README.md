> [!IMPORTANT]
> Remove this line to confirm you've reviewed this PR before submitting.

# Zode

<img src="assets/readme/zode-logo.png" width="128" height="128" alt="Zode logo">

Zode is a Linux code editor based on [Zed](https://github.com/zed-industries/zed). It comes with the Studio Graphite theme and docked panels for search, problems, and output.

## Install on Linux

Download [the Linux x86_64 ZIP](https://github.com/anzuu-dev/Zode/releases/latest/download/zode-linux-x86_64.zip) from [GitHub Releases](https://github.com/anzuu-dev/Zode/releases). The prebuilt package was tested on CachyOS x86_64 and requires glibc 2.44 or newer and compatible desktop libraries. It installs for your user account without Rust or `sudo`.

```bash
unzip zode-linux-x86_64.zip
cd zode-linux-x86_64
bash install.sh
```

Open **Zode** from the application menu. To open the current folder from a terminal, run `~/.local/bin/zode .`.

### Build from source

If the prebuilt package is incompatible with your Linux distribution, build from source.

```bash
git clone https://github.com/anzuu-dev/Zode.git
cd Zode
./script/linux
./script/install-studio-linux
```

## Update an existing install

Extract the new ZIP into a fresh folder, run `bash install.sh`, and reopen Zode. If you built from source, update your checkout and rerun `./script/install-studio-linux`. Both methods reuse your settings, stored by default at `~/.local/share/zed-studio/config/settings.json`.

## Upstream and licensing

For Linux build details, see the [Zed development guide](./docs/src/development/linux.md). For contributions to upstream Zed, see [CONTRIBUTING.md](./CONTRIBUTING.md).

The source is licensed primarily under [GPL-3.0-or-later](./LICENSE-GPL), with [Apache-2.0](./LICENSE-APACHE) components where marked.

The Zode Split logo and application icons are covered by the [Zode Logo License](Zode%20Logo%20-%20Split%20Teal/LOGO-LICENSE.txt).
