# 鲸鲸 · Q 版角色包

**Jingjing — chibi whale maid, 48-layer native-RGBA character pack**

![cover](cover.png)

Q 版鲸鱼女仆「鲸鲸」的**分层角色资源**：864×1152 原生透明 RGBA，48 个零件，
配一份 `rig.json` 描述每层的包围盒、旋转原点、层级、网格与五官锚点。

> **EN** — A 48-layer chibi character pack: pre-rendered transparent PNG parts (864×1152)
> plus a JSON rig (`schema 2`) describing bounds, pivots, z-order, mesh density and face anchors.
> Load it in LangCore Studio straight from this repo with `?pkg=OWNER/REPO`, or render it yourself in ~30 lines.
> The repo ships **assets only** — no renderer, so it does not animate on its own. **Not** a Cubism `.moc3` model.
> Licensed CC BY-NC-SA 4.0.

| | |
|---|---|
| 授权 | **CC BY-NC-SA 4.0**（署名 · 非商业 · 相同方式共享）→ [LICENSE.md](LICENSE.md) |
| 宿主 / 渲染器 | [LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio/)（开源项目，需用它加载本包） |
| 加载 | `?pkg=Hidcote/cute-jingjing-live2d`（远程扩展包，见下） |
| 画布 | 864 × 1152 |
| 层数 | 48（zIndex -1 → 57） |
| 体积 | ≈ 2.1 MB |
| 格式 | LangCore rig **schema 2**（JSON + PNG 目录） |

> ⚠️ 这不是 Cubism 的 `.moc3` 模型，也不是 Live2D 官方格式。
> 它是「预渲染分层立绘 + JSON 骨架」的一套轻量方案：PNG 直接就是最终画质，靠 JSON 做位移/旋转/形变。

> ⚠️ **这里只有素材和骨架，没有渲染器。** 呼吸、摆头、鲸尾物理、视线、口型都是
> [LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio/) 的 `src/engine/`
> 实时算出来的，所以**单独打开这个仓库里的文件是动不起来的**——它要被 studio 加载（下面第 1 或第 2 种用法）。
> 仓库根目录的 `langcore.json` 就是给 studio 的远程包清单。

## 快速使用

### 1. 一行链接加载（推荐，零安装）

仓库根目录带 `langcore.json`（schema v1），在开源项目
[LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio/) 中可以直接把整个仓库当扩展包加载：

```
https://<studio 地址>/?pkg=<你的GitHub ID>/<仓库名>
```

- 本仓库：`https://github.com/Hidcote/cute-jingjing-live2d`
- 官方线上 studio：`https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=Hidcote/cute-jingjing-live2d@v1.0.0`
- 或者打开任意 studio →「扩展包」面板 → 粘贴 `Hidcote/cute-jingjing-live2d` → 加载

零件通过 jsDelivr / GitHub Raw 按需拉取，不用 clone、不用改代码。
分享链接时 `?pkg=` 会一起带上，别人点开就是他自己的「鲸鲸」。

> 注意：远程包的 `id` 不能和 studio 内置角色重名——内置优先，同名的远程包会被静默忽略。
> 在你自己那份已经把 `jingjing` 编译进去的 dev 里自测时会踩到这个，用官方线上 studio 测最省事。

### 2. 内置进自建 studio

`characters/jingjing/` 就是 studio 的落点：

```
1) characters/jingjing/*            →  langcore-studio/public/characters/jingjing/
2) characters/jingjing/pack.json    →  langcore-studio/src/characters/jingjing/pack.json
   并把里面的 "assetBase": "." 改成 "assetBase": "./characters/jingjing"
3) npm run dev
```

`src/characters/registry.ts` 用 `import.meta.glob('./*/pack.json')` 自动发现角色，
不用改代码；`order: 2` 决定它在选择器里的位置，`accent: #3B6FE0` 是配色。

### 3. 自写渲染器

1. 按 `zIndex` 从小到大（底 → 顶）遍历 `parts`；
2. 跳过 `visible: false`，把 `opacity` 乘进该层 alpha；
3. 把 `parts/<id>.png` 画到 `bounds {x, y, w, h}`（`w/h` 就是 PNG 的像素尺寸，1:1 无缩放）；
4. 需要旋转/缩放时绕 `pivot` 变换；
5. 要还原呼吸、摆头、鲸尾摆动，读 `headPivot / neckPivot / bust / eyeLCenter / eyeRCenter / mouthCenter` 这几组锚点。

大面积层（如 `apron_main`）的 `bounds` 可以超出画布，按画布裁剪即可。

### 4. 只要一张图

