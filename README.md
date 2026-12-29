<h1 align="center">
<picture>
  <source media="(max-width: 540px)" srcset="./.github/media/cover-small.png">
  <img width="100%" src="./.github/media/cover.png" alt="AI Weekly · HuberyYang Studio">
</picture>
</h1>

<p align="center">Every Monday, catch up on AI research and software releases in English or Chinese.</p>

<p align="center"><strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>　　<strong><a href="https://ai.huberyyang.site/ai-news-digest/">Latest issue</a></strong> · <a href="https://ai.huberyyang.site/ai-news-digest/issues/">Archive</a> · <a href="#story-selection">Selection</a> · <a href="#quick-start">Local preview</a></p>

<p align="center"><a href="https://github.com/HuberyYang-Studio/ai-news-digest/actions/workflows/collect-to-server.yml"><img alt="Collect" src="https://github.com/HuberyYang-Studio/ai-news-digest/actions/workflows/collect-to-server.yml/badge.svg"></a> <a href="https://github.com/HuberyYang-Studio/ai-news-digest/actions/workflows/translate-for-server.yml"><img alt="Translate" src="https://github.com/HuberyYang-Studio/ai-news-digest/actions/workflows/translate-for-server.yml/badge.svg"></a> <a href="https://ai.huberyyang.site/ai-news-digest/"><img alt="Weekly · Mon" src="https://img.shields.io/badge/Weekly-Mon-485366?style=flat"></a> <a href="./LICENSE"><img alt="License · MIT" src="https://img.shields.io/badge/license-MIT-c89627?style=flat"></a></p>

## Read this week’s issue

