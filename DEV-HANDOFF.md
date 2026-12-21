# Instacash 圣诞活动页 — 开发交接说明

设计稿基准宽度：**1440px**  
预览参考：https://584010452-dot.github.io/instacash-xmas-preview/  
完整可运行示例：同目录 `index.html` + `assets/`

---

## 一、新增元素总览

| 区域 | 元素 | 资源 | 行为 |
|------|------|------|------|
| 导航 Logo | 圣诞帽 | `santa-hat.png` | 静态叠在 Logo 图标上 |
| 导航 Tab「ホーム」 | 铃铛 | `ornament-bells.png` | 仅选中显示；摆动 **1 次** |
| 导航 Tab「全てのファンド」 | 星星 + 拐杖糖 | `ornament-sparkle.png` + `ornament-candy.png` | 仅选中显示；弹出/闪烁 **1 次** |
| 导航 Tab「会社概要」 | 左右星 | `ornament-star.png` ×2 | 仅选中显示；爆开 **1 次** |
| 导航 Tab「ニュース」 | 圣诞袜 | `ornament-stocking.png` | 仅选中显示；摇摆 **1 次** |
| 导航 Tab「お問い合わせ」 | 姜饼人 | `ornament-gingerbread.png` | 仅选中显示；弹跳 **1 次** |
| 导航 CTA | 节日描边按钮 | `nav-cta-native.png` | 2× 透明 PNG，含正常按钮填色与红绿虚线边 |
| 页面中部 | 雪人 | `snowman.png` + `snowman-eyelid.png` | 持续轻微摇摆 + 眨眼 |
| 页面中部/全页 | 落雪条（全页飘落） | `snowfall-raw.png` | 页面加载后下落 **1 次**（约 14s） |
| FAQ 黑圆按钮下方 | 摇摆圣诞老人 | `santa-sway-native.png` | 4× 透明 PNG，持续绳摆；层级在黑按钮**下方** |
| FAQ | 黑色圆形按钮 | `faq-circle-btn.png` | 静态，盖在圣诞老人上方 |
| 卡片顶部 | 积雪檐 ×5 | `snow-top-31/47/48/49/50.png` | **静态**（见第二节） |
| 页面背景 | 大雪花 ×4 | `flake-big/right/card-43/mid.png` | **静态** |
| 底部黑色 Footer | 左右雪花簇 | `footer-flake-left/right.png` | **静态**，半透明 |
| 保有按钮 | 节日质感 + 金铃铛 | `hold-btn-style.png` + `hold-deco.png` | **静态** |
| 底部绿 CTA | 驯鹿 + 圣诞老人探头 | `santa-reindeer.png` | **静态** |

说明：

- 静态积雪、保有按钮、页尾雪花和驯鹿使用原始 Figma 2× 合成画面（`page-static-0.png`～`page-static-3.png`），预览不再重复添加独立叠层。下方拆出的素材与坐标仅供单独集成参考；不能叠到现有切片上。
- 卡片上的是 **积雪檐（snow-top）**，不是雪花条；勿用 `flake-strip*.png`。
- Banner 里被隐藏的圣诞树图层（设计稿中关闭的）**不要打开/导出**。
- **导航 Tab 装饰必须透明底**，不要带白底方块。
- **未选中 Tab 的装饰必须完全隐藏**（`opacity: 0`），不要残留底图铃铛。

---

## 二、坐标与尺寸（相对 1440 画板）

### 1. 导航 Logo + 圣诞帽

| 节点 | left | top | width | height | z-index |
|------|------|-----|-------|--------|---------|
| Logo（SVG） | 80 | 34 | 158 | 20 | 1 |
| 圣诞帽 | 92 | 13 | 33.27 | 41.98 | 2（盖在 Logo 上） |

- Logo 用矢量 `logo.svg`（或同源组件），不要用低清栅格。
- 帽子需透明 PNG，帽檐盖住 Logo 图标左上角，**不要出现白洞/白底矩形**。

### 2. 导航 CTA

| 节点 | left | top | width | height |
|------|------|-----|-------|--------|
| CTA 图 / 热区（含描边） | 1190 | 21 | 172 | 46 |

### 3. Tab 文案位置（热区）

