<div align="center">
  <img src="docs/assets/nowen-note-icon.png" alt="Nowen Note" width="104" />
  <h1>Nowen Note</h1>
  <p><strong>Self-hosted, offline-first all-in-one personal &amp; team workspace</strong></p>
  <p>
    <strong>Dual-Mode Editing · Native Office (Word / Excel / PPT) · Finance &amp; Asset Tracking · All-Document AI Copilot · Tasks &amp; Journals</strong><br />
    Run on your own Docker or NAS — replace half a dozen paid apps while keeping 100% ownership of your data
  </p>
</div>

> **In short**: Nowen Note (v1.6.5) is far more than a note editor — it is a user-owned workspace combining **Rich Text, Markdown, Word / Excel / PPT, and Mind Maps** in one tree, with a built-in **Finance & Physical Asset Center**, an **all-document AI Writing Copilot**, **privacy-aware RAG**, and an **MCP Server**. Self-host via Docker or on **UGREEN NAS (UGOS / UGOS Pro)** and **Feiniu NAS (fnOS)**, and work offline across Web, Desktop (Windows / macOS / Linux), Android, and HarmonyOS.

<p align="center">
  <img src="docs/screenshots/v1.6.3/01-桌面端/00-笔记编辑.png" alt="Nowen Note desktop editor and knowledge tree" width="92%" />
</p>

<div align="center">
  <p>
    <strong>Try in 30 seconds</strong>: Open the Live Demo (<code>demo</code> / <code>demo123456</code>)
  </p>
</div>

---

## Why Nowen Note

| The friction | How Nowen Note (v1.6.5) solves it |
| --- | --- |
| **Markdown, Rich Text & Office docs split across 4–5 apps** | **One tree + dual editors + native Office**: Switch freely between Tiptap 3 Rich Text (with 3-tier virtualized long-doc editing) and CodeMirror 6 Markdown, and manage **Word (DOCX), Excel (XLSX), PowerPoint (PPTX), TXT, and Mind Maps** directly in the same hierarchy — including one-click Markdown-to-PPT generation. |
| **Expense trackers only show spending, never real asset value** | **Built-in Finance & Asset Center**: Track expenses, income, transfers, multi-account balances, budgets, and CSV exports alongside **My Assets (physical items)** — calculating holding days, depreciation, payback progress, and **daily cost**. Big purchases can auto-create items, and selling an item automatically logs resale income, with one-tap privacy masking. |
| **AI chatbots feel bolted on and disconnected from your work** | **All-document AI Copilot + private RAG + MCP Server**: Context-aware AI writing across document types with reviewable edits, local-first RAG (Ollama compatible), AI chat archiving, and an **MCP Server extended to multi-doc types, Mind Maps, and Excel** for Claude Code / Cursor / VS Code. |
| **Subscription fatigue, broken offline mode & rigid UI** | **100% self-hosted + offline-first + fluid frosted Bento UI**: Deploy on Docker, Feiniu fnOS, or UGREEN UGOS with reliable offline sync receipts; enjoy the refreshed Bento UI, **show/hide & drag-reorder all 15 sidebar modules** (synced per account), and switch to Mobile Lite Mode on phones. |

## Screenshots

These screenshots were taken from the Nowen Note v1.6.3 branch.

### Desktop

| Daily records | Finance and assets |
| :---: | :---: |
| ![Daily records](docs/screenshots/v1.6.3/01-桌面端/06-日记.png) | ![Finance and assets](docs/screenshots/v1.6.3/01-桌面端/11-财务.png) |

| Mind maps | AI knowledge Q&A |
| :---: | :---: |
| ![Mind maps](docs/screenshots/v1.6.3/01-桌面端/08-思维导图.png) | ![AI knowledge Q&A](docs/screenshots/v1.6.3/01-桌面端/09-AI知识问答.png) |

### Mobile

| Note list | Reading view | Navigation drawer |
| :---: | :---: | :---: |
| ![Note list](docs/screenshots/v1.6.3/02-移动端/00-笔记列表.png) | ![Reading view](docs/screenshots/v1.6.3/02-移动端/00b-笔记阅读.png) | ![Navigation drawer](docs/screenshots/v1.6.3/02-移动端/14-侧栏导航.png) |

### Mobile Lite Mode

