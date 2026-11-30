# LLM Interview Handbook

大模型 / AI 算法岗面试资料站，纯静态、零依赖、可离线。

**内容**：124 道面试题的自答版 · 37 篇通俗图解 · 4 类面试项目拆解 · 6 篇学习文档（约 11.5 万字）。

仓库：`https://github.com/yu1jie/llm-interview-handbook`
在线访问（开启 Pages 后）：`https://yu1jie.github.io/llm-interview-handbook/`

---

## 目录结构

```
.
├── index.html              门户首页（复刻版式 + 全站入口）
├── notes/
│   ├── index.html          总目录：面试题 / 图解 / 项目 / 学习文档
│   ├── agent.html          Agent 面试题 · 30 题
│   ├── rag.html            RAG 面试题 · 23 题
│   ├── llm.html            大模型工程面试题 · 23 题
│   ├── tools.html          LLM 工具调用面试题 · 22 题
│   ├── langchain.html      LangChain 框架面试题 · 12 题
│   ├── coding.html         AI 编程面试题 · 14 题
│   ├── project.html        面试项目拆解 · 4 类
│   ├── diagram/            图解专栏 · 37 篇
│   │   ├── index.html      三栏入口与体例说明
│   │   ├── agent.html      图解 Agent · 8 篇
│   │   ├── claudecode.html 图解 Claude Code · 25 篇
│   │   └── codex.html      图解 Codex · 4 篇
│   ├── study/              学习文档 · 6 篇
│   │   ├── roadmap.html        AI 算法岗冲刺路线
│   │   ├── yolo-export.html    YOLO 导出六参数
│   │   ├── trt-routes.html     TensorRT 两条路线
│   │   ├── trt-bench.html      TensorRT 基准测试
│   │   ├── detr-ad.html        DETR 与无监督异常检测
│   │   └── prd.html            工业需求调研与 PRD
│   └── assets/
│       ├── style.css       题册与应用页样式
│       └── diagram.css     图解页样式 + SVG 图元类
├── .nojekyll               禁用 GitHub Pages 的 Jekyll 处理
└── README.md
```

## 本地查看

直接双击 `index.html` 即可，无需服务器、无外部请求。全站页面互相使用相对路径跳转，整个目录拷走就能用。

## 部署

**GitHub Pages**：Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`，保存后等 1 分钟。

**Cloudflare Pages / Netlify / Vercel**：连接本仓库，构建命令留空，输出目录填 `/`（仓库根即站点根）。

> 入口必须位于仓库根，否则 Pages 会 404。本仓库已按此结构组织。

## 内容来源与边界

- 题目清单、栏目划分参考 [xiaolinnote.com](https://xiaolinnote.com) 的公开目录，用于界定覆盖范围。
- **答案、图解、项目拆解均为自行整理**；图解中的示意图为手写 SVG，非截图。
- 站内不设付费产品入口；出处链接只保留在页脚一处。
- 技术细节（协议、框架 API、工具版本）迭代较快，涉及版本的内容以对应官方文档为准。
- 面试项目部分按同类项目的通用架构拆解，不代表任何具体项目文档；写进简历前需替换为本人真实经历。

## 技术说明

- 单文件内联样式 + 少量原生 JS，无框架、无构建步骤、无 CDN。
- 深浅色主题记忆在 `localStorage`，跟随 `prefers-color-scheme` 初始化。
- 题册页左侧目录自动生成，滚动高亮；图表支持浏览器打印为 PDF。
