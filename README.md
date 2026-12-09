# design-system-shadcn

Qiulin 的个人设计系统：一套 shadcn/ui 主题加常用组件，新项目一条命令接入。
这个仓库本身就是 shadcn registry（根目录的 `registry.json`），不需要构建或托管。

## 风格

浅色通透背景、黑色主按钮、薄荷绿强调色、大圆角，含深色模式。

| 用途 | 变量 | 浅色 | 深色 |
|---|---|---|---|
| 页面背景 | `background` | #eceff1 | #0d0e0f |
| 卡片 / 弹层 | `card` `popover` | #ffffff | #1c1e20 |
| 主按钮、重要操作 | `primary` | #141516 | #eef0f2 |
| 品牌强调（少量使用） | `brand` | #74d7c4 | #74d7c4 |
| 悬停、选中背景 | `accent` | #dff4ef | #183330 |
| 次要文字 | `muted-foreground` | #6b7177 | #8d9399 |
| 边框 | `border` | #dde1e4 | #2a2c2f |
| 成功 / 警告 / 错误 | `success` `warning` `destructive` | #2aa592 / #b7791f / #d65f54 | #74d7c4 / #e0a948 / #ef8a7c |
| 圆角 | `radius` | 1rem | |
| 字体 | `font-sans` | Noto Sans SC，回退到苹方、微软雅黑 | |

## 可以安装的项目

| 名字 | 内容 |
|---|---|
| `theme` | 只装主题（颜色、圆角、字体） |
| `base` | 主题 + 常用组件：button、card、input、label、textarea、select、dialog、tabs、badge、table、dropdown-menu、separator、sonner |
| `rules` | 在项目根目录写入 `AGENTS.md` 和 `CLAUDE.md`，告诉 Claude Code / Codex 怎么用这套设计 |

## 新项目怎么用

```bash
# 1. 新建一个 Vite + React + Tailwind + shadcn 项目
npx shadcn@latest init -t vite

# 2. 装上主题和常用组件，再写入项目规则
npx shadcn@latest add creole12138/design-system-shadcn/base creole12138/design-system-shadcn/rules
```

已有的 shadcn 项目直接运行第 2 步。只想换配色：`npx shadcn@latest add creole12138/design-system-shadcn/theme`。

想锁定版本，在地址后面加 `#标签` 或 `#提交`，例如 `creole12138/design-system-shadcn/base#v1`。

## 修改设计

1. 改 `registry.json` 里 `theme` 和 `base` 两项的 `cssVars`（两处保持一致）。
2. 运行 `npx shadcn@latest registry validate` 检查格式，提交推送。
3. 已有项目要更新：`npx shadcn@latest add creole12138/design-system-shadcn/base --overwrite`。

字体想用网络字体（Noto Sans SC），在项目的 `index.html` 里加 Google Fonts 的链接；不加也会回退到系统字体。
