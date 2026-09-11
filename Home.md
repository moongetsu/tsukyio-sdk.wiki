# 📖 Tsukyio SDK Documentation Wiki

Welcome to the official **Tsukyio SDK** developer wiki.

The **`tsukyio-sdk`** package provides a lightweight, universal, zero-dependency client library for Node.js, Bun, Deno, Electron, Tauri, Web Browsers, and Adobe After Effects extensions.

---

## ⚡ Quick Navigation

- 🚀 **[Getting Started](Getting-Started)**: Installation, authentication, and client configuration options.
- 💎 **[Creator Vault](Creator-Vault)**: Search and download 40,000+ anime video editing assets.
- 🤖 **[AI Tools & Processors](AI-Tools-and-Processors)**: Demucs 4-stem audio splitter, deadframe cleaner, scene cuts.
- 📥 **[Media Downloaders](Media-Downloaders)**: Extract media from YouTube (4K 60fps), Spotify (320k), TikTok, SoundCloud.
- 🗜️ **[After Effects Suite](After-Effects-Suite)**: AEP & FFX downgrading to CS6, project inspection.
- 🔑 **[OAuth Device Flow](OAuth-Device-Flow)**: RFC 8628 Device Code authorization for Desktop & AE.
- 🛡️ **[Error Handling](Error-Handling)**: Typed errors, retry policies, and backoff handling.

---

## 📦 Quick Install

```bash
npm install tsukyio-sdk
```

```typescript
import { createTsukyioClient } from "tsukyio-sdk";

const tsukyio = createTsukyioClient({
  apiKey: process.env.TSUKYIO_API_KEY,
});

// Search 40k+ assets
const results = await tsukyio.vault.search("impact", "overlays");
```
