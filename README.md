> [!IMPORTANT]
> Remove this line to confirm you've reviewed this PR before submitting.

# Zode

<img src="assets/readme/zode-logo.png" width="128" height="128" alt="Zode logo">

Zode is a Linux code editor based on [Zed](https://github.com/zed-industries/zed), with the Studio Graphite theme and a docked workspace for editing, reviewing Git changes, and inspecting diagnostics.

![Zode editing a Python project, with Git changes on the left, diagnostics below, and Codex on the right](assets/readme/zode-workspace.png)

## Workspace features

- Keep search, problems, and output in docked panels while you edit.
- Lock editor panes and manage tabs with tab actions.
- Collapse Codex activity in the agent panel to make more room for the conversation.

## Install on Linux

The prebuilt package requires Linux x86_64, glibc 2.44 or newer, and compatible desktop libraries. It was tested on CachyOS and installs for your user account without Rust or `sudo`.

Download [`zode-linux-x86_64.zip`](https://github.com/anzuu-dev/Zode/releases/latest/download/zode-linux-x86_64.zip) from [GitHub Releases](https://github.com/anzuu-dev/Zode/releases). Run these commands in the download directory.

```bash
unzip zode-linux-x86_64.zip
cd zode-linux-x86_64
bash install.sh
```

Open **Zode** from the application menu, or open the current folder from a terminal with `~/.local/bin/zode .`.

### Build from source

If the prebuilt package is incompatible with your distribution, install Rust with `rustup` and run the following commands. The [Zed Linux build guide](./docs/src/development/linux.md) covers the system dependencies installed by `./script/linux`.

```bash
git clone https://github.com/anzuu-dev/Zode.git
cd Zode
./script/linux
./script/install-studio-linux
```

## Update an existing install

- **Prebuilt package** — Extract the new ZIP into a fresh folder, run `bash install.sh`, and reopen Zode.
- **Source build** — Update your checkout, rerun `./script/install-studio-linux`, and reopen Zode.

Both methods preserve your settings. Zode stores them at `$XDG_DATA_HOME/zed-studio/config/settings.json`, which defaults to `~/.local/share/zed-studio/config/settings.json` when `XDG_DATA_HOME` is unset.

## Upstream and licensing

For contributions to upstream Zed, see [CONTRIBUTING.md](./CONTRIBUTING.md).

The source is licensed primarily under [GPL-3.0-or-later](./LICENSE-GPL), with [Apache-2.0](./LICENSE-APACHE) components where marked.

The Zode Split logo and application icons are covered by the [Zode Logo License](Zode%20Logo%20-%20Split%20Teal/LOGO-LICENSE.txt).
