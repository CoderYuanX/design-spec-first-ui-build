<div align="center">

# 🎯 Design Spec First UI Build

**一个让 UI 实现不再偏离设计稿的 Claude / agent 技能。**

*先把设计变成**可度量**的规格,再写代码。*

[![Skill](https://img.shields.io/badge/type-agent_skill-7C3AED)](#)
[![Claude Code](https://img.shields.io/badge/Claude_Code-compatible-D97757)](#)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](#-许可证)

[English](README.md) · **简体中文**

</div>

---

## 问题所在

你把一张截图、一个 Figma 画板,或一个导出的 HTML 文件丢给 agent,说一句*"照着做"*。拿回来的东西**看着大致对**——然后接下来一个小时你不停地说*"跟设计稿不太像"*、*"间距不对"*、*"再高保真一点"*,而结果还在持续漂移。每次修都是猜,什么都没被度量,你永远说不清到底是**哪一层**错了。

根因永远是同一个:**agent 直接从像素跳到了代码**,从没把设计转成显式、可校验的数值。

## 解决方案

这个技能只强制一条规则:

> ### 先把设计变成可度量的,再写代码。

它在*"这是设计"*和*"这是代码"*之间插入一条纪律化的流水线:

```
确认设计源  →  分级并提取数值  →  写出设计规格
        →  确认范围  →  分层实现  →  用截图验证
        →  一次只修一层地修正漂移
```

每个数值都能追溯到来源(`HTML 计算样式`、`Figma dev mode`、`截图 INFERRED`),动效与交互被当作一等公民(而非最后才补的打磨),并且**绝不**把"编译通过"当作视觉正确的证据。

---

## ✨ 你会得到什么

| 能力 | 作用 |
|---|---|
| 🔒 **唯一源锁定** | 在写任何代码前,强制你指定*一个*主设计源——不在三张 mockup 之间偷偷瞎猜。 |
| 📐 **落盘的设计规格** | 布局、令牌、组件、状态、动效、交互、内容规则、风险登记、验收检查——全部作为开发契约存成文件,而不是留在聊天里。 |
| 🧬 **源生数值提取** | 按源类型提取真实数值(HTML/CSS、Figma dev mode、截图、原型),而不是凭眼睛估。推断出来的值会被标注。 |
| 🧾 **规格驱动实现** | 要求后续每一轮编码都重新打开规格文件、把改动映射到规格小节,并在编码新增/变更需求前先更新规格。 |
| 🧩 **模块化实现契约** | 分离表现层、状态层、服务/提供方、组合边界,使各模块能独立测试。 |
| 🪚 **逐步项目切片** | 在大规模 UI 改动前,先要求一张项目地图、依赖方向,和可测试的实现切片。 |
| 🖥️ **跨平台 UI 保真** | 把同一套"源优先"流程应用到 Web、桌面、iOS、Android、Flutter、React Native、SwiftUI、Compose、QML。 |
| 🎬 **动效与交互一等公民** | 触发、起止值、缓动、时长、变换原点、焦点顺序、关闭方式——在编码前就被捕获,而不是事后补上。 |
| 🪜 **分层实现与验证** | 令牌 → 布局 → 组件 → 状态 → 动效。每层之后都验证,使漂移始终被隔离在一个地方。 |
| 🔁 **修正漂移的循环** | 按优先级、带证据、按层分类的 diff 列表。连续 3 轮失败就停下来问,而不是乱改。 |
| 📱 **无实时预览模式** | 在用户看不到本地渲染的渠道(如微信),改用文字进度 + 按区域的 diff 报告。 |
| 🎯 **超高保真 HTML→组件模式** | 一个把**可运行 HTML** 像素级转换成框架组件的严格子模式(见下)。 |
| 📋 **完整元素清单** | 提取时穷举*每一个*承载布局的元素(box model + token),把间距记成元素之间的关系,并把统一的高度/间距归一成令牌——这样实现里它们才真正一致,而不是每次差一像素地漂移。 |

---

## 🎯 重点:可运行 HTML → 组件,像素级还原

当源是一个**可运行的 HTML 文件**、而你需要一个**精确复刻**它的 React/Vue/Svelte/Tailwind 组件时,技能会切换到一个更严格的模式([`references/html-to-component-fidelity.md`](references/html-to-component-fidelity.md))。

只有一条规则:**机械式 1:1 映射——源 HTML 是唯一的真相,不允许任何"优化"。**

- **不吸附档位** —— `width: 184px` 变成 `w-[184px]`,绝不变成 `w-48`。要么精确值,要么不写。
- **4 层转换** —— DOM 层级 → 绝对样式锁定 → 环境隔离 → 状态/动效,不许跨层抄近路。
- **环境隔离**(即使在强模型上也会悄悄破坏保真的部分):
  - 在根**和所有后代**上强制 `box-sizing: border-box`(它不会继承);
  - 钉死 **rem 基线**(源里的 `html{font-size:62.5%}` 会让另一个根字号项目里的每个 `rem` 都被重新缩放);
  - 显式覆盖 `font-family`,以免组件继承宿主字体。
- **逐字复制 `@keyframes`** —— 精确提取,绝不用框架内置动画近似替代。
- **强制 Self-Diff Report** —— *Dropped Ledger / Merge Ledger / Environment Risks*。一个静默丢弃(例如一个不会渲染的非法颜色)会被视为**不诚实的保真声明**。
- **Ghost-overlay 检查** —— 把你的组件以 `opacity: 0.5` 叠在源截图上,暴露肉眼并排扫一眼会漏掉的亚像素偏差。

> 这个模式经过真实的 RED→GREEN 测试验证:一个基线 agent 静默丢掉了 `box-sizing`(导致溢出 bug)、并发出了一个非法 border 却毫无警告;加上规则后,两者都被抓到并报告了出来。

---

## 📦 安装

这是一个[agent 技能](https://agentskills.io)。把这个文件夹放到你的运行时能发现技能的位置即可。

### Claude Code

```bash
# 个人技能目录
git clone git@github.com:CoderYuanX/design-spec-first-ui-build.git \
  ~/.claude/skills/design-spec-first-ui-build
```

重启 Claude Code(或开一个新会话)。技能会从它的 `SKILL.md` frontmatter 自动被发现。

### 其它运行时

Codex、Copilot CLI、Gemini CLI 也认跨运行时的别名目录 `~/.agents/skills/`:

```bash
git clone git@github.com:CoderYuanX/design-spec-first-ui-build.git \
  ~/.agents/skills/design-spec-first-ui-build
```

---

## 🚀 使用

正常干活就行。当你给 agent 一个视觉源、并要求构建/对齐/打磨/修正一个 UI 去匹配它时,技能就会触发——例如:

- *"用 `design.html` 把这个组件做出来。"*
- *"它跟截图不像——做到像素级精确。"*
- *"把这个导出的 HTML 转成 React + Tailwind 组件。"*
- *"原型一直在漂移,把它做到高保真。"*
- *"让同一个 Figma 页面在 iOS、Android、桌面上都能跑,且不要把服务逻辑混进 UI。"*

Agent 会确认设计源、写一份落盘的规格、确认范围、从规格文件分层实现、用截图验证——并诚实地暴露剩余的差距,而不是声称"做完了"。

### 什么时候**不**适用

- 后端 / 数据逻辑 / 纯文案工作,或一次性的样式微调。
- "从这个灵感参考里发明一种全新风格"——先把风格设计出来,*然后*再用这个技能去复刻确认后的设计。
- 用户明确说保真度不重要。

---

## 🗂 仓库结构

```
design-spec-first-ui-build/
├── SKILL.md                                  # 主工作流(技能本体)
├── README.md                                 # 英文说明
├── README.zh-CN.md                           # 你正在看的这一份
├── templates/
│   └── design-spec-template.md               # 全量工作的填空式规格模板
└── references/
    ├── visual-fidelity-checklist.md          # 实现后 / 打磨期核对清单
    ├── html-to-component-fidelity.md          # 超高保真 HTML→组件模式
    ├── cross-platform-ui-fidelity.md          # 平台翻译与验证规则
    ├── mobile-native-fidelity.md              # iOS/Android/Flutter/RN 保真规则
    └── qml-desktop-fidelity.md                # Qt/QML 与桌面悬浮窗保真规则
```

---

## 💡 内置的实用 Prompt(随技能附带)

- 从一个源**提取设计规格**,先不写代码。
- 把当前截图与目标**对比**,产出一份按层分类的 diff 列表。
- 只实现确认后的规格,分层修改令牌与组件。

完整文本见 [`SKILL.md`](SKILL.md)。

---

## 🤝 参与贡献

欢迎 Issue 与 PR——尤其是:新的源类型提取配方、框架特定的保真笔记、以及额外的核对清单条目。本技能采用测试优先(RED→GREEN→REFACTOR)的方式编写;如果你收紧了一条规则,附上一句"它防住了什么样的失败"会很受欢迎。

## 📄 许可证

MIT —— 见 [LICENSE](LICENSE)。随便用、随便 fork、随便发布。
