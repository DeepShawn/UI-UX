---
name: ui-ux-toolkit
description: 为界面设计与前端开发选择配套工具：设计规范、配色字体、原型与组件库、微交互动效、高频控件、预览与浏览器验收。当用户要做页面视觉设计、搭建界面规范、选组件库或动效库、做看板/图表/通知/悬浮菜单、或要验收页面排版与交互时使用。Use when designing UI, choosing design-system skills, component libraries, motion libraries, or verifying layouts in the browser.
---

# UI/UX 工具包

这份 Skill 把 README 中整理的 17 个工具按用途归为四组。先判断任务属于哪一组，再只启用需要的工具，避免为一个小改动引入整套依赖。

## 1. 审美与设计规范

在动手写页面前，先确定视觉方向。

| 工具 | 何时用 | 仓库 |
| --- | --- | --- |
| UI UX Pro Max | 从零定义一套配色、字体和界面规范，并按行业和产品风格生成 | github.com/nextlevelbuild/ui-ux-pro-max-skill |
| Taste Skill | 页面要有商业产品的质感，避免模板感；约束版式、字体和配图选择 | github.com/Leonxlnx/taste-skill |
| Impeccable | 已有页面需要审美评审和精修；内置 62 条质量检查规则 | github.com/pbakaus/impeccable |
| Emil Kowalski Skills | 需要选对微交互曲线与时长，尤其是按钮、弹出层、过渡 | github.com/emilkowalski/skill |

建议顺序：UI UX Pro Max 定规范 → Taste Skill 控版式 → Impeccable 做收尾评审。

## 2. 原型、样式与基础组件

- **Penpot**：开源原型工具，需要可导出代码和设计变量时使用。
- **shadcn/ui**：组件源码直接拷进项目后修改。优先用于 React 项目的基础控件。
- **Tailwind CSS**：用类名控制布局、间距和响应式。新项目的样式默认方案。
- **Radix UI**：无样式的交互原语（弹窗、下拉、键盘导航）。需要自定义外观又不想重写无障碍逻辑时使用。
- **Lucide**：统一风格的线性图标，与 shadcn/ui 搭配最顺手。

## 3. 微交互、动效与高频控件

- **Motion**：弹簧动画、布局过渡、滚动动画。React 项目的主力动效库。
- **Magic UI**：带光效的展示组件，适合首屏与展示卡片。注意不要在后台页面大量使用。
- **Floating UI**：气泡、悬浮菜单、下拉定位。只要元素可能越界，就用它定位。
- **Sonner**：轻提示通知。替代自写 toast。
- **dnd kit**：看板排序、列表拖拽。需要键盘可达的拖拽时优先选它。
- **Recharts**：后台与数据页的交互图表。配色和坐标轴遵循 dataviz 规范。

## 4. 预览与浏览器验收

- **Storybook**：把组件独立成故事，逐个检查各种状态（默认、加载、空、错误、禁用）。
- **Playwright**：在真实浏览器中打开页面、截图、跑交互。交付前至少验收：桌面与手机宽度下无横向滚动、键盘可操作、浅色与深色模式对比度正常。

## 工作流

1. 明确任务范围，判断属于哪几组。
2. 若是新视觉，先走第 1 组定规范；若是已有页面，直接走 Impeccable 评审。
3. 选组件与样式（第 2 组），交互与动效（第 3 组）只引入真正需要的库。
4. 用 Storybook 检查组件状态，用 Playwright 截图验收。
5. 在最终说明中列出用了哪些工具，以及哪些检查尚未运行。

## 注意事项

- 仓库链接来自 README，使用前应确认仍然有效。
- 不要为了“完整”而同时引入多个功能重叠的库（例如两个通知库、两个动效库）。
- 涉及中文排版时，检查字体回退和标点挤压，这些通用工具通常不会自动处理。