| Tab | left | width | top | height | 选中色 |
|-----|------|-------|-----|--------|--------|
| ホーム | 424 | 54 | 30.5 | 27 | `#0c5353` + bold |
| 全てのファンド | 518 | 126 | 30.5 | 27 | 同上 |
| 会社概要 | 684 | 72 | 30.5 | 27 | 同上 |
| ニュース | 796 | 72 | 30.5 | 27 | 同上 |
| お問い合わせ | 908 | 108 | 30.5 | 27 | 同上 |

未选中文字色：`#3f3f56`，字号 18px。

### 4. Tab 装饰相对各自 Tab 热区的偏移

| class | 资源 | left | top | w × h | transform-origin |
|-------|------|------|-----|-------|------------------|
| `.orn-home` | 铃铛 | -24 | -2.5 | 28 × 28 | 52% 13% |
| `.orn-funds-spark` | 星光 | -12 | -3.5 | 16 × 16 | 50% 50% |
| `.orn-funds` | 拐杖糖 | 116 | 3.5 | 28 × 28 | 50% 50% |
| `.orn-star-l` | 左星 | -13 | 12.5 | 14 × 14 | 50% 50% |
| `.orn-star-r` | 右星 | 69 | -5.5 | 14 × 14 | 50% 50% |
| `.orn-news` | 袜子 | -18 | 5.5 | 28 × 28 | 50% 9% |
| `.orn-contact` | 姜饼人 | 102 | 0.5 | 28 × 28 | 50% 50% |

### 5. 页面装饰层

| 元素 | left | top | width | height | 备注 |
|------|------|-----|-------|--------|------|
| 雪人 | 1159 | 1355 | 230 | 230 | origin: 57.8% 81.3% |
| 雪人眼皮 | 相对雪人 107, 91 | — | 28 × 12 | 眨眼图层 |
| 圣诞老人 | 113 | 5341 | 126 | 168 | origin: 57.14% 0%（绳顶挂点） |
| FAQ 黑圆按钮 | 160 | 5293 | 52 | 52 | z-index **高于** 圣诞老人 |
| 落雪条 | 0 | 动画驱动 | 1440 | 1050 | `mix-blend-mode: screen` |

层级建议：落雪 20 → FAQ 按钮 16 → 圣诞老人 14 → 雪人 12。

### 6. 卡片积雪檐（静态，盖在卡片顶边）

注意：是 fluffy **积雪檐**，不是雪花贴图。

| 位置 | left | top | width | height | 资源 |
|------|------|-----|-------|--------|------|
| 计算器青绿卡顶 | 108 | 1038 | 723 | 112 | `snow-top-31.png` |
| 步骤卡（右） | 920 | 1862 | 360 | 64 | `snow-top-47.png` |
| 步骤卡（中） | 537 | 1970 | 368 | 66 | `snow-top-48.png` |
| 步骤卡（左） | 153 | 2070 | 362 | 64 | `snow-top-49.png` |
| 保有区小积雪条 | 620 | 3973 | 203 | 35 | `snow-top-50.png` |

### 7. 页面背景大雪花（静态）

| 位置 | left | top | width | height | 资源 | 备注 |
|------|------|-----|-------|--------|------|------|
| 左侧大雪花 | -61 | 1617 | 135 | 105 | `flake-big.png` | 可略超出画板 |
| Hero 旁右侧大雪花 | 1289 | 738 | 300 | 300 | `flake-right.png` | 设计稿有旋转，切图已烤旋转 |
| 步骤区右侧雪花 | 1260 | 2311 | 339 | 339 | `flake-card-43.png` | 同上 |
| 中下左侧大雪花 | -102 | 3943 | 189 | 141 | `flake-mid.png` | 可略超出画板 |

### 8. 底部黑色 Footer 区（静态）

| 位置 | left | top | width | height | 资源 | 透明度 |
|------|------|-----|-------|--------|------|--------|
| 左上雪花簇 | 0 | 6505 | 443 | 416 | `footer-flake-left.png` | ≈ **0.22** |
| 右下大雪花簇 | 1000 | 6859 | 440 | 366 | `footer-flake-right.png` | ≈ **0.13** |

另有合集参考图 `footer-flake.png`（可不单独上线）。小星点一般已合进左右簇图。

### 9. 保有按钮区装饰（静态）

