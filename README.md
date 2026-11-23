# PSD to Figma

一个专为 **Figma** 打造的 PSD 双向插件（插件名：**PSD Import & Export**）：既可以将画布选中的节点高保真导出为可在 Photoshop 中编辑的 `.psd`，也可以将 `.psd` 作为可编辑图层导入 Figma。

[功能特性](#功能特性) · [安装与上手](#安装与上手) · [导出 PSD](#导出-psd) · [导入 PSD](#导入-psd) · [配合 9-Slice 插件](#配合-9-slice-插件) · [开发说明](#开发说明) · [更新历史](#更新历史)

当前版本：`v1.6.16`

## 功能特性

- **Figma → PSD 高清导出**：支持 `1×`–`5×` 导出倍率（默认 `3×`）、多选批量导出、默认忽略隐藏图层，导出后文字依然保持可编辑并自动映射常见字体标识符
- **PSD → Figma 批量导入**：将 `.psd` 解析为原生可编辑图层，支持一次拖拽/选择多个 `.psd` 文件批量导入并自动排布
- **高保真还原与往返（Round-trip）**：保留图层层级、文字样式、蒙版、混合模式与复杂图层效果；对通过本插件导入的 PSD 节点保留元数据，再次导出时尽量贴近原稿
- **装饰组转图**：支持自动合成复杂遮罩装饰组，也支持通过 `[转图]` / `[raster]` 前缀手动将装饰组按倍率合成单层位图
- **双语界面与日志复制**：支持界面 **中 / EN** 一键切换并自动记住偏好；底部提供**复制日志 / Copy log** 按钮，方便排查告警与反馈问题
- **配合 9-Slice 插件**：支持九宫 UI 切图的导入 / 导出往返与元数据保留（详见 [配合 9-Slice 插件](#配合-9-slice-插件)）
- **本地处理设计稿**：PSD 解析与生成全部在本地完成，不上传任何画布或文件数据（仅启动时向 GitHub Releases API 查询是否有插件新版本）

## 安装与上手

### 方式一：下载发布包安装

1. 前往 [Releases 页面](https://github.com/4NaNBo1/psd-to-figma/releases/latest) 下载插件压缩包并解压到本地目录。
2. 打开 [Figma 桌面客户端](https://www.figma.com/downloads/)（Web 端不支持导入本地开发插件）。
3. 在菜单栏选择 **Plugins → Development → Import plugin from manifest...**。
4. 选择解压目录中的 `manifest.json` 文件，完成导入。

### 方式二：从源码本地构建安装

```bash
npm install        # 需要 Node.js >= 18
npm run build      # 生成构建产物到 dist/
```

构建完成后，在 Figma 桌面客户端通过 **Plugins → Development → Import plugin from manifest...** 选择 `dist/manifest.json` 即可。

### 界面概览

在 Figma 中打开任意设计文件，从菜单启动 **PSD Import & Export** 插件：

- **页签栏**：默认定位在第一项 **导出 PSD**，可随时切换到 **导入 PSD**。
- **语言切换**：点击右上角 **中 / EN** 按钮切换界面语言（涵盖界面文案、进度与错误提示），偏好会自动保存到 Figma 本地存储。
- **底部状态栏**：显示当前插件版本与更新提醒；点击右侧 **复制日志 / Copy log** 按钮可一键复制本次导入/导出的运行日志与告警信息。

## 导出 PSD

把 Figma 画布中的节点反向打包为 `.psd` 文件，方便交付给 Photoshop 或二次编辑。

### 操作流程

1. 在画布中选中一个或多个节点（支持单个图层、Frame、编组、组件或实例）。
2. 打开插件，默认处于 **导出 PSD** 标签页。
3. **导出文件名**：
   - 单选时默认使用节点名，可直接修改（无需手动加 `.psd` 后缀）。
   - 多选时每个节点按各自名称依次导出，同名文件会自动追加编号。
4. **导出倍率**：按需选择 `1×` / `2×` / `3×` / `4×` / `5×`（默认 `3×`），画布像素与可编辑文字字号都会按倍率同步缩放。
5. **忽略隐藏图层**：默认勾选，隐藏的组和其子图层会一起跳过；取消勾选可将它们保留为 PSD 中的隐藏图层。
6. 点击 **导出 PSD**（或 **导出 N 个 PSD**），插件会为每个选中节点依次生成并下载 `.psd` 文件。

> 导出过程完全在本地运行，不会上传任何设计节点数据。

### Figma 装饰组转图

- **手动标记转图**：给需要合成的可见装饰组、Frame、组件或实例名称加上 `[转图]` 或 `[raster]` 前缀（例如 `[转图] bg_recommend`），再选中整个画板导出。插件会按当前导出倍率将该组合成为一个普通像素图层。
- **自动合成复杂装饰**：带蒙版且不含文字的独立装饰组，以及带圆角矢量蒙版且依赖同形底图做柔光等混合效果的按钮底板，插件会自动合成为带透明边缘的像素层，避免颜色、描边或阴影重复叠加。
- **保留文字可编辑**：含文字的组不会强制转成整图，文字图层依然保留分层与可编辑性。
- **混合模式提示**：如果组内的混合模式或背景模糊依赖组外底图，请把实际参与合成的底图和装饰放进同一个转图组内，导出后再在 Photoshop 中核对效果。

### 支持的内容

导出时会尽可能保留以下信息，使生成的 PSD 在 Photoshop 中接近原始外观：

- **图层层级**：Frame / Group / Component 输出为 PSD 图层组，保持嵌套结构与展开状态；超过 Photoshop 支持深度且无独立效果的容器会自动折叠，减少打开文件时的组修复警告。
- **基础属性**：位置、尺寸、不透明度、可见性、混合模式（涵盖 Normal / Multiply / Screen / Overlay 等全部 PS 支持的模式）。
- **文字图层**：保留文案、字体、字号、字色、字间距、行高、对齐方式与大小写；多段样式输出为 PSD 的 `styleRuns`，区分点文本（Point Text）与段落文本（Box Text）；支持**多重描边叠加**，并将常见 Figma 字体映射为 Photoshop 可识别的 PostScript 字体标识符。
- **图层效果**：投影、内阴影、外发光 / 内发光、斜面与浮雕、绸缎、纯色叠加、图案叠加、渐变叠加（线性 / 径向 / 角度 / 反射 / 菱形）、描边（inside / center / outside 对齐）。
- **位图与裁剪**：矩形 / 椭圆 / 矢量 / 布尔运算节点栅格化为 PNG 图层位图；带图片填充的节点直接读取原图哈希导出；裁剪画框、组蒙版与翻转装饰按实际渲染位置输出。
- **智能对象**：Instance（实例）支持作为 PSD 的 `placedLayer`（智能对象）输出，实例画板同时保留 Figma 实际合成图作为 PSD 预览。
- **蒙版关系**：支持剪贴蒙版（`clipping` 标志）与图层蒙版，保留遮罩范围。
- **PSD 往返（Round-trip）**：若节点最初是通过本插件从 PSD 导入而来，导出时会自动复用原始 PSD 的 `engineData`、变换 / 矢量 / 效果元数据，让 Photoshop 重新打开时文字定位、字体度量与矢量信息更贴近原稿。

### 已知限制

- **矢量栅格化**：矢量、椭圆、布尔运算等会导出为位图而非 PS 的形状图层，不再可编辑为路径。
- **描边类型**：仅 `SOLID` 颜色描边会被导出，渐变 / 图片描边会被忽略。
- **图片尺寸上限**：`1×` 导出时单个节点位图单边上限为 4096px；多倍导出（`2×`–`5×`）时单边上限为 8192px、总像素上限为 3200 万像素（32M px），超限会自动降尺度或保留分层。
- **导出超时**：单个节点的 `exportAsync` 上限为 15 秒，超时的节点会跳过位图导出但保留结构与样式信息。
- **嵌套深度**：超过 50 层嵌套的子节点会被跳过，并在日志中给出告警。
- **色彩与通道**：所有内容按 RGB 8-bit 写出，不生成 CMYK、专色通道或额外 Alpha 通道。

## 导入 PSD

将 Photoshop 的 `.psd` 文件解析为可编辑的 Figma 图层树。

### 操作流程

1. 打开插件，切换到 **导入 PSD** 标签页。
2. 点击上传区或直接拖拽一个或多个 `.psd` 文件到窗口中。
3. 等待解析与渲染完成，导入的图层会自动插入当前页面并聚焦到视野中心。

> 批量导入时，多个 PSD 的根节点会在画布上**水平依次排开**（间距 100px），进度文案显示 `[i/N]`，整批结束后统一聚焦。批次进行中可随时继续追加新文件，无需等待当前批次结束。

### 还原能力

- **图层结构与基础属性**：保留分组嵌套、隐藏状态、不透明度、旋转与变换、混合模式（含缩写别名兼容）。
- **可编辑文字**：还原点文本 / 段落文本、多段富文本样式、旋转与变形、大小写、行高与字间距，并写入 round-trip 元数据以便后续导出还原。
- **蒙版还原**：支持图层蒙版、组蒙版（将组蒙版 alpha 烘焙到子图层）与剪贴蒙版（详见 [docs/clipping-mask.md](docs/clipping-mask.md)）。
- **图层效果**：支持投影、内阴影、内外发光、斜面与浮雕、绸缎、纯色 / 渐变 / 图案叠加与描边。
  - 形状受 Figma 单节点限制只渲染第一条描边并记录告警。
  - 内阴影、发光、斜面浮雕、绸缎、图案叠加等 Figma 无法直接原生表达的效果，会自动栅格化合成以还原视觉外观。
- **位图与智能对象**：保留图片内容、智能对象滤镜/遮罩视觉效果与原始元数据。

## 配合 9-Slice 插件

UI 切图里常见的九宫缩放（按钮底图、弹窗背景、气泡框等）在 Figma 中没有原生 `border-image` 属性。建议与配套的 **[9-Slice 插件](https://github.com/4NaNBo1/9slice/releases)** 一起使用：9-Slice 负责在 Figma 里生成可缩放的九宫组件，本插件负责 PSD 与画布之间的双向打通，并在往返时保留切片元数据。

> 9-Slice 插件下载：<https://github.com/4NaNBo1/9slice/releases/latest>

### 为什么配合使用效果更好

| 场景 | 只用本插件 | 配合 9-Slice |
| --- | --- | --- |
| 普通位图图层 | 导入 / 导出为单层 PNG，效果正常 | 无额外收益 |
| 需要九宫缩放的 UI 切图 | 直接导出 9 个切片矩形会让 PSD 里出现碎片层，往返编辑不便 | 9-Slice 生成标准九宫组件；本插件导出时**自动折叠回单层**并保留切片参数 |
| PSD ↔ Figma 往返 | 位图可还原，但切片信息会丢失 | 切片元数据随 PSD 图层名或 plugin data 一并往返，回到 Figma 后可被 9-Slice 识别 |

两个插件针对同一套 `nineSliceSettings` 元数据格式协作，避免手工拆图、手工记切片值。

### 配合还原机制

```
PSD 图层（nineSliceSettings 编码于图层名）
  ↓ 导入（本插件）
矩形图层 + nineSliceSettings（sharedPluginData / pluginData）
  ↓ 9-Slice 读取元数据，或用户手动 Create Component
九宫组件（9 个子矩形：topLeft / top / … / bottomRight）
  ↓ 导出（本插件）
折叠为单层位图 + nineSliceSettings → 编码进 PSD 图层名
  ↓ 再次导入
还原 displayName + nineSliceSettings → 9-Slice 可继续编辑
```

**元数据内容**（JSON，`version: 1`）：

- `imageSize`：原图宽高（像素）
- `slices`：`{ top, right, bottom, left }` 四边切片距离

**三条传递通道**（按优先级）：

1. **同文件内 plugin data**：导入 PSD 时，本插件把元数据写入节点的 `nineSliceSettings`，并通过 `sharedPluginData('9slice', …)` 暴露给 9-Slice 读取。
2. **PSD 图层名后缀**：导出 PSD 时，元数据经 Base64URL 编码后附在图层名末尾（以私有区段字符 `\uE000` 分隔，Photoshop 中仍显示正常名称）。再次导入时自动解码并写回 plugin data。这是**跨文件、跨同事**最可靠的通道。
3. **从子节点几何推断**：若 plugin data 因跨插件隔离不可见，本插件会根据 9 个命名子矩形的布局反推 `slices`，并结合组件内存储的原图尺寸补全 `imageSize`。

**导出时的折叠策略**：

- 若该九宫组件旁存在**同名的隐藏 PSD 导入原层**（带 `psd_original_image` 等 round-trip 标记），优先用这层导出完整位图并继承 PSD 原始元数据，九宫组件本身不再单独输出。
- 否则从组件的图片填充或 `exportAsync` 读取完整图源，合并为**一个 PSD 图层**，同时附带 `nineSliceSettings`。

### 导入效果较好的做法

1. **从本插件导出的 PSD 再导入**：若导出时成功写入了图层名后缀，导入日志会出现 `restored 9-slice metadata from PSD layer name`，矩形图层会自动带上 `nineSliceSettings`，9-Slice 可直接识别。
2. **从 Photoshop 来的 PSD**：若图层名不含编码后缀，导入后仍得到普通位图；选中该图层，用 9-Slice 手动设置 `Top / Right / Bottom / Left` 并 **Create Component** 即可。
3. **导入后立刻做九宫**：对带图片填充的矩形运行 9-Slice → **Create Component**。组件会出现在原图层右侧（命名形如 `图层名 / 9-Slice`），原图层可保留或隐藏。
4. **不要改子图层名称**：9-Slice 生成的 9 个子矩形必须保持 `topLeft`、`top`、`topRight`、`left`、`center`、`right`、`bottomLeft`、`bottom`、`bottomRight` 命名，否则本插件无法通过几何推断切片。

### 导出效果较好的做法

1. **先建九宫再导出**：对需要交付给 Photoshop 或做 PSD 往返的 UI 切图，务必先用 9-Slice 生成组件，再选中包含该组件的 Frame / 编组导出。本插件会识别九宫结构并折叠为单层，而不是输出 9 张透明碎片。
2. **保持组件结构完整**：导出前不要打散（ungroup）九宫组件，也不要删除 9 个子矩形；元数据读取依赖组件树或 plugin data。
3. **PSD 往返链路**：`PSD → 本插件导入 → 9-Slice 编辑 → 本插件导出 → PSD` 是保真度最高的路径。若导入时保留了隐藏原层，导出会优先使用该层的完整位图与 PSD 元数据。
4. **选中范围**：导出时选中整个 Frame 或编组即可；九宫组件作为子节点会被自动折叠，无需单独选中。
5. **验收方式**：在 Photoshop 中打开导出的 PSD，图层应显示为**单层完整位图**（非 9 层透明碎片）；再次导入后，9-Slice 应能读取切片值并重新生成可缩放组件。

### 9-Slice 插件快速上手

1. 从 [9-Slice Releases](https://github.com/4NaNBo1/9slice/releases) 下载并安装（导入 `manifest.json`）。
2. 选中带图片填充的图层，运行 9-Slice 插件。
3. 调整 Top / Right / Bottom / Left 切线，点击 **Create Component**。
4. 缩放生成的组件验证边缘与中心拉伸是否符合预期。
5. 需要交付 PSD 时，用本插件 **导出 PSD** 即可。

## 开发说明

仅在你需要从源码本地开发或构建时使用。普通用户从 [Releases](https://github.com/4NaNBo1/psd-to-figma/releases/latest) 下载压缩包即可。

### 本地构建

```bash
npm install        # 安装依赖并自动应用 patches/（需要 Node.js >= 18）
npm run build      # 构建一次到 dist/
npm run watch      # 监听源码变化并自动重编
```

构建产物位于 `dist/` 目录，包含 `manifest.json`、`code.js` 与内联样式/脚本后的 `ui.html`。在 Figma 桌面端导入 `dist/manifest.json` 即可实时调试。

### 架构与主要模块

插件采用 TypeScript + Preact + `@create-figma-plugin/ui` + `ag-psd`，由 `esbuild` 打包：

- **导入链路**：`src/parser/psd-parser.ts` → `src/ir/builder.ts` → `src/platform/figma-renderer.ts`
- **导出链路**：`src/exporter/node-serializer.ts`（含 `nine-slice-collapse.ts`）→ `src/exporter/psd-builder.ts`
- **界面与多语言**：`src/ui.tsx`、`src/ui.css`、`src/i18n.ts`（中英文文案）
- **插件主线程与辅助**：`src/code.ts`、`src/font-names.ts`（字体 PostScript 映射）、`src/logger.ts`（统一日志收集）

### 自检脚本

仓库内置 5 项本地自检脚本，用于验证导出、蒙版、混合模式、旋转与图片缩放行为：

```bash
node scripts/self-check-figma-export.mjs
node scripts/self-check-effect-blend.mjs
node scripts/self-check-group-mask-alpha.mjs
node scripts/self-check-rotation-baked.mjs
node scripts/self-check-scale-mode.mjs
```

### 版本发布规范

每次交付新版插件（包括本地验收版），先递增版本号，同步 `package.json`、`package-lock.json` 和本页更新历史，再重新构建。版本号以插件界面显示为准，方便区分本次构建和上一次验收版本。

## 更新历史

### v1.6.16

- 移除 MasterGo 平台适配、配置与构建产物，聚焦 Figma 插件体验。
- 将「导出 PSD」置于页签栏首位。
- 新增顶部中 / EN 双语切换，覆盖界面文案、进度提示与错误提示，并自动记住语言偏好。
- 优化底部复制日志按钮，改用剪贴板文档图标并直接展示文字标签，无需悬停即可识别。

### v1.6.15

- 打开插件时默认进入「导出 PSD」页签。

### v1.6.14

- 修复带圆角矢量蒙版的按钮底板。柔光等效果使用组内同形底图时，装饰会合成为一张带透明边缘的图片，按钮文字仍可编辑。

### v1.6.13

- Figma 导出的裁剪画框、组蒙版和翻转装饰使用实际渲染位置。复杂装饰以合成像素保留，避免重复叠加颜色、描边和阴影。带蒙版且不含文字的独立装饰组可自动合成。
- 多行正文保留为 Photoshop 段落文字，实例画板也使用 Figma 的实际合成图作为 PSD 预览。
- 折叠超过 Photoshop 支持深度且没有独立效果的容器，减少打开文件时的组修复警告。

### v1.6.12

- 导出 PSD 时默认忽略隐藏图层，可取消勾选以保留这些图层。

### v1.6.11

- 修复普通矢量层、布尔形状和椭圆的描边重复导出，避免透明背景在 Photoshop 中发黑。

### v1.6.10

- PSD 导出支持 1×–5×，默认 3×，文字仍可编辑。
- 支持用 `[转图]` 标记 Figma 装饰组，按导出倍率合成为一个像素图层。
- 修复文字预览、虚线、渐变底板和部分背景渐变在导出时丢失的问题。

### v1.6.9

- 修复 PSD 组图层蒙版：将组蒙版 alpha 烘焙到子图层像素，避免导入后蒙版区域不正确。
- 修复旋转位图重复旋转：栅格像素已烘焙旋转时不再二次应用旋转变换。
- 修复多子图层组效果合成：以 union-alpha 叠加方式合成组内效果，避免效果丢失或错位。
- 修复 Figma 上 IR `STRETCH` 图片缩放：降级为 `FILL`，与平台 fill 行为对齐。
- 兼容缺少 `ImageBitmap.close` 的宿主环境，避免导入流程报错。

### v1.6.8

- 修复 PSD 矢量 shape 旋转 round-trip：解析 `keyOriginBoxCorners` 还原旋转，导出时同步旋转 vectorMask 与 shape 层点 bbox。
- 改进 styleOnly 矩形导出定位，并清理写入 PSD 时非法的 layer effects。
- 修复 isMask 节点无可见填充时图层蒙版 alpha 缺失：序列化阶段补充 exportAsync，写入 PSD 时无像素则回退 cornerRadii 几何合成蒙版形状。

### v1.6.7

- 纯 fill + effects/strokes 的矩形导出为可编辑 PSD 矢量 shape（vectorMask + vectorFill），不再栅格化。
- 修复 MasterGo isMask 裁剪导出 PSD 时蒙版与合成保留问题。

### v1.6.6

- 修复旋转位图层导出 PSD 时尺寸与位置不正确的问题：`exportAsync` 返回的 PNG 已烘焙旋转视觉，现改用 `absoluteRenderBounds` 作为图层 bbox，与 MasterGo / Figma 面板显示的旋转后尺寸一致。
- 旋转非文本位图层跳过 `fitCanvasCoverCrop`，直接按 baked PNG 尺寸定位，避免 ~525×523 被压进未旋转的 ~429×426 框。

### v1.6.5

- 导出 PSD 时支持渐变描边：Figma / MasterGo 中的线性、径向、角度、菱形渐变描边会写入 PSD 图层效果的渐变 stroke。
- 序列化描边时保留 `fillType`、`gradientStops` 与渐变角度，与纯色描边共用同一 stroke 权重与对齐方式。

### v1.6.4

- 修复 PSD 导出时 pass-through 叠加层烘焙范围：文本、矢量、椭圆及带图片填充的独立内容层不再被误当作穿透叠加层合成进基底层。
- 仅当 pass-through 叠加层紧挨基底层之上时才执行烘焙，避免中间夹有独立内容层时误合成。
- 修复图层效果（阴影/发光等）中 `pass through` 混合模式写入 ag-psd 报错的问题，round-trip 残留值递归降级为 `normal`。

### v1.6.3

- 修复 PSD 剪贴蒙版：蒙版使用效果合成前的原始 channel alpha，避免 outer glow / outside stroke 撑大裁剪轮廓。
- 剪贴蒙版基底层效果改为叠加图，还原 Photoshop 的 base content → clipped content → base effects 顺序；辅助节点导出时自动跳过。
- 改进图层效果栅格化：支持阴影/发光/斜面的 blend mode，修正 bevel Depth、内外斜面定位、inner glow choke 与 inner shadow 边界填充等问题。
- 文本层画布显示统一使用 PSD 原始字形像素，保留可编辑 TextNode 与 round-trip 元数据。

### v1.6.2

- 修复部分 PSD 导入时图层效果（lfx2）混合模式枚举解析失败的问题。
- 兼容 `BlnM.normal` 等使用完整键名（而非 `BlnM.Nrml` 缩写）的描述符格式。
- 补充 `normal`、`lddg`、`lbrn` 等混合模式缩写别名。

### v1.6.1

- 与 [9-Slice 插件](https://github.com/4NaNBo1/9slice/releases) 打通：导出时自动将九宫组件折叠为单层位图，避免 MasterGo 等平台切片导出透明碎片。
- 支持 `nineSliceSettings` 元数据往返：经 plugin data、PSD 图层名 Base64URL 编码与几何推断三条通道传递。
- 修复 9-Slice 导出往返时 PSD 通道像素保留问题，提高位图保真度。
- 校验嵌入式智能对象源数据，跳过无效的 `placedLayer` 写入。
- 修复 PSD 导出时透传叠加层烘焙与 MasterGo 图层层叠顺序问题。
- 移除 codegraph / graphify 代码智能分析工具链。

### v1.6.0

- 将单子图层组的效果合成进栅格图层，修复导出后效果丢失问题。

### v1.5.0

- 提升智能对象滤镜、遮罩、模糊效果与重渲染流程的 PSD 往返保真度。
- 修复 MasterGo 文本 Y 轴漂移，并为低覆盖描边图层增加栅格化回退。
- 增强图案、图层蒙版、继承组效果、剪贴蒙版、旋转文字、文字变形与大小写等导入导出能力。
- 增加调整图层与原始图像保留相关处理。
- 默认 README 切换为中文，并补充按 tag 记录的更新历史。

### v1.4.0

- 支持批量导入 PSD，并在导出时剥离导入器辅助包装节点。
- 保留 PSD transform、effect、vector 等原始元数据，提高往返输出精度。
- 合成 inner shadow、glow、bevel、satin、pattern、多重描边等复杂图层效果。
- 修复描边与填充层级，简化错误展示。
- 刷新 README，使功能覆盖范围更完整。

### v1.3.0

- 新增 PSD 导出能力与标签页式插件 UI。
- 保留 PSD 文本 `engineData` 与边界信息，提高文字往返保真度。
- 修复渐变角度、描边圆角、导出文件名自动跟随与面板布局稳定性。
- 将插件命名调整为 **PSD Import & Export**，并优化 UI footer。

### v1.2.0

- 引入 IR 中间层与平台渲染器，为 Figma / MasterGo 双平台打通统一导入链路。
- 注入构建版本，并新增更新检查能力。
- 将 `.cursor/rules` 纳入版本控制。

### v1.1.0

- 新增 PSD 图层蒙版支持。
- 修复文本自动行高处理。

### v1.0.0

- 建立基础 PSD 到 Figma 插件能力。
- 支持旋转文本图层、文字边界与仿射变换相关修复。
- 建立 CI 与发布工作流，并开始提供中英文 README。

## License

MIT
