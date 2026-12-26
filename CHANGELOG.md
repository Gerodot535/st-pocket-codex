# Changelog — Pocket Codex & Forge

## [1.1.8-beta] — 2026-12-26
### Live OpenAI / Custom Pipeline & Independent Streaming Toggle
- **Live `createGenerationParameters` Pipeline (`ai_engine.js`):** Uses SillyTavern's native `createGenerationParameters(oai_settings)` + `ChatCompletionService.sendRequest` across all 20+ Chat Completion providers (OpenAI, Custom, OpenRouter, Claude, Gemini, etc.) without `generateRawData` forcing `quiet` non-streaming mode or `createRawPrompt` leaking open-bot names, and strips empty `stop: []` / unsupported `top_k`.
- **Independent Extension Streaming Toggle (`suite_entry.js`):** Added an independent **Stream AI Responses** switch (`enableStreaming: true` by default) in Codex Settings that works in both **Through Active Tavern Preset** and **Direct JSON Schema** modes (including Connection Manager profiles) without altering SillyTavern's own chat streaming toggle.

## [1.1.7-beta] — 2026-12-26
### Performance & Zero-Bloat Storage Diet
- **Server-Disk Media Storage (`/api/images/upload`):** All custom Notebook covers (Global & Chat), Lorebook covers, and note image attachments are now uploaded losslessly to SillyTavern's server disk (`/user/images/PocketCodex/...`) instead of embedding raw `base64` strings inside `settings.json`, chat `.jsonl` metadata, or Lorebook JSON files.
- **Automatic Background Media Diet:** Existing inline `data:image/*;base64,...` covers and image attachments in settings, open chats, and Lorebooks are transparently migrated to lightweight server file paths on the fly without any quality loss.
- **Instant Non-Blocking Lorebook Shelf Hydration:** Added a lightweight `localStorage` metadata cache (`st_pcx_shelf_meta_v2`) for entry counts and cover paths, replacing 6-way parallel full-Lorebook downloads on Forge entry with an instant render and gentle sequential background refresh.
- **Config Cleanup & Code Deduplication:** Removed obsolete pre-v1.1 keys from `extension_settings.st_pocket_codex` and deduplicated internal Forge binding helpers. No artificial timeout caps on AI requests so long-thinking models can finish large Lorebooks safely.

## [1.1.6-beta] — 2026-11-27
- Three-wing navigation (`Home · Notebook · Forge`), atomic Lorebook writes, `Everywhere · Character · Chat` binding drawers for any character or saved chat without leaving the active scene, `{{notebook}}` macro, and direct character intake from `NexusMatch Forge`.