| 元素 | left | top | width | height | 资源 | 备注 |
|------|------|-----|-------|--------|------|------|
| 按钮节日质感/描边 | 620 | 3985 | 200 | 56 | `hold-btn-style.png` | opacity ≈ **0.2** |
| 金铃铛 | 772 | 3970 | 53 | 55 | `hold-deco.png` | 与导航铃铛不是同一张图 |

### 10. 底部绿 CTA 上的驯鹿 + 圣诞老人探头（静态）

| 元素 | left | top | width | height | 资源 |
|------|------|-----|-------|--------|------|
| 驯鹿 + Santa 探头 | **1174** | **6477** | **174** | **110** | `santa-reindeer.png` |

注意：这与 FAQ 绳摆圣诞老人（`santa-sway.png`）是**两套资产**，不要混用。

---

## 三、动画规则（重要）

1. **Tab 装饰动画只播一次**（`animation-fill-mode: forwards`），切换 Tab 时重播。
2. **仅当前选中 Tab** 显示对应装饰；离开后隐藏。
3. 雪人摇摆、眨眼、圣诞老人绳摆：**循环**。
4. 落雪：页面 load 后播 **一次**（约 14s），不要无限循环。

| 动画名 | 用在 | 时长 | 次数 |
|--------|------|------|------|
| `bell-swing` | 铃铛 | 2s | 1 |
| `candy-pop` | 拐杖糖 | 2s | 1 |
| `sparkle-pulse` | 星光 | 2s | 1 |
| `star-burst-l` / `star-burst-r` | 左右星 | 2s | 1 |
| `stocking-sway` | 袜子 | 2s | 1 |
| `ginger-bounce` | 姜饼人 | 2s | 1 |
| `snowman-sway` + `snowman-blink` | 雪人 | 17.5s | infinite |
| `santa-rope-sway` | 圣诞老人 | 17.5s | infinite |
| `snow-fall` | 落雪 | 14s | 1 |

关键帧完整定义见 `index.html` 内 `@keyframes`（可直接复制）。

---

## 四、给开发直接用的结构 / 逻辑

### HTML 结构（导航装饰示意）

```html
<header class="nav">
  <img class="nav-logo" src="logo.svg" width="158" height="20" alt="Instacash" />
  <img class="nav-hat" src="santa-hat.png" alt="" />
  <button class="nav-cta" type="button" aria-label="取引を始める">
    <img src="nav-cta-native.png" width="172" height="46" alt="" />
  </button>

  <button class="tab-hit is-active is-playing" data-tab="home">
    <img class="ornament orn-home" src="ornament-bells.png" alt="" />
    ホーム
  </button>
  <button class="tab-hit" data-tab="funds">
    <img class="ornament orn-funds-spark" src="ornament-sparkle.png" alt="" />
    <img class="ornament orn-funds" src="ornament-candy.png" alt="" />
    全てのファンド
  </button>
  <button class="tab-hit" data-tab="company">
    <img class="ornament orn-star-l" src="ornament-star.png" alt="" />
    <img class="ornament orn-star-r" src="ornament-star.png" alt="" />
    会社概要
  </button>
  <button class="tab-hit" data-tab="news">
    <img class="ornament orn-news" src="ornament-stocking.png" alt="" />
    ニュース
  </button>
  <button class="tab-hit" data-tab="contact">
    <img class="ornament orn-contact" src="ornament-gingerbread.png" alt="" />
    お問い合わせ
  </button>
</header>

<!-- 页面内容区旁挂装饰层 -->
<div class="deco-layer">
  <img class="snowfall" id="snowfall" src="snowfall-raw.png" alt="" />
  <div class="snowman">
    <img class="body" src="snowman.png" alt="" />
    <img class="eyelid" src="snowman-eyelid.png" alt="" />
  </div>
  <div class="santa-sway">
    <img src="santa-sway-native.png" width="126" height="168" alt="" />
  </div>
  <img class="faq-circle" src="faq-circle-btn.png" alt="" />
</div>
```

### Tab 切换 JS（重播一次动画）

