# Web Prototypes

[![Live Showcase](https://img.shields.io/badge/Live_Demo-GitHub_Pages-1a1816?style=flat-square)](https://agony13.github.io/web-prototypes/)
[![Zero Dependencies](https://img.shields.io/badge/Stack-Vanilla_HTML%2FCSS%2FJS-2d5a43?style=flat-square)](#why-single-file-vanilla-html)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](./LICENSE)

Three self-contained, single-file HTML/CSS/JS web prototypes built for distinct real-world sectors: a Copenhagen specialty coffee roastery, a Zurich architectural practice, and an EU/UK B2B VAT reconciliation workbench. No frameworks, no build step, responsive across desktop and mobile.

Live showcase: **[agony13.github.io/web-prototypes](https://agony13.github.io/web-prototypes/)** · [中文说明](#中文说明)

## Live Prototypes

| Prototype | Sector / Locale | File Size | Live Demo | Source |
| :--- | :--- | :--- | :--- | :--- |
| **01 · Birk & Sons Coffee** | Specialty Coffee Roastery · Copenhagen | 39 KB | [Live Preview](https://agony13.github.io/web-prototypes/birk-coffee/) | [birk-coffee/index.html](./birk-coffee/index.html) |
| **02 · Bauer & Lind** | Architecture & Interiors · Zurich | 35 KB | [Live Preview](https://agony13.github.io/web-prototypes/bauer-lind/) | [bauer-lind/index.html](./bauer-lind/index.html) |
| **03 · Ledgerline** | B2B VAT & Invoice Reconciliation · Amsterdam / London | 48 KB | [Live Preview](https://agony13.github.io/web-prototypes/ledgerline/) | [ledgerline/index.html](./ledgerline/index.html) |

## Previews & Implemented Features

### 01 · Birk & Sons Coffee (Copenhagen)

[![Birk & Sons Coffee](assets/previews/birk-coffee.png)](https://agony13.github.io/web-prototypes/birk-coffee/)

- Interactive bag customizer with live tactile Nordic label preview (origin, grind, weight, flavor notes)
- Interactive live pour-over brew timer alongside weekly Nordhavn roastery schedule
- Slide-over shopping bag drawer with quantity controls and subtotal calculation
- Friday cupping session booking modal
- Typography: Space Grotesk, Newsreader, JetBrains Mono

### 02 · Bauer & Lind (Zurich)

[![Bauer & Lind](assets/previews/bauer-lind.png)](https://agony13.github.io/web-prototypes/bauer-lind/)

- Architectural daylight study switcher on the hero pavilion photography
- Filterable `Selected Works` index across residential, civic, and timber-retrofit projects
- Interactive Swiss SIA 102 (phases 31–53) scope & fee estimator (`CHF`, 90–750 m² floor area slider, schedule estimate, and studio brief handoff)
- Typography: DM Sans, Instrument Serif

### 03 · Ledgerline (Amsterdam / London)

[![Ledgerline](assets/previews/ledgerline.png)](https://agony13.github.io/web-prototypes/ledgerline/)

- Live multi-currency invoice reconciliation workbench with status filters, currency switcher, KPI strip (reconciled, open count, VAT, FX), and row inspector pane
- Cross-border EU/UK VAT reverse-charge and domestic rule sandbox
- Volume-tier pricing calculator and walkthrough booking modal
- Typography: Instrument Sans, JetBrains Mono

## Why Single-File Vanilla HTML?

Every prototype ships in one self-contained `index.html` with inline CSS and vanilla JS (only Google Fonts and local `assets/` imagery are referenced externally):

- **Instant load**: ~35–48 KB uncompressed HTML with zero JS framework bundle overhead
- **Zero dependency rot**: no `node_modules`, no webpack/Vite breakage years later
- **10-second static deploy**: drop onto GitHub Pages, Cloudflare Pages, Vercel, or any Nginx static folder as-is

## Local Preview

```bash
git clone https://github.com/Agony13/web-prototypes.git
cd web-prototypes
python -m http.server 8000
```

Then open `http://localhost:8000`, or open any subdirectory's `index.html` directly in a browser.

## Custom Landing Pages & Prototypes

Available for custom landing pages, studio/merchant websites, and interactive HTML prototypes with a preview-first workflow:

- **Turnaround**: 24–48 hours for single-page prototypes and landing pages
- **Preview First**: Review the live interactive preview link on desktop and mobile before final settlement
- **Typical Range**: `$150–$350 USDC` for custom single-page sites/prototypes (`¥88–¥388` for lightweight domestic static pages)
- **Payment**: USDC / USDT or Alipay
- **Inquiry**: [Submit a Prototype Request](https://github.com/Agony13/web-prototypes/issues/new?template=custom-prototype.yml) with your scope, reference links, and target timeline

## Related Open-Source Tools

- **[agent-handoff-kit](https://github.com/Agony13/agent-handoff-kit)** (`pip install agent-handoff-tools`) — Zero-dependency Python CLI & GitHub Action to scan, redact, diff, and 3-way merge AI agent memory/handoff files (`MEMORY.md`, `CLAUDE.md`, `AGENTS.md`).
- **[contract-preflight](https://github.com/Agony13/contract-preflight)** — Zero-dependency Node.js CLI & GitHub Action for ~100ms static security preflight across Solidity, Solana (Anchor), and Soroban contracts (with optional $250 USDC manual pre-audit screening).

---

## 中文说明

一组零依赖、单文件 HTML/CSS/JS 网页原型作品集，分别面向哥本哈根精品咖啡烘焙坊、苏黎世建筑事务所与欧洲/英国 B2B 税务对账工具场景。无前端框架与构建打包步骤，直接适配桌面与移动端浏览。

在线总览页：**[agony13.github.io/web-prototypes](https://agony13.github.io/web-prototypes/)**

### 原型列表

| 原型项目 | 行业与定位 | 文件大小 | 在线预览 | 源码入口 |
| :--- | :--- | :--- | :--- | :--- |
| **01 · Birk & Sons Coffee** | 哥本哈根精品咖啡烘焙坊 | 39 KB | [点击预览](https://agony13.github.io/web-prototypes/birk-coffee/) | [birk-coffee/index.html](./birk-coffee/index.html) |
| **02 · Bauer & Lind** | 苏黎世建筑与室内事务所 | 35 KB | [点击预览](https://agony13.github.io/web-prototypes/bauer-lind/) | [bauer-lind/index.html](./bauer-lind/index.html) |
| **03 · Ledgerline** | 阿姆斯特丹/伦敦 B2B 多币种增值税与发票对账台 | 48 KB | [点击预览](https://agony13.github.io/web-prototypes/ledgerline/) | [ledgerline/index.html](./ledgerline/index.html) |

### 实装交互亮点

- **Birk & Sons Coffee**：实时北欧风咖啡袋标签定制器（产地、研磨度、克重、风味描述实时联动）、手冲实时计时器、Nordhavn 每周烘焙排期、侧滑购物袋抽屉与周五杯测预约弹窗。
- **Bauer & Lind**：建筑日光时段效果切换器、按住宅/公共/木构改造分类筛选的作品索引、瑞士 SIA 102（31–53 阶段）建筑面积与设计费实时测算器（支持 90–750 m² 滑块与需求摘要回传）。
- **Ledgerline**：多币种发票对账台（状态筛选、币种切换、已对账/未平账/VAT/汇差实时 KPI 与侧栏详情检视）、欧盟/英国跨境 VAT 规则沙盒、按单量分档的价格计算器与预约演示弹窗。

### 为什么做成单文件原生 HTML？

- **加载快**：单文件未压缩仅 35–48 KB，没有前端框架运行时负担。
- **免维护**：零 `node_modules` 依赖，不担心半年后构建工具链报错。
- **随手部署**：直接丢进 GitHub Pages、Cloudflare Pages 或任意 Nginx 静态目录即可上线。

### 本地预览

```bash
git clone https://github.com/Agony13/web-prototypes.git
cd web-prototypes
python -m http.server 8000
```

随后访问 `http://localhost:8000`，或直接双击打开各子目录下的 `index.html`。

### 定制开发与接单说明

承接产品落地页、品牌/工作室官网与交互式 HTML 原型定制（先看在线预览再结清）：

- **交付周期**：单页落地页 / 交互原型通常 24–48 小时交付
- **先验货后结清**：交付前先发真实在线预览链接，电脑与手机端验收满意后再结尾款
- **参考报价**：轻量单页静态站 `¥88–¥388`，英文品牌/交互式产品原型 `$150–$350 USDC`
- **结算方式**：支持支付宝或 USDC / USDT
- **需求对接**：请点击 [提交定制需求表单](https://github.com/Agony13/web-prototypes/issues/new?template=custom-prototype.yml) 填写页面类型、参考风格与期望时间

### 相关开源工具

- **[agent-handoff-kit](https://github.com/Agony13/agent-handoff-kit)**（`pip install agent-handoff-tools`）：零依赖 Python CLI 与 GitHub Action，用于扫描 AI Agent 记忆/交接文件中的泄露密钥、脱敏、差异比对与三方合并。
- **[contract-preflight](https://github.com/Agony13/contract-preflight)**：零依赖 Node.js 智能合约静态预检 CLI 与 GitHub Action（覆盖 Solidity / Anchor / Soroban，提供可选 `$250 USDC` 人工上线前预筛）。

## License

Released under the [MIT License](./LICENSE).
