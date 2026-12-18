# SessionWatcher

SessionWatcher is a paid usage tracker for AI coding tools: it shows how much of each usage limit you have left and when it resets, for 22 tools including Claude Code, Codex, Cursor, GitHub Copilot and Antigravity. It runs in the Mac menu bar and the Windows taskbar, with an iPhone and Apple Watch companion and widgets, from $6.99 one-time with a 14-day refund window.

<p>
  <a href="https://sessionwatcher.com"><strong>sessionwatcher.com</strong></a> ·
  <a href="https://sessionwatcher.com/download">Download for Mac or Windows</a> ·
  <a href="https://apps.apple.com/app/id6813910174">iPhone and Apple Watch</a> ·
  <a href="https://sessionwatcher.com/pricing">Pricing</a> ·
  <a href="https://sessionwatcher.com/facts">Facts</a>
</p>

<img src="docs/screenshots/mac-menu-bar.png" alt="SessionWatcher's Mac menu bar panel on the Claude tab, with Overview and Codex tabs beside it: 42% of the 5-hour session used, resets in 2h 12m, 14% under pace and on track; 18% of the weekly limit used, resets in 3 days 4 hours, 36% under pace and on track; a 7-day Daily Usage chart; and Token Usage with tokens and cost for today, 7 days, this month and 30 days, split across Opus 5.5, Sonnet 5.5 and Fable 5.2" width="380">

This repository holds no source code. It is the public home of the app on GitHub: what it does, how to install it, and where to get help.

## What it shows

- Each limit as a percentage: the 5-hour session and the weekly limit for Claude Code and Codex, and each provider's own limits for the others.
- When each limit resets, with a countdown.
- Pace: whether you are ahead of or under the rate that would use the limit exactly by its reset, and roughly when you would hit it.
- Tokens and an estimated cost per day and per month, broken down by model.
- Daily usage history: 7 days on Solo and Bundle, 90 days on Pro.
- A suggestion of which tool to switch to when one is close to its limit (Pro).
- Notifications at 70% and 90% of a limit, and again when it resets.
- Several Claude and Codex accounts side by side, for example work and personal (Pro).

| iPhone | Home Screen widgets | Apple Watch |
| --- | --- | --- |
| <img src="docs/screenshots/iphone-app.png" alt="SessionWatcher on iPhone: Codex at 81% of its weekly limit, Claude at 42% of its 5-hour limit and 18% of its weekly limit, Kimi below" width="240"> | <img src="docs/screenshots/iphone-widgets.png" alt="SessionWatcher widgets on the iPhone Home Screen: Codex, a second Claude account and Claude, and a ring for Claude's weekly limit" width="240"> | <img src="docs/screenshots/apple-watch.png" alt="SessionWatcher on Apple Watch: Claude at 18% of its weekly limit, resets in 3 days 5 hours, 36% under pace" width="240"> |

## Install

**Mac.** macOS 14 (Sonoma) or later, Apple Silicon and Intel. The app is signed and notarized by Apple.

