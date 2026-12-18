<div align="center">

# 深蓝科技风 PPT Skill

**把中文教程脚本，做成一页页风格统一的深蓝科技风演示图。**

交给 Codex 这类支持 Agent Skill 的助手：按原稿拆页、套锁定的母版、逐页导出 PNG，再自己检查一遍。

<sub>Deep Blue Tech PPT Agent Skill　·　16:9 和 1:1　·　输出静态 HTML + PNG　·　MIT 开源</sub>

[快速开始](#快速开始) · [能做什么](#能做什么不做什么) · [怎么做出来的](#怎么做出来的) · [案例](#真实案例) · [质量检查](#质量检查) · [许可证](#许可证与案例授权)

<br>

<img src="cases/codex-beginner/cover.png" width="32%" alt="Codex 从 0 到 1 保姆级教程">
<img src="cases/workbuddy-beginner/cover.png" width="32%" alt="WorkBuddy 新手教学">
<img src="cases/minimax-h3-local/cover.png" width="32%" alt="MiniMax H3 本地部署教程">

</div>

## 这是什么

一套**先出图**的演示图片 Skill。你给它中文脚本、Markdown、教程提纲或已经定好的内容结构，调用它的 Agent 会按原稿拆页，用锁定的深蓝母版生成静态 HTML，在浏览器里逐页导出 PNG，最后拼一张总览图、抽查关键页。

它不是能点来点去的演示网站，也不是 PowerPoint 编辑器。HTML 只是为了排版稳定、方便浏览器渲染；真正交付的是 PNG，拿去剪视频、发内容都行。

| 仓库自带 | 由调用它的 Agent 完成 |
| :--- | :--- |
| `SKILL.md`：工作流、内容和视觉上的约束 | 读原稿，定页面计划 |
| 两套 HTML 母版：16:9、1:1 | 复制母版，写进这次的内容 |
| 标题、字体、画布和安全区的规范 | 用浏览器按目标尺寸逐页截图 |
| 源码检查和 Playwright 浏览器检查 | 用图像工具拼总览图、出关键页预览 |
| 三套真实案例，附来源、尺寸和 SHA-256 | 逐张检查标题、截图、溢出、节奏和内容覆盖 |

> [!IMPORTANT]
> 仓库目前只提供母版和质量检查，不带独立的 PNG 导出器和总览图生成器。逐页截图和拼图靠 Agent 自己的浏览器和图像处理能力。

## 快速开始

**1. 安装**：克隆仓库，把它挂到目标项目的 `.agents/skills/` 下。

```bash
git clone https://github.com/s840207702/deep-blue-tech-ppt-agent-skill.git /path/to/deep-blue-tech-ppt-agent-skill
mkdir -p "/path/to/project/.agents/skills"
ln -s "/path/to/deep-blue-tech-ppt-agent-skill" "/path/to/project/.agents/skills/deep-blue-tech-ppt"
```

**2. 直接说**

做 16:9 教程图：

```text
使用 $deep-blue-tech-ppt，把这篇中文教程脚本制作成 16:9 静态演示图片。
保留原稿含义，按内容决定页数；交付 HTML、逐页 PNG、contact sheet 和关键页预览。
```

做 1:1 方图：

```text
使用 $deep-blue-tech-ppt，把这篇 Markdown 制作成 1:1 演示图片。
画布、浏览器 viewport、截图区域和最终 PNG 统一使用 1920×1920。
```

只修某几页：

```text
使用 $deep-blue-tech-ppt，只修第 4 页标题断行和第 12 页底部安全区。
建立新的 patch 输出目录，只重导相关页面和 contact sheet，不覆盖旧素材。
```

## 能做什么，不做什么

| 能做的 | 实际的边界 |
| :--- | :--- |
| **教程拆页** | 一页讲一个点；页数跟着原稿走，不套固定页数 |
| **忠于原稿** | 要求 Agent 对照原稿，不编入口、按钮、功能、链接和结论；这是工作流上的要求，不是自动查证工具 |
| **内容不漏** | 关键术语、步骤、风险提醒、例子和结论都要对一遍 |
| **深蓝视觉** | 深蓝黑底、青色强调、统一的粗标题、轻量卡片和淡淡的页码 |
| **中文标题** | 手动按意思断行，避免一个字掉到下一行、尾巴太短、自动换行和字体走样 |
| **放截图** | 真实界面放进深色圆角框，既看得清又有层次 |
| **画布** | 16:9 是 1920×1080；1:1 是 1920×1920 |
| **静态渲染** | 一个 HTML 固定所有页面，用 `?slide=N` 选要导出的那页 |
| **风格不跑偏** | 源码检查锁定样式参数；浏览器检查实际算出来的样式、真正加载的字体和图片的原始尺寸 |
| **不覆盖旧图** | 每次生成、修补和重导都用新的编号，旧素材不会被覆盖 |

目前只做好并验证了 **16:9 和 1:1**。别的比例需要另加一套配置、母版和检查规则，不能当作已经支持。

下面这些现在**不提供**：键盘、滚轮、触摸翻页这类交互；导航圆点、进度条或入场动画；在线发布；导出 PDF；生成或编辑可修改的 `.ppt` / `.pptx`；一键导出 PNG 和总览图的命令行工具。

## 怎么做出来的

```text
原稿 → 核对来源和内容覆盖 → 页面计划 + 中文标题断行 → 复制 16:9 或 1:1 母版
     → 源码检查 → 浏览器检查 → 逐页截图 → 总览图 + 关键页人工检查 → 新的一组输出
```

几条设计原则：

- 一张图只放一个核心观点、步骤、判断或画面。
- 内容太多就拆页，不靠缩小字号硬塞。
- 屏幕上的字都是给观众看的，不留制作备注。
- 中文标题按意思手动断行；封面、章节、引用、结尾和普通内容页用同一套标题。
- 截图不直接铺满，放进深色圆角框。
- 不用廉价渐变、霓虹堆叠、通用 SaaS 模板、Bootstrap 卡片感和不相干的图库图。

完整规范见 [references/style-spec.md](references/style-spec.md)。

<details>
<summary><b>锁定的视觉参数</b></summary>
<br>

| 配置 | 画布 | 母版 |
| :--- | ---: | :--- |
| `terminal-studio-16x9-v1` | 1920×1080 | [assets/terminal-studio-16x9.html](assets/terminal-studio-16x9.html) |
| `terminal-studio-1x1-v1` | 1920×1920 | [assets/terminal-studio-1x1.html](assets/terminal-studio-1x1.html) |

两套共用同一组标题参数：

- 标题字体 `Noto Sans SC`，字重 `900`；
- 标签和页码用 `JetBrains Mono`；
- 封面字号 `clamp(3.7rem, 6vw, 6.4rem)`；
- 内容页主标题字号 `clamp(3rem, 5vw, 5.3rem)`；
- 主标题字距 `-0.045em`，行高 `1.08`。

内容、卡片数量、截图和布局可以变；除非你明确要求换风格，否则不会另起一套标题。

</details>

## 真实案例

这里每套只放第一张和几张代表页。完整的来源、页码、尺寸和 SHA-256 见 [cases/CASE_INDEX.md](cases/CASE_INDEX.md)，图片授权见 [cases/LICENSE.md](cases/LICENSE.md)。这些案例只证明能做静态演示图，不代表有交互、动画、在线发布、PDF 或 PPTX 能力。

**Codex 从 0 到 1 保姆级教程**：图上的页码显示整套 22 页；维护者在未公开的生产工程里核验到 15 张明确命名的 `terminal-studio` 图片，这里只收了第 1、5、15 页三张。

<p align="center">
  <img src="cases/codex-beginner/desktop-login.png" width="49%" alt="Codex 桌面端登录页">
  <img src="cases/codex-beginner/skill-vs-plugin.png" width="49%" alt="Codex Skill 与插件说明页">
</p>

**WorkBuddy 新手教学**：36 页、1920×1080，展示长教程拆页、真实界面、功能说明和自动化边界。[看 36 页总览](cases/workbuddy-beginner/contact-sheet.png)

<p align="center">
  <img src="cases/workbuddy-beginner/home-overview.png" width="49%" alt="WorkBuddy 首页说明页">
  <img src="cases/workbuddy-beginner/automation.png" width="49%" alt="WorkBuddy 自动化说明页">
</p>

**MiniMax H3 本地部署喂饭级教程**：32 页、1920×1080，展示本地部署环境、节点工作流、模型模块和操作结论。[看 32 页总览](cases/minimax-h3-local/contact-sheet.png)

<p align="center">
  <img src="cases/minimax-h3-local/workflow.png" width="49%" alt="MiniMax H3 节点画布启动页">
  <img src="cases/minimax-h3-local/h3-system.png" width="49%" alt="MiniMax H3 三模块说明页">
</p>

## 质量检查

源码检查只用 Python 标准库；浏览器检查用 `package-lock.json` 里锁定版本的 Playwright。

```bash
npm ci

python3 scripts/validate_style.py assets/terminal-studio-16x9.html
python3 scripts/validate_style.py assets/terminal-studio-1x1.html

python3 scripts/verify_rendered_style.py assets/terminal-studio-16x9.html
python3 scripts/verify_rendered_style.py assets/terminal-studio-1x1.html

python3 scripts/test_validate_style.py
python3 scripts/test_rendered_style.py
```

系统里没有 Chrome、Chromium 或 Edge 时，先运行 `npx playwright install chromium`，也可以用 `CHROME_PATH` 指定浏览器。跑渲染测试时要确认它真的跑了，而不是因为缺 Node、Playwright 或浏览器被跳过。

<details>
<summary><b>字体和图片</b></summary>
<br>

- 默认母版会从 Google Fonts 加载 `Noto Sans SC` 和 `JetBrains Mono`。
- 离线或访问不了 Google Fonts 时，需要提供等价的本地 `@font-face`。
- 浏览器检查会核对实际加载的标题字体和等宽字体，以及图片的 `naturalWidth` / `naturalHeight`，不允许悄悄换成系统字体或缺图还通过。
- 自动检查代替不了逐页看图；错图、长文本和复杂截图仍要看 PNG 和总览图人工复核。

生成出来的 HTML 和 PNG 不依赖 npm，也不需要构建或开开发服务器。

</details>

<details>
<summary><b>仓库结构</b></summary>
<br>

```text
.
├── SKILL.md                       # Agent Skill 入口
├── agents/openai.yaml             # UI 元数据与默认提示词
├── assets/                        # 16:9、1:1 锁定母版
├── references/                    # 风格、画布与 HTML 约定
├── scripts/                       # 源码门禁、浏览器门禁与测试
├── cases/                         # 精选静态案例与证据索引
├── package.json                   # Playwright QA 开发依赖
├── package-lock.json              # 锁定依赖版本
├── CONTRIBUTING.md                # 贡献范围与验证要求
├── LICENSE                        # MIT License
├── SECURITY.md                    # 安全与公开发布边界
└── README.md
```

</details>

<details>
<summary><b>发布前自检</b></summary>
<br>

```bash
git diff --check
git ls-files
git grep -n -I -E 'api[_-]?key|access[_-]?token|client[_-]?secret|BEGIN .*PRIVATE KEY|password'
npm audit --package-lock-only
```

还要人工确认：

- README 里所有本地图片和文档链接都能打开；
- 案例图片的尺寸和 SHA-256 与 `cases/CASE_INDEX.md` 一致；
- 没有原始脚本、账号、uTools 数据库、剪辑工程、缓存、令牌、证书或私钥；
- 当前 Git 历史里没有不该公开的作者信息、旧案例或已经撤回的能力；
- 案例图片有公开展示所需的授权；
- README 和 `SKILL.md` 只写仓库里真实存在的能力。

</details>

## 许可证与案例授权

除了案例 PNG，本项目的代码、Skill 指令、HTML 母版、检查脚本和文档都用 [MIT 许可证](LICENSE)。

`cases/` 下的 PNG 不在 MIT 范围内，版权归 `Feige (s840207702)`，只用于本仓库展示和风格回归，不授予复制、修改、再发布、商用或当素材包分发的权利，完整条款见 [cases/LICENSE.md](cases/LICENSE.md)。

第三方的产品名、商标和界面只用于教程说明，不代表官方背书。安全与公开发布的边界见 [SECURITY.md](SECURITY.md)。

## 致谢

README 的结构参考了 [readme-ai](https://github.com/eli64s/readme-ai) 对首屏、快速导航、能力分区和上手步骤的组织方式。本仓库没有把 `readme-ai` 当运行依赖，也没有让自动生成的内容代替事实核对。
