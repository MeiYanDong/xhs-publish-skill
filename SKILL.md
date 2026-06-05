---
name: xhs
description: "小红书图文发布全流程 Skill。也用于 xhs-publish / xhs-publsih 旧称：从文本、URL 或文件出发，生成多图卡片、写标题正文话题标签，自动填入小红书创作平台，最后一步发布交给用户。触发词：小红书、xhs、发小红书、小红书写作风格。"
user_invocable: true
version: "1.0.0-codex.1"
---

# xhs：小红书图文发布

从内容到发布的一条流水线。最后一步「点发布」永远交给用户。

## 工具路由

- 内容/URL 抓取：使用 `web-access`；公开静态页可先用 `web.run`，动态页或登录页再进浏览器。
- 多图卡片：使用 `ljg-card -c`，输出通常在 `~/Downloads/`。如需读取步骤，打开 `~/.codex/skills/ljg-card/SKILL.md`。
- 小红书创作平台：需要真实登录态和文件上传时，优先使用用户 Chrome / Chrome 插件；不可用时再按 `web-access` 的 CDP Proxy 路径处理。
- 当前 Skill 的文案规则：按需读取 `references/copywriting.md`，不要一次性把所有参考内容塞进回复。

## 流程总览

```text
输入内容
  -> 步骤 0：确定归档文件夹
  -> 步骤 1：理解内容，确定主题和气质
  -> 步骤 2：生成多图卡片（调用 ljg-card -c）
  -> 步骤 2.5：将图片归档到会话文件夹
  -> 步骤 3：写标题、正文、话题标签并保存到归档
  -> 步骤 4：自动填入小红书创作平台
  -> 步骤 5：高亮发布按钮，交给用户
```

## 步骤 0：确定归档文件夹

先从内容里提取一个 10 字以内的主题名，去掉标点和路径不安全字符。

归档路径固定为：

```bash
SESSION_DIR="$HOME/Documents/publish/$(date +%Y%m%d)_主题名"
mkdir -p "$SESSION_DIR"
```

主题名在步骤 1 后确定，文件夹在步骤 2 前正式创建。不要把本次笔记散落到其他目录。

## 步骤 1：理解内容

输入可以是：

- URL：用 `web-access` 抓取或浏览页面内容。
- 粘贴文本：直接使用当前对话文本。
- 文件路径：读取文件内容。

提取四件事：

- 核心主题
- 关键数据点或关键论证
- 内容气质：技术、警告、教程、测评、观点、方法论等
- 目标读者：默认按中文小红书读者理解，必要时按用户指定人群调整

## 步骤 2：生成多图卡片

调用 `ljg-card -c`，把内容整理成适合 1080 x 1440 多卡片阅读的结构。

色调选择参考 `references/copywriting.md` 中的「色调与内容气质对应」：

- 根据内容气质自动匹配色系。
- 同一系列多篇笔记优先用不同色系区分。

卡片截图完成后，立即执行步骤 2.5，再打开图片预览。

## 步骤 2.5：归档图片

截图成功后立刻归档，不等用户确认。

```bash
# {name} 为 ljg-card 使用的文件名前缀，与步骤 2 保持一致
mv ~/Downloads/{name}_*.png "$SESSION_DIR/"
```

移动完成后再打开 `$SESSION_DIR` 内的图片预览，并告知用户图片已归档到该目录。

## 步骤 3：写文案

读取 `references/copywriting.md`，按规范写：

- 标题：不超过 20 字。
- 正文：结构化，包含核心信息、行动指引和可信来源。
- 话题标签：5-8 个，兼顾精准标签和大流量标签。

写完文案后立刻保存到 `$SESSION_DIR/copywriting.md`，再展示给用户。用户确认是为了进入步骤 4，不是为了决定是否保存文件。

文件格式：

```md
# 标题
{标题内容}

# 正文
{正文内容}

# 话题标签
{话题标签}
```

## 步骤 4：自动填入小红书

必须先确认当前浏览器路径能使用用户登录态。

目标页面：

```text
https://creator.xiaohongshu.com/publish/publish
```

操作顺序：

1. 打开小红书创作平台。
2. 切换到「上传图文」tab。
3. 用文件上传能力一次上传卡片图片，按文件名顺序排列。
4. 填写标题：`input[placeholder*="标题"]`。
5. 填写正文：`contenteditable` 区域，用 `document.execCommand("insertText", false, text)`，不要直接改 `innerHTML`。
6. 等待字数显示和图片上传状态稳定，确认内容完整。

注意：

- 标题超过 20 字会标红，必须提前控制。
- 上传图片后至少等 5 秒再操作其他元素。
- 正文字数显示可能延迟，填完后等 1-2 秒再确认。
- 小红书页面结构会变；如果 selector 失效，重新检查 DOM，不要硬套旧选择器。

## 步骤 5：交给用户发布

只高亮发布按钮，不点击。

```javascript
var btn = [...document.querySelectorAll("button")].find(b => b.innerText?.trim() === "发布");
btn.style.outline = "3px solid red";
btn.scrollIntoView({ behavior: "smooth", block: "center" });
```

告知用户：

```text
已准备完毕，请去 Chrome 点红框「发布」按钮。
```

## 可选操作

仅在用户明确确认后执行：

- 挂群聊：在发布页面「选择群聊」关联已有小红书群，需用户提前在 App 建好。
- 加入合集：在「加入合集」选择已有合集，或提示用户先新建合集。

## 交付标准

- 卡片图片已生成并预览。
- 图片已归档到 `$HOME/Documents/publish/YYYYMMDD_主题名/`。
- `copywriting.md` 已写入归档目录并展示给用户。
- 用户确认后，图片已上传到创作平台。
- 标题、正文已填入。
- 发布按钮已红框高亮。
- 明确告知用户可以点击发布。
