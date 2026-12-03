# Media Placeholder（媒体占位 / 图片展示）Component Rules

> **Figma（Pacvue Design System）：** `wgvYWGdj9Bfq2HSEpRbnLN` · page `Media Placeholder 媒体占位（暂存）`（`36525:5`）
> **规范画板：** `Media Placeholder · 设计规范 v1`（`36526:53`）· **组件：** `Media Placeholder`（`36525:115`，State × Size 共 12 个变体）
> **图标：** `Media Placeholder/Icon/empty`（`36525:10`）· `Media Placeholder/Icon/no-video`（`36525:14`）· **Tooltip：** `Media Placeholder/Tooltip`（`36650:474`）
> **状态：** v1，Figma 页面仍标「暂存」，规则可能还会调整。

---

## Definition

**Media Placeholder** 统一处理「图片 / 视频位没有可展示内容」时的表现。

- **适用范围**：Pacvue 全平台的表格缩略图、卡片封面、预览区、视频播放器。
- **只替换图片位里的内容**：图片位本身的尺寸、比例、圆角，以及和旁边文字的间距，都跟随所在组件，不因为有图或无图而变化。
- **不可点击**：占位整体不响应点击。
- **没有单独的失败态**：资源加载失败或超时，按「无图 / 无视频」显示，不出现破图。

---

## 01 结构（Anatomy）

| # | 部分 | 规则 |
|---|---|---|
| 1 | 容器 | 沿用组件原有的图片位，尺寸、比例、圆角不变 |
| 2 | 底色 + 内描边 | 底色「图标色/输入框禁用底色」，1px 内描边「表格/分割线」 |
| 3 | 状态图标 | 线性图标，颜色「图标色/浅色」，水平垂直居中 |
| 4 | 安全区 | 中心 50% 区域。图标和文案只放在这里，任何裁切都不会伤到主体 |
| 5 | 文案 | 只有短边 ≥ 96px 才显示；更小时用 hover tooltip |

### 色彩与文字（引用 Figma 现有样式）

| 用途 | 色值 | Figma 样式 |
|---|---|---|
| 底色 | `#F4F5F6` | 图标色/输入框禁用底色 |
| 内描边 1px、加载骨架 | `#EDEEF1` | 表格/分割线 |
| 状态图标 | `#B2B2B8` | 图标色/浅色 |
| 文案 12/18 Regular | `#66666C` | 文字/正文 · 正文/Text |

- **圆角**：S、M 档 4px；L 档 6px；XL 档 8px。
- **加载骨架**：在「表格/分割线」`#EDEEF1` 和底色 `#F4F5F6` 之间做 1.2s 呼吸动画。

---

## 02 尺寸档位（按图片位的**短边**取档）

| 档位 | 短边 | 图标 | 描边 | 圆角 | 文案 | 典型场景 |
|---|---|---|---|---|---|---|
| **S** | 24–36px | 14px | 1.8 | 4px | — | 紧凑表格、选择器、标签里的小缩略图 |
| **M** | 40–56px | 20px | 1.6 | 4px | — | DS 基础表格默认：行高 72，图片位 44×44，图文间距 12 |
| **L** | 64–95px | 24px | 1.5 | 6px | — | 列表大图、上传后的素材预览 |
| **XL** | ≥ 96px | 32px | 1.4 | 8px | 12/18 | 卡片封面、预览抽屉、视频播放器；显示文案 |

**规则：**
- 图标约等于短边的 45%，最小 14px，最大 32px。
- 短边 < 96px 不显示文案，改用 tooltip。
- 比例跟随真实素材位（1:1 / 16:9 / 9:16）。XL 可以自由拉伸，内容始终居中。

---

## 03 状态（3 种状态 × 4 档尺寸）

- S、M、L 只显示图标，状态靠 hover tooltip 说明；XL 直接显示文案。
- 界面文案用英文，和产品一致；中文只作说明。

| 状态 | State | 触发条件 | 优先级 | XL 文案 | Tooltip（S/M/L） | 中文说明 |
|---|---|---|---|---|---|---|
| 无图 | `empty` | 图片地址为空，或素材本身没有图片 | 一期必做 | No preview available | No preview available | 暂无预览图 |
| 无视频 | `no-video` | 视频素材没有封面帧，或视频地址为空 | 一期必做 | No video preview | No video preview | 视频暂无预览 |
| 加载中 | `loading` | 有地址，资源还没返回。已有 Skeleton 的页面沿用现有组件 | 按需 | —（不显示） | —（不显示） | 不显示文案 |

---

## 04 场景应用

