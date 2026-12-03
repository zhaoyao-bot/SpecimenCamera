# 显微镜模拟器渲染时序

> 对应代码: `SpecimenCamera/MicroscopeSimulatorView.swift` 中的 `MicroscopeObserverView`（观察页）
> 最后更新: 2026-12-03（基于当日代码行号，后续改动以方法名为准）

## 1. 角色总览

| 角色 | 职责 |
|------|------|
| 用户手势 | 载物台滑杆 / 方向平移按钮 / 调焦滑杆（粗+细） |
| `MicroscopeObserverView` | 状态机（loading/ready/failed）、视口调度、拼合、五层插值显示 |
| `APIService` | 拉取瓦片产品列表、下载瓦片图片（OSS 代理）、HEAD 探测 |
| 瓦片 LRU 缓存 | `tileCache` + `tileCacheOrder`，上限 150 块，key 为 `"{layer}\|{tx},{ty}"` |
| `renderRegion` | 后台线程把视口区域内的瓦片拼成一张大图（`Task.detached`） |
| SwiftUI 渲染树 | `eyepieceView` 五层叠加 + 亮度 overlay + 圆窗裁剪 |
| `Microscope.metal` | 光学 shader（色差/暗角/噪点），**当前开关关闭仅占位，结构不可删除** |

## 2. 启动加载时序（进入观察页）

```mermaid
sequenceDiagram
    participant U as 页面进入
    participant V as MicroscopeObserverView
    participant API as APIService
    participant OSS as OSS(代理)

    U->>V: task { load() }
    V->>API: fetchTileProducts(stackId:)
    API->>OSS: GET /manager/specimen-tile-products/list?stack_id=
    API-->>V: [SpecimenTileProduct]（仅 stack_id 关联，无 specimen_id/ratio_id）
    Note over V: 只保留 loc_mid 非空的记录，按 (locX,locY) 去重 → metaByCoord<br/>启发式判断坐标是索引还是像素（max < 256 为索引）<br/>计算 gridWidth/gridHeight
    V->>API: locateSpecimen() — 并发 HEAD 所有 mid 瓦片
    API-->>V: content-length（空白占位 PNG 约 1.7KB）
    Note over V: 取字节数最大且 > 8000 的瓦片中心作为初始 center，<br/>clamp 到载物台合法范围
    V-->>U: phase = .ready（圆窗出现， eyepiecePlaceholder → eyepieceView）
    V->>V: ensureViewport()（首次拼合 mid + bottom + top 三层）
    V->>API: 异步下载 (0,0) 空白占位瓦片 → averageColor
    Note over V: blankColor = 空白场平均色，供 blank 层与拼合底色使用
```

## 3. 平移时序（载物台滑杆 / 方向按钮）

```mermaid
sequenceDiagram
    participant U as 用户
    participant V as MicroscopeObserverView
    participant T as 后台拼合

    U->>V: pan(dx,dy) / stageX·YBinding.set
    Note over V: ① 立即 withAnimation 更新 center（clamp 到网格范围）<br/>② 已有图像按新 center 纯位移显示（不重拼），画面连续
    V->>V: debounceViewportReload() — 防抖 250ms
    alt 停顿超过 250ms
        V->>T: ensureViewport() → buildViewport(layer, 范围, 签名)
        T-->>V: 新视口图（见 §5）
    else 连续拖动
        Note over V: 旧 Task 被取消，不触发下载风暴
    end
```

防抖入口有三处，全部收敛到 `ensureViewport()`：

- `pan(dx:dy:)`（平移按钮，250ms）
- `stageXBinding / stageYBinding`（载物台滑杆，250ms，`debounceViewportReload()`）
- `setFocus(_:)`（调焦，200ms）

## 4. 调焦时序 —— ⭐ 五层插值主链路

```mermaid
sequenceDiagram
    participant U as 用户
    participant V as MicroscopeObserverView
    participant E as eyepieceView(_:)
    participant T as 后台拼合

    U->>V: setFocus(v)   // focus ∈ [-1, 1]
    Note over V: ① focus 立即赋值（UI 0.08s 动画跟随）
    V->>E: SwiftUI 重新求值
    Note over E: ⭐【五层帐篷插值·调用点①】eyepieceView(_:)<br/>MicroscopeSimulatorView.swift:594-619<br/>n = (focus+1)*2 ∈ [0,4]<br/>wBlank/wBottom/wMid/wTop = max(0, 1-|n-k|)
    E-->>U: 五层叠加按新权重显示（GPU alpha blending，无重拼）
    V->>V: 防抖 200ms 后 ensureViewport()
    Note over V: ⭐【五层插值·调用点②】ensureViewport() 的 alt 层预拼<br/>MicroscopeSimulatorView.swift:1079-1087<br/>bottom/top 各自签名变化时 buildViewport(layer:)
    T-->>V: viewportAltImages["bottom"/"top"] 更新
    Note over E: 下一次插值直接用已就绪的 alt 层图，跨方向调焦不跳变
```

**两个调用方法（重点标注）**：

