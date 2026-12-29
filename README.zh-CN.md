<h1 align="center">
<picture>
  <source media="(max-width: 540px)" srcset="./.github/media/cover-small.png">
  <img width="100%" src="./.github/media/cover.png" alt="AI Weekly · HuberyYang Studio">
</picture>
</h1>

<p align="center">每周一更新，收录 AI 研究进展和软件发版消息，可切换中英文。</p>

<p align="center"><a href="./README.md">English</a> · <strong>简体中文</strong>　　<strong><a href="https://ai.huberyyang.site/ai-news-digest/">阅读本期</a></strong> · <a href="https://ai.huberyyang.site/ai-news-digest/issues/">往期</a> · <a href="#内容怎么选">选稿</a> · <a href="#快速开始">预览</a></p>

<p align="center"><a href="https://github.com/HuberyYang-Studio/ai-news-digest/actions/workflows/collect-to-server.yml"><img alt="Collect" src="https://github.com/HuberyYang-Studio/ai-news-digest/actions/workflows/collect-to-server.yml/badge.svg"></a> <a href="https://github.com/HuberyYang-Studio/ai-news-digest/actions/workflows/translate-for-server.yml"><img alt="Translate" src="https://github.com/HuberyYang-Studio/ai-news-digest/actions/workflows/translate-for-server.yml/badge.svg"></a> <a href="https://ai.huberyyang.site/ai-news-digest/"><img alt="Weekly · Mon" src="https://img.shields.io/badge/Weekly-Mon-485366?style=flat"></a> <a href="./LICENSE"><img alt="License · MIT" src="https://img.shields.io/badge/license-MIT-c89627?style=flat"></a></p>

## 读这一期

