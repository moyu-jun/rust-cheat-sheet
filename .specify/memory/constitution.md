<!--
Sync Impact Report
==================
Version change: 1.0.0 → 1.1.0
Bump rationale: MINOR — materially expanded技术约束:
  (1) Rust 目标版本从 ≥1.75/edition 2021 更新为 1.95.0/2024 Edition
  (2) 放宽第三方依赖策略,允许通过 CDN 引入 CSS 库以满足现代视觉美感需求

Modified principles:
  - I. 内容准确优先 — Rust 版本引用更新为 1.95.0
  - III. 性能优先 — CSS 预算从 ≤30KB 调整为 ≤60KB(含 CDN CSS 库)
  - V. 简单可维护 — 放宽依赖策略,明确允许 CDN CSS 库

Modified sections:
  - 技术约束 — Rust edition 2024, 新增第三方 CSS 库策略
  - 开发与质量门 — rustc edition 标志更新为 2024

Added sections: None
Removed sections: None

Templates requiring updates:
  - ✅ .specify/templates/plan-template.md — Constitution Check 网关引用此文件,无需修改
  - ✅ .specify/templates/spec-template.md — 与本宪法兼容
  - ✅ .specify/templates/tasks-template.md — 任务分类兼容
  - ✅ CLAUDE.md — 无冲突

Deferred items: None
-->

# Rust Cheat Sheet Constitution

## Core Principles

### I. 内容准确优先 (Content Accuracy First)

所有 Rust 代码示例 **MUST** 在 rustc 1.95.0 (Rust 2024 Edition) 上无警告编译通过;术语、
所有权规则、生命周期注解、trait 边界等技术描述 **MUST** 与官方 Rust Reference 与 Rust By
Example 保持一致。错误信息引用 **MUST** 使用编译器实际输出原文。任何不确定项 **MUST** 标记
为 `NEEDS CLARIFICATION` 而非编造内容。

**理由**: 速查表的核心价值是可信度。一个错误示例会持续误导读者并损害项目信誉,远比缺失内容
危害更大。

### II. 可访问性与语义化 (Accessibility & Semantic HTML)

所有页面 **MUST** 使用语义化 HTML5 标签 (`<header>`, `<nav>`, `<main>`, `<aside>`,
`<article>`, `<section>`, `<footer>`),不得用 `<div>` 堆砌结构。代码块 **MUST** 使用
`<pre><code>` 并附 `class="language-rust"`。导航与交互组件 **MUST** 满足 WCAG 2.2 Level AA:
键盘可达、焦点可见、对比度 ≥ 4.5:1、`prefers-reduced-motion` 受尊重、ARIA 属性正确使用。
图标按钮 **MUST** 提供 `aria-label`。

**理由**: 文档站点的读者包括屏幕阅读器用户、键盘用户与认知差异用户。可访问性不是附加功能,
而是文档可用性的下限。

### III. 性能优先 (Performance First, NON-NEGOTIABLE)

生产构建 **MUST** 满足:LCP < 2.5s, CLS < 0.1, TBT < 200ms (移动端 4G 测速)。单页面 JS
载荷 (gzipped) **MUST** ≤ 80KB; CSS (含 CDN 库) **MUST** ≤ 60KB。**MUST NOT** 引入运行时
JS 框架(React/Vue/jQuery 等)。第三方 CSS 库 **MAY** 通过 CDN 引入,**MUST** 附带 SRI
校验且 **MUST** 使用 `<link rel="preload">` 或 `media="print" onload` 策略避免阻塞渲染。
图片 **MUST** 显式声明 `width`/`height` 并优先使用 AVIF/WebP。

**理由**: 速查表的使用场景是"快速查阅"——加载慢一秒就会被替换。性能是产品功能,不是优化项。

### IV. 渐进增强 (Progressive Enhancement)

所有核心内容 (代码示例、说明文字、页面间导航) **MUST** 在 JavaScript 禁用时仍完整可读。
JS 仅用于增强体验 (语法高亮主题切换、侧边栏折叠、搜索过滤、复制按钮),**MUST NOT** 用于
渲染主要内容。链接 **MUST** 是真实的 `<a href>`,不得依赖 `onClick` 跳转。

**理由**: 静态文档应在任何浏览器、任何网络环境、任何辅助工具下可用。渐进增强保证最低可用性
基线,同时不阻止现代体验。

