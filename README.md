# CurrencyBar

A lightweight macOS sidebar widget that displays live currency pair rates. Designed for quick glances — updates automatically when you bring the sidebar into focus.

## Features

- Display a curated list of currency pairs in the macOS sidebar (Notification Center widget)
- Add or remove currency pairs on the fly
- Auto-refresh exchange rates when the widget becomes visible
- Minimal, native macOS look and feel

## Prerequisites

### Hardware Requirements

Any Apple Silicon Mac (M1/M2/M3/M4) or Intel Mac from 2018 onwards will work fine. Recommended specs for comfortable development:

- **RAM**: 8 GB minimum, 16 GB recommended. Xcode and the iOS Simulator are memory-hungry — with 8 GB you'll feel the squeeze when running multiple simulators or having many browser tabs open alongside.
- **Storage**: At least 30 GB free space. Xcode itself takes ~12 GB, plus simulators, derived data, and caches add up quickly. For a focused project like this, 30 GB is plenty; for broader iOS/macOS work, aim for 50+ GB free.
- **Chip**: Apple Silicon is noticeably faster for Swift compilation, but Intel Macs work perfectly well for a lightweight widget project.

### Xcode

You'll need Xcode 15 or later installed from the Mac App Store. After installation, open Xcode once to accept the license agreement and install additional components. Make sure Command Line Tools are installed by running `xcode-select --install` in Terminal.

### Apple Developer Account

A free Apple Developer account is sufficient for local development and testing on your own Mac. You'll need to sign in via Xcode → Settings → Accounts. For distribution outside your machine, a paid Developer Program membership is required.

### macOS Version

Development is possible on macOS 13 (Ventura) or later with Xcode 15.2. However, interactive widget features (buttons, text input inside widgets) require macOS 14 (Sonoma). For this project — displaying currency rates with auto-refresh — Ventura works perfectly fine. You can target macOS 14+ for end users while developing on Ventura.

## Architecture Overview

### WidgetKit + SwiftUI

The widget is built using Apple's WidgetKit framework with SwiftUI for the UI layer. WidgetKit handles the lifecycle, timeline updates, and system integration. The widget lives in a separate target within the Xcode project — this is a requirement from Apple.

### Data Flow

A lightweight App Group container shares data between the main app (where you configure currency pairs) and the widget extension. Exchange rates are fetched from a public API (e.g., exchangerate.host or similar free tier service) and cached locally. The widget requests a timeline refresh when it becomes visible, triggering a fresh API call if the cached data is stale.

### Project Structure

```
CurrencyBar/
├── CurrencyBar/              # Main app target (settings UI)
├── CurrencyBarWidget/        # Widget extension target
├── Shared/                   # Shared models, API client, storage
└── CurrencyBar.xcodeproj
```

The main app is intentionally minimal — just a simple interface to add/remove pairs and configure refresh behavior. All the heavy lifting happens in the widget extension.

## Getting Started

1. Clone this repository
2. Open `CurrencyBar.xcodeproj` in Xcode
3. Select your development team in Signing & Capabilities for both targets
4. Build and run the main app target first, then add the widget via Notification Center

## License

MIT