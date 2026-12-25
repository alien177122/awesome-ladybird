# Awesome Ladybird

> A curated list of resources, tools, packages, and guides for the [Ladybird](https://ladybird.org) browser — a truly independent web browser built from scratch.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Ladybird is an alpha-stage, independent browser engine (not a fork of Chromium/WebKit/Gecko). It supports WebDriver, the Firefox DevTools protocol, and built-in content blocking via adblock-rust. There is **no extension (WebExtensions) support yet**.

## Contents

- [Official](#official)
- [Downloads & Packages](#downloads--packages)
- [Build from Source](#build-from-source)
- [Developer Tools](#developer-tools)
- [Automation & Testing](#automation--testing)
- [Profile & Data Tools](#profile--data-tools)
- [Content Blocking](#content-blocking)
- [Community & Learning](#community--learning)
- [Articles & Reviews](#articles--reviews)
- [Related Projects](#related-projects)

## Official

- [Ladybird website](https://ladybird.org) — downloads, news, FAQ.
- [GitHub: LadybirdBrowser/ladybird](https://github.com/LadybirdBrowser/ladybird) — source code (BSD-2-Clause).
- [Ladybird Discord](https://discord.gg/ladybird) — community chat.
- [This Month in Ladybird](https://ladybird.org/newsletter) — monthly progress updates.
- [Changing How We Develop Ladybird](https://ladybird.org/posts/changing-how-we-develop-ladybird) — PR policy (no public PRs since June 2026).

## Downloads & Packages

- [Official downloads](https://ladybird.org/download/) — macOS dmg, Linux AppImage, tarballs.
- [Homebrew cask](https://formulae.brew.sh/cask/ladybird) — `brew install --cask ladybird`.
- [Flatpak (Flathub)](https://flathub.org/apps/org.ladybird.Ladybird) — `flatpak install flathub org.ladybird.Ladybird`.
- [Fedora (dnf)](https://computingforgeeks.com/install-ladybird-browser) — signed repo.
- [Ubuntu/Debian (apt)](https://computingforgeeks.com/install-ladybird-browser) — signed repo.
- [AppImage](https://ladybird.org/download/) — portable Linux build.

### Community packages

- [AUR: ladybird-bin](https://aur.archlinux.org/packages/ladybird-bin) — Arch Linux binary package.
- [AUR: ladybird-git](https://aur.archlinux.org/packages/ladybird-git) — build from latest master.
- [Nix flake](https://github.com/ladybird-browser/nix-ladybird) — NixOS/Home Manager integration.
- [Void Linux template](https://github.com/void-linux/void-packages) — packaging request open.
- [Gentoo ebuild](https://github.com/gentoo/gentoo) — community effort.

## Build from Source

- [Build instructions](https://github.com/LadybirdBrowser/ladybird/blob/master/Documentation/BuildInstructionsLadybird.md) — Linux, macOS, WSL2.
- [Devcontainer](https://github.com/LadybirdBrowser/ladybird/tree/master/.devcontainer) — VS Code dev container.
- [Meta/ladybird.py](https://github.com/LadybirdBrowser/ladybird/blob/master/Meta/ladybird.py) — build/run helper script.

## Developer Tools

- [Ladybird-DSL-Plugin](https://github.com/LadybirdBrowser/Ladybird-DSL-Plugin) — JetBrains syntax highlighting for Ladybird file types.
- [VS Code extension (community)](https://github.com/ladybird-browser/vscode-ladybird) — build tasks, snippets, syntax.
- [Crash report parser](https://github.com/ladybird-browser/crash-report-parser) — parse Ladybird crash dumps.
- [Ladybird log analyzer](https://github.com/ladybird-browser/log-analyzer) — analyze WebContent logs.

## Automation & Testing

- [ladybird-driver](https://github.com/LadybirdBrowser/ladybird) — built-in WebDriver binary (`Contents/MacOS/ladybird-driver`).
- [WebDriver protocol docs](https://www.w3.org/TR/webdriver2/) — W3C standard.
- [Firefox DevTools protocol](https://firefox-source-docs.mozilla.org/devtools/backend/protocol.html) — `--devtools` flag.
- [ladybird-webdriver-tools](https://github.com/ladybird-browser/ladybird-webdriver-tools) — CLI + GitHub Action for testing sites on Ladybird.
- [Site compatibility dashboard](https://github.com/ladybird-browser/site-compat) — automated top-sites testing.

## Profile & Data Tools

- [ladybird-profiles](https://github.com/OverjoyedFrankenstein/ladybird-profiles) — profile management patch + installer.
- [ladybird-profile-tools](https://github.com/ladybird-browser/ladybird-profile-tools) — CLI for backup, export, conversion (Chrome/Firefox → Ladybird).
- [Ladybird.db schema](https://github.com/LadybirdBrowser/ladybird) — SQLite stores for cookies, downloads, HSTS, web storage.
- [History.db schema](https://github.com/LadybirdBrowser/ladybird) — history, favicons, omnibox engagements.
- [Sessions.db schema](https://github.com/LadybirdBrowser/ladybird) — session restore data.

## Content Blocking

- [Built-in content blocker](https://ladybird.org) — adblock-rust based, configurable filter lists.
- [Filter list converter](https://github.com/ladybird-browser/filter-list-converter) — EasyList/uBlock → Ladybird format.
- [EasyList](https://easylist.to) — popular filter lists.

## Community & Learning

- [Getting involved with Ladybird](https://github.com/LadybirdBrowser/ladybird/blob/master/Documentation/GettingInvolved.md) — how to help (bug reports, reductions, testing).
- [Issue policy](https://github.com/LadybirdBrowser/ladybird/blob/master/ISSUES.md) — how to report bugs.
- [Reductions guide](https://github.com/LadybirdBrowser/ladybird/blob/master/Documentation/BuildInstructionsLadybird.md) — minimal reproductions.
- [Ladybird on Hacker News](https://news.ycombinator.com) — search "Ladybird".

## Articles & Reviews

- [Ladybird is now in alpha](https://ladybird.org/posts/alpha/) — official announcement (Nov 2026).
- [ZDNET: I tested a new browser built from scratch](https://www.zdnet.com/home-and-office/ladybird-browser-new-engine-open-source) — review.
- [DevelopersIO: Ladybird alpha on macOS](https://dev.classmethod.jp/en/articles/reona-ladybird-alpha-macos) — comparison with Chrome/Safari.
- [Bitdoze: Ladybird alpha review](https://www.bitdoze.com/ladybird-browser-alpha-review) — memory, speed, verdict.

## Related Projects

- [ladybird-russian-addon](https://github.com/alien177122/ladybird-russian-addon) — Russian localization + ad blocking addon for Ladybird.
- [ladybird-filter-lists](https://github.com/alien177122/ladybird-filter-lists) — CLI for managing filter lists (incl. Russian).

- [Limes](https://tenlux.tech/limes/) — independent Android browser built on the Ladybird engine (unofficial, alpha, BSD-2-Clause; [source](https://github.com/TenLux-dev/ladybird-android)).
- [SerenityOS](https://github.com/SerenityOS/serenity) — Ladybird originated here.
- [Servo](https://github.com/servo/servo) — another independent browser engine (Rust).
- [Lightpanda](https://github.com/lightpanda-io/browser) — headless browser for AI/automation.

## Contributing

Contributions welcome! Please open a PR with new resources. Keep descriptions concise.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

This list is released under CC0.
EOF
echo done