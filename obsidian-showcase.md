---
title: Antigravity Spectrum · Obsidian 主题验收笔记
tags:
  - antigravity
  - obsidian-theme
  - spectrum-90-8-2
mode: light / dark
status: ready
---

# Antigravity Spectrum · Obsidian 视觉验收

欢迎体验 **Antigravity for Obsidian**（浅色 **空气极光 Prismatic Aura** / 深色 **深空像素 Dark Prismatic Pixel**）。支持 `Live Preview` 与 `Reading View` 视觉统一，包含内链 [[Antigravity Design System]]、标签 #antigravity #design-tokens 、行内代码 `antigravity.apply("spectrum")`、==荧光高亮文本==、快捷键 <kbd>Ctrl</kbd> + <kbd>P</kbd> 与外链 [GitHub](https://github.com/XVSHIFU/antigravity-typora-theme)[^1]。

## 1. 引用与六阶光谱 Callouts

> 90% 纯净中性画布留白 + 8% 极克制顶部边缘极光 + 2% 高纯度六阶光谱点缀。往下滚屏时极光自然随文首滚走，长文专注不干扰。

> [!note] 引力蓝 · Note
> 适合记录背景说明、架构原理与核心概念，采用内缩圆角胶囊彩条，彻底告别圆角弯钩。

> [!tip] 生机绿 / 翡翠青 · Tip
> 若已安装 **Style Settings** 插件，可在设置中一键切换母版 4 大发散变体：`Spectrum / Ice / Warm / Pixel`，以及开关顶部极光晕与 Tab 光谱细丝。

> [!important] 棱镜紫 / 星云紫 · Important
> 同步定义了 Obsidian 全部 `--color-base-00..100` 与 `--color-*-rgb` 变量，第三方插件与 Graph View 图谱无缝融入。

> [!warning] 日光黄 / 像素黄 · Warning
> 暗色模式下直接导出 PDF 时，`@media print` 会自动全量覆写纸面高对比变量，不会出现白字隐身。

> [!danger] 赤焰红 / 电光粉 · Danger
> 请勿将高饱和彩色当作大面积实底色，保持 90-8-2 的透气节奏。

## 2. 双引擎六阶光谱代码高亮（CM6 + Prism）

```typescript
// Antigravity Spectrum — Live Preview & Reading View unified syntax
import { applyPalette, type SpectrumMode } from "@antigravity/obsidian";

interface VaultThemeConfig {
  readonly name: string;
  mode: SpectrumMode;
  variant: "spectrum" | "ice" | "warm" | "pixel";
}

export function bootstrapTheme(cfg: VaultThemeConfig): number {
  const accent = cfg.mode === "dark" ? "#5ea2ff" : "#1a63db";
  applyPalette({ ...cfg, accent, ratio: [90, 8, 2] });
  console.log(`Loaded ${cfg.name} (${cfg.variant})`);
  return 200;
}
```

## 3. 核心色板与任务列表

| 视觉角色 | Light · 空气极光 | Dark · 深空像素 | 语义用途 |
| :--- | :--- | :--- | :--- |
| 画布背景 | `#fbfcfe` | `#0b0e14` | 90% 主阅读区 |
| 侧边栏 / Ribbon | `#f3f5f9` | `#07090d` | 文件树与导航 |
| 浮空卡片 / 代码块 | `#ffffff` | `#11151f` | 代码、表格、Mermaid |
| 主交互强调 | `#1a63db` | `#5ea2ff` | 链接、激活 Tab、焦点 |
| 关键字 / 标签 | `#6f38c5` | `#c084fc` | 语法关键字、Important |
| 成功 / 字符串 | `#177548` | `#34d399` | 字符串、Tip |

- [x] 完整对齐 Obsidian `--color-base-*`、`--color-*-rgb` 与 Live Preview / Reading View
- [x] 支持 **Style Settings** 四变体（`Spectrum / Ice / Warm / Pixel`）与氛围开关
- [ ] 在 Obsidian「设置 → 外观 → 主题」中分别切换浅色与深色模式验收

行内公式：$\text{CR}(L_1, L_2) = \frac{L_1 + 0.05}{L_2 + 0.05} \ge 4.5$

## 4. Mermaid 全图表渲染测试

```mermaid
flowchart LR
    A(["Antigravity Master Palette"]) --> B["Obsidian Theme Tokens"]
    subgraph Views["统一双视图与扩展"]
        direction TB
        C["Live Preview + Reading View"]
        D["Graph View + Canvas + Style Settings"]
    end
    B --> C
    B --> D
    C --> E(("WCAG AA 合规"))
    D --> E
```

```mermaid
pie showData
    title Antigravity Spectrum 视觉占比参考
    "引力蓝 · 交互" : 34
    "棱镜紫 · 关键字" : 22
    "生机绿 · 字符串" : 18
    "日光黄 · 提醒" : 12
    "赤焰红 · 警告" : 8
    "冰晶青 · 类型" : 6
```

---

[^1]: 配色与比例规范源自 `antigravity-palette-master.html`。
