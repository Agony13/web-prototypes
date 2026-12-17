# Web Prototypes

Three self-contained, single-file HTML/CSS/JS web prototypes built for distinct real-world sectors: a Nordic coffee roastery, a Swiss architectural practice, and an EU/UK B2B VAT reconciliation workbench. Zero frameworks, zero build steps, responsive across desktop and mobile.

Live showcase: **[agony13.github.io/web-prototypes](https://agony13.github.io/web-prototypes/)** · [中文说明](#中文说明)

## Live Prototypes

| Prototype | Sector / Locale | Live Demo | Source |
| :--- | :--- | :--- | :--- |
| **01 · Birk & Sons Coffee** | Specialty Coffee Roastery · Copenhagen | [Live Preview](https://agony13.github.io/web-prototypes/birk-coffee/) | [birk-coffee/index.html](./birk-coffee/index.html) |
| **02 · Bauer & Lind** | Architecture & Interiors · Zurich | [Live Preview](https://agony13.github.io/web-prototypes/bauer-lind/) | [bauer-lind/index.html](./bauer-lind/index.html) |
| **03 · Ledgerline** | B2B VAT & Invoice Reconciliation · Amsterdam / London | [Live Preview](https://agony13.github.io/web-prototypes/ledgerline/) | [ledgerline/index.html](./ledgerline/index.html) |

## Previews & Implemented Features

### 01 · Birk & Sons Coffee (Copenhagen)

[![Birk & Sons Coffee](assets/previews/birk-coffee.png)](https://agony13.github.io/web-prototypes/birk-coffee/)

- Weekly roast schedule table and origin specifications
- Interactive brew ratio and recipe switcher (V60, Kalita, Aeropress, Espresso)
- Slide-over shopping bag drawer with quantity controls and subtotal updates
- Friday cupping session booking form
- Typography: Space Grotesk, Newsreader, JetBrains Mono

### 02 · Bauer & Lind (Zurich)

[![Bauer & Lind](assets/previews/bauer-lind.png)](https://agony13.github.io/web-prototypes/bauer-lind/)

- Daylight / appearance mode toggle
- Filterable built-works index across residential, civic, and timber-retrofit projects
- Interactive SIA 102 architectural fee estimator by project phase and construction volume
- Typography: DM Sans, Instrument Serif

### 03 · Ledgerline (Amsterdam / London)

[![Ledgerline](assets/previews/ledgerline.png)](https://agony13.github.io/web-prototypes/ledgerline/)

- Multi-currency invoice ledger workbench with live status filtering
- Interactive EU/UK VAT reverse-charge and domestic rule sandbox
- Volume-tier pricing calculator
- Typography: Instrument Sans, JetBrains Mono

## Technical Notes & Local Preview

Each prototype ships as a single HTML file containing inline styles and vanilla JavaScript. Aside from linked Google Fonts and local hero imagery (`assets/`), there are no external runtime dependencies or bundlers.

To preview locally:

```bash
git clone https://github.com/Agony13/web-prototypes.git
cd web-prototypes
python -m http.server 8000
```

Then open `http://localhost:8000`, or open any subdirectory's `index.html` directly in a browser.

## Custom Landing Pages & Prototypes

Available for custom landing pages, studio/merchant websites, and interactive HTML prototypes:

- **Turnaround**: 24–48 hours for single-page prototypes and landing pages
- **Delivery**: Clean single-file or static HTML/CSS/JS ready to deploy on GitHub Pages, Cloudflare Pages, or any static host
- **Payment**: USDC / USDT or Alipay
- **Inquiry**: [Open a GitHub Issue](https://github.com/Agony13/web-prototypes/issues/new) with your project scope, reference links, and target date

---

## 中文说明

一组零依赖、单文件 HTML/CSS/JS 网页原型作品集，涵盖北欧精品咖啡烘焙品牌、苏黎世建筑事务所与欧洲/英国 B2B 税务对账工具，无前端构建打包步骤，直接适配桌面与移动端浏览。

在线总览页：**[agony13.github.io/web-prototypes](https://agony13.github.io/web-prototypes/)**

### 原型列表

| 原型项目 | 行业与定位 | 在线预览 | 源码入口 |
| :--- | :--- | :--- | :--- |
| **01 · Birk & Sons Coffee** | 哥本哈根精品咖啡烘焙坊 | [点击预览](https://agony13.github.io/web-prototypes/birk-coffee/) | [birk-coffee/index.html](./birk-coffee/index.html) |
| **02 · Bauer & Lind** | 苏黎世建筑与室内事务所 | [点击预览](https://agony13.github.io/web-prototypes/bauer-lind/) | [bauer-lind/index.html](./bauer-lind/index.html) |
| **03 · Ledgerline** | 阿姆斯特丹/伦敦 B2B 多币种增值税与发票对账台 | [点击预览](https://agony13.github.io/web-prototypes/ledgerline/) | [ledgerline/index.html](./ledgerline/index.html) |

### 实装交互亮点

- **Birk & Sons Coffee**：每周烘焙排期表、手冲/意式萃取比例实时切换器、侧滑购物袋抽屉与周五杯测预约表单。
- **Bauer & Lind**：日光/深色模式切换、按建筑类型筛选的作品索引、SIA 102 阶段建筑设计费实时测算器。
- **Ledgerline**：多币种发票台账工作台、欧盟/英国 VAT 反向征收规则沙盒、按单量分档的阶梯定价计算器。

### 本地预览

克隆仓库后启动任意静态服务器即可本地查看，或直接用浏览器打开各目录的 `index.html`：

```bash
git clone https://github.com/Agony13/web-prototypes.git
cd web-prototypes
python -m http.server 8000
```

### 定制开发与接单说明

承接独立产品落地页、商家/工作室官网与交互式 HTML 原型定制：

- **交付周期**：单页落地页 / 交互原型通常 24–48 小时交付
- **交付格式**：结构清晰的单文件或纯静态 HTML/CSS/JS，可直接托管至 GitHub Pages、Cloudflare Pages 或自有服务器
- **结算方式**：支持支付宝或 USDC / USDT
- **需求对接**：请直接在仓库中 [提交 GitHub Issue](https://github.com/Agony13/web-prototypes/issues/new) 说明页面用途、参考风格与期望时间

## License

Released under the [MIT License](./LICENSE).
