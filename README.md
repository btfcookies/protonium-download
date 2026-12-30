# Protonium

A Mac app for running Claude Code agents side by side.

**[Download for Mac](https://github.com/btfcookies/protonium-download/releases/latest/download/Protonium-arm64.dmg)** | [Website](https://protonium.vercel.app)

You need an Apple Silicon Mac with macOS 13 or newer, and Claude Code with your own
account. Protonium helps you link it on first launch. The four developers also need
[Oh My Pi](https://omp.sh) (`omp`), installed and signed in to a model.

## Installing

Open the download. The window that appears walks you through it, including the
one-time approval macOS asks for because Protonium is not notarized by Apple.

## Updates

Protonium asks GitHub for the latest version number when it opens and every six
hours. When there is a newer one, click **New version**: Protonium downloads it,
checks it, and reopens on the new version. The permissions you gave it are kept.

Coming from version 1.0.2 or older, the button still opens the download page: install
that one by hand, replacing the app in Applications. macOS may ask for permissions
once more. After that, updates are one click.

## Privacy

Protonium has no analytics and no account. The version check above, and the
download when you click it, are the only requests it makes on its own. Claude Code and Oh My Pi, which you install separately,
talk to their model providers under your accounts.

An independent project, not affiliated with Anthropic.
