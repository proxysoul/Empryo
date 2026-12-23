<div align="center">

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/empryo-mote-dark.svg" />
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/empryo-mote-light.svg" />
  <source media="(prefers-color-scheme: dark)" srcset="assets/empryo-mote-dark-normal.gif" />
  <source media="(prefers-color-scheme: light)" srcset="assets/empryo-mote-light-normal.gif" />
  <img src="assets/empryo-mote-light-normal.gif" width="120" height="120" alt="Mote, the Empryo mascot" />
</picture>

# Empryo

**Knows your projects by heart.**

A coding agent for your desktop, terminal and phone. It maps your code, edits it by name and checks its own work. When one agent is not enough, Mito leads a whole bunch of them.

[Download](https://empryo.com/download) · [Docs](https://empryo.com/docs) · [Benchmarks](https://empryo.com/benchmarks) · [Changelog](https://empryo.com/changelog) · [Discord](https://discord.gg/fX4H7GYSMJ)

<a href="https://discord.gg/fX4H7GYSMJ"><img alt="Join the Empryo Discord" src="https://img.shields.io/discord/1502779577804656874?label=Discord&logo=discord&logoColor=white&color=5865F2&style=flat" /></a>
<a href="https://x.com/BniWael"><img alt="Follow @BniWael on X" src="https://img.shields.io/badge/follow-%40BniWael-000000?logo=x&logoColor=white&style=flat" /></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/desktop-dark.webp" />
  <source media="(prefers-color-scheme: light)" srcset="assets/desktop-light.webp" />
  <img alt="The Empryo desktop app: the live map of a repository, one file and everything that imports it" src="assets/desktop-light.webp" width="880" />
</picture>

</div>

## Install

**Terminal**

```bash
curl -fsSL https://empryo.com/install.sh | bash   # macOS, Linux
irm https://empryo.com/install.ps1 | iex          # Windows
brew install proxysoul/tap/empryo                 # Homebrew
```

**Desktop and phone**

| Where | Get it |
| --- | --- |
| macOS, Windows, Linux | [empryo.com/download](https://empryo.com/download) |
| Homebrew, macOS | `brew install --cask proxysoul/tap/empryo-desktop` |
| Microsoft Store | [Desktop](https://apps.microsoft.com/detail/9p1j4fcrwcdk) · [Terminal](https://apps.microsoft.com/detail/9pg61dcgkw2w) |
| iPhone, iPad, Apple Watch | [App Store](https://apps.apple.com/us/app/empryo/id6817397907) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.empryo.mobile) |
| Arch Linux | [pacman repository](https://empryo.com/docs/installation) |

Open a project, connect a model and say what you want. Empryo maps the code and finds your tests on its own.

## Use the plan you already pay for

Run `/login` and sign in with a [subscription you have](https://empryo.com/docs/providers/subscriptions), like ChatGPT, Copilot, Grok or Kimi. An [API key](https://empryo.com/docs/providers/overview) or a local model works too. Some vendors only want their plan in their own app, so read their terms first.

## What it does

- **It reads the map first.** It knows what an edit will touch before it makes it.
- **It edits by name.** A function or class, replaced exactly.
- **It checks its own work.** Typecheck, lint and tests, fixed in the same turn.
- **It remembers.** Decisions and past bugs, per project.
- **You can change it.** [Morphs](https://empryo.com/docs/tools/morphs) add your own panels and commands to the desktop app.

## Mito leads the others

You tell [Mito](https://empryo.com/docs/agents/mito) what you want. Mito opens lanes across your projects, each one an agent with one job, keeps them moving and only bugs you when something needs you. It won't push or release without your yes. Turn it on with `/bot on`.

<div align="center">
<a href="https://dl.empryo.com/media/4.0/mito.mp4">
<img alt="From the Mito film: the computer is busy, so Mito runs the checkout first, pauses the Android build and queues the load test" src="https://dl.empryo.com/media/4.0/mito-poster.webp" width="760" />
</a>

<sub>Click for the Mito film.</sub>
</div>

## On your phone

The agent works on your computer and your phone shows every step. Steer it, answer a question or approve a plan from the sofa. Type `/remote` and scan the code. [How it works](https://empryo.com/docs/surfaces/phone)

## Where Empryo stands

<div align="center">
<a href="https://empryo.com/benchmarks">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/benchmark-dark.webp" />
  <source media="(prefers-color-scheme: light)" srcset="assets/benchmark-light.webp" />
  <img alt="Every published run added up: Empryo against OpenCode, Claude Code and pi, on time and cost" src="assets/benchmark-light.webp" width="880" />
</picture>
</a>

<sub>Every published run, added up. Shorter bars win. Checked against the bill. [All rounds](https://empryo.com/benchmarks)</sub>
</div>

## In your terminal, scripts and other apps

Same agent, same map, same memory. Run it in the [terminal](https://empryo.com/docs/surfaces/tui), [without a screen](https://empryo.com/docs/surfaces/headless) in scripts and CI, or in any editor that speaks [ACP](https://empryo.com/docs/surfaces/acp) with `empryo acp`.

**Building an app? Any free app may detect Empryo, start it and show it in its own interface. You don't have to ask me.** For a paid app, write to me first.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/terminal-dark.webp" />
  <source media="(prefers-color-scheme: light)" srcset="assets/terminal-light.webp" />
  <img alt="The Empryo terminal app" src="assets/terminal-light.webp" width="880" />
</picture>
</div>

## License

Empryo is free, also at work, and you can sell what you build with it. It is not open source. Offering Empryo in a paid app, bundling it in a paid product or selling Empryo itself needs my written permission, so ask at **empryo@proxysoul.com**.

The short version is in [COMMERCIAL_LICENSE.md](COMMERCIAL_LICENSE.md), and the full text is the [Empryo License 1.0](LICENSE).

## What is in this repository

Issues, [translations](locales) and [morphs](morphs) for Empryo. The source code you see here is SoulForge v2, the version before Empryo, under its [own license](SOULFORGE_LICENSE.md). It stopped at 2.20.25 in July. I develop today's Empryo privately, so don't install from the releases on this page.

Bugs go to [Issues](https://github.com/proxysoul/Empryo/issues), ideas to [Discussions](https://github.com/proxysoul/Empryo/discussions).

## Sponsors

<div align="center">

<a href="https://llmgateway.io/dashboard?ref=6tjJR2H3X4E9RmVQiQwK" title="LLM Gateway">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/llmg-white.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/llmg-dark.svg" />
    <img alt="LLM Gateway" src="assets/llmg-dark.svg" height="48" />
  </picture>
</a>

<sub>[Sponsor on GitHub](https://github.com/sponsors/proxysoul) · [All backers](BACKERS.md)</sub>

</div>
