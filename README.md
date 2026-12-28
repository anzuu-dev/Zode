> [!IMPORTANT]
> Remove this line to confirm you've reviewed this PR before submitting.

# Zode

<img src="assets/readme/zode-logo.png" width="128" height="128" alt="Zode logo">

Zode is a Linux code editor based on [Zed](https://github.com/zed-industries/zed). It comes with the Studio Graphite theme and docked panels for search, problems, and output.

## Install on Linux

Clone the repository, install the build dependencies, and build Zode locally.

```bash
git clone https://github.com/anzuu-dev/Zode.git
cd Zode
./script/linux
./script/install-studio-linux
```

Open **Zode** from the application menu. To open the current folder from a terminal, run `~/.local/bin/zode .`.

## Update an existing install

After updating your checkout, run `./script/install-studio-linux` again and reopen Zode. The installer reuses settings from earlier Zed Studio installations, stored by default at `~/.local/share/zed-studio/config/settings.json`.

## Upstream and licensing

For Linux build details, see the [Zed development guide](./docs/src/development/linux.md). For contributions to upstream Zed, see [CONTRIBUTING.md](./CONTRIBUTING.md).

The source is licensed primarily under [GPL-3.0-or-later](./LICENSE-GPL), with [Apache-2.0](./LICENSE-APACHE) components where marked.
