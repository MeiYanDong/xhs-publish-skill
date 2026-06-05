# 小红书文案写作规范

## 标题公式（≤ 20 字）

### 高效公式

| 公式 | 示例 |
|------|------|
| 数字 + 核心词 + 结果 | `6家中转站价格横评（2026）` |
| 动词 + 痛点 + 解法 | `Claude API 避坑指南` |
| 身份 + 场景 + 价值 | `程序员必看：API省钱攻略` |
| 悬念/对比 | `花了冤枉钱？这几家别碰` |

### 标题规则

- ≤ 20 字，小红书硬限制，超出标红。
- 核心词前置，让读者 0.5 秒内判断是否相关。
- 避免「最全」「超详细」「干货」等烂大街词。
- 数字比形容词有说服力：「6家」好过「多家」。
- 年份/时效性标注可提升点击，例如 `（2026最新）`。

## 正文结构

```text
第一句：点明价值/痛点（读者为什么要看）
↓
核心内容（列表/对比/数据）
↓
行动指引（推荐/避坑/下一步）
↓
数据来源（增加可信度）
↓
话题标签
```

### 正文规则

- 开头不废话，直接给价值。
- 可用 emoji 作视觉分隔（❌ ✅ 💰 ⚠️），每段一个，不堆砌。
- 列表用换行，不要塞进一段话。
- 结尾可引导互动，例如：「想看推荐的？看上一篇👆」
- 字数控制在 300-500 字，太长小红书会折叠。

## 话题标签策略

### 组合原则

- 精准标签（2-3 个）：精确描述内容，如 `#Claude` `#API中转站`。
- 职业标签（1-2 个）：目标人群，如 `#程序员` `#独立开发者`。
- 大流量标签（2-3 个）：借势，如 `#AI工具` `#AI副业` `#人工智能`。

### 常用标签库

```text
技术类：#Claude #API #程序员 #独立开发者 #AI工具 #大模型
内容类：#避坑指南 #选购攻略 #省钱攻略 #测评
流量类：#AI副业 #人工智能 #科技 #效率工具
```

## 色调与内容气质对应

| 内容气质 | bg | accent | 场景 |
|----------|-----|--------|------|
| 技术/价格对比 | `#F5F7FA` | `#3D5A80` | 横评、测评、价格表 |
| 警告/避坑 | `#FAF8F4` | `#8B3A3A` | 避坑、踩雷、不推荐 |
| 教程/方法论 | `#F4F8F6` | `#2D6A4F` | 操作指南、步骤说明 |
| 观点/反思 | `#FAFAF8` | `#4A4A4A` | 认知、方法、复盘 |
| 默认 | `#FAFAF8` | `#4A4A4A` | 其他 |

配套系列笔记用不同色系区分，读者一眼识别。

## 小红书创作平台操作经验

以下 DOM 经验来自旧版 `xhs-publish` Skill，最早验证时间为 2026-04-10。小红书页面可能变化；如果失败，重新检查 DOM。

### 文件上传

- selector：`input.upload-input`，accept `.jpg,.jpeg,.png,.webp`
- 用文件上传能力一次传多张，上传后等 5 秒再操作其他元素。

### 标题填写

```javascript
var el = document.querySelector("input[placeholder*='标题']");
el.focus();
el.value = "标题文字";
el.dispatchEvent(new Event("input", { bubbles: true }));
el.dispatchEvent(new Event("change", { bubbles: true }));
```

### 正文填写

```javascript
var editor = document.querySelector("[contenteditable='true']");
editor.focus();
document.execCommand("insertText", false, "正文内容");
```

不要用 `innerHTML` 赋值，换行容易丢失。

### 发布按钮

```javascript
var btn = [...document.querySelectorAll("button")].find(b => b.innerText?.trim() === "发布");
btn.style.outline = "3px solid red";
btn.scrollIntoView({ behavior: "smooth", block: "center" });
```

不要代替用户点击发布。

### 切换「上传图文」tab

```javascript
var spans = [...document.querySelectorAll("span")].filter(el => el.innerText?.trim() === "上传图文");
spans[0].click();
```

### 已知问题

- 默认可能落在「上传视频」tab，需切换。
- 正文字数显示有延迟，填完后等 1-2 秒再截图确认。
- 标题超 20 字会标红但不一定阻止发布，需自行控制。