The Lite Mode screenshots use the Chinese interface.

| Note list | Reading view | Contents | More tools |
| :---: | :---: | :---: | :---: |
| ![Note list](docs/screenshots/v1.6.3/05-移动端-精简模式/01-笔记列表.png) | ![Reading view](docs/screenshots/v1.6.3/05-移动端-精简模式/02-笔记阅读.png) | ![Contents](docs/screenshots/v1.6.3/05-移动端-精简模式/03-目录.png) | ![More tools](docs/screenshots/v1.6.3/05-移动端-精简模式/04-更多.png) |

## Install

[View all releases](..releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Nowen-Note-x64.7z](..releases) | Run installer → launch Nowen Note |
| **Linux x64** | [Nowen-Note-Linux-x64.run](..releases) | `chmod +x` → run installer |
| **macOS Intel** | [Nowen-Note-macOS-x64.dmg](..releases) | Open DMG → drag to Applications |
| **macOS Apple Silicon** | [Nowen-Note-macOS-arm64.dmg](..releases) | Open DMG → drag to Applications |

Desktop builds require macOS 12 (Monterey) or later; macOS 11 users will not be offered this version through automatic updates.

GitHub's macOS packages lack Apple Developer ID signing and notarization. Direct Windows EXE downloads are unsigned.

## Core capabilities (v1.6.5)

| Module | Current capabilities |
| --- | --- |
| **Unified knowledge tree & native Office** | Mix folders, Rich Text, Markdown, **Word (DOCX), Excel (XLSX / spreadsheets), PowerPoint (PPTX), TXT, and Mind Maps** in one unlimited hierarchy with root-level docs, drag-sorting, DOCX/PPTX/XLSX import & export, Markdown-to-PPT generation, and Excel Sync V2 + read-only sharing. |
| **Dual-mode fast editing** | Tiptap 3 Rich Text & CodeMirror 6 Markdown with per-note conversion, **3-tier virtualized long-document rendering & single-section editing**, live/split preview, outlines, tables, code blocks, KaTeX, Mermaid, footnotes, Callouts, inline comments, image editing, reading-position restore, and version history. |
| **Finance & Asset Center** | Fast ledger for expenses, income, transfers, and balance adjustments across multiple accounts with monthly budgets and CSV export; **My Assets** tracks purchase/extra cost, depreciation, holding days, payback progress, and daily cost, linking purchases to items and resale income back to accounts with one-tap privacy masking. |
| **All-document AI & MCP ecosystem** | **Upgraded all-document AI Writing Copilot** (continue, polish, translate, summarize, reviewable diffs) supporting OpenAI-compatible APIs, Qwen, Gemini, DeepSeek, Doubao, and Ollama; local-first RAG Q&A, AI Quick Capture, AI conversation archive, and an **MCP Server covering multi-doc types, Mind Maps, Excel, tasks, files, and automations** (Claude Code / Cursor / VS Code). |
| **Fluid Bento UI & customization** | Refreshed **frosted Bento UI** across light and dark themes; **all 15 sidebar entries support show/hide and drag-and-drop reordering** synced across devices; Standard / Three-Column / Focus desktop layouts plus one-tap Mobile Lite Mode. |
| **Tasks & daily records** | Hierarchical tasks with List, Kanban, Calendar, Gantt/timeline, time blocks, dependencies, recurrence, reminders, templates, My Day, Inbox, habits, AI task generation, and Excel/Markdown exports; unified Daily Records for Moments, calendar, encrypted journals, and AI weekly/monthly digests. |
| **Knowledge organization & search** | Colored tags, favorites, pinning, permission-aware full-text search, scoped directory search, in-document find & replace, bidirectional links, block references, backlinks, and knowledge graph. |
| **Collaboration, permissions & sharing** | Yjs + WebSocket real-time collaboration, workspace invitations & user-group ACLs, @mentions, folder passwords, Restricted mode, share passwords/expiry, guest comments, and public knowledge spaces. |
| **File center & object storage** | Explorer-style folders, masonry view, tags, smart folders, multi-select batch actions, recycle bin with reference protection, external image localization, and AI file organization; supports local disk plus S3, Cloudflare R2, and MinIO. |
| **Offline-first sync & reliability** | Yjs persistence confirmation, per-note sync receipts, incremental desktop/mobile sync, draft recovery, corrupted attachment quarantine/repair, and account-synced timezone preferences. |
| **Migration, backups & security** | Import from Markdown, Word, URLs, WeChat, SingleFile HTML, Notion, SiYuan, Obsidian, Logseq, and Xiaomi Notes; automated local backups, verified ZIP restore, email & encrypted WebDAV backups, device-aware 2FA, login history, and safe Docker online update/rollback. |
| **Cross-platform & developer APIs** | Web, Electron (Windows / macOS / Linux), Android, iOS project, HarmonyOS project, Docker, UGREEN UGOS, and Feiniu fnOS with in-app hot updates; OpenAPI 3.0, TypeScript SDK, CLI, Webhooks, Extension Center, Personal App Studio, and browser clipper. |

