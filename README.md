# TaskFlow Bloom

花园主题任务管理应用，基于纯静态 HTML/CSS/JS 构建。

## 本地预览

直接在浏览器中打开 `index.html`，或用任意静态服务器：

```bash
# 使用 Python
python3 -m http.server 3000

# 使用 Node.js npx serve
npx serve .
```

访问 http://localhost:3000

## 部署到 Vercel

**方式一：Vercel CLI（推荐）**

```bash
# 安装 Vercel CLI
npm i -g vercel

# 在 taskflow4 目录下执行
cd taskflow4
vercel

# 生产部署
vercel --prod
```

**方式二：GitHub 导入**

1. 将 `taskflow4` 目录推送到 GitHub 仓库
2. 访问 https://vercel.com/new
3. 导入该仓库
4. Framework Preset 选 **Other**，根目录保持默认
5. 点击 Deploy

## 项目结构

```
taskflow4/
├── index.html    # 应用主文件（含全部 CSS/JS）
├── vercel.json   # Vercel 部署配置
└── README.md     # 本文件
```

## 功能说明

- 任务创建、拆解、优先级管理
- AI 辅助任务拆解（需配置 DeepSeek API Key）
- 一键执行：逐步 AI 生成执行结果并汇总报告
- 专注计时（番茄钟）
- 执行结果复制 / 下载（HTML & Markdown）
- 全部数据本地 localStorage 持久化，无需后端
