<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="spt-mixstar — 电影同框照与三视角服装设定图 Agent Skill">
</p>

<p align="center">
  <a href="https://mixstar-online.vercel.app/"><img src="https://img.shields.io/badge/Live_UI_Archive-MixStar_Web-E8562A?style=flat-square" alt="MixStar Web UI Archive"></a>
  <img src="https://img.shields.io/badge/Agent_Skill-Claude_Code_%7C_Antigravity_%7C_Codex_%7C_Cursor-1A4971?style=flat-square" alt="Multi-Agent Compatible">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-4E6B84?style=flat-square" alt="MIT License"></a>
</p>

把你上传的人像自然融入经典电影或剧集场景，与主演或经核实的小众配角同框合影。

纯独立 Agent Skill，直接调用你当前 Agent（Antigravity、Claude Code、Codex、Cursor 等）自带的推理、检索和生图能力，无需注册登录、无需配置后端数据库，也不依赖任何第三方网站接口。

## 能做什么

- **分步引导出片**：上传照片 → 选电影（内置 6 部经典快捷入口，也支持任意电影/剧集）→ 选同框角色（兼顾主角与小众配角）→ 选真实剧情场景或开盲盒 → 设置比例、清晰度与数量（1–3 张）→ 生成同框照。
- **反幻觉事实核验**：自动核对影片版本、演员与角色对应关系及真实出场情节，拒绝乱编跨片客串；原创互动会明确标注。
- **全套续作能力**：
  - **重拍（Retake）**：复用原提示词与原始人像重新抽一张。
  - **局部修改（Refine）**：基于已出成片定向调整光线、表情或细节，保持人物与服装连贯。
  - **三视角服装设定图（Sheet）**：结合成片服装与原始人像，生成正面、侧面、背面 3 张独立 9:16 全身设定图。
- **零侵入适配**：自动识别你当前 Agent 可用的图像生成/编辑工具，不绑定特定厂商模型；若当前环境暂未接入生图工具，也会完整产出可用的提示词计划。

## 快速安装

### 方式一：命令行一键安装（推荐）

```bash
npx skills add sptang2027/spt-mixstar
```

### 方式二：直接发给你的本地 Agent 安装

把下面这句话复制发给 Antigravity / Claude Code / Codex / Cursor：

```text
请帮我安装 GitHub 仓库 https://github.com/sptang2027/spt-mixstar 这个 Skill（可运行 npx skills add sptang2027/spt-mixstar 或按仓库 README 安装），安装完成后按它的流程帮我生成一张电影同框剧照。
```

### 方式三：手动克隆到你的 Agent Skills 目录

按你使用的工具选择对应目录：

```bash
# 通用 Agent 目录（Codex / 通用 CLI）
git clone https://github.com/sptang2027/spt-mixstar.git ~/.agents/skills/mixstar

# Claude Code
git clone https://github.com/sptang2027/spt-mixstar.git ~/.claude/skills/mixstar

# Google Antigravity
git clone https://github.com/sptang2027/spt-mixstar.git ~/.gemini/config/skills/mixstar
```

## 怎么用

安装完成后，在对话中附上你的人像照片（或给出本地图片路径），直接说：

- `用 $mixstar 根据我的照片做一张电影同框照`
- `用这张照片，我想进《教父》1972，和迈克尔同框，给我几个真实场景选一下`
- `用这张图全盲盒生成 2 张 16:9 电影穿越照`
- 出图后继续追问：`第 2 张改成夜景` / `用第 1 张的衣服生成三视角服装设定图`

## 使用前提

- 你所使用的 Agent 需要能读取本地或聊天图片；直接出图需要当前环境已启用支持**参考图输入**的生图/修图工具或 MCP。
- 可选辅助脚本 `scripts/build_plan.py` 仅使用 Python 3 标准库（不联网、不读密钥），无 Python 环境也可直接按 `SKILL.md` 执行。

## 产品演进背景：从全栈 Web 应用到 Agent Skill

<details>
  <summary><strong>查看项目演进历程（全栈 Web 商业原型 → 开源 Agent Skill）</strong></summary>
  <br>
  <ul>
    <li><strong>阶段一（完整前后端全栈产品）</strong>：<code>MixStar</code> 最初作为独立全栈 AI 影像 Web 应用开发并部署上线（在线展示站：<a href="https://mixstar-online.vercel.app/">mixstar-online.vercel.app</a>），包含 Next.js 前端交互、后端生图调度、数据库持久化与云端影库，以及早期 Stripe / 微信支付的完整购买闭环（Web 工程源码保持闭源私有）。</li>
    <li><strong>阶段二（保留云端影库展示 + 自带 Key 试玩）</strong>：项目进入归档展示阶段后，关闭了支付计费与免费赠送额度，但<strong>仍保留完整后端与云端数据库</strong>——访客可自由注册登录、联网搜电影角色与真实场景、使用云端影库（<code>My Cinema</code>）归档，生图时按提示自带 Google Gemini / OpenAI API Key 或一键安装本开源 Skill（与无后端存储的轻量展示站 <code>HollyCut</code> 形成区分）。</li>
    <li><strong>阶段三（演进为轻量化开源 Agent Skill）</strong>：随着多 Agent 生态成熟，将整套经过实战打磨的选片、反幻觉事实核验、电影正片级提示词工程与三视角定妆设定图工作流沉淀为本开源 Skill——去掉注册、支付与服务器维护成本，直接在本地任意 Agent 中零门槛使用。</li>
  </ul>
</details>

## 目录结构

```text
spt-mixstar/
├── SKILL.md                      # Skill 主入口与完整交互流程
├── agents/
│   └── openai.yaml               # Codex / OpenAI Agent 界面元数据
├── assets/
│   └── readme/
│       └── hero.svg              # 1960s 复古未来仓库头图
├── references/
│   ├── cinema-workflow.md        # 选片、配角核验与场景菜单规范
│   ├── image-adapter.md          # 多宿主图像工具适配与传图规则
│   ├── prompt-rules.md           # 提示词规范与计划脚本字段说明
│   └── examples.md               # 典型对话与边界情况示例
├── scripts/
│   └── build_plan.py             # 可选标准库计划构建脚本（纯离线）
├── README.md
└── LICENSE
```

## 开源协议

本项目基于 [MIT License](LICENSE) 开源。

---

<sub>由 <a href="https://github.com/sptang2027">超级TANG (@sptang2027)</a> 制作 · 如果这套 Skill 帮到了你，欢迎顺手点一个 Star。</sub>