## Connect AI clients to Nowen Note (MCP Server)

The Nowen Note MCP Server connects to Claude Code, Cursor, VS Code, and other compatible clients. It exposes notes, scoped knowledge-tree resources, personal tasks/projects, personal file management, and personal automations **within Personal API Token permissions**. A token can access selected team notebooks within the member’s current team role and folder permissions. Sensitive mutations require explicit authorization, preview/confirmation, and concurrency revision checks; dangerous capabilities are disabled by default.

The supported source-build launcher uses Node.js 24.22.1+ (24.x LTS) and `packages/nowen-mcp/bin/nowen-mcp.mjs`. Do not point clients directly to the internal `dist/scoped-entry.js`. The normal transport is stdio; v1.5.2 also introduces **explicitly enabled, authenticated, loopback-only Streamable HTTP**. Create a separate least-privilege token for each client; never embed administrator passwords in MCP configurations.

## Recent releases

### v1.6.5 highlights

- **Editor.** Markdown gains inline live preview, note back-navigation history, block and chapter embeds, and a line-start plus button. The selection toolbar can be pinned or dragged, and a single passage can be decrypted on its own.
- **Mind maps and finance.** Mind maps add a flowchart editor, a template library, node attachments, and branch-to-task conversion. Finance supports second-level categories with first-level totals.
- **Tasks.** Adds a pinnable desktop task window and Android and HarmonyOS home-screen task widgets.
- **Extensions and imports.** The extension platform moves to API V4 with open mode on by default and a community submission entry. WeChat official-account articles can be clipped from the browser and grouped.
- **Attachments and deployment.** Attachments can be downloaded directly through short-lived S3 presigned links. Adds a Docker-free native fnOS FPK package.

> [!IMPORTANT]
> Back up the database, attachments, and deployment configuration before upgrading, and verify that you can restore them. **Rolling back the application or Docker image does not roll back persistent data.**

### Earlier highlights

- **v1.6.2** (2026-11-26) added Word, PowerPoint, and Excel editing and improved NAS sync, attachments, and team collaboration.

- **v1.6.1** (2026-11-23) introduced in-app hot updates for Windows, macOS, Linux, and Android and improved editing, sharing, and sign-in.

- **v1.6.0** (2026-11-21) updated the extension center and settings, improved note imports, AI chat archiving, and Moment attachments, and expanded MCP team-space authorization and personal task operations.
- **v1.5.5** (2026-11-09) improved two-way sync across web, desktop, and Android, knowledge-tree conflict recovery, and desktop startup.
- **v1.5.4** (2026-11-02) introduced reviewable AI edits and Markdown chapter folding and improved attachment recovery and offline use on desktop.
- **v1.5.3** (2026-10-23) improved editing, image handling, encryption controls, calendars and reminders, and cross-platform stability.

## Data, backups, and configuration

### Persistent directory

The persistent directory inside the container is **`/app/data`**, not `/data`. The default Compose file uses the `nowen-note-data` Docker volume.

```text
/app/data/
├── nowen-note.db
├── attachments/
├── backups/
├── fonts/
└── .jwt_secret
```

- SQLite is the default production database at `/app/data/nowen-note.db`.
- Attachments are stored under `/app/data/attachments` and organized by `YYYY/MM`.
- Automatic backups are stored under `/app/data/backups` by default.
- Map `BACKUP_DIR` to an independent physical disk and follow a 3-2-1 backup strategy for production.
- Third-party image-host uploads are retired. New images use the attachment system; historical remote images can be migrated.
- PostgreSQL adaptation and migration are still under validation. Production deployment and recovery remain based on SQLite.

