> [!IMPORTANT]
> Remove this line to confirm you've reviewed this PR before submitting.

<h1 align="center">
  <img src="assets/readme/zode-logo.png" width="96" height="96" alt=""><br>
  Zode
</h1>

<p align="center">
  A Linux code editor built on <a href="https://github.com/zed-industries/zed">Zed</a> with the Studio Graphite theme.<br>
  Review Git changes, inspect diagnostics, and work with Codex alongside your code.
</p>

<p align="center">
  <a href="#install-on-linux"><strong>Install on Linux</strong></a> ·
  <a href="#build-from-source">Build from source</a> ·
  <a href="#updates-and-settings">Updates and settings</a> ·
  <a href="https://github.com/anzuu-dev/Zode/releases">Releases</a>
</p>

![Zode editing a Python project with Git changes on the left, diagnostics below the editor, and Codex on the right](assets/readme/zode-workspace.png)

## Workspace

| Area | What you can do |
| --- | --- |
| Left dock | Browse project files and review Git changes. |
| Bottom dock | Switch between Search, Problems, and Output while keeping your code in view. |
| Right dock | Follow a Codex conversation alongside the files you're editing. |

**New since 1.36.0** — You can lock editor panes, manage tabs with new tab actions, and collapse Codex activity to focus on the conversation. [Build from source](#build-from-source) to try these changes on `main`.

## Install on Linux

The **[Linux x86_64 ZIP](https://github.com/anzuu-dev/Zode/releases/latest/download/zode-linux-x86_64.zip)** requires **glibc 2.44 or newer** and compatible desktop libraries. It was tested on CachyOS. The installer runs under your account without Rust or `sudo`.

1. Download the ZIP. To verify it, compare the output of `sha256sum zode-linux-x86_64.zip` with the SHA-256 in the [release notes](https://github.com/anzuu-dev/Zode/releases/latest).
2. In the download directory, extract the archive and run the installer.

   ```bash
   unzip zode-linux-x86_64.zip
   cd zode-linux-x86_64
   bash install.sh
   ```

3. Launch **Zode** from the application menu or open the current project from its directory.

   ```bash
   ~/.local/bin/zode .
   ```

### Build from source

Use this option if the ZIP is incompatible with your distribution or you want the latest changes on `main`. Install [rustup](https://rustup.rs/) and Git first.

```bash
git clone https://github.com/anzuu-dev/Zode.git
cd Zode
./script/linux
./script/install-studio-linux
```

[`script/linux`](script/linux) installs system dependencies. See the [Linux build guide](docs/src/development/linux.md#dependencies) for manual setup. [`script/install-studio-linux`](script/install-studio-linux) builds the editor and CLI and adds Zode to your application menu.

## Updates and settings

Close Zode before updating, then reopen it when the installer finishes.

- **ZIP** — Extract the [latest release](https://github.com/anzuu-dev/Zode/releases/latest) into a fresh directory and run `bash install.sh` inside the extracted folder.
- **Source** — From your checkout on `main`, run `git pull --ff-only` followed by `./script/install-studio-linux`.

Both installers keep your existing settings. They copy the [Studio defaults](assets/settings/studio.json) only when the settings file is missing.

| Item | Default location |
| --- | --- |
| Launcher | `~/.local/bin/zode` |
| Application | `~/.local/opt/zed-studio/` |
| Settings | `~/.local/share/zed-studio/config/settings.json` |

If you set `XDG_DATA_HOME`, Zode reads settings from `$XDG_DATA_HOME/zed-studio/config/settings.json`.

## Upstream and licensing

For contributions to upstream Zed, see the [contributing guide](CONTRIBUTING.md).

The source is licensed primarily under [GPL-3.0-or-later](LICENSE-GPL), with [Apache-2.0](LICENSE-APACHE) components where marked. The [Zode Logo License](Zode%20Logo%20-%20Split%20Teal/LOGO-LICENSE.txt) covers the Zode Split logo and application icons.