| 场景 | 档位 | 规则 |
|---|---|---|
| ① 表格缩略图 | M · 44×44 | 行高 72，图文间距 12。商品无图用 `empty`，视频无封面用 `no-video` |
| ② 卡片网格（素材库） | XL · 16:9 | 显示文案。**只替换卡片封面的图片区**，标题和元信息（如 `Video · 1920 × 1080`）照常显示 |
| ③ 预览抽屉 | XL · 跟随素材比例 | 显示文案 |
| ④ 视频播放器 | XL | 显示 `No video preview`；控制条置灰、不可用，时间显示 `--:-- / --:--` |

### 业务场景示例（Figma ⑤ ⑥）

**Amazon Commerce · Inventory › Inventory › ASIN（Vendor）· Product 列**
- 现状问题：
  - 直接拿图标当占位，没有底色和描边；整列重复时很重。
  - 图片位约 52×42，和 DS 的 44×44 方形不一致，有图和无图时宽度可能不同。
  - 和 Walmart Creative 列表的兜底样式不是一套。
- 改法：换成 Media Placeholder（`State=empty`，`Size=M`），图片位固定 44×44，图文间距 12。
- 不在本次范围：商品标题同时为空时整行只剩 ASIN，建议转给该业务的 PM。

**Creative Hub · Ads 列表（试点场景）**
- 尺寸（按截图估算，待前端确认）：Ad 列 96×54（16:9，短边 54 → M 档：图标 20、无文案、hover 出 tooltip）；Related Assets / Advertised Products 40×40（M 档）。
- **有图时**：图片在同一浅灰底里等比完整显示（contain）。**无图时**：同一个图片位换成占位，尺寸、圆角、底色都不变，有图和无图混排也对齐。
- 圆角跟随所在图片位：Ad 列 6px，小图 4px。
- **「无图」和「无数据」要分清**：有商品但图片缺失 → `empty`；根本没有关联商品 → 保持 `--`。
- 视频类 Ad 没有封面时用 `no-video`，不要用通用的无图图标。
- 试点改完后，记录改动工时和前后对比，作为推广到其他平台的材料。

---

## Do / Don't

| Don't | Do |
|---|---|
| 把大插画塞进小图片位，按宽度缩放后被裁切 | 小图片位只用状态图标，主体放在中心安全区 |
| 用纯灰块：看不出是「没图」还是「还没加载出来」 | 用状态图标区分无图和无视频，加载中用骨架 |
| 各平台各用一套灰色、圆角和图标 | 统一使用 Media Placeholder 组件和引用的样式 |
| 在 S / M / L 小尺寸里塞文案，字小到看不清 | 短边 < 96px 只放图标，用 tooltip 说明状态 |

---

## 05 开发交付

### A · 状态判定（从上往下，命中即停）

1. 地址为空？ → 视频类型显示 `no-video`，其他显示 `empty`。
2. 已请求、资源还没返回 → `loading`。
3. `img` / `video` 触发 `onerror`，或超过 **10s** 没返回 → 按 `empty` / `no-video` 显示。
4. 加载成功 → 显示素材，`object-fit: cover`。

### B · 尺寸映射

按图片位短边取档，见上面「02 尺寸档位」表。

### C · 参考样式

```css
.pv-media {
  width: var(--pv-media-size, 44px);
  height: var(--pv-media-size, 44px);
  flex: none;
  overflow: hidden;
  border-radius: 4px;
  background: #F4F5F6;                  /* 图标色/输入框禁用底色 */
  box-shadow: inset 0 0 0 1px #EDEEF1;  /* 表格/分割线 */
  display: flex;
  flex-direction: column;
  gap: 6px;
  align-items: center;
  justify-content: center;
}
.pv-media > img,
.pv-media > video { width: 100%; height: 100%; object-fit: cover; }
.pv-media__icon { width: 45%; min-width: 14px; max-width: 32px; color: #B2B2B8; }
.pv-media__label { font: 400 12px/18px Inter; color: #66666C; } /* 只在短边 ≥ 96px 时显示 */
.pv-media--loading { background: #EDEEF1; animation: pv-pulse 1.2s ease-in-out infinite; }
@keyframes pv-pulse { 50% { background: #F4F5F6; } }
```

### D · 资源

- 图标：`pv-media-empty` / `pv-media-no-video`，SVG，24 栅格，stroke 用 `currentColor`；底色和描边由容器负责。
- 只能换图片文件的旧页面：用带底色的整张 SVG（`preserveAspectRatio="xMidYMid slice"`）同名替换。

### E · 验收清单

- [ ] 图标完整居中，任何比例下都不被裁切
- [ ] 图片位尺寸和有图时完全一致，行高、对齐不跳动
- [ ] 和右侧文字的间距符合所在组件（DS 表格为 12px）
- [ ] S / M / L hover 出现 tooltip，XL 显示文案
- [ ] 资源加载失败或超时回落为无图 / 无视频，不出现破图
- [ ] 整列都是占位时，视觉上不抢名称和指标
