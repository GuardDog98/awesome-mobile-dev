
# Awesome Mobile Dev [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools, guides, and workflows for writing, building, and shipping software from your phone, with a focus on [Termux](https://github.com/termux/termux-app) on Android.

No laptop? No problem. This list collects tools and workflows that work on a phone.

Contributions are welcome. Please read the [contribution guidelines](contributing.md) first.

## Contents

- [Getting Started](#getting-started)
- [Terminal Emulators and Core Apps](#terminal-emulators-and-core-apps)
- [Editors and IDEs](#editors-and-ides)
- [Shells and Productivity](#shells-and-productivity)
- [Version Control and CI](#version-control-and-ci)
- [Languages and Runtimes](#languages-and-runtimes)
- [Android Development](#android-development)
- [Linux Distros and Desktop](#linux-distros-and-desktop)
- [Remote Access](#remote-access)
- [Tips and Workflows](#tips-and-workflows)

## Getting Started

- [Termux Wiki](https://wiki.termux.com) - Official documentation: package management, storage access, and API usage.
- [Termux on GitHub](https://github.com/termux/termux-app) - The terminal emulator and Linux environment for Android.
- [Termux Packages](https://github.com/termux/termux-packages) - Build scripts for packages available through `pkg`.
- [F-Droid](https://f-droid.org) - Recommended source for installing Termux and its plugins. Keep all Termux apps from the same source.

## Terminal Emulators and Core Apps

- [fterm](https://github.com/CrashedSystem/fterm) - Windows Terminal-style front-end for an existing Termux shell, with tabs, themes, and a persistent Rust daemon.
- [Termux:API](https://github.com/termux/termux-api) - Access Android features such as the clipboard, notifications, and sensors from the shell.
- [Termux:Boot](https://github.com/termux/termux-boot) - Run scripts when the device boots.
- [Termux:Styling](https://github.com/termux/termux-styling) - Color schemes and fonts for Termux.
- [Termux:Tasker](https://github.com/termux/termux-tasker) - Run Termux commands from Tasker.
- [Termux:Widget](https://github.com/termux/termux-widget) - Start shell scripts from the home screen.

## Editors and IDEs

- [Acode](https://github.com/Acode-Foundation/Acode) - Code editor app for Android with plugin support.
- [code-server](https://github.com/coder/code-server) - VS Code in the browser, usable on a phone via a local server.
- [Helix](https://helix-editor.com) - Modern modal editor with built-in LSP support.
- [Micro](https://micro-editor.github.io) - Beginner-friendly terminal editor with familiar shortcuts.
- [Neovim](https://neovim.io) - Modal editor, available via `pkg install neovim`.

## Shells and Productivity

- [bat](https://github.com/sharkdp/bat) - `cat` with syntax highlighting.
- [Fish](https://fishshell.com) - Friendly interactive shell with good defaults.
- [fzf](https://github.com/junegunn/fzf) - Fuzzy finder for files and history.
- [htop](https://htop.dev) - Interactive process viewer.
- [ripgrep](https://github.com/BurntSushi/ripgrep) - Fast recursive search.
- [Starship](https://starship.rs) - Fast, customizable prompt.
- [tmux](https://github.com/tmux/tmux) - Terminal multiplexer, useful on small screens with extra keys.
- [Zsh](https://www.zsh.org) and [Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh) - Popular shell and configuration framework.

## Version Control and CI

- [Git](https://git-scm.com) - Distributed version control system, available via `pkg install git`.
- [GitHub Actions](https://docs.github.com/actions) - Build APKs in the cloud when your phone cannot.
- [GitHub CLI](https://cli.github.com) - Manage repositories, pull requests, and Actions from the terminal.
- [lazygit](https://github.com/jesseduffield/lazygit) - Terminal UI for Git.

## Languages and Runtimes

- Python, Node.js, Go, Rust, Clang, Ruby, and OpenJDK are available through `pkg`. Run `pkg search <name>` to see current versions.

## Android Development

- [AndroidIDE](https://github.com/AndroidIDEOfficial/AndroidIDE) - IDE for building Android projects on-device.
- [android-sdk-tools](https://github.com/lzhiyong/android-sdk-tools) - Android SDK tools built for Termux on ARM devices.
- [termux-ndk](https://github.com/lzhiyong/termux-ndk) - Prebuilt NDK for Termux on ARM devices.

## Linux Distros and Desktop

- [proot-distro](https://github.com/termux/proot-distro) - Install Debian, Ubuntu, Arch, and other distributions inside Termux without root.
- [Termux:X11](https://github.com/termux/termux-x11) - X server for running graphical Linux apps.

## Remote Access

- [Mexaroot](https://github.com/boy-offi9-inc/mexaroot) - Authenticated daemon connecting Termux, proot distros, and a PC for remote commands, shells, and file transfer.
- [Mosh](https://mosh.org) - Resilient shell sessions on unstable mobile connections.
- [OpenSSH](https://www.openssh.com) - SSH into your phone or connect to remote servers, available via `pkg install openssh`.

## Tips and Workflows

- **Build without a PC:** Push your Android project to GitHub and let GitHub Actions build the APK, then download it from the run's artifacts.
- **Access phone storage:** Run `termux-setup-storage` to link shared storage.
- **Keep sessions alive:** Use `tmux` and disable battery optimization for Termux.
- **Extra keys:** Customize the extra keys row in `~/.termux/termux.properties` for Esc, Tab, Ctrl, and arrow keys.
- **Backups:** Archive your `$HOME` directory regularly with `tar` and save it to shared storage.