- `cover.png` —— 仓库封面用的浅蓝渐变底成图（864×1152）
- `characters/jingjing/preview.png` —— 白底、按 z 从底到顶叠好的 864×1152 合成图
- `characters/jingjing/avatar.png` —— 裁好的头像

## 目录结构

```
.
├── langcore.json               # 给 studio 的远程包清单（schema 1：角色入口 + 授权）
├── README.md
├── LICENSE.md                  # 署名与授权（必读）
├── cover.png                   # README 封面
└── characters/
    └── jingjing/
        ├── pack.json           # 角色卡元数据：id / 配色 / 5 语 i18n / 渲染参数
        ├── rig.json            # schema 2：48 层的几何与层级
        ├── preview.png         # 864×1152 合成预览
        ├── avatar.png          # 头像
        └── parts/              # 48 张零件 PNG，已裁透明边（pad 8px）
```

## rig.json 字段

| 字段 | 说明 |
|---|---|
| `schema` | `2` |
| `modelName` / `version` | `jingjing-q-nb3` / `1.0.0-nb3-native-rgba` |
| `canvasWidth` / `canvasHeight` | `864` / `1152`，所有坐标都在这个坐标系里 |
| `headPivot` / `neckPivot` | 头部、颈部的旋转锚点 |
| `eyeLCenter` / `eyeRCenter` / `mouthCenter` | 左右眼、嘴的中心点，用于视线与口型 |
| `bust` | 呼吸/身体摆动的幅度参数（`left` / `right` / `radius` / `amount`） |
| `parts[]` | 图层数组，见下 |

单层字段：

| 字段 | 说明 |
|---|---|
| `id` | 图层名，同时是 PNG 文件名（`parts/<id>.png`） |
| `nameZh` / `name` | 中文名 / 英文名 |
| `group` | `face`(24) · `body`(12) · `hair`(5) · `accessory`(5) · `head`(2) |
| `zIndex` | 层级，支持小数（如腿部 5.4 / 5.5 用于插在裙子下面） |
| `bounds` | `{x, y, w, h}` 绝对像素；`w/h` 与 PNG 尺寸严格一致 |
| `pivot` | 旋转原点（绝对像素） |
| `meshCols` / `meshRows` | 形变网格密度，越大越平滑 |
| `visible` / `opacity` | 默认可见性 / 不透明度 |
| `clipBy`（可选） | 只画在某个图层的不透明范围内（眼睛虹膜裁到眼白、舌头裁到口腔） |

## 图层清单

<details>
<summary>48 层，按 zIndex 从上到下（点击展开）</summary>

| z | id | 名称 | 尺寸 | 可见 |
|---:|---|---|---|:--:|
| 57 | `hair_bangs` | 前发刘海与发冠 | 319×259 | ✓ |
| 56 | `hair_side_L` | 左侧波浪鬓角 | 283×558 | ✓ |
| 52 | `hair_side_R` | 右侧波浪鬓角 | 148×378 | ✓ |
| 51.5 | `bodice_chest` | 女仆胸衣、白领与领结 | 139×180 | ✓ |
| 51 | `apron_main` | 白色蕾丝围裙 | 862×1149 | ✓ |
| 49 | `body_inner` | 躯干、延伸颈与白丝 | 152×147 | ✓ |
| 48 | `arm_L` | 左手臂与泡泡袖 | 156×306 | ✓ |
| 47 | `arm_R` | 右手臂与泡泡袖 | 160×304 | ✓ |
| 45 | `eye_R_lashes_upper` | 右上睫毛 | 80×64 | ✓ |
| 44 | `bow_head_L` | 天蓝蝴蝶结发饰 | 74×77 | ✓ |
| 39 | `maid_headdress` | 白色蕾丝女仆头饰 | 325×244 | ✓ |
| 38 | `head_fin_L` | 左蓝鲸头鳍 | 120×100 | ✓ |
| 37 | `head_fin_R` | 右蓝鲸头鳍 | 110×94 | ✓ |
| 36 | `mouth_closed` | 温柔闭嘴微笑 | 50×20 | ✓ |
| 35 | `mouth_pout` | 嘟嘴 O 型口 | 39×29 | ✓ |
| 34 | `mouth_lip_open` | 张口唇线 | 53×50 | — |
| 33 | `mouth_teeth` | 洁白上牙 | 56×30 | — |
| 32 | `mouth_tongue` | 粉红舌头 | 49×42 | ✓ |
| 31 | `mouth_cavity` | 口腔底色（蒙版） | 47×40 | ✓ |
| 30 | `brow_L` | 左眉 | 74×29 | ✓ |
| 29 | `brow_R` | 右眉 | 68×29 | ✓ |
| 28 | `eye_L_closed` | 左微笑闭眼 | 83×43 | ✓ |
| 27 | `eye_L_lashes_upper` | 左上睫毛 | 81×61 | ✓ |
| 26 | `eye_L_lashes_lower` | 左下睫毛 | 37×21 | — |
| 25 | `eye_L_starry` | 左星星眼叠层 | 47×53 | ✓ |
| 24 | `eye_L_highlight_main` | 左眼主高光 | 22×23 | — |
| 23 | `eye_L_highlight_sub` | 左眼副高光 | 23×23 | — |
| 22 | `eye_L_iris` | 左蓝宝石虹膜 | 57×64 | ✓ |
| 21 | `eye_L_sclera` | 左眼白（蒙版） | 71×62 | ✓ |
| 20 | `eye_R_closed` | 右微笑闭眼 | 83×43 | ✓ |
| 18 | `eye_R_lashes_lower` | 右下睫毛 | 79×74 | — |
| 17 | `eye_R_starry` | 右星星眼叠层 | 47×55 | ✓ |
| 16 | `eye_R_highlight_main` | 右眼主高光 | 22×23 | — |
| 15 | `eye_R_highlight_sub` | 右眼副高光 | 21×23 | — |
| 14 | `eye_R_iris` | 右蓝宝石虹膜 | 57×65 | ✓ |
| 13 | `eye_R_sclera` | 右眼白（蒙版） | 70×62 | ✓ |
| 12 | `nose` | 精致鼻尖 | 23×25 | ✓ |
| 11 | `face_base` | 无耳脸模 | 240×278 | ✓ |
| 7.5 | `strap_L` | 左肩带 | 53×130 | — |
| 7 | `strap_R` | 右肩带 | 59×116 | — |
| 6.5 | `hip_pouch_ribbon_L` | 腰侧缎带 | 71×85 | — |
| 6 | `skirt_pleated` | 深蓝百褶女仆裙 | 540×414 | ✓ |
| 5.5 | `leg_L` | 左腿 | 83×230 | ✓ |
| 5.4 | `leg_R` | 右腿 | 82×230 | ✓ |
| 5 | `neck_shadow` | 颈部动态阴影 | 43×36 | ✓ |
| 1 | `back_hair` | 波浪背发 | 581×621 | ✓ |
| 0 | `whale_tail` | 深海鲸尾 | 218×265 | ✓ |
| -1 | `ahoge` | 弹性呆毛 | 153×104 | ✓ |

</details>

默认关闭的层：`mouth_lip_open`、`mouth_teeth`、`eye_L_lashes_lower`、`eye_L_highlight_main`、`eye_L_highlight_sub`、`eye_R_lashes_lower`、`eye_R_highlight_main`、`eye_R_highlight_sub`、`strap_L`、`strap_R`、`hip_pouch_ribbon_L`。

## 授权与署名

**CC BY-NC-SA 4.0** —— 可自由分享与改编，但必须署名、不得商用、衍生作品需以相同协议发布。
完整署名链见 [LICENSE.md](LICENSE.md)。

- 人设原案：**ZipZipPipe**
- 上游角色：**溟月**、**上善无形**
- 本包：**Hidcote**（[GitHub](https://github.com/Hidcote)）— 静态图立绘由 GPT-image-2.5 Sunburst 生成，拆图流程使用 Nano Banana 3 辅助；拆层 / 864×1152 绑定 / `rig.json` / `whale_tail` 生成件
- 渲染器：[LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio/)（代码 AGPL-3.0；本包不含、不引用其自带素材）

## 已知限制

- **腿是静态挂件**（zIndex 5.4 / 5.5，压在裙子下）：随身体一起位移，没有独立的大腿/小腿物理链。
- **鲸尾是单段弹簧**：没有多段联动，摆幅靠一条链。
- **下睫毛默认关闭**：`eye_L/R_lashes_lower` 的源切分是坏的（一侧只剩虚线、一侧整条弧压到另一只眼上），关掉更干净。
- **唇线与牙齿是按画风刻意关闭的**（不是错层或缺件）：`mouth_teeth` / `mouth_lip_open` 默认 `visible: false`，
  这套嘴型不带唇线更贴合 Q 版风格；想要的话把对应层改回 `visible: true` 再对一次位置。
- 本仓库**只含成品资源**，不含渲染器，也不含绑定/微调工具链（生成脚本、调试面板那些不随包发布）。

## 版本

| 版本 | 日期 | 说明 |
|---|---|---|
| v1.0.0 | 2026-12-15 | 首次公开发布：48 层 / 864×1152 / `rig.json` schema 2；围裙、上睫毛、脸部与颈部等零件已重新替换并对齐；呆毛（`ahoge`）绑骨根点已固定在头顶正中的右端尖角 |
