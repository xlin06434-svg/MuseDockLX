# MuseDockLX

[简体中文](README.md) | **English**

 > **Upstream project**: [Multi-Agent Account Manager](https://github.com/ldjx7/multi-agent-account-manager). MuseDockLX is an independent fork; use this repository for project-specific releases and service information.

[Quick Start](#3-minute-quick-start) · [Features](#key-features) · [Screenshots](#screenshots) · [Download](#download--installation) · [Development](#local-development)



---

**MuseDockLX** is a cross-platform AI multi-account workbench built with Tauri 2 (macOS / Windows / Android / iOS). Keep multiple accounts strictly isolated in one app, orchestrate group chats, bind per-account IPs, and sync across desktop and mobile.

## 3-Minute Quick Start

1. **Install & launch**: Download from [Releases](https://github.com/ldjx7/multi-agent-account-manager/releases). On macOS, drag to `/Applications` and run `xattr -rd com.apple.quarantine /Applications/叠号.app` if blocked; on Windows, click **More info → Run anyway**.
2. **Add your first account**: Pick a platform on the left → click **+ Add** to sign in. If Google sign-in is blocked, export cookies from Chrome and paste them in.
3. **Explore as needed**: Use **Proxy Pool** for separate exit IPs, **QR Sync** for mobile, or **Group Chat** to coordinate multiple AIs.

> Step-by-step illustrated walkthroughs live at **[diehao.ldjx7.qzz.io/guide](https://diehao.ldjx7.qzz.io/guide)**.

## Supported Platforms

| Platform | Highlights |
| --- | --- |
| **Muse · Meta** | Native isolation, direct Noise/Protobuf protocol, rich media & quota sync |
| **Hark** | Native isolation, direct protocol, browser OAuth, daily/monthly quota sync |
| **Cue · Manus** | Streaming protocol, multi-roles (official cloud Agents + isolated local personas), credit sync |
| **Xiaodou · Doubao** | Direct protocol via SMS code, QR scan, or Cookie |
| **ChatGPT · Dot** | Official OAuth login, native protocol, 5h / weekly / Credits quotas |
| **Gemini · Google** | Cookie import supported |
| **Custom Sites / API / CLI** | Presets for ChatGPT, Claude, Gemini, DeepSeek, Kimi & Grok, plus any web app or OpenAI-compatible API |

## Key Features

- **Account Isolation & Live Quotas**: OS-native isolated containers (`v0.8+` SQLite storage), compact quota tracking (2s hover details on desktop), and one-click lightweight ↔ WebView switching.
- **Multi-AI Group Chat & Media**: **Parallel / Review / A2A Relay / Commander** modes, `@channel` auto-switching, chunked drag-and-drop video upload (500MB), PDF / DOCX / XLSX text extraction, inline PDF preview, and cross-platform video downloads (saved to Photos on mobile).
- **Creative Studio / Infinite Canvas (Pro)**: Multi-reference image-to-video, custom durations (up to 30s+), and AI-driven canvas workflow creation directly from direct/group chats.
- **One-Click Broadcast (Desktop & Mobile)**: Dedicated **Broadcast** tab in Settings (direct entry in Mobile "Me" tab) that hides unlogged channels and concurrently sends a preset or custom prompt to all logged-in accounts in selected channels.
- **4-Platform Proxy Pool (sing-box)**: Built into macOS, Windows, iOS, and Android with subscription import, target-platform probes (Muse / Hark / Cue) with warm-connection RTT, bypass-TUN, Resin IP rotation, 2-hop pre-proxy, and Clash Verge support.
- **Zero-Knowledge Encrypted Sync**: One-time LAN QR transfer, optional Cloudflare relay, Docker / CF Workers WebSocket realtime sync, WebDAV, and `.maam` snapshots with full Meta subdomain cookie sync (add-only merge).
- **Local MCP Server & Computer Use**: Built-in `127.0.0.1` Bearer-authenticated MCP server (never exposes cookies) letting external agents list/call accounts and studio workflows; 10 desktop tools, tiered approvals, `Cmd/Ctrl+Shift+Esc` kill switch, and E2EE mobile remote control.
- **Companion, IM & Cross-Platform Polish**: Auto-updating Chrome/Edge sidebar extension, WeChat iLink / QQ Bot bridges, shared Markdown notebook, dark theme + Liquid Glass UI across all 4 platforms, built-in free translation, Android 16KB page alignment, and Simplified Chinese iOS prompts.

## Screenshots

<p align="center">
  <img src="docs/screenshots/desktop-v05-overview.png" alt="Desktop Overview" width="90%" />
</p>

<p align="center">
  <img src="docs/screenshots/desktop-group-chat.png" alt="Multi-AI Group Chat" width="49%" />
  <img src="docs/screenshots/desktop-v05-proxy-pool.png" alt="Built-in Proxy Pool" width="49%" />
</p>

<p align="center">
  <img src="docs/screenshots/android-muse-accounts.png" alt="Mobile Accounts" width="210" />
  <img src="docs/screenshots/android-muse-chat.png" alt="Mobile Isolated Chat" width="210" />
  <img src="docs/screenshots/desktop-v05-cue-roles.png" alt="Cue Multi-Roles" width="380" />
</p>

## Download & Installation

## Download & Installation

**MuseDockLX installers have not yet been published or validated.** Watch this repository's [Releases](https://github.com/xlin06434-svg/MuseDockLX/releases). Do not use the upstream Multi-Agent Account Manager installers as MuseDockLX builds.

## Local Development

Requirements: Node.js 22+, Rust 1.85+, Go 1.25+ (mobile sing-box), Android SDK/NDK 26+, macOS + Xcode (iOS).

```bash
npm ci
npm run tauri -- dev
npm run tauri -- build
bash scripts/build-ios-ipa.sh
cd sync-server && docker compose up -d
cd sync-server-cf && npx wrangler deploy
```

## Credits & License

- References: [qybaihe/botark](https://github.com/qybaihe/botark), [Resinat/Resin](https://github.com/Resinat/Resin).
- Licensed under [Apache-2.0](LICENSE). MuseDockLX is an independent modification of [ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager); upstream license, applicable copyright notices, attribution, and third-party notices are retained.