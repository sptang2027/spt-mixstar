<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="spt-mixstar — 电影同框照与三视角服装设定图 Agent Skill">
</p>

<p align="center">
  <a href="https://mixstar-online.vercel.app/"><img src="https://img.shields.io/badge/Live_UI_Archive-MixStar_Web-E8562A?style=flat-square" alt="MixStar Web UI Archive"></a>
  <img src="https://img.shields.io/badge/Agent_Skill-Claude_Code_%7C_Antigravity_%7C_Codex_%7C_Cursor-1A4971?style=flat-square" alt="Multi-Agent Compatible">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-4E6B84?style=flat-square" alt="MIT License"></a>
</p>

上传一张照片，直接“参演”你最爱的经典电影或剧集——把你自然放进真实剧情名场面，自动贴合原片年代戏服、布光与胶片质感，和主演或冷门配角演同一场对手戏，就像真的参与了这部电影的拍摄一样。

纯独立 Agent Skill，直接调用你当前 Agent（Antigravity、Claude Code、Codex、Cursor 等）自带的推理、检索和生图能力，无需注册登录、无需配置后端数据库，也不依赖任何第三方网站接口。

## 🎬 成片展示（正片级电影同框剧照）

支持自由切换 **16:9 宽银幕**、**4:3 经典银幕**、**3:4** 与 **9:16** 比例，保留你的面部特征并自动匹配原片年代戏服、布光与胶片颗粒，让你像真正参演一样融入电影画面：

### 16:9 宽银幕电影同框

<div align="center">

<table>
  <tr>
    <td align="center" valign="top" width="345">
      <img src="./assets/examples/01-harry-potter-duo-16x9.jpg" width="305" alt="16:9 哈利波特与火焰杯双人飞天扫帚战火龙" /><br />
      <sub><strong>16:9</strong> · 《哈利·波特》双人战火龙</sub>
    </td>
    <td align="center" valign="top" width="345">
      <img src="./assets/examples/02-harry-potter-solo-16x9.jpg" width="305" alt="16:9 哈利波特三强争霸赛金蛋时刻" /><br />
      <sub><strong>16:9</strong> · 《哈利·波特》夺金蛋时刻</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" valign="top" width="345">
      <img src="./assets/examples/03-fantastic-four-bridge-16x9.jpg" width="305" alt="16:9 神奇四侠布鲁克林大桥护盾场景" /><br />
      <sub><strong>16:9</strong> · 《神奇四侠》大桥护盾</sub>
    </td>
    <td align="center" valign="top" width="345">
      <img src="./assets/examples/04-action-warehouse-16x9.jpg" width="305" alt="16:9 动作大片工业仓库对戏剧照" /><br />
      <sub><strong>16:9</strong> · 动作大片仓库对戏</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" valign="top" width="345">
      <img src="./assets/examples/05-into-the-blue-16x9.jpg" width="305" alt="16:9 碧海追踪深海沉船探险剧照" /><br />
      <sub><strong>16:9</strong> · 《碧海追踪》深海沉船</sub>
    </td>
    <td align="center" valign="top" width="345">
      <img src="./assets/examples/06-euphoria-neon-16x9.jpg" width="305" alt="16:9 亢奋霓虹紫蓝胶片特写" /><br />
      <sub><strong>16:9</strong> · 《亢奋》霓虹胶片特写</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" valign="top" width="345">
      <img src="./assets/examples/07-harry-potter-battle-16x9.jpg" width="305" alt="16:9 哈利波特霍格沃茨大战剧照" /><br />
      <sub><strong>16:9</strong> · 《哈利·波特》霍格沃茨大战</sub>
    </td>
    <td align="center" valign="top" width="345">
      <img src="./assets/examples/08-endgame-tokyo-rain-16x9.jpg" width="305" alt="16:9 复仇者联盟4东京雨夜浪人对决" /><br />
      <sub><strong>16:9</strong> · 《复仇者联盟4》东京雨夜</sub>
    </td>
  </tr>
</table>

</div>

### 4:3 经典银幕比例

<div align="center">

<table>
  <tr>
    <td align="center" valign="top" width="230">
      <img src="./assets/examples/09-fantastic-four-holo-4x3.jpg" width="196" alt="4:3 神奇四侠巴克斯特全息月球实验室剧照" /><br />
      <sub><strong>4:3</strong> · 《神奇四侠》全息实验室</sub>
    </td>
    <td align="center" valign="top" width="230">
      <img src="./assets/examples/07-fantastic-four-lab-4x3.jpg" width="196" alt="4:3 神奇四侠巴克斯特全息作战台剧照" /><br />
      <sub><strong>4:3</strong> · 《神奇四侠》巴克斯特台</sub>
    </td>
    <td align="center" valign="top" width="230">
      <img src="./assets/examples/08-hannibal-kitchen-4x3.jpg" width="196" alt="4:3 汉尼拔经典厨房对手戏剧照" /><br />
      <sub><strong>4:3</strong> · 《汉尼拔》厨房对手戏</sub>
    </td>
  </tr>
</table>

</div>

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
    <li><strong>阶段一（完整前后端全栈产品）</strong>：<code>MixStar</code> 最初作为独立全栈 AI 影像 Web 应用开发并部署上线（在线体验站：<a href="https://mixstar-online.vercel.app/">mixstar-online.vercel.app</a>），包含 Next.js 前端交互、后端生图调度、数据库持久化与云端影库，以及早期 Stripe / 微信支付的完整购买闭环。</li>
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
│   ├── examples/                 # 16:9 与 4:3 电影正片同框展示样片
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

<sub>由 <a href="https://github.com/sptang2027">超级TANG (@sptang2027)</a> 制作</sub>
