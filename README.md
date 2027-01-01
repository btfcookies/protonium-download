# Protonium

A Mac, Windows and Linux app for running Claude Code agents side by side.

**[Download for Mac](https://github.com/btfcookies/protonium-download/releases/latest/download/Protonium-arm64.dmg)** | **[Download for Windows](https://github.com/btfcookies/protonium-download/releases/latest/download/Protonium-windows-x64.exe)** | **[Install on Linux](#linux)** | [Website](https://protonium.vercel.app)

You need an Apple Silicon Mac with macOS 13 or newer, a PC with Windows 10 (1809)
or newer, or a 64-bit Intel or AMD computer with a recent Linux, and Claude Code with
your own account. Protonium helps you link it on first launch. The four developers also
need [Oh My Pi](https://omp.sh) (`omp`), installed and signed in to a model. On Windows,
install it from PowerShell with `irm https://omp.sh/install.ps1 | iex`; on Mac and
Linux, with `curl -fsSL https://omp.sh/install | sh`.

## Installing

**Mac:** open the download. The window that appears walks you through it, including the
one-time approval macOS asks for because Protonium is not notarized by Apple.

**Windows:** run the download. It installs for you alone, without administrator
rights, and opens Protonium. The installer is not signed, so Windows may say
**Windows protected your PC**: click **More info**, then **Run anyway**.

### Linux

Paste this into a terminal. It installs Protonium, and run again it updates it:

```sh
curl -fsSL https://protonium.vercel.app/install.sh | sh
```

On Debian, Ubuntu and Fedora (22.04 or newer for Ubuntu) it installs the `.deb` or
`.rpm` and asks for your password once. Elsewhere it unpacks the app under `~/.local`.
The packages are also here:
[.deb](https://github.com/btfcookies/protonium-download/releases/latest/download/Protonium-linux-x64.deb) |
[.rpm](https://github.com/btfcookies/protonium-download/releases/latest/download/Protonium-linux-x64.rpm) |
[.tar.gz](https://github.com/btfcookies/protonium-download/releases/latest/download/Protonium-linux-x64.tar.gz).

The keys Protonium shows are the ones for your system.

## Updates

Protonium asks GitHub for the latest version number when it opens and every six
hours. When there is a newer one, click **New version**: on a Mac, Protonium downloads
it, checks it, and reopens on the new version, keeping the permissions you gave it. On
Windows, the click downloads the new installer: run it, and it replaces the old one. On
Linux, the click opens this page: run the install command again, then reopen Protonium.

Coming from version 1.0.2 or older, the button still opens the download page: install
that one by hand, replacing the app in Applications. macOS may ask for permissions
once more. After that, updates are one click.

## Privacy

Protonium has no analytics and no account. The version check above, and the
download when you click it, are the only requests it makes on its own. Claude Code and Oh My Pi, which you install separately,
talk to their model providers under your accounts.

An independent project, not affiliated with Anthropic.