| # | 方法 | 位置 | 职责 |
|---|------|------|------|
| ① | `eyepieceView(_ vp: UIImage)` | `MicroscopeSimulatorView.swift:594`（权重计算 598-605，叠加 607-619） | 每帧按 `focus` 计算五层帐篷权重并叠加显示，是**插值视觉发生的地方** |
| ② | `ensureViewport()` | `MicroscopeSimulatorView.swift:1051`（alt 层预拼 1079-1087） | 调焦/平移后按需重拼 bottom/top 两层备用图，是**插值数据准备的地方** |
| 辅助 | `layerImage(_:origin:opacity:)` | `MicroscopeSimulatorView.swift:579` | 单层图按视口原点偏移 + 权重 opacity 参与叠加 |
| 辅助 | `setFocus(_:)` | `MicroscopeSimulatorView.swift:1010` | 调焦入口：立即更新 + 200ms 防抖触发 ② |

## 5. 五层帐篷插值详解（核心机制）

```
层级（从下到上）:  blank(0) → bottom(1) → mid(2) → top(3) → blank(4)
节点坐标:          n = (focus + 1) * 2 ∈ [0, 4]     focus ∈ [-1, 1]
帐篷函数:          weight(k) = max(0, 1 - |n - k|)
```

- `focus = -1`（后离焦，n=0）→ blank 层权重 1，纯空白背景色
- `focus = -0.5`（n=1）→ bottom 层权重 1
- `focus = 0`（合焦，n=2）→ mid 层权重 1
- `focus = +0.5`（n=3）→ top 层权重 1
- `focus = +1`（前离焦，n=4）→ blank 层权重 1

**关键性质**：帐篷函数保证任意时刻只有相邻两层权重 > 0，且权重之和恒为 1——所以离焦过渡永远在相邻两层之间渐变，不会同时叠四层。

**数据就绪策略**：mid 是常驻底层（`viewportImage`）；bottom/top 各自独立预拼缓存（`viewportAltImages`），与 mid 共享同一份瓦片 LRU 缓存；某焦面某块瓦片缺失时拼合图对应区域透明，露出下层 mid；**整层一块都没有时不更新 UI**（全透明顶层会压低 mid 权重露黑底，见 `buildViewport` 注释）。

术语约定：`+`/focus>0 = top = 前离焦；`-`/focus<0 = bottom = 后离焦。

## 6. buildViewport 时序（任一层拼合的内部步骤）

```mermaid
sequenceDiagram
    participant V as MicroscopeObserverView
    participant API as APIService
    participant C as 瓦片LRU缓存
    participant R as renderRegion(后台)

    V->>V: 签名守卫① signature == activeSignature(layer)?
    Note over V: 签名 = "{layer}|x0,y0,x1,y1"，变化即作废旧任务
    V->>C: 遍历视口范围，找缺失瓦片
    V->>API: withTaskGroup 并发下载缺失瓦片
    API->>C: 已完成下载全部入缓存（取消也不浪费）
    V->>V: 签名守卫② 只攒缓存不更新 UI
    V->>C: 收集区域瓦片，px/py 换算为相对区域原点坐标
    V->>R: Task.detached 拼合（mid 不透明/alt 透明底，缺失填空白色）
    R-->>V: UIImage（尺寸 = 块数 × 512px，scale=1）
    V->>V: 签名守卫③
    alt layer == "mid"
        V->>V: viewportImage / viewportOrigin / viewportTiles 更新
    else bottom / top
        V->>V: viewportAltImages[layer] / viewportAltOrigins[layer] 更新
    end
```

视口范围计算（`ensureViewport`）：视野边长 = `windowSize.width / viewScale`，覆盖约 2×2 块瓦片；调试开关 `onlyCenterTile` 可强制只拼中心 1×1 块（隔离验证用，当前 false）。

## 7. 最终合成（SwiftUI 渲染树，每帧）

```
ZStack（eyepieceView 内, 从下到上）:
  1. viewportBg (#F0EAF5)
  2. blankColor × wBlank          ← 五层插值
  3. bottom 拼合图 × wBottom      ← layerImage(interpolation: .medium)
  4. mid 拼合图 × wMid
  5. top 拼合图 × wTop
→ Group + layerEffect(ShaderLibrary.microscopeView)   ⚠️ 结构占位，useMicroscopeShader=false 不执行，不可删除（删除即圆窗黑屏）
→ 亮度 overlay（1~10 级，白/黑半透明覆盖）
→ clipShape(Circle) + 白描边
→ 边缘内氲 RadialGradient（外缘 6% 渐白）
→ 比例尺 overlay（定长标尺，红尺黑字）+ 物镜转盘 overlay
```

`Microscope.metal` 的 `microscopeView` shader 只做光学（横向色差/暗角/噪点），离焦不靠卷积而是靠五层真实数据插值；当前 `useMicroscopeShader = false`，shader 仅作为结构占位。

## 8. 关键参数速查

| 参数 | 值 | 说明 |
|------|-----|------|
| `viewScale` | 0.5 | 源图像素 → 屏幕 pt，视野约覆盖 1.3 块瓦片 |
| `tileW/H` | 512px | 瓦片产品尺寸 |
| `tileCacheLimit` | 150 | LRU 上限，三层共享 |
| `focusStep` | 0.05 | 调焦步进，全程 [-1,1] 共 40 步 |
| 平移防抖 | 250ms | `pan` / 载物台滑杆 |
| 调焦防抖 | 200ms | `setFocus` |
| `onlyCenterTile` | false | 调试开关：只拼中心单块 |
| `useMicroscopeShader` | false | shader 开关；**Group+layerEffect 结构不可删除** |
