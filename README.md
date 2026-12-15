# GameStudio Catalog

GameStudio 生态的**工具与依赖索引**：这里只放一张表，不放代码。

任何 QuickGameStudio / GameStudio 仓库需要新工具、新库、新模板时，先来这里看一眼——**不必为了"发现"而更新下游仓库**。
看中什么，就去它的源仓库拉下来、放进下游的 `Tools/` 或 `Packages/` 槽位，并在那边的 `manifest.json` 登记一条。

> 一句话边界：本仓库回答「有什么可以用」，不回答「某个下游装了什么」。已装清单永远以下游自己的 `manifest.json` 为准。

---

## 目录

| 名称 | 类型 | 用途 | 适合做 | 仓库地址 | 许可 |
|------|------|------|--------|----------|------|
| **FairyGUI Editor** | 工具 | 可视化 UI 编辑器：拖拽排版、组件化、动效，导出 `.fui` 包给各平台运行时 | 背包 / 商店 / 技能面板这类复杂界面；不想手写 DOM 与布局 | <https://www.fairygui.com/> | 免费闭源（无源码仓库） |
| **FairyGUI-unity** | 库 | FairyGUI 的 Unity 运行时（解析 `.fui` 包、构建 UI 树） | Unity 工程的 UI 层；也可作为「`.fui` 该怎么解析」的参考实现 | <https://github.com/fairygui/FairyGUI-unity> | MIT |
| **FairyGUI-pixi** | 库 | FairyGUI 的 PixiJS 运行时（Web 2D） | Web 2D 项目直接接 FairyGUI；Three.js 项目想接的话，这是最接近的适配参照 | <https://github.com/fairygui/FairyGUI-pixi> | MIT |
| **SkillFlow** | 库 | 技能 / 战斗流程解释器：技能写成可序列化的节点图，无状态 tick 推进；不读系统时钟，零第三方依赖 | 技能系统、连招、buff 流程、CD、事件等待（WaitEvent / Timeout / CancelScope） | <https://github.com/m969/SkillFlow> | 见仓库 |
| **VFXTweens** | 库 | 代码 + 缓动组合的特效模板库；Unity 编辑器调参 → 导出 JSON → Three.js 运行时播放 | 冲击环、地面波纹、弧形斩击这类程序化特效 | <https://github.com/m969/VFXTweens> | 见仓库 |
| **SkillPlayground** | 演示 | 技能特效实验场：一组可运行的 demo 项目，含 17 个技能模板 | 抄视觉与手感；看「一个技能从头到尾长什么样」 | <https://github.com/m969/SkillPlayground> | 见仓库 |
| **Pixel VFX Codex** | 库 | 138 个像素风特效定义 + 零依赖软件光栅化引擎（3D / 2.5D / 2D 三相机）；可调参、导出 sprite sheet，并复制 Canvas / Three.js / Godot / Unity 的复刻 prompt | 做像素风技能特效时参考视觉、时间轴、色阶与命中反馈；直接借鉴 `engine/pxfx.js` 渲染器与 `fx/*.js` 定义 | <https://github.com/888wing/pixel-vfx-codex> | MIT |

几条选型提醒（能省掉重复造轮子）：

- 要做技能 / 连招 / 流程控制 → 先看 **SkillFlow** 的节点类型，别自己写状态机。
- 要做技能特效 → 先看 **VFXTweens** 已覆盖的范围，再决定自己画。
- 要做像素风技能特效 → 先看 **Pixel VFX Codex** 的 138 个特效、三相机对照与各引擎 prompt。
- 要看「一个技能完整的实现」→ **SkillPlayground** 的 `SkillDemo`。
- 要做复杂 UI（背包、商店、技能面板）→ 用 **FairyGUI Editor** 排版导出 `.fui`，
  运行时按引擎选：Unity 用 `FairyGUI-unity`、Web 2D 用 `FairyGUI-pixi`。
  **Three.js 没有官方运行时**——3D 项目要么继续用 DOM HUD，要么照 pixi 版自己写一层适配
  （`.fui` 是资源包格式，与引擎无关，缺的只是渲染适配）。