```js
const tabBtns = Array.from(document.querySelectorAll(".tab-hit"));

tabBtns.forEach((btn) => {
  btn.addEventListener("click", () => {
    tabBtns.forEach((t) => {
      t.classList.remove("is-active", "is-playing");
      t.querySelectorAll(".ornament").forEach((el) => {
        el.style.animation = "none";
      });
    });
    btn.classList.add("is-active", "is-playing");
    void btn.offsetWidth; // 强制重排以重启动画
    btn.querySelectorAll(".ornament").forEach((el) => {
      el.style.animation = "";
    });
  });
});
```

### 落雪触发

```js
const snow = document.getElementById("snowfall");
function playSnow() {
  snow.classList.remove("is-falling");
  void snow.offsetWidth;
  snow.classList.add("is-falling");
}
window.addEventListener("load", playSnow);
```

### 关键 CSS 约定

```css
.ornament { opacity: 0; pointer-events: none; }
.tab-hit.is-active .ornament { opacity: 1; }

/* 示例：选中且播放中才挂动画 */
.tab-hit.is-playing[data-tab="home"] .orn-home {
  animation: bell-swing 2s ease-in-out forwards;
}
```

完整坐标、keyframes、z-index 以 `index.html` 为准，可整段拷贝。

### 静态装饰叠层示意（若组件化、不烤进大图）

```html
<!-- 均 pointer-events:none；无动画 -->
<img class="snow-top" style="left:108px;top:1038px;width:723px;height:112px" src="snow-top-31.png" alt="" />
<!-- …其余 snow-top / flake / footer-flake / hold / santa-reindeer 按第二节坐标同理 -->
<img class="footer-flake" style="left:0;top:6505px;width:443px;height:416px;opacity:.22" src="footer-flake-left.png" alt="" />
<img class="footer-flake" style="left:1000px;top:6859px;width:680px;height:709px;opacity:.13" src="footer-flake-right.png" alt="" />
<img class="santa-reindeer" style="left:1174px;top:6477px;width:174px;height:110px" src="santa-reindeer.png" alt="" />
```

预览 `index.html` 当前把这些合成在 `page-static-*.png` 里，未再挂独立 DOM；上线按实现方式二选一即可。

---

## 五、需交付开发的切图清单（建议）

**A. 必须独立切、透明底（带动画 / 导航叠层）：**

- `logo.svg`（或品牌组件）
- `santa-hat.png`（建议 3x/4x）
- `cta-btn.png`（建议 3x/4x）
- `ornament-bells.png` / `ornament-sparkle.png` / `ornament-candy.png` / `ornament-star.png` / `ornament-stocking.png` / `ornament-gingerbread.png`
- `snowfall-raw.png`
- `snowman.png` / `snowman-eyelid.png`
- `santa-sway.png`
- `faq-circle-btn.png`

**B. 静态装饰（组件化实现时独立切；也可烤进大图）：**

- 卡片积雪檐：`snow-top-31.png` `snow-top-47.png` `snow-top-48.png` `snow-top-49.png` `snow-top-50.png`
- 背景大雪花：`flake-big.png` `flake-right.png` `flake-card-43.png` `flake-mid.png`
- Footer 黑区：`footer-flake-left.png` `footer-flake-right.png`（注意透明度）
- 保有按钮：`hold-btn-style.png` `hold-deco.png`
- 底部绿 CTA：`santa-reindeer.png`

**C. 页面主体切片：** hero / 内容 / FAQ / footer（若 B 全烤进大图，则 B 可不单独上线）。

**不要用：** `flake-strip*.png`（曾误当卡片雪）、`ornament-tree.png`（曾误当糖果）。

预览工程成品在：`assets/` 上述文件名。

---

## 六、验收注意点

1. Logo 清晰（矢量或高倍图），圣诞帽无白底遮罩。
2. Tab 装饰：未选中不可见；选中只播一次，再点别的 Tab 再播。
3. CTA 描边清晰，不要发糊。
4. 圣诞老人在 FAQ 黑按钮**下面**晃，按钮始终可点在上层。
5. 落雪只落一次；雪人持续轻微动。
6. 装饰 PNG 全部透明，无灰底/白底矩形。
7. **卡片顶有积雪檐**（5 处），不是雪花条。
8. **页面左右背景有大雪花**（4 处，可出画）。
9. **底部黑 Footer 有半透明雪花簇**（左 + 右）。
10. **保有按钮**有节日质感层 + 金铃铛；**底部绿 CTA**有驯鹿+Santa 探头（`1174, 6477`）。
