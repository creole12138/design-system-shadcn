# 设计规范（来自 creole12138/design-system-shadcn）

- 界面用 shadcn/ui 组件。需要组件时先用 `npx shadcn@latest search` 或 `docs` 查，有就用 `npx shadcn@latest add` 安装，不要从头手写。
- 外观只通过 CSS 变量调整，不要在组件里写死颜色值。
- 颜色用语义名：
  - 主按钮、重要操作：`bg-primary text-primary-foreground`（黑色）
  - 品牌强调、进行中、高亮：`bg-brand text-brand-foreground`（薄荷绿），少量使用
  - 悬停、选中背景：`bg-accent`
  - 成功 / 警告 / 错误：`success` / `warning` / `destructive`
- 圆角跟随 `--radius`（1rem），卡片和弹窗用较大圆角，整体风格通透、克制，留白充足。
- 文案简洁直接，中文界面优先。
- 主题或组件需要更新时，运行 `npx shadcn@latest add creole12138/design-system-shadcn/base --overwrite`。

## 排版

- 首屏内容从页面顶部自然往下排，不要用 `min-h-screen` 配垂直居中把内容硬撑到屏幕中间，顶部不要留大块空白。
- 弹窗（Dialog）底部按钮放在 `DialogFooter` 里，靠右对齐，左右边距和弹窗正文一致；主操作用 `primary`，取消或关闭用 `outline` / `ghost`。
- 卡片、弹窗内部的标题、正文、按钮共用同一套内边距，不要各自缩进。
