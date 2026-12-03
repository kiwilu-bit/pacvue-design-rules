# Input — Figma (Design-system-for-AI)

> **File:** `1rspJpJUrExxPk7vmSlDJg` · Page: `- Input`  
> **Deliverable:** `Variable Showcase` · node `2067:207`  
> **Master (API only):** `Input` · node `2069:145` — single component + description; expand variants on request  
> **Visual source:** Pacvue Design System library instances (`输入框` / `搜索框` / `特殊输入框` / `文本域` / `输入框+标题+提示文案`)

---

## What ships in Figma

| Artifact | Purpose |
|----------|---------|
| **Variable Showcase** | One case per VARIANT value + BOOLEAN examples (no Brand row, no 192-matrix) |
| **Input** (1× master) | Property API anchor; instances in showcase drive real visuals |

**Not shipped by default:** full `Brand × Type × Status × States × Size` variant matrix.

---

## Collections

| Collection | Modes | Notes |
|------------|-------|-------|
| **Brand** | Blue, Orange | Used in code/theme; **not** on showcase page |
| **Input Tokens** | Value | Optional; bind when building local atoms |

---

## Component property API

### Input (atom)

| Property | Type | Values |
|----------|------|--------|
| Type | VARIANT | Text, Password, Search, Affix, Combo, Textarea |
| Status | VARIANT | Default, Success, Warning, Error |
| States | VARIANT | default, disabled |
| Size | VARIANT | default, subtle |
| has leading icon | BOOLEAN | Leading layer visibility |
| has trailing icon | BOOLEAN | Trailing / clear / password affordance |
| filled | BOOLEAN | Value + clear (Text) |
| Value text | TEXT | Placeholder / value copy |

**Not in Figma variants:** hover, focus, click, **Brand**.

### Input Field (composition — BOOLEAN cases only)

| Case | Pacvue instance |
|------|-----------------|
| 带标题 | `输入框+标题+提示文案` (hint hidden) |
| 带提示文案 | `输入框+标题+提示文案` (title + hint visible) |

---

## Showcase layout (`2067:207`)

| Section | Cases |
|---------|--------|
| **Type（6）** | Text · Password · Search · Affix · Combo · Textarea |
| **Status（4）** | Default · Success · Warning · Error |
| **States（2）** | Default · Disabled |
| **Size（2）** | Default (36px) · Subtle (32px) |
| **BOOLEAN 属性案例** | has leading icon · has trailing icon · 带标题 · 带提示文案 |

**Typography:** page title 14 SemiBold · section 13 SemiBold · case label 12 Regular · row gap 20 · section gap 20 · padding 24.

**Type mapping (Pacvue):**

| Type | Source |
|------|--------|
| Text | `输入框` · 默认 |
| Password | `输入框` · 默认 + trailing visible + placeholder `Password` |
| Search | `搜索框` · 样式一 |
| Affix | `特殊输入框` · 前 |
| Combo | `特殊输入框` · 组合输入框 |
| Textarea | `文本域` |

---

## Run / rebuild showcase

Ask agent: “Rebuild Input Variable Showcase on `- Input`” (Figma MCP `use_figma`, fileKey `1rspJpJUrExxPk7vmSlDJg`).

See `scripts/figma/input/RUN.md`.