Open the [latest issue](https://ai.huberyyang.site/ai-news-digest/) and pick a section. Start with a lab announcement, follow the headline to the original, or skip to the Claude section for blog posts and Claude Code releases.

- **Several outlets, one story.** Similar headlines share an entry. The count shows how many other sources covered it.
- **English or Chinese.** Switch languages to compare a translation with the original. If a translation is missing, the English text stays visible.
- **Keep an issue.** The homepage changes every week. Open the [archive](https://ai.huberyyang.site/ai-news-digest/issues/) and bookmark the numbered issue instead.

The other sections cover labs, technology publications and independent blogs. Your browser remembers your light, dark or system theme.

## Quick start

Use Node.js 22 and pnpm 11.22.0. A fresh checkout has no news archive. The development server uses a sample issue, so you can work on the interface without fetching feeds or providing a translation key.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

[main.ts](src/main.ts) loads the [sample](src/data/sample-issue.ts) in development. To see what the static build will actually serve, stop the development server and run these commands.

```sh
pnpm build
pnpm preview
```

The build reads local JSON and makes no network requests. An empty data directory produces only the homepage and the archive index. The sample never becomes a published issue.

### Test with a copy of the archive

The default `content/` directory is Git-ignored. For real data, set `AI_WEEKLY_DATA_DIR` to the absolute path of a separate copy containing `snapshots/` and `issues/`. Keep local secrets in the ignored `.env` file.

| Task | Command | Effect |
| --- | --- | --- |
| Fetch feeds | `pnpm collect` | Reads enabled sources over the network and writes today’s local snapshot |
| Preview the last seven days | `pnpm publish-issue --recent 7 --dry-run --skip-translation` | Uses existing snapshots without writing an issue or calling DeepL |
| Assemble the next issue | `pnpm publish-issue --skip-translation` | Writes a local issue without translations |
| Rebuild issue 3 | `pnpm rebuild-issue 3 --skip-translation` | Uses the original dates and replaces issue 3 in the copy if the result is nonempty |

> **Check your data path first.** Rebuilding needs the original issue and its snapshots. Work on a copy. A dry run with `--dry-run` can still consume DeepL quota unless you also pass `--skip-translation`.

`pnpm publish-issue` normally picks up where the previous issue ended. Use `--recent <days>` to set a window for the first issue. These scripts do not update the live site. Avoid `pnpm publish`, which publishes an npm package.

## How it works

Feeds often contain only the latest articles. Several collection runs each day give the server a chance to archive the first valid snapshot for that day in Beijing time. Selection uses article publication dates and continues from the previous issue’s cutoff.

Translation runs on the selected titles and summaries. The server stores the originals and translations together, builds the site offline with Vue and vite-ssg, then checks the routes, assets and version before switching to the new build. A code push alone doesn’t publish an issue.

### Story selection

**Group similar headlines.** The algorithm uses IDF-weighted Jaccard similarity. A common word like “AI” contributes less than a rarer term such as “Hugging Face”.

**Choose a threshold.** In a sample of 110 headlines, matches across sources scored between 0.155 and 0.187. A false match scored 0.169. The current cutoff of `0.18` leaves some duplicates in exchange for fewer unrelated stories grouped together. Rebuild several historical issues on a copy before adjusting the cutoff.

**Rank within each section.** The selection script sorts by the number of outlets, then source priority, then publication time. Each source can contribute up to four stories per section. Each section gets up to 12 stories. See the [selection code](src/data/build-issue.ts).

## Configure feeds

Edit [sources.json](sources.json). Sections appear in the order their categories first occur. The optional `priority` defaults to 1 and affects both the representative story and its rank.

```json
{
  "name": "Your Source",
  "url": "https://example.com/feed.xml",
  "category": "科技媒体",
  "priority": 2
}
```

The current configuration enables 12 of 13 feeds. Three optional fields apply per source.

| Field | Default | Current use |
| --- | --- | --- |
| `enabled` | `true` | VentureBeat AI is paused after repeated HTTP 429 responses. Its ranking weight stays in place and skipped runs do not count as failures |
| `autoDecompress` | `false` | Native `fetch` decompresses Google DeepMind Blog responses before `rss-parser` reads the XML |
| `retryOnTransientError` | `false` | Hacker News (AI) retries once after two seconds on timeout, HTTP 502 or `ECONNRESET`. HTTP 429 does not trigger a retry |

## Schedule

All times are in Beijing time (UTC+8). Check the server archive, receipt and public page to confirm publication. A workflow run alone cannot confirm it.

| Time | Task | Behavior |
| --- | --- | --- |
| Daily at 00:23, 07:23 and 15:23 | [Collect](.github/workflows/collect-to-server.yml) | Check the receipt, skip collection if today’s snapshot exists, and check for missed runs, backup or publication failures |
| Monday at 08:23 | Select | Freeze the source text and request translations |
| Monday at 08:43, 09:23 and 15:23 | [Translate](.github/workflows/translate-for-server.yml) | Claim valid batches only, up to three attempts per batch |
| Every minute | Receive | Publish when ready. At 23:53 on Monday, use the originals for outstanding translations |
| Daily at 11:23 | Back up | Keep seven daily backups, store cutover copies separately and [expire old files](.docs/offline-publishing.md#自动清理) after a successful backup |

Published issues stay in the archive. The server keeps at least the last 14 calendar days of snapshots, plus any data needed for pending or future selections. Stored issues are enough to rebuild the site. Rerunning selection requires the underlying snapshots.

Both Actions support manual runs from `main`. Server jobs invoke one-shot services. See the [operations guide](.docs/offline-publishing.md) for updates, reruns, alerts, backups and recovery.

### Failure handling

- Each feed has a 15-second request timeout and a 20-second hard timeout per attempt. A timeout closes the connection. Final failures appear in the snapshot’s `errors` array. Collection fails if none of the enabled feeds returns content.
- Later runs skip an archived day. A skipped run tells you nothing about the recovery of an individual feed.
- Translation requests time out after 15 seconds. Without `DEEPL_API_KEY`, or if the request fails, readers see the original text.
- The static build can use stored data while RSS or translation services are unavailable.

## Source guide

| Entry point | Responsibility |
| --- | --- |
| [Exchange](scripts/actions-exchange.ts) | Fetch, claim batches, upload and check receipts |
| [Publication](scripts/publish-site.ts) | Receive files, prepare translations and rebuild offline |
| [Selection](src/data/build-issue.ts) | Group, rank and limit stories |
| [Static site](src/data/publish-offline.ts) | Validate assets, routes and versions before switching builds |
| [Archive](ops/archive.py) | Check JSON and pending translations, and restore into an isolated location |

## Stack

- Node.js 22, native ES modules and tsx run the data scripts. [rss-parser](https://www.npmjs.com/package/rss-parser) reads RSS and Atom. [DeepL](https://www.deepl.com/docs-api) translates titles and summaries.
- Vue 3, Vue Router, [VueUse](https://vueuse.org/) and `@unhead/vue` power the interface. [vite-ssg](https://github.com/antfu-collective/vite-ssg) builds the static pages for client hydration.
- The project uses pnpm, Vite, TypeScript, ESLint, commitlint and Husky. Tests use the Node.js test runner and Python unittest.

## Contributing

[Open an issue](https://github.com/HuberyYang-Studio/ai-news-digest/issues) or send a pull request. For selection changes, compare rebuilt issues on a copy of the archive. For UI changes, check `pnpm build` and `pnpm preview`.

```sh
pnpm typecheck
pnpm lint
pnpm check-docs
node --import tsx --test tests/*.test.ts
python3 -B -m unittest discover -s tests -p 'test_retention.py'
```

See the [contributor notes](AGENTS.md) and [project context](.docs/codex-context/README.md).

---

[**HuberyYang Studio**](https://github.com/HuberyYang-Studio) · [MIT](./LICENSE) © 2026 [Hubery Yang](https://github.com/Hub-yang)
