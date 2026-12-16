# GameStudio Catalog

GameStudio 生态的**工具与依赖索引**：这里只放一张表，不放代码。

任何 QuickGameStudio / GameStudio 仓库需要新工具、新库、新模板时，先来这里看一眼——**不必为了"发现"而更新下游仓库**。
看中什么，就去它的源仓库拉下来、放进下游的 `Tools/` 或 `Packages/` 槽位，并在那边的 `manifest.json` 登记一条。

> 一句话边界：本仓库回答「有什么可以用」，不回答「某个下游装了什么」。已装清单永远以下游自己的 `manifest.json` 为准。

---

## 目录

| 名称 | 类型 | 用途 | 适合做 |
|------|------|------|--------|
| [**FairyGUI Editor**](https://www.fairygui.com/) | 工具 | 可视化 UI 编辑器：拖拽排版、组件化、动效，导出 `.fui` 包给各平台运行时 | 背包 / 商店 / 技能面板这类复杂界面；不想手写 DOM 与布局 |
| [**FairyGUI-unity**](https://github.com/fairygui/FairyGUI-unity) | 库 | FairyGUI 的 Unity 运行时（解析 `.fui` 包、构建 UI 树） | Unity 工程的 UI 层；也可作为「`.fui` 该怎么解析」的参考实现 |
| [**FairyGUI-pixi**](https://github.com/fairygui/FairyGUI-pixi) | 库 | FairyGUI 的 PixiJS 运行时（Web 2D） | Web 2D 项目直接接 FairyGUI；Three.js 项目想接的话，这是最接近的适配参照 |
| [**SkillFlow**](https://github.com/m969/SkillFlow) | 库 | 技能 / 战斗流程解释器：技能写成可序列化的节点图，无状态 tick 推进；不读系统时钟，零第三方依赖 | 技能系统、连招、buff 流程、CD、事件等待（WaitEvent / Timeout / CancelScope） |
| [**VFXTweens**](https://github.com/m969/VFXTweens) | 库 | 代码 + 缓动组合的特效模板库；Unity 编辑器调参 → 导出 JSON → Three.js 运行时播放 | 冲击环、地面波纹、弧形斩击这类程序化特效 |
| [**SkillPlayground**](https://github.com/m969/SkillPlayground) | 演示 | 技能特效实验场：一组可运行的 demo 项目，含 17 个技能模板 | 抄视觉与手感；看「一个技能从头到尾长什么样」 |
| [**Pixel VFX Codex**](https://github.com/888wing/pixel-vfx-codex) | 库 | 138 个像素风特效定义 + 零依赖软件光栅化引擎（3D / 2.5D / 2D 三相机）；可调参、导出 sprite sheet，并复制 Canvas / Three.js / Godot / Unity 的复刻 prompt | 做像素风技能特效时参考视觉、时间轴、色阶与命中反馈；直接借鉴 `engine/pxfx.js` 渲染器与 `fx/*.js` 定义 |
| [**Pixel-Art-Prototyping-CC0-Collection**](https://github.com/PixelRubro/Pixel-Art-Prototyping-CC0-Collection) | 素材 | CC0 像素角色与原型素材合集：Treasure Hunters 主角 Captain Clown Nose 带剑 / 空手全套动作序列帧（待机、跑、跳、落、受击、死亡、三段攻击、空中攻击、掷剑 + 剑特效）、The Crusty Crew（Crabby / Fierce Tooth / Pink Star）、商船 / 海盗船 / 棕榈岛 / 宝藏 / 陷阱 / 木纸风 UI，附 Aseprite 源文件；另有俯视图块、道具与手柄 UI 图 | 做 2D 像素游戏的角色动作、敌人、场景贴图与原型界面；直接使用 PNG 序列帧或改造 `.aseprite` 源工程 |

几条选型提醒（能省掉重复造轮子）：

- 要做技能 / 连招 / 流程控制 → 先看 **SkillFlow** 的节点类型，别自己写状态机。
- 要做技能特效 → 先看 **VFXTweens** 已覆盖的范围，再决定自己画。
- 要做像素风技能特效 → 先看 **Pixel VFX Codex** 的 138 个特效、三相机对照与各引擎 prompt。
- 要做 2D 像素角色与场景素材 → 先看 **Pixel-Art-Prototyping-CC0-Collection** 的 Treasure Hunters 全套动作与 Aseprite 源文件。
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
| 名称 | 仓库或工具的正式名，加粗并做成链接指向源仓库或官网发布页（闭源工具写官网发布页；不要写 npm / 网盘页面） |
| 类型 | `工具`（可运行 GUI/CLI）／`库`（被引用）／`模板`（工程骨架）／`演示`（可运行示例）／`素材`（模型、贴图、音效） |
| 用途 | 一句话说「这是什么」，不写形容词 |
| 适合做 | 写具体场景，让人一眼判断要不要用 |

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

## 模板商城（独立仓库）

启动器（`Tools/Apps/StudioLauncher`）的「模板商城」页签读取独立仓库 [`GameProgramTemplates`](https://github.com/m969/GameProgramTemplates)：
该仓库存放模板索引 `templates.json`、`templates/*.zip` 模板包与 `previews/` 预览图。
本仓库只保留工具与依赖索引，不再存放模板包；字段说明、上架流程与安全约定见
[`GameProgramTemplates` README](https://github.com/m969/GameProgramTemplates/blob/main/README.md)。
