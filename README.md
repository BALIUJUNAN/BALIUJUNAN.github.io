# BALIUJUNAN's Blog

> 一个用于记录技术实践、项目复盘和个人思考的轻量级个人站点。

## 技术栈

- **框架**: [Astro](https://astro.build)
- **部署**: [GitHub Pages](https://pages.github.com/) + GitHub Actions
- **内容**: Markdown / MDX
- **样式**: 自定义 CSS（极简风格）

## 本地开发

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建
npm run build

# 预览构建结果
npm run preview
```

## 项目结构

```
├── src/
│   ├── content/
│   │   ├── posts/          # 博客文章
│   │   └── projects/       # 项目展示
│   ├── layouts/            # 页面布局
│   ├── pages/              # 路由页面
│   ├── components/         # 可复用组件
│   └── styles/             # 全局样式
├── public/
│   ├── images/             # 静态图片
│   └── favicon.svg         # 网站图标
├── .github/workflows/      # CI/CD
├── astro.config.mjs        # Astro 配置
└── package.json
```

## 写文章

在 `src/content/posts/` 下创建 `.md` 或 `.mdx` 文件：

```yaml
---
title: "文章标题"
description: "文章摘要"
pubDate: 2026-06-15
category: "技术笔记"
tags: ["JavaScript", "Node.js"]
---

正文内容...
```

## 添加项目

在 `src/content/projects/` 下创建 `.md` 或 `.mdx` 文件：

```yaml
---
title: "项目名"
description: "一句话说明"
techStack: ["TypeScript", "React"]
status: "active"       # active | completed | maintaining
github: "https://github.com/..."
demo: "https://..."
featured: true
sortOrder: 1
---

项目详细说明...
```

## License

MIT