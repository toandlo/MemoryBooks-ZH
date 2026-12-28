# 章节记忆 · Memory Books

在扩展设置里绑定世界书，选择内置 summary（章节归档）预设，圈选已定稿的正文，生成后先核对再保存。旧的自定义预设不会被覆盖，已有英文模板可切换或恢复内置预设。开发构建用 bun install 和 bun run build。

## 安装中文版

登录有权限的 GitHub 账号下载 ZIP，解压到 SillyTavern/data/用户目录/extensions/MemoryBooks-ZH/，确保 manifest.json 直接位于该目录。备份设置并停用同名原版，刷新酒馆。此版关闭自动更新。部分高级选项与原始素材仍为英文。

中文版修改了界面、提示词与配置。上游项目及许可见下方。

Aiko Hanasaki · AGPL-3.0-only · https://github.com/0cyris/sillytavern-memorybooks

---

<!--
Copyright (C) 2024–2026 Aiko Hanasaki
SPDX-License-Identifier: AGPL-3.0-only
-->

# 📕 Memory Books

Memory Books is a SillyTavern extension for creating and managing long-term chat memory. It turns completed scenes or automatically selected portions of a chat into structured, editable lorebook entries that preserve important events, decisions, relationships, discoveries, promises, and unresolved threads.

As your chat grows, older messages can be hidden from the active context while their important information remains available through the Memory Book. You keep a durable record of what actually happened without carrying the entire raw conversation inside every new request.

Use Memory Books manually when you want precise control over scene boundaries, or automate the process and let it create memories as the chat continues.

> **Not sure how AI memory actually works?**
> Read [How Memory Works in SillyTavern](https://www.hanasaki.ai/ref/stmemory.html) for a plain-language explanation of chat history, summaries, lorebooks, vector retrieval, trackers, and where Memory Books fits.

## 📖 Learn Memory Books

STMB has a lot of features, and its documentation became too large to navigate comfortably as a traditional README. Choose whichever guide option works best for you. 

### Quickstart

Just want to get STMB up and running? [Start here.](./Start_Here.md)

### AI Reference Manual

Download the [Memory Books AI Reference Manual](userguides/1%20Memory_Books_AI_Reference_Manual.md), upload it to your preferred assistant, and ask it questions about Memory Books.

## Copyright and License

SillyTavern Memory Books is Copyright © 2024–2026 Aiko Hanasaki.

The original code in this repository is licensed under the GNU Affero General Public License v3.0. Modified versions and forks must preserve applicable copyright and license notices, identify their modifications, and comply with the AGPL's source-availability requirements. 

See [LICENSE](./LICENSE).
