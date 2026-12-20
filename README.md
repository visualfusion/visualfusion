# Christian Hamann

Senior UI/UX Architect and Software Developer. Founder of [visualfusion](https://www.visualfusion.de/en).

<p align="left">
  <img src="https://img.shields.io/badge/Swift-6.0-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift 6" />
  <img src="https://img.shields.io/badge/SwiftUI-iOS_%7C_iPadOS_%7C_macOS-007AFF?style=flat-square&logo=apple&logoColor=white" alt="SwiftUI" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/MCP-Model_Context_Protocol-8A2BE2?style=flat-square" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/Figma-Design_Systems-F24E1E?style=flat-square&logo=figma&logoColor=white" alt="Figma" />
  <img src="https://img.shields.io/badge/Languages-DE_%7C_EN_%7C_JA-informational?style=flat-square" alt="German, English, Japanese" />
</p>

I have designed and built software for over 25 years, moving between interface work in Figma and production code in Swift, TypeScript, and Node.js. I run [visualfusion](https://www.visualfusion.de/en) in Traunstein, Bavaria, and spend as much time as I can in Tokyo.

Most of my current work goes into native Apple apps, self-hosted tools with Model Context Protocol support, and client web platforms.

---

## Selected Projects

| Project | Type | Status | Stack | Links |
| :--- | :--- | :--- | :--- | :--- |
| **FeedKeeper** | Native App (iOS, iPadOS, macOS) & Server | App Store & Open Source | Swift 6, SwiftUI, SQLite FTS5, Node.js, MCP | [feedkeeper.cloud](https://feedkeeper.cloud) · [App Store](https://apps.apple.com/app/id6819176523) · [GitHub](https://github.com/visualfusion/feedkeeper) |
| **ProjectPulse** | Native macOS App & Antigravity Plugin | Free & Open Source | Swift 6, SwiftUI, Liquid Glass, TypeScript, MCP | [visualfusion.de/projectpulse](https://www.visualfusion.de/en/projectpulse) · [Plugin](https://github.com/visualfusion/projectpulse) · [Homebrew Tap](https://github.com/visualfusion/homebrew-tap) |
| **LumiGlass** | Native Smart Home Client (iOS, iPadOS, macOS) | In development | Swift 6, SwiftUI, HomeKit, Home Assistant WebSockets | [lumiglass.app](https://lumiglass.app) · [Roadmap](https://www.visualfusion.de/en/lumiglass#roadmap) |
| **visualfusion** | Agency Website (DE / EN / JA) | Live | React, Vite SSG, Three.js WebGL, Tailwind CSS, Umami | [visualfusion.de](https://www.visualfusion.de/en) |
| **Portfolio** | Headless SPA & CMS (DE / EN / JA) | Live | React, Vite SSG, Craft CMS 5, GraphQL, Cloudflare Workers | [christianhamann.de](https://christianhamann.de) |

---

## Products & Open Source

### FeedKeeper

An editorial reader for RSS, Atom, JSON Feeds, Bluesky, Mastodon, podcasts, and YouTube channels, built for iPhone, iPad, and Mac alongside a self-hosted server.

[App Store](https://apps.apple.com/app/id6819176523) · [feedkeeper.cloud](https://feedkeeper.cloud) · [Open Source Server (GitHub)](https://github.com/visualfusion/feedkeeper)

- Written in Swift 6 and SwiftUI with zero external Swift package dependencies.
- Includes a curated newspaper edition ("Deine Zeitung"), offline reading with delta sync, local SQLite FTS5 search, notes with Markdown export, and native `AVPlayer` audio and video playback with chapter markers.
- Supports Passkeys, Sign in with Apple, and a Safari feed preview extension. Localized in German, English, and Japanese, including phrase-aware Japanese line breaking.
- Works with [FeedKeeper Cloud](https://feedkeeper.cloud) (with AI curation in your reading language) or any self-hosted FeedKeeper Core instance.

#### FeedKeeper Core (MIT)

<p align="left">
  <a href="https://github.com/visualfusion/feedkeeper/releases"><img src="https://img.shields.io/github/v/release/visualfusion/feedkeeper?style=flat-square&label=release" alt="Latest release" /></a>
  <a href="https://www.npmjs.com/package/feedkeeper"><img src="https://img.shields.io/npm/v/feedkeeper?style=flat-square&logo=npm" alt="npm" /></a>
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License" />
  <img src="https://img.shields.io/badge/MCP-Streamable_HTTP-8A2BE2?style=flat-square" alt="MCP" />
</p>

A multi-user, self-hosted RSS, podcast, and YouTube server built on Node.js, Express, and SQLite FTS5, with a web UI in English, German, Japanese, and Russian.

- Ships with an authenticated remote MCP endpoint (`/mcp`) supporting OAuth and personal access tokens so Claude, ChatGPT, and other MCP clients can read, search, and organize feeds.
- Listed in the official MCP Registry (`io.github.visualfusion/feedkeeper`) and verified in Claude's connector directory.
- Exposes an OpenAPI REST API (`/api/v1`) and runs via Docker (`amd64` / `arm64`) or `npx feedkeeper`.

### ProjectPulse

A local Git dashboard for developers working across multiple repositories, available as a free macOS app and an open-source plugin for Google Antigravity.

[Download for macOS](https://www.visualfusion.de/en/projectpulse) · [Antigravity Plugin (GitHub)](https://github.com/visualfusion/projectpulse) · [Homebrew Tap](https://github.com/visualfusion/homebrew-tap)

<p align="left">
  <a href="https://github.com/visualfusion/projectpulse"><img src="https://img.shields.io/badge/Plugin-MIT-green?style=flat-square" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/macOS-26%2B_Liquid_Glass-007AFF?style=flat-square&logo=apple&logoColor=white" alt="macOS 26+" />
  <img src="https://img.shields.io/badge/MCP-stdio-8A2BE2?style=flat-square" alt="MCP stdio" />
</p>

- The native macOS app is built with Swift 6, SwiftUI, and Liquid Glass for macOS 26+. It calls system `git` without a sandbox and includes live `FSEvents` monitoring, a menu bar status item, inline text and visual image diffs, a quick-edit document viewer, and Sparkle 2 auto-updates.
- Distributed as a Developer ID signed and notarized `.dmg` or via Homebrew: `brew install --cask visualfusion/tap/projectpulse`.
- The [Antigravity plugin](https://github.com/visualfusion/projectpulse) brings local repository status, staging, commits, branches, stashes, and diffs into the Antigravity side pane over local stdio MCP.
- Both editions are localized in English, German, and Japanese and avoid destructive flags (`--force`, `--no-verify`, `--tags`).

### LumiGlass

A native smart home client combining Apple HomeKit and Home Assistant in a Liquid Glass interface. In development.

[lumiglass.app](https://lumiglass.app) · [Roadmap](https://www.visualfusion.de/en/lumiglass#roadmap)

- Built with Swift 6 and SwiftUI for iOS, iPadOS, and macOS (Mac Catalyst for full HomeKit support on the Mac).
- Runs Apple Home (`HMHomeManager`) and Home Assistant (WebSocket API, local discovery, remote access) side by side, merging duplicate devices and rooms.
- Controls lighting, climate, shading, locks, and sensors, with 24-hour Home Assistant history charts and on-device MusicKit, EventKit, WeatherKit, and AlarmKit integrations.
- Localized in German, English, and Japanese.

---

## Stack

- Apple platforms: Swift 6, SwiftUI, Swift Concurrency, AppKit, Mac Catalyst, StoreKit 2, WebKit, HomeKit, AVPlayer, SQLite FTS5, Xcode Cloud, Sparkle 2
- Design & web: Figma, Sketch, Affinity Suite, React, TypeScript, Tailwind CSS, Three.js / WebGL, Vite SSG, BudouX (Japanese line breaking), WCAG 2.1 AA
- Backend & ops: Node.js, Express, Model Context Protocol (Streamable HTTP, stdio, OAuth PKCE), PHP, Craft CMS 5 (GraphQL), Contao, SQLite, MariaDB, Cloudflare Workers, Docker, Coolify, GitHub Actions

---

## Background

Certified Digital Media Specialist (*Geprüfter Medienfachwirt Digital IHK*). Over the past two decades I have designed and built web platforms, campaigns, and interfaces for organizations including Porsche Holding, Porsche Bank, XXXLutz, Procter & Gamble, Nestlé, Pampers, Unilever, Nivea (Beiersdorf), Bertelsmann Group, Disney Channel, and the Salzburg Easter Festival.

Languages: German (native), English (fluent), Japanese (advanced), Italian (basic).

---

## How I Work

- Native apps should use native controls, keyboard shortcuts, and platform conventions.
- No ad trackers or telemetry in local tools.
- Small dependency graphs and typed codebases that stay readable years later.

---

## Connect

- Portfolio: [christianhamann.de](https://christianhamann.de)
- Studio: [visualfusion.de](https://www.visualfusion.de/en)
- FeedKeeper: [App Store](https://apps.apple.com/app/id6819176523) · [github.com/visualfusion/feedkeeper](https://github.com/visualfusion/feedkeeper)
- ProjectPulse: [visualfusion.de/projectpulse](https://www.visualfusion.de/en/projectpulse) · [github.com/visualfusion/projectpulse](https://github.com/visualfusion/projectpulse)
- LinkedIn: [linkedin.com/in/christian-r-hamann](https://linkedin.com/in/christian-r-hamann)
- Email: christian.hamann@visualfusion.de