### V. 简单可维护 (Simplicity & Maintainability)

**MUST** 优先使用原生 HTML/CSS/JS,**MAY** 引入第三方 CSS 库 (如 Tailwind CDN、Pico CSS、
Open Props 等) 以实现简洁现代的视觉风格,通过 CDN 加载。**MUST NOT** 引入运行时 JS 依赖或
需要 Node 构建链的复杂度(打包器/转译器/CSS-in-JS)。单个 HTML/CSS/JS 文件 **MUST** ≤ 800
行;超出 **MUST** 拆分。命名 **MUST** 使用 kebab-case 文件名、camelCase JS 标识符、
kebab-case CSS 类名。

**理由**: 这是文档项目而非应用项目。复杂工具链会推高贡献门槛、放大长期维护成本,与项目目标
不匹配。但页面视觉美感直接影响用户体验与项目专业度,因此允许通过 CDN 引入成熟 CSS 库来实现
简洁现代的设计。

## 技术约束 (Technical Constraints)

- **目标平台**: 现代浏览器最近两个版本 (Chrome/Firefox/Safari/Edge)。**MUST NOT** 为
  IE/legacy Edge 添加 polyfill。
- **代码语言**: 站点本身 = HTML5 + CSS3 + 原生 ES2020+ JavaScript + 第三方 CSS 库
  (CDN 加载,SRI 校验)。展示代码 = Rust 2024 Edition (rustc 1.95.0)。
- **第三方 CSS**: **MAY** 使用 CDN 加载的 CSS 框架/工具库以实现简洁现代视觉。**MUST**
  附带 `integrity` 属性 (SRI)。**MUST NOT** 引入任何运行时 JS 依赖。
- **语法高亮**: 优先 CSS-only 方案;若需 JS,**MUST** 使用 ≤ 20KB gzipped 的库 (如
  Prism.js core)。
- **托管**: 静态托管 (GitHub Pages/Cloudflare Pages/Netlify),**MUST NOT** 依赖运行时
  服务器。
- **国际化**: 默认中文;英文翻译为 P2 优先级,通过 `lang` 属性与 `<link rel="alternate">`
  实现。

## 开发与质量门 (Development & Quality Gates)

- **代码审查**: 每个 PR **MUST** 通过 `code-reviewer` 与(涉及交互时)`security-reviewer`
  代理审查。CRITICAL/HIGH 问题 **MUST** 在合并前修复。
- **构建验证**: 每个 PR **MUST** 通过 HTML 校验 (W3C validator)、CSS Lint、Lighthouse
  性能分 ≥ 90、可访问性分 ≥ 95。
- **Rust 代码示例**: **MUST** 在 PR CI 中通过 `rustc --edition=2024 -W warnings` 编译
  (可使用 doctest 风格抽取)。
- **提交规范**: **MUST** 遵循 Conventional Commits (`feat:`/`fix:`/`docs:`/...)。
- **分支策略**: 功能分支 (`feature/*`) → PR → `main`。**MUST NOT** 直接推送到 `main`。
- **可访问性测试**: 任何修改导航/交互的 PR **MUST** 附带键盘操作录屏或描述。

## Governance

本宪法 **凌驾于所有其他实践与默认惯例**。当本文件与 `CLAUDE.md`、个人偏好、第三方模板冲突
时,以本宪法为准。

**修订程序**: 任何修订 **MUST** (1) 提交 PR 描述变更动机, (2) 同步更新版本号, (3) 同步更
新 Sync Impact Report, (4) 同步检查 `.specify/templates/` 下所有模板的兼容性。

**版本规则** (语义化版本):
- **MAJOR**: 删除原则、重定义原则范围、不向后兼容的治理变更
- **MINOR**: 新增原则、新增章节、实质性扩展指引
- **PATCH**: 措辞澄清、错别字、不改变语义的细化

**合规审查**: 所有 PR review **MUST** 验证宪法合规性。复杂度提升 **MUST** 在 plan.md 的
"Complexity Tracking" 中明确说明。日常实施细节请参见 `CLAUDE.md` 与 `.specify/templates/`
下的指引。

**Version**: 1.1.0 | **Ratified**: 2026-05-27 | **Last Amended**: 2026-05-27