---

## 怎么用

1. 在这张表里按「用途」或「适合做」找到候选。
2. 去源仓库看 README 确认它真的合适（表格只有一行，不替代文档）。
3. 拉进下游仓库的对应槽位：
   - 可运行的工具 → 下游 `Tools/<形态>/<名称>/`
   - 可被引用的代码 → 下游 `Packages/<名称>/`（**整份源码副本**，不是包管理器引用）
4. 在下游的 `Tools/manifest.json` 或 `Packages/manifest.json` 登记（用途、来源 URL、版本/commit）。
5. 下游的工具索引表用 `node Tools/gf.mjs docs` 重新派生。

## 怎么加一条

改本文件，加一行表格，然后提 PR / 直接提交。一行要写清：

| 列 | 要求 |
|----|------|
| 名称 | 仓库或工具的正式名，加粗 |
| 类型 | `工具`（可运行 GUI/CLI）／`库`（被引用）／`模板`（工程骨架）／`演示`（可运行示例）／`素材`（模型、贴图、音效） |
| 用途 | 一句话说「这是什么」，不写形容词 |
| 适合做 | 写具体场景，让人一眼判断要不要用 |
| 仓库地址 | 源仓库链接；闭源工具写官网发布页（不要写 npm / 网盘页面） |
| 许可 | 能写就写（MIT / Apache-2.0 / 见仓库），写不出就写「见仓库」 |

加条目时注意：

- **只收有独立发布渠道的**（源仓库或官网发布页）。某个下游仓库里顺手写的脚本不算生态工具，别往这里放。
- **不要把「已装清单」混进来**：本表是所有下游共享的候选池，与任何具体仓库的槽位状态无关。
- 条目长期失效（仓库归档 / 删库）就直接删行，不要留 `~~删除线~~` 的历史。

---

## 与其他仓库的关系

```
本仓库（索引）            下游仓库（QuickGameStudio 等）
README 表格      ──看──▶  Packages/README.md 的「能力速查」
                          Packages/manifest.json   已装依赖
                          Tools/manifest.json      已装工具
                                ▲
                                └── 从本表挑中后，手动拉源码 + 登记
```

- 依赖方向：下游 → 本仓库 → 各自的源仓库。本仓库不认识任何下游。
- 本仓库**不存代码副本**，所以也没有「同步上游」这件事；上游变了，下游按自己的节奏重新拉。

## 模板商城（成品工程整包）

启动器（`Tools/Apps/StudioLauncher`）的「模板商城」页签读本仓库的 [`templates.json`](./templates.json)。
索引里每个条目指向 `templates/` 下的一个 zip（成品工程整包）与 `previews/` 下的预览图；
`source.url`、`preview` 都是**相对 templates.json 的路径**——远程（GitHub raw）与本地文件两种来源用同一份索引。

| 字段 | 说明 |
|------|------|
| `id` / `name` / `version` | 模板标识、显示名、版本 |
| `engine` / `category` / `tags` | `2d` / `3d`、分类、标签（启动器按它们筛选） |
| `summary` / `description` | 一句话与详细说明 |
| `author` / `license` | 来源与许可 |
| `preview` | 预览图相对路径（可省略） |
| `source` | `{ "type": "zip", "url": "templates/xxx.zip", "sha256": "…", "size": 字节数 }` |

**上架一个模板**：把成品工程打成 zip（不含 `node_modules`、`dist`、`package-lock.json`、`*.kra`），放进 `templates/`，
算 sha256 与字节数，在 `templates.json` 加一条，提 PR。安装时启动器会把 `package.json` 的 `name` 与 `vite.config.ts` 的 `port` 改写成目标值。

**安全约定**：模板只当数据解压——启动器不执行包内任何脚本、不自动 `npm install`；安装前校验 sha256、拒绝绝对路径 / `..`、限制大小与条目数。
