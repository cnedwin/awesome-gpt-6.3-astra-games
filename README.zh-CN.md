<p align="center">
  <img src="assets/banner.jpg" alt="Awesome GPT-6.3 Astra Games — GPT-6.3 Astra 爆款游戏、3D 世界、复现提示词与 60fps 手感精修合集" width="100%">
</p>

<h1 align="center">Awesome GPT-6.3 Astra Games（中文版）</h1>

<p align="center">
  <b>OpenAI <code>GPT-6.3 Astra</code>（<code>gpt-6.3-astra</code>）全网爆款游戏、Blender-Python → Three.js / WebGPU / C++ / UE5 3D 世界、可复现提示词与 60fps 手感精修 Agent Skill（<code>SKILL.md</code>）合集</b><br>
  <a href="README.md"><b>English</b></a> · <a href="README.zh-CN.md"><b>简体中文</b></a>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="https://github.com/gdfsdjj145/awesome-gpt-6.3-astra-games/stargazers"><img src="https://img.shields.io/github/stars/gdfsdjj145/awesome-gpt-6.3-astra-games?style=flat&color=ffd23f" alt="GitHub Stars"></a>
  <a href="https://gameskill.dev/zh/game-feel-skill?utm_source=github&utm_medium=badge_zh&utm_campaign=awesome-gpt-6.3-astra-games"><img src="https://img.shields.io/badge/60fps%20在线手感实验室-28%20个可玩对比台-4ade80" alt="28 个 60fps 实验室"></a>
  <a href="https://github.com/gdfsdjj145/awesome-game-skill"><img src="https://img.shields.io/badge/主技能库-awesome--game--skill-38bdf8" alt="awesome-game-skill"></a>
  <a href="https://x.com/kajianAI"><img src="https://img.shields.io/badge/X-@kajianAI-000000?logo=x&logoColor=white" alt="Follow @kajianAI on X"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981.svg" alt="MIT License"></a>
</p>

