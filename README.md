# UsageMon · 用量悬浮窗

<p align="center"><img src="docs/banner.png" alt="UsageMon: your AI coding quotas, always in view" width="100%"></p>

[![Downloads](https://img.shields.io/github/downloads/nathanatgit/UsageMon/total?label=downloads&color=0067c0)](https://github.com/nathanatgit/UsageMon/releases)
[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Get%20it-0067c0?logo=microsoft&logoColor=white)](https://apps.microsoft.com/detail/9N46FDXP5FWT)
[![Latest release](https://img.shields.io/github/v/release/nathanatgit/UsageMon?color=0067c0)](https://github.com/nathanatgit/UsageMon/releases/latest)

Just another simple floating/taskbar monitor, that's all of it.

For your AI usage in WinUI3 style, with Mica and Arcylic material.

**Providers**

<table align="center"><tr><td align="center" width="110"><img src="docs/logos/claude.svg" width="36" height="36" alt="Claude Code"><br><sub>Claude Code</sub></td><td align="center" width="110"><img src="docs/logos/openai.svg" width="36" height="36" alt="Codex (ChatGPT)"><br><sub>Codex (ChatGPT)</sub></td><td align="center" width="110"><img src="docs/logos/copilot.svg" width="36" height="36" alt="GitHub Copilot"><br><sub>GitHub Copilot</sub></td><td align="center" width="110"><img src="docs/logos/grok.svg" width="36" height="36" alt="Grok (xAI)"><br><sub>Grok (xAI)</sub></td></tr><tr><td align="center" width="110"><img src="docs/logos/gemini.svg" width="36" height="36" alt="Gemini"><br><sub>Gemini</sub></td><td align="center" width="110"><img src="docs/logos/antigravity.svg" width="36" height="36" alt="Antigravity"><br><sub>Antigravity</sub></td><td align="center" width="110"><img src="docs/logos/deepseek.svg" width="36" height="36" alt="DeepSeek *"><br><sub>DeepSeek *</sub></td><td align="center" width="110"><img src="docs/logos/kimi.svg" width="36" height="36" alt="Kimi *"><br><sub>Kimi *</sub></td></tr></table>

<sub>* experimental: API balance, plus the Kimi Code plan quota after a browser sign-in.</sub> Each one is a toggle in Settings → Providers; Grok, Copilot, Gemini and Antigravity reuse the sign-in you already have, or sign in from Settings.

一个简单的 WinUI3 风格的 AI 用量显示悬浮窗，可选云母、亚克力材质，支持 Claude、ChatGPT（Codex）、GitHub Copilot、Grok，以及实验性的 DeepSeek 和 Kimi。

Simple and native, no expensive settings and fancy UIs. Minimal and clean, click and leave it there.

## Download

**Microsoft Store (recommended, auto-updates):** [get UsageMon from the Microsoft Store](https://apps.microsoft.com/detail/9N46FDXP5FWT). 也可在微软商店搜索 “UsageMon”。

Or get the latest build from [Releases](https://github.com/nathanatgit/UsageMon/releases/latest), picking x64, x86 or arm64 to match your PC.

| Build | Files | Needs |
|---|---|---|
| Self-contained | `…-portable.zip` (unzip and run `UsageMon.exe`, no install), `….msi`, `….msixbundle` | Nothing else |
| Framework-dependent (smallest) | `…-framework-dependent.zip` | [.NET 8 Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) and [Windows App Runtime 2.0](https://learn.microsoft.com/windows/apps/windows-app-sdk/downloads) |

The `.msixbundle` is self-signed: import `UsageMon-signing-certificate.cer` into *Trusted People* (or *Trusted Root Certification Authorities*) before installing it.

## UI Screenshots(支持简体中文和英文）

**Panel layouts** — all six providers in a joined or separate panel, horizontal or vertical, and docked to a screen edge as an auto-hide handle (shown in *Parallel per provider* mode: a provider's bars side by side, providers end to end). The percentage text on the rings can be switched on or off in Settings.

![Panel layouts](docs/panel-layouts.png)

**Taskbar meter** — rings with the 5-hour and 7-day percentages beside them.

![Taskbar meter](docs/taskbar.png)

**Provider rings** — Copilot's outer ring is chat and its inner ring completions, Kimi's are 5-hour and weekly, and Grok has a single ring. Hover for the details.

![Copilot quota tooltip](docs/providers.png)

**Settings** — one Providers section with a toggle per provider.

![Settings](docs/settings.png)

## License

[MITNC-1.0 (MIT + NO CLAUDE)](LICENSE). Third-party notices are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