打开[本期周报](https://ai.huberyyang.site/ai-news-digest/)，从目录跳到实验室公告、科技媒体或独立博客。点标题就能读原文。想查 Claude Code 的更新，直接看末尾的 Claude 专区，那里也收录官方博客。

- **「另有 3 家报道」是什么意思？** 周报把标题相近的报道放在一起。除了眼前这条，还有 3 个来源被归入了这一组。
- **想对照英文原文？** 切换语言就能比较标题和摘要。缺少译文时，页面保留英文。
- **想收藏这一期？** 首页每周更新。请从[往期目录](https://ai.huberyyang.site/ai-news-digest/issues/)打开具体期号，再把那一页加入书签。

页面支持浅色、深色和跟随系统。浏览器会记住你的选择。

## 快速开始

使用 Node.js 22 和 pnpm 11.22.0。刚检出的仓库不含新闻归档。只调整页面和交互时，用内置示例即可，不需要采集新闻或配置翻译密钥。

```sh
pnpm install --frozen-lockfile
pnpm dev
```

开发模式由 [main.ts](src/main.ts) 读取[示例数据](src/data/sample-issue.ts)。检查真正的静态产物时，先停止开发服务，再执行以下命令。

```sh
pnpm build
pnpm preview
```

构建只读本地 JSON，不请求外部服务。空数据构建只会生成首页和往期目录，开发模式中的示例不会变成正式期号。

### 用数据副本验证选稿

默认本地目录 `content/` 已被 Git 忽略。使用真实数据时，把 `AI_WEEKLY_DATA_DIR` 指向独立副本的绝对路径，确认其中有 `snapshots/` 和 `issues/`。本地密钥只放在被 Git 忽略的 `.env` 文件中。

| 目的 | 命令 | 影响 |
| --- | --- | --- |
| 获取最新条目 | `pnpm collect` | 联网读取启用的 RSS 源，写入本地当天快照 |
| 预看最近七天的结果 | `pnpm publish-issue --recent 7 --dry-run --skip-translation` | 使用已有快照，不写期号，不请求翻译 |
| 生成下一期 | `pnpm publish-issue --skip-translation` | 在本地数据目录生成一期，跳过翻译 |
| 重算已存在的第 3 期 | `pnpm rebuild-issue 3 --skip-translation` | 沿用原时间窗口，非空结果会覆盖副本中的第 3 期 |

> **先确认数据目录。** 重算需要原有期号和对应窗口的原始快照。请勿直接对正式归档执行。`--dry-run` 单独使用仍可能消耗 DeepL 额度，离线验证要同时加 `--skip-translation`。

`pnpm publish-issue` 默认接续上一期。首次生成时可用 `--recent <天数>` 选择最近的时间窗口。以上命令不会发布线上站点。注意不要误用 `pnpm publish`，那是发布 npm 包的命令。

## 工作原理

RSS 通常只保留近期条目，因此采集任务每天有多次运行机会。服务器按北京时间保存当天第一份有效快照。出刊时按新闻的发布时间筛选，接续上一期的时间窗口，再把入选的标题和摘要交给翻译任务。

服务器把译文和原文一起保存到当期数据中，用 Vue 和 vite-ssg 离线生成页面。路由、资源和版本校验通过后才切换站点。代码推送本身不会出刊。

### 内容怎么选

**先合并相近标题。** 算法使用 IDF 加权的 Jaccard 相似度。很多标题都包含「AI」，这个词对区分事件帮助不大。像「Hugging Face」这样出现较少的词，能提供更多线索。

**再决定合并尺度。** 在一组 110 条真实标题中，几对跨源同一事件的相似度在 0.155 到 0.187 之间，一组误配的得分是 0.169。当前阈值为 `0.18`，可以减少误合并，也会漏掉一些重复报道。这个样本不能代表每一期，调整前应在多份历史副本上复算。

**最后排序并限制单一来源。** 在每个分类内，依次比较报道家数、来源权重和发布时间。每个来源在同一分类最多占 4 条，每个分类最多选 12 条。[选稿实现](src/data/build-issue.ts)中保留了参数和取舍依据。

## 自定义数据源

在 [sources.json](sources.json) 中增删来源。分类按首次出现的顺序展示。`priority` 默认值为 1，影响同一事件的代表来源与最终排序。

```json
{
  "name": "Your Source",
  "url": "https://example.com/feed.xml",
  "category": "科技媒体",
  "priority": 2
}
```

当前配置 13 个来源，其中 12 个启用。下面三个可选字段均按来源生效。

| 选项 | 默认值 | 当前用途 |
| --- | --- | --- |
| `enabled` | `true` | VentureBeat AI 持续返回 429，暂设为 `false`。跳过采集和失败统计，保留选稿权重 |
| `autoDecompress` | `false` | Google DeepMind Blog 使用原生 `fetch` 自动解压，再交给 `rss-parser` 解析 |
| `retryOnTransientError` | `false` | Hacker News (AI) 遇到超时、HTTP 502 或 `ECONNRESET` 时，等待 2 秒，仅重试一次。429 不重试 |

## 定时任务的执行机制

下表使用北京时间。到了计划时间，任务也可能跳过。判断某一期是否完成，需核对服务器归档、回执和公开页面。

| 时间 | 任务 | 行为 |
| --- | --- | --- |
| 每天 00:23、07:23、15:23 | [Actions 采集](.github/workflows/collect-to-server.yml) | 先读回执。当天已归档就跳过采集，并检查缺采、备份和出刊异常 |
| 周一 08:23 | 服务器选稿 | 冻结入选原文并生成待译请求 |
| 周一 08:43、09:23、15:23 | [Actions 翻译](.github/workflows/translate-for-server.yml) | 只领取有效批次，每批最多三次 |
| 每分钟 | 服务器收件 | 收齐即发。最晚周一 23:53，未译部分保留原文 |
| 每天 11:23 | 本机备份 | 保留七份日备份，切换副本另存。备份成功后[清理过期文件](.docs/offline-publishing.md#自动清理) |

正式周报永久保存。原始快照至少保留最近 14 个自然日，未出刊和后续选稿仍需使用的原料继续保留。历史站点可以用成品重建，重新选稿则需要完整的原始快照副本。

两项 Actions 均支持从 `main` 手动触发。服务器定时任务调用一次性服务。代码更新、补跑、告警、备份和回退见[运行手册](.docs/offline-publishing.md)。

### 容错机制

- 每个来源独立采集。每次尝试设 15 秒请求超时和 20 秒硬超时，超时会中止连接。最终失败记入快照的 `errors`，其他来源继续。所有启用来源均无内容时，采集失败。
- 当天快照已经归档后，后续调度不会补采失败来源。任务跳过只表示存在归档，不能用来证明某个来源已恢复。
- 翻译请求超时为 15 秒。缺少 `DEEPL_API_KEY`、超时或接口失败时，未翻译的条目保留英文原文。
- 静态构建不依赖在线 RSS 或翻译服务，外部接口临时不可用时仍可从已存数据重建。

## 项目结构

| 入口 | 职责 |
| --- | --- |
| [文件交接](scripts/actions-exchange.ts) | 联网采集、批次认领、上传和回执核对 |
| [出刊入口](scripts/publish-site.ts) | 收件、准备待译期号、推进发布和离线重建 |
| [筛选与聚类](src/data/build-issue.ts) | 去重、排序和来源配额 |
| [静态发布](src/data/publish-offline.ts) | 校验路由、资源和版本，原子切换站点 |
| [备份与恢复](ops/archive.py) | 校验 JSON 和待译状态，隔离恢复 |

## 技术栈

- 数据处理使用 Node.js 22、原生 ESM 和 tsx。[rss-parser](https://www.npmjs.com/package/rss-parser) 解析 RSS 与 Atom，[DeepL API](https://www.deepl.com/docs-api) 翻译标题和摘要。
- 页面使用 Vue 3、Vue Router、[VueUse](https://vueuse.org/) 和 `@unhead/vue`。[vite-ssg](https://github.com/antfu-collective/vite-ssg) 在构建时生成多页静态站点，浏览器接管交互。
- 工程使用 pnpm、Vite、TypeScript、ESLint、commitlint 和 Husky。测试使用 Node 内置测试运行器和 Python unittest。

## 参与贡献

欢迎提交 [Issue](https://github.com/HuberyYang-Studio/ai-news-digest/issues) 或拉取请求。调整选稿算法时，用历史快照副本复算并对照差异。调整页面时，用 `pnpm build` 和 `pnpm preview` 检查静态产物。

```sh
pnpm typecheck
pnpm lint
pnpm check-docs
node --import tsx --test tests/*.test.ts
python3 -B -m unittest discover -s tests -p 'test_retention.py'
```

另见[协作规则](AGENTS.md)和[项目接续入口](.docs/codex-context/README.md)。

---

[**HuberyYang Studio**](https://github.com/HuberyYang-Studio) · [MIT](./LICENSE) © 2026 [Hubery Yang](https://github.com/Hub-yang)
