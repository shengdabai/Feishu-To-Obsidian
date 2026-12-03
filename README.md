# Feishu/Lark to Obsidian

One-click tools for exporting Feishu/Lark documents into Markdown files that work well in Obsidian.

This repository includes two workflows:

- A local batch exporter for processing many shared Feishu/Lark links
- A browser extension for one-click download of the current Feishu/Lark page

[中文说明](./README.zh-CN.md)

## What it does

- Opens Feishu/Lark pages you can view and are authorized to export
- Expands common collapsed sections and waits for dynamic content
- Scrolls through internal document containers to capture more complete text
- Exports Markdown for Obsidian
- Also saves a raw text backup to reduce the risk of missing content

## Why this exists

Feishu/Lark pages are dynamic and often use internal scroll containers, lazy loading, and block-based rendering. Generic web clippers frequently miss content or only capture the visible section. This project uses a Feishu/Lark-specific extraction strategy that performed much better in local testing.

## Repository structure

- [Browser extension](browser-extension/) for Chrome and Edge
- [Batch exporter](src/index.mjs) and [example link list](links.example.txt). The CLI reads a local `links.txt`, which you create before running it.
- [Package scripts](package.json) for install, lint, and tests

## Option 1: Browser extension

Best for quick one-off exports.

### Install

1. Open `chrome://extensions` or `edge://extensions`
2. Enable Developer Mode
3. Click `Load unpacked`
4. Select `browser-extension/`

### Use

1. Open a document or wiki page you are authorized to export on a supported HTTPS Feishu/Lark subdomain
2. Wait until the page content is visible
3. Click the extension icon once
4. The extension downloads:
   - `Document Title.md`
   - `Document Title.raw.txt`

Look in the browser's downloads directory under `Feishu Exports/`. **ERR** indicates a problem. Hover over the icon for details. Check both downloaded files against the original even if the badge shows **OK**.

The [Manifest V3 extension](browser-extension/manifest.json) uses `activeTab`, `scripting`, and `downloads` for the active page and local files. It does not require the Node.js CLI.

## Option 2: Local batch exporter

Best for processing many shared links.

### Install

```bash
npm ci
```

### Prepare links

Copy [links.example.txt](links.example.txt) to `links.txt` in the repository root. The placeholder examples below are for preflight only. Use one authorized document URL per line for a real export.

```text
https://example.feishu.cn/wiki/xxxx
https://example.larksuite.com/docx/xxxx
```

### Preflight without opening a browser

```bash
npm run export -- --check
```

Preflight checks the local list and accepts only HTTPS Feishu/Lark subdomains without embedded credentials or custom ports. It ignores blank or comment lines and deduplicates URLs. With a valid list it creates local directories, but does not start Chromium or check document access, extraction, or downloads.

### Run a real export

```bash
npm run install:browser
npm run export
```

A separate Chromium window opens. Sign in there if needed, then press Enter in the terminal to begin. The CLI reuses the local `browser-profile/` directory across runs. Do not share that directory or its saved session.

On macOS, [Check Environment.command](<Check Environment.command>) runs the preflight and [Run Export.command](<Run Export.command>) starts the real export.

### Output

- `output/markdown/*.md`
- `output/raw-text/*.raw.txt`
- `output/meta/*.json`
- `output/manifest.json`

The manifest records each link's result. Even one failed link makes the run exit nonzero after writing the manifest. Preserve a separate copy for each batch you need to retain, because later runs replace the manifest and may replace files with the same document filename.

## Notes and limitations

- This does not bypass Feishu/Lark permissions
- Complex embeds, multi-dimensional tables, and some cards may not convert perfectly to Markdown
- The text backup contains the visible text the tool collected. It can miss content or omit repeated lines, and is not a full export of embeds or attachments.
- Markdown and metadata can contain titles, source URLs, and copied content. Check them before importing into a synced Obsidian vault or sharing outside the original audience.

## Offline verification

After `npm ci`, run `npm run lint` for JavaScript syntax and `npm test` for the repository's Node test suite. Neither command needs a real Feishu account or Chromium. Pair these with the placeholder-list preflight above. These checks do not verify a real export.

## Tested idea

The extraction logic was validated against a shared Feishu wiki page that initially exported only a partial section with a generic approach. After switching to container-aware scrolling and cumulative text collection, the exported text length became much closer to the full document.