- Download the DMG from [sessionwatcher.com/download](https://sessionwatcher.com/download), or
- install it with Homebrew:

```sh
brew install --cask sessionwatcher
```

**Windows.** Windows 10 (version 2004) or later and Windows 11, x64 and ARM64. Download the installer from [sessionwatcher.com/download](https://sessionwatcher.com/download) or from the [Windows releases](https://github.com/Soren-Starck/sessionwatcher-windows/releases/latest). On Windows 11 the readout sits inside the taskbar. On Windows 10 it sits in a small window next to it. The installer is not code-signed yet, so SmartScreen asks once: click **More info**, then **Run anyway**.

**iPhone and Apple Watch.** Get the companion on the [App Store](https://apps.apple.com/app/id6813910174). It shows what SessionWatcher on your Mac reads, synced through your own iCloud, so it needs the Mac app. It includes widgets, a Dynamic Island Live Activity, a Watch app and Watch complications. It comes with every paid plan.

Both desktop apps update themselves. One licence key works on Mac and Windows.

## Supported tools

Solo covers one of the first three. The Bundle covers all three. Pro covers all 22.

| Tool | Solo | Bundle | Pro |
| --- | :-: | :-: | :-: |
| Claude Code | Yes | Yes | Yes |
| Codex | Yes | Yes | Yes |
| Cursor | Yes | Yes | Yes |
| GitHub Copilot | | | Yes |
| Antigravity | | | Yes |
| opencode | | | Yes |
| Devin | | | Yes |
| Grok | | | Yes |
| Grok Bot | | | Yes |
| OpenRouter | | | Yes |
| Z.ai | | | Yes |
| Kimi / Kimi Code workflows | | | Yes |
| Qwen | | | Yes |
| DeepSeek | | | Yes |
| Synthetic | | | Yes |
| Fireworks AI | | | Yes |
| TypeSafe AI (Jev) | | | Yes |
| Command Code | | | Yes |
| Mistral Vibe | | | Yes |
| Charm Hyper | | | Yes |
| Muse Code (Muse Wonder) | | | Yes |
| Kiro | | | Yes |

Claude Code, Codex and Cursor are read from the login already on your computer. Some providers ask for an API key or a one-time sign-in inside the app instead: OpenRouter and Z.ai take an API key, Qwen and Mistral a console sign-in.

## Pricing

| Plan | Price | Tools | Devices |
| --- | --- | --- | --- |
| Solo | $6.99 one-time | One of Claude Code, Codex or Cursor | 1 |
| Bundle | $14.99 one-time | Claude Code, Codex and Cursor | 1 |
| Pro | $4.99 a month, $24 a year, or $79 one-time | All 22, several Claude and Codex accounts | Up to 5 |
| Pro for Teams | $40 per seat a year, or $4 per seat a month, 3 seats minimum | Pro for each person | 2 Macs per seat |

A device is a Mac or a Windows PC, in any mix. Every plan starts with a 7-day free trial with all of Pro on Mac and Windows, and no card. Every purchase has a 14-day refund window. Full details and upgrade prices: [sessionwatcher.com/pricing](https://sessionwatcher.com/pricing). Company plan: [sessionwatcher.com/teams](https://sessionwatcher.com/teams).

## Privacy

- It reads usage from the logins, logs and keys your AI tools already keep on your computer, and shows it there.
- It does not read your code or your conversations.
- For some providers, usage is fetched from that provider's own API, from your computer.
- Licence checks send the licence key and device details to SessionWatcher.
- The iPhone and Apple Watch apps sync from your Mac through your own iCloud. There is no SessionWatcher account.

Full policy: [sessionwatcher.com/legal/privacy](https://sessionwatcher.com/legal/privacy).

## FAQ

**Is it free?**
No. The 7-day trial gives you all of Pro, with no card. After that it needs a licence, from $6.99 one-time. For a quick free check, run `/usage` in Claude Code or `/status` in the Codex CLI.

**Can I get a refund?**
Yes. Every purchase has a 14-day refund window. Write to contact@sessionwatcher.com.

**Does one licence work on both Mac and Windows?**
Yes. Solo and Bundle cover 1 device. Pro covers up to 5, Macs and Windows PCs in any mix.

**Does it work on Linux?**
No. There is no Linux build.

**Does it raise or reset my limits?**
No. It shows them. The limits belong to each provider.

**Is the cost my provider's bill?**
No. Costs are estimates from token counts, not your provider's invoice.

**Can I track two Claude or Codex accounts?**
Yes, with Pro. They show side by side, each with its own limits and reset times.

**What does the iPhone app need?**
SessionWatcher running on a Mac with the same iCloud account. The iPhone and Watch apps are not on Windows yet.

**Is there a team dashboard?**
No. Pro for Teams is per-seat licensing. Each person sees their own usage on their own machine, and there is no admin view of the team's usage. Pro for Teams covers Macs only for now.

**Which features are Mac only?**
Desktop widgets, iCloud sync between Macs, the iPhone and Apple Watch companion, and Homebrew.

**Is this the "session-watcher" Claude Code plugin?**
No. SessionWatcher (one word) is the app from sessionwatcher.com. It is also not Microsoft's RemoteSystemSessionWatcher API.

## More

- [Release notes](https://sessionwatcher.com/releases)
- [Setup guide for Mac and Windows](https://sessionwatcher.com/guides/sessionwatcher-setup-guide)
- [Windows installers](https://github.com/Soren-Starck/sessionwatcher-windows)

## Support

Email contact@sessionwatcher.com, or see [sessionwatcher.com/support](https://sessionwatcher.com/support). Bug reports and feature requests go there too.

SessionWatcher is made by Soren Starck, an independent developer. It is not affiliated with Anthropic, OpenAI, Cursor, GitHub or any provider it tracks.