> **为什么要建这个库？** 北京时间 2026 年 12 月 12 日凌晨 OpenAI 突袭发布 **`GPT-6.3 Astra`（`gpt-6.3-astra`）** 后，全网瞬间炸出大批惊艳作品：一句话生成的 10 人城市破坏联机游戏、50 分钟用 Blender Python 现捏 80 个模型 + 实时合成雷声的 `9.86 MB` 丧尸围城、3 小时持续模式（Persistent Mode）跑出来的 3D《清明上河图》、20 分钟纯 Three.js 海盗炮战……
>
> 我们第一时间整理了**全网最火的 12 个真实案例 + 复现 Prompt**，并在**每一条案例旁配上了免登录 60fps 在线手感精修实验台（[gameskill.dev](https://gameskill.dev/zh/game-feel-skill?utm_source=github&utm_medium=hero_zh&utm_campaign=awesome-gpt-6.3-astra-games)）**——帮你补齐大模型直出游戏最致命的「砍空气零顿帧、20 只怪同帧围殴 1.45 秒暴毙、75 万面掉帧、合成音效爆音」四大硬伤。

---

## ⚡ 一行命令给 Codex / Claude Code / Cursor 装上 `GPT-6.3 Astra` 60fps 手感护栏

在开启 Codex **Persistent Mode（持续推理模式）** 跑 3D 游戏前，先装上我们的 MIT 开源技能规约：

```bash
# 安装 GPT-6.3 Astra 专属 60fps 游戏手感与 272K Token 省钱护栏
npx skills add gdfsdjj145/awesome-gpt-6.3-astra-games

# 或一键安装主库全部 25+ 个实战游戏手感 Skill
npx skills add gdfsdjj145/awesome-game-skill
```

- 📄 查看完整 Skill 规约：[`skills/gpt-6-3-astra-game-feel/SKILL.md`](skills/gpt-6-3-astra-game-feel/SKILL.md)
- 📋 直接抄作业的持续模式 Prompt 模板：[`prompts/persistent-mode-prompts.md`](prompts/persistent-mode-prompts.md)
- 🎮 在线试玩从 2 个月 `59,094` 行 Steam 肉鸽实战提炼的 28 个 60fps 手感对比台：**[gameskill.dev/zh/game-feel-skill](https://gameskill.dev/zh/game-feel-skill?utm_source=github&utm_medium=install_zh&utm_campaign=awesome-gpt-6.3-astra-games)**（圣诞早鸟码 `XMAS20` 折合 **`$3.27/月`**）

---

## 🔬 为什么 `GPT-6.3 Astra` 画面炸裂，但直出代码玩起来还是「飘」？

`GPT-6.3 Astra` 已经能自己写脚本调 Blender 建模了，但**不加规约的直出代码依然会写 `if (isGrounded) jump()`、依然让 20 只丧尸同一帧出刀秒杀玩家、依然没有 `110ms` 命中顿帧**。点开下面 3 个免登录 60fps 实验台直接上手对比：

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://gameskill.dev/zh/labs/coyote-time-jump-buffer?utm_source=github&utm_medium=gif_wall_zh&utm_campaign=awesome-gpt-6.3-astra-games">
        <img src="assets/demo-ep32-coyote-time.gif" alt="土狼时间与跳跃缓冲 60fps 实验台" width="100%">
      </a>
      <br><b>110ms 土狼时间 &amp; 跳跃预输入</b><br>
      <sub>AI 直出通过率 <b>22%</b> vs 精修后 <b>100%</b><br><a href="https://gameskill.dev/zh/labs/coyote-time-jump-buffer?utm_source=github&utm_medium=gif_wall_zh&utm_campaign=awesome-gpt-6.3-astra-games"><b>👉 在线试玩 60fps 精修同款</b></a></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://gameskill.dev/zh/labs/attack-token-queue?utm_source=github&utm_medium=gif_wall_zh&utm_campaign=awesome-gpt-6.3-astra-games">
        <img src="assets/demo-ep30-attack-token.gif" alt="师父 Sifu 双攻击令牌队列 60fps 实验台" width="100%">
      </a>
      <br><b>《师父》双令牌群怪调度器</b><br>
      <sub>AI 直出 <b>1.45s 被围殴死</b> vs 双令牌 <b>公平博弈</b><br><a href="https://gameskill.dev/zh/labs/attack-token-queue?utm_source=github&utm_medium=gif_wall_zh&utm_campaign=awesome-gpt-6.3-astra-games"><b>👉 在线试玩 60fps 精修同款</b></a></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://gameskill.dev/zh/labs/boss-phase-transition?utm_source=github&utm_medium=gif_wall_zh&utm_campaign=awesome-gpt-6.3-astra-games">
        <img src="assets/demo-ep27-boss-phase-lock.gif" alt="Boss 半血锁血转阶段 60fps 实验台" width="100%">
      </a>
      <br><b>Boss 转阶段硬锁血 &amp; 5 层打击感</b><br>
      <sub>同屏对比：<b>45 血硬锁护盾</b> vs <b>秒阶段/回血 Bug</b><br><a href="https://gameskill.dev/zh/labs/boss-phase-transition?utm_source=github&utm_medium=gif_wall_zh&utm_campaign=awesome-gpt-6.3-astra-games"><b>👉 在线试玩 60fps 精修同款</b></a></sub>
    </td>
  </tr>
</table>

---

## 🔥 全网最火 12 个 `GPT-6.3 Astra` 游戏与 3D 案例（2026-12-12 实测核验）

*数据采集于北京时间 `2026-12-12 17:15`；原帖未披露的耗时/成本统一标注「未说明」，绝不瞎编。*

| # | 作品与作者 | 技术栈 / 引擎 | 模式与耗时 | X 热度 | Astra 惊艳点 vs 直出手感硬伤 | 站内 60fps 精修实验台与 Skill |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **The Meridian Job（10 人城市劫案与物理破坏）**<br>[@mattshumer_](https://x.com/mattshumer_/status/2131474253505573013) | Web 3D (`spawn.co`) | 一句话生成 · 未说明 | `1.13万赞`<br>`198万浏览` | ✅ 街区可破坏、抓钩+火箭筒+载具联机<br>⚠️ 爆炸与受击需补 5 层顿帧与后坐弹簧 | **[👉 试玩 5 层打击感精修台](https://gameskill.dev/zh/labs/hit-feel?utm_source=github&utm_medium=zh_table_1&utm_campaign=awesome-gpt-6.3-astra-games)** · [物理调优 Skill](https://gameskill.dev/zh/skills/physics-tuning?utm_source=github&utm_medium=zh_table_1&utm_campaign=awesome-gpt-6.3-astra-games) |
| 2 | **Slopwater（深海发光水母探索游戏）**<br>[@theo](https://x.com/theo/status/2131472985521607127) | 浏览器 3D / WebGL | 多轮打磨 · 未说明 | `7,218赞`<br>`53.7万浏览` | ✅ 体积水下光效与珊瑚水母生态极美<br>⚠️ 大量发光生物同屏不加剔除必掉帧 | **[👉 试玩 60fps 视锥剔除台](https://gameskill.dev/zh/labs/frustum-culling?utm_source=github&utm_medium=zh_table_2&utm_campaign=awesome-gpt-6.3-astra-games)** · [Three.js Skill](https://gameskill.dev/zh/skills/threejs-game-skills?utm_source=github&utm_medium=zh_table_2&utm_campaign=awesome-gpt-6.3-astra-games) |
| 3 | **1851 伦敦水晶宫重建（视频驱动人群动画）**<br>[@Dimillian](https://x.com/Dimillian/status/2131468152685121921) | Blender Python + Cycles 4K | 持续模式 `4h` 搭建 | `5,683赞`<br>`56.7万浏览` | ✅ 原生看懂真人参考视频与音频驱动动画<br>⚠️ 视频原始帧率直接进游戏会显得拖沓 | **[👉 试玩视频转游戏帧节奏台](https://gameskill.dev/zh/labs/video-to-sprite-animation?utm_source=github&utm_medium=zh_table_3&utm_campaign=awesome-gpt-6.3-astra-games)** · [Blender Skill](https://gameskill.dev/zh/skills/blender-core?utm_source=github&utm_medium=zh_table_3&utm_campaign=awesome-gpt-6.3-astra-games) |
| 4 | **9.86 MB 暴雨丧尸围城（80 个自建模型 + 实时合成雷声）**<br>[@TokenGremlin](https://x.com/TokenGremlin/status/2131546330287784256) | Blender Python (`75.9万面`) → Three.js + WebAudio | `50分钟`（仅耗 `$200` Pro 2% 额度） | `4,631赞`<br>`50.6万浏览` | ✅ 零外部素材！19 骨骼丧尸 + 代码合成打雷<br>⚠️ 尸潮无令牌会同帧秒人 + 合成音效易爆音 | **[👉 试玩双令牌群怪调度台](https://gameskill.dev/zh/labs/attack-token-queue?utm_source=github&utm_medium=zh_table_4&utm_campaign=awesome-gpt-6.3-astra-games)** · [合成音效 Skill](https://gameskill.dev/zh/skills/web-audio-sfx-synth?utm_source=github&utm_medium=zh_table_4&utm_campaign=awesome-gpt-6.3-astra-games) |
| 5 | **3D《清明上河图》北宋汴京世界**<br>[@Khazix0918](https://x.com/Khazix0918/status/2131535183144996911)（[完整 Prompt](https://x.com/Khazix0918/status/2131543712190837060)） | Blender Python + 多子 Agent 审图迭代 | 持续模式 `3–4h` | `3,492赞`<br>`49.4万浏览` | ✅ 子 Agent 自审死磕干掉了廉价 CG 塑料感<br>⚠️ 转成实时可玩网页版必须做 LOD 与合批 | **[👉 获取 Blender 游戏性能优化 Skill](https://gameskill.dev/zh/skills/blender-game-optimization?utm_source=github&utm_medium=zh_table_5&utm_campaign=awesome-gpt-6.3-astra-games)** · [剔除台](https://gameskill.dev/zh/labs/frustum-culling?utm_source=github&utm_medium=zh_table_5&utm_campaign=awesome-gpt-6.3-astra-games) |
| 6 | **3,240 万面纯 C++ 19 镜头实时 3D 短片**<br>[@studio_yebisu](https://x.com/studio_yebisu/status/2131579293029597259) | 原生 C++（零实拍素材） | `1小时07分` | `2,573赞`<br>`17.8万浏览` | ✅ 19 个镜头 3240 万多边形纯代码生成<br>⚠️ 交互切镜若无临界阻尼弹簧会生硬眩晕 | **[👉 获取相机阻尼系统 Skill](https://gameskill.dev/zh/skills/camera-systems?utm_source=github&utm_medium=zh_table_6&utm_campaign=awesome-gpt-6.3-astra-games)** |
| 7 | **GILT TIDE（GTA 风霓虹海岸飙车）**<br>[@kimmonismus](https://x.com/kimmonismus/status/2131522912675156443) | Blender Python (35 模型) → Three.js | 1 句主提示 + 1 次追问 | `1,918赞`<br>`12.3万浏览` | ✅ 湿地霓虹反射、跑车驾驶与小地图一次齐活<br>⚠️ 原生转向偏木讷，缺漂移侧滑与涡轮反馈 | **[👉 获取赛车漂移手感 Skill](https://gameskill.dev/zh/skills/mechanic-kart-drift-boost?utm_source=github&utm_medium=zh_table_7&utm_campaign=awesome-gpt-6.3-astra-games)** · [GLB 组装](https://gameskill.dev/zh/skills/threejs-glb-scene-assembly?utm_source=github&utm_medium=zh_table_7&utm_campaign=awesome-gpt-6.3-astra-games) |
| 8 | **50,000 物种真实海洋生态模拟器**<br>[@pter](https://x.com/pter/status/2131511624758669562) | 自研模拟（`1小时 = 1个月` 演化） | 1 周深度共创 | `1,733赞`<br>`8.95万浏览` | ✅ 5 万物种自带记忆、解剖结构与生老病死<br>⚠️ 复杂生态极易数值崩盘，需效用 AI 曲线约束 | **[👉 试玩敌人效用 AI 实验台](https://gameskill.dev/zh/labs/enemy-ai-lab?utm_source=github&utm_medium=zh_table_8&utm_campaign=awesome-gpt-6.3-astra-games)** · [数值平衡台](https://gameskill.dev/zh/labs/balance-lab?utm_source=github&utm_medium=zh_table_8&utm_campaign=awesome-gpt-6.3-astra-games) |
| 9 | **Black Tide（20 分钟纯 Three.js 海盗船炮战）**<br>[@akakuma0219](https://x.com/akakuma0219/status/2131561938668945746) | 纯 Three.js（零 Blender） | `20分钟` · 在线可玩 | `1,297赞`<br>`23.5万浏览` | ✅ 海浪、落弹倒计时、风向罗盘与左右舷齐射<br>⚠️ 0.8s 极限规避炮弹必须配第 1 帧无敌帧窗口 | **[👉 试玩无敌帧与受击盒透视台](https://gameskill.dev/zh/labs/dodge-roll-iframes?utm_source=github&utm_medium=zh_table_9&utm_campaign=awesome-gpt-6.3-astra-games)** · [残血锁血感](https://gameskill.dev/zh/labs/clutch-hp-illusion?utm_source=github&utm_medium=zh_table_9&utm_campaign=awesome-gpt-6.3-astra-games) |
| 10 | **Unreal Engine 5.9 Beta 直播手搓 3D 游戏**<br>[@_MaxBlade](https://x.com/_MaxBlade/status/2131582084250567106) | Unreal Engine 5.9 Beta | 直播现场搭建 | `1,080赞`<br>`5.5万浏览` | ✅ UE 5.9 空间布局与蓝图/C++ 协同极快<br>⚠️ 高爆发武器打 Boss 没硬锁血会直接跳过二阶段 | **[👉 试玩 Boss 半血硬锁转阶段台](https://gameskill.dev/zh/labs/boss-phase-transition?utm_source=github&utm_medium=zh_table_10&utm_campaign=awesome-gpt-6.3-astra-games)** |
| 11 | **纯代码中国水墨游龙 & WebGPU 骑行游戏**<br>[@j4kcdq](https://x.com/j4kcdq/status/2131519395314925694) & [@daradoescode](https://x.com/daradoescode/status/2131632836381962518) | 程序化 Canvas / WebGPU | 一句话生成 | `804赞` & `298赞`<br>`10.1万浏览` | ✅ 零贴图纯数学水墨渲染与 WebGPU 物理<br>⚠️ 接入完整关卡时需补齐 60fps 手感与混音 | **[👉 一键体验全部 28 个 60fps 手感台](https://gameskill.dev/zh/game-feel-skill?utm_source=github&utm_medium=zh_table_11&utm_campaign=awesome-gpt-6.3-astra-games)** |
| 12 | **《哈尔的移动城堡》风开源网页游戏**<br>[@BlendiByl](https://x.com/BlendiByl/status/2131625330167402954) | 开源 Web (`patch.gg`) | 一句话生成 | `176赞`<br>`7,068浏览` | ✅ 空间审美强，单任务成本仅 Fable 5.2 的 ~1/4<br>⚠️ 平台边缘起跳需补 `110ms` 土狼时间防吞键 | **[👉 试玩 110ms 土狼时间精修台](https://gameskill.dev/zh/labs/coyote-time-jump-buffer?utm_source=github&utm_medium=zh_table_12&utm_campaign=awesome-gpt-6.3-astra-games)** |

---

## 社区投稿 · 可玩游戏

- **云上活字局（Skybound Press）** · ✅ 可玩 · Edwin Chen（@cnedwin）。小墨狸跃过浮空活字，集齐印记后印出一封信。
  - **模型与推理档位** · GPT-6.3 Astra（Ultra）参与原创模型、骨架、程序纹理、着色器、字标和界面制作。会话模式、耗时和费用未公布。
  - **引擎与技术栈** · Egret Rebuild World3D / WebGL2。
  - [在线试玩](https://cnedwin.github.io/PortedGamesEgret/SkyboundPress/) · [英文展示页](https://cnedwin.github.io/PortedGamesEgret/?lang=en) · [游戏源码](https://github.com/cnedwin/PortedGamesEgret/tree/main/SkyboundPress) · [作者模型用法记录](https://github.com/cnedwin/PortedGamesEgret/blob/3ca05a741918763b334c50891147ed10ba3b1a39/SkyboundPress/docs/ART.md#L3)

## 🧠 `GPT-6.3 Astra` 游戏开发避坑速查卡

基于 `@OpenAI`（[官方主帖](https://x.com/OpenAI/status/2131466959531442389)）、`@OpenAIDevs`（[开发者帖](https://x.com/OpenAIDevs/status/2131467777986945381)）及 `@ArtificialAnlys`（[跑分与定价评测](https://x.com/ArtificialAnlys/status/2131467789378683090)）交叉核验：

- **API 模型 ID**：`gpt-6.3-astra`（`1.05M` 上下文，原生支持**视频 + 音频**输入理解）。
- **Codex 持续推理模式（Persistent Reasoning Mode）**：最长可连续自主推进 24 小时，非常适合 **「Blender Python 建模 → 渲染多视角图 → 视觉自审去塑料感 → 导出 GLB → Three.js 组装」** 闭环（注意：持续模式单次消耗约为 `max` 档的 `3x`，务必按本库 [`SKILL.md`](skills/gpt-6-3-astra-game-feel/SKILL.md) 先用白盒把 60fps 手感跑通再生成高模！）。
- **订阅额度暴涨 3 倍**：Plus / Pro / Business 套餐额度相比 `GPT-6.2 Astra` 直接提升 **`3x`**。
- **⚠️ 警惕 `272K` 输入 Token 阶梯涨价悬崖**：
  - `< 272K` 输入：**`$8` / `$40`** 每百万 Token（单任务综合成本 `$6.13`，仅为 Claude Fable 5.2 `$26.54` 的 **约 1/4**）。
  - `> 272K` 输入：**整单翻倍跳至 `$16` / `$60`**！千万别把 `.gltf` 原始 JSON 或 Base64 贴图直接塞进对话上下文，用我们的 `< 4 KB` `SCENE_MANIFEST.json` 规范可稳稳压在低价档。

---

## 🔗 姐妹项目与实战资源

- 🎮 **[gameskill.dev](https://gameskill.dev/zh?utm_source=github&utm_medium=footer_zh&utm_campaign=awesome-gpt-6.3-astra-games)** — 28 个免登录 60fps 游戏手感实验室、140+ 免费 `SKILL.md`，以及 12 套商业级 Pro 源码资产包（含 Godot 4 / Unity C# / Web 源码 + 89 条商业母带音效 + 12 个 VFX 着色器）。
- ⭐ **[gdfsdjj145/awesome-game-skill](https://github.com/gdfsdjj145/awesome-game-skill)** — AI 游戏开发 Agent Skill、60fps 实验台与 MCP 主合集仓库。
- 🎄 **[圣诞手感倒数日历（12月9日–25日）](https://gameskill.dev/zh/advent?utm_source=github&utm_medium=footer_zh&utm_campaign=awesome-gpt-6.3-astra-games)** — 每天免费拆开 1 个 60fps 实验台 + MIT `SKILL.md`（使用圣诞码 `XMAS20` 订阅年付 Pro 仅需 **`$39.20/年` ≈ `$3.27/月`**）。

欢迎提交 PR 补充你的 `GPT-6.3 Astra` 游戏作品（见 [CONTRIBUTING.md](CONTRIBUTING.md)），仓库采用 [MIT](LICENSE) 协议开源。