### Common environment variables

See `.env.example` for the complete template.

| Variable | Default | Purpose |
| --- | --- | --- |
| `NOWEN_PORT` | `3001` | Exposed Compose port |
| `NOWEN_DOMAIN` | empty | Public hostname used by the optional Caddy HTTPS template |
| `TZ` | `Asia/Shanghai` | Container timezone |
| `PUBLIC_WEB_ORIGIN` | empty | Public or reverse-proxy origin used to generate share links |
| `FILE_PUBLIC_ORIGIN` | inherits `PUBLIC_WEB_ORIGIN` | Optional public origin used when copying File Manager / image-host direct links; uploads, previews, and owner downloads keep using the current server connection |
| `JWT_SECRET` | generated and persisted | Session signing and fallback encryption; must match across instances |
| `BACKUP_DIR` | `/app/data/backups` | Automatic backup directory |
| `BACKUP_WEBDAV_ENCRYPTION_KEY` | falls back to `JWT_SECRET` | Encrypts stored WebDAV credentials; use a dedicated production key |
| `CORS_ORIGINS` | native client origins | Additional comma-separated web origins |
| `MAX_ATTACHMENT_SIZE_MB` | `100` | Maximum attachment size |
| `ATTACHMENT_STORAGE` | `local` | Set to `s3` for S3/R2/MinIO |
| `CALENDAR_EXPORT_ENCRYPTION_KEY` | empty | Encrypts calendar S3 export credentials |
| `NOWEN_PLUGIN_OPEN_MODE` | `1` | Plugins installed by an administrator get their declared permissions and start at once; set to `0` to restore per-plugin approval and the previous limits |
| `NOWEN_UPDATER_TOKEN` | empty | Enables the managed Docker updater |

## Client and platform status

| Platform | Status |
| --- | --- |
| **Windows / macOS / Linux** | Electron client can connect to a remote service or use the local backend |
| **Android** | Actively maintained; system share import, Markdown file import, immersive editing, mobile knowledge tree, gesture image preview, native task reminders, and remote NAS service sign-in |
| **iOS** | Requires Apple signing and a developer account |
| **HarmonyOS** | ArkTS + ArkWeb MVP; some native capabilities are still being completed |

> Available packages vary by release. Check GitHub Releases.

## AI Skills for users and contributors

This repository provides Agent Skills for different uses. **A Skill is guidance for an AI assistant, not an authenticated connection to your server; it contains no private notes or API credentials.**

- **nowen-note**: for people who want AI to search, read, create and organize their own notes using authorized MCP tools or an already configured CLI.

Matching copies are available under `.claude/skills/` for clients that use that layout. Copy the relevant Skill to the directory supported by your AI client, or ask the agent to read the appropriate `SKILL.md`. **Automatic Skill discovery is client-dependent.**

To **actually access a personal knowledge base**, follow the MCP setup guide and grant a restricted Personal API Token. Installing a Skill alone does not grant access to your notes.

## Current boundaries

- **Database:** SQLite is the fully supported production default. PostgreSQL adapters, schemas, and partial dual-database tests exist, but production switching is not yet enabled.
- **Format conversion:** Rich-text/Markdown conversion preserves major structures where possible. Highly customized HTML, complex extension nodes, or third-party syntax may still require manual review.
- **WebDAV:** Used for completed backup files, not real-time sync, live database storage, or attachment hosting. Remote retention must be managed separately.
- **Managed Docker updates:** Only support the official managed Compose deployment.
- **Third-party image hosting:** Upload integration is retired; only historical configuration cleanup and image migration remain.
- **macOS:** Unsigned or unnotarized packages may require removing quarantine attributes; see the desktop tutorial.
- **Mobile:** Android has the most complete maintenance coverage. iOS and HarmonyOS distribution, signing, and some native bridges remain platform-dependent.
- **Releases:** Features and packages move quickly; refer to Releases, in-app version info, and CHANGELOG.md.

## License

Nowen Note is licensed under the GNU General Public License v3.0.

<!-- CHANGELOG:BEGIN -->
<!-- Detailed release history lives in CHANGELOG.md. Keep the README focused on stable capabilities and recent highlights. -->
<!-- CHANGELOG:END -->
