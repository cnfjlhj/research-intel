<p align="center">
  <img src="docs/assets/readme/hero-banner.svg" width="100%" alt="Research Intel" />
</p>

<p align="center">
  <a href="#快速开始"><strong>快速开始</strong></a> · <a href="examples/profile/default/research_brief.md">示例研究画像</a> · <a href="docs/部署说明.md">部署说明</a> · <a href="https://github.com/cnfjlhj/research-intel/releases/tag/v0.1.0">v0.1.0</a>
</p>

读到第三篇讲 agent 记忆的论文，很自然会想把前两篇翻出来对照。它们分别记住了什么？换个任务以后，作者怎么证明这些记忆还管用？

Research Intel 让你过几周还能按这些问题找到当时读过的论文。它根据你的研究方向从 arXiv 筛选论文，给出阅读顺序，从 PDF 整理单篇 HTML 笔记，并把相关方法放进一棵可以持续更新的方法树。你可以在本机浏览历史记录，也可以把日报发到 Telegram。

<p align="center">
  <img src="docs/assets/readme/hero-ui.jpg" alt="Research Intel 的论文列表与阅读界面" width="100%" />
</p>

## 从一个具体问题开始

比如，最近想读“智能体怎样从失败中学到下一次能用的东西”。在[研究画像](examples/profile/default/research_brief.md)里，可以这样描述自己的取舍。

| 写进画像的内容 | 例子 |
| --- | --- |
| 当前问题 | 换到新任务后，历史失败记录还能改善决策吗？ |
| 想优先看到 | 带执行轨迹、跨任务评测，或移除记忆后的对照实验 |
| 可以先放一放 | 只报告总分，看不出改进来自哪里 |
| 已读论文 | 把准备拿来比较的工作放进 `seed_papers.jsonl` |

系统将候选论文分成当天精读的 `must_read` 和留待翻阅的 `watchlist`。[示例画像](examples/profile/default/)把篇数目标设为 5，范围为 3–8 篇。你可以改成适合自己阅读时间的数量。

阅读路线会标出哪些工作适合先读、后面可以比较什么。每篇精读论文有独立工作目录，保留 PDF、提取文本、HTML 和检查结果。笔记涵盖动机、建模、实验设计、主要结果与局限，有 OpenReview 资料时也会整理评审意见。

浏览器检查页面渲染和资源加载。准备引用实验结果时，仍要回到论文原表，核对指标、预算和对照设置。

## 快速开始

以下按 Linux 主机和默认的 [Codex CLI](https://github.com/openai/codex) 配置说明。准备 Node.js 20+、tmux、`pdftotext`、Chrome 或 Chromium，确认当前终端里的 Codex 已能调用你选的模型。也可以在 [.env.example](.env.example) 中查看 Claude Code 的配置项。

```bash
git clone https://github.com/cnfjlhj/research-intel.git
cd research-intel
npm install
cp .env.example .env
```

编辑 `.env`，替换 `RESEARCH_INTEL_WEB_PASSWORD` 和 `RESEARCH_INTEL_WEB_SESSION_SECRET` 的示例值。仅在本机查看时，设 `RESEARCH_INTEL_WEB_HOST=127.0.0.1`，保留 `RESEARCH_INTEL_PUBLIC_MODE` 为空。确认所选模型可用，Telegram 配置先留空。

**只在空白环境加载示例。** `profile:example` 会写入 `work/research-intel/profile/`，可能覆盖同名文件。已有画像可以直接跳过这一步。

```bash
npm run profile:example
npm run daily:no-telegram
```

这次试跑仍会联网查论文、调用模型并写入本地数据，只跳过 Telegram 投递。先打开 `research-intel-records/daily/<日期>/brief.md` 看选了哪些论文，再读同目录的 `reading_route.md`。想用浏览器看历史记录，运行下面的命令。

```bash
npm run web:start
npm run web:status
```

按默认端口打开 [Web 控制台](http://127.0.0.1:3086/research-intel/)。用完后可运行 `npm run web:stop`。

## 切换到自己的方向

运行 `npm run profile:init` 交互填写，或在 Web 控制台的「编辑区」使用研究画像向导。已有画像时，也可以直接改对应文件。

| 想调整什么 | 在 `work/research-intel/profile/` 里找 |
| --- | --- |
| 研究问题、关键词、篇数和发送时间 | `research_brief.md` |
| 作为比较起点的已读论文 | `seed_papers.jsonl` |
| 之前哪些推荐有用、哪些偏题 | `feedback.jsonl` |
| 方法如何分类、哪些区别值得保留 | `method_taxonomy.json` 和 `method_tree_notes.md` |

过几周再回看，从 `research-intel-records/knowledge/method_tree.md` 找同一类方法。想追查某天的排序依据，去当天的日报目录看 `reading_route.json` 和 `dependency_graph.json`。原始材料和单篇笔记在 `work/research-intel/daily/<日期>/papers/`。

## 可选的每日推送

在 `.env` 中填写 `TELEGRAM_BOT_TOKEN` 和 `TELEGRAM_CHAT_ID`，确认接收方后再运行以下命令。

| 命令 | 会发生什么 |
| --- | --- |
| `npm run daily` | 运行日报流程并尝试投递 |
| `npm run cron:install` | 根据画像中的时区和发送时间安装定时任务 |
| `npm run verify` | 检查投递记录，**会尝试补发**漏掉的内容 |

这是面向个人的自托管项目。检索会访问外部论文源，生成笔记时所选模型服务可能处理论文和研究上下文。请把 `.env`、`work/`、`research-intel-records/`、`logs/` 留在自己的环境中，分享前检查笔记和记录中的私人信息。

## 文档与开发

[部署与 Docker](docs/部署说明.md) · [画像格式](docs/初始化画像说明.md) · [数据目录](docs/数据目录说明.md) · [架构说明](docs/架构说明.md) · [MIT](LICENSE)

[日报入口](scripts/research-intel/daily-run.js)负责串起筛选、生成和投递。[核心模块](scripts/research-intel/lib/)包括阅读路线、模型选择和方法树。测试命令为 `npm test`。
