# PersonalHomepage - AI Agent 协作规范

## 项目概述

算法基础课程大作业：使用 AI Agent 辅助搭建个人主页与技术博客。
- **技术栈**：纯 HTML + CSS + JavaScript（无框架依赖）
- **部署方式**：静态页面，可直接托管或本地预览

## 项目结构

```
PersonalHomepage/
├── index.html              # 个人主页（首页）
├── blog/
│   ├── index.html          # 博客列表页
│   └── posts/
│       └── first-post.html # 第一篇技术博客
├── css/
│   ├── style.css           # 全局样式 & 主页样式
│   ├── blog.css            # 博客列表页样式
│   └── post.css            # 博客文章页样式
├── js/
│   └── main.js             # 全局交互逻辑
├── assets/
│   └── images/             # 图片资源
├── AGENTS.md               # 本规范文档
└── README.md               # 作业要求说明
```

## 页面规范

### 首页 (index.html)
- Hero 区：个人基本信息、头像/昵称
- About 区：学习方向、技术兴趣、研究方向简介
- 内容分区：项目展示 / 开源作品 / 论文 等（至少一个）
- 博客入口：可跳转到博客列表页

### 博客列表页 (blog/index.html)
- 展示所有博客条目（标题、摘要、日期）
- 点击可跳转至具体博文

### 博客文章页 (blog/posts/first-post.html)
- 第一篇技术博客内容（主题待定）

## 编码规范

### HTML
- 使用语义化标签：`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`
- 所有页面设置 `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- 设置 `lang="zh-CN"`

### CSS
- 移动优先的响应式设计
- 使用 Flexbox / Grid 布局
- 使用 CSS 自定义属性管理颜色和间距
- 字体栈：`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji"`

### JavaScript
- ES6+ 语法（const/let、箭头函数、模板字符串）
- 纯原生 JS，不引入任何库或框架
- 代码放在 `</body>` 前，避免阻塞渲染

## 设计风格

- **整体风格**：简洁现代、学术感与个人特色结合
- **配色方案**：以深色/浅色中性色为主，搭配 1-2 个强调色；使用浅色背景
- **布局**：单栏为主，最大宽度约 1200px，居中显示
- **响应式断点**：
  - Mobile: < 768px
  - Tablet: 768px - 1024px
  - Desktop: > 1024px

## Git 提交规范

- feat: 新功能（如新增页面区块）
- fix: 修复问题
- style: 样式调整
- docs: 文档变更
- refactor: 重构

## 注意事项

- 所有链接在提交前必须验证可正常跳转
- 页面需在主流浏览器（Chrome/Firefox/Safari/Edge）中正常显示
- AI 生成的代码和文字必须人工审核修改
- 博客内容体现个人思考，AI 仅辅助润色
