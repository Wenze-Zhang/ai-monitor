# Hot Monitor · 前端

AI 热点监控工具的前端，基于 **React 19 + Vite 7 + TypeScript + Tailwind CSS 4**。

> 整体项目介绍与快速开始请见仓库根目录的 [README](../README.md)。

## 目录结构

```
src/
├── components/       # 通用组件（筛选排序栏、UI 背景特效等）
├── services/
│   ├── api.ts        # REST API 封装（Axios / fetch）
│   └── socket.ts     # Socket.IO 客户端与订阅逻辑
├── utils/
│   ├── sortHotspots.ts   # 多维排序
│   └── relativeTime.ts   # 相对时间格式化
├── lib/utils.ts      # 类名合并等小工具 (clsx + tailwind-merge)
├── App.tsx           # 主应用入口
└── index.css / App.css
```

## 开发脚本

```bash
npm install          # 安装依赖
npm run dev          # 启动开发服务器 (http://localhost:5173)
npm run build        # 类型检查 + 生产构建
npm run preview      # 预览生产构建
npm run lint         # ESLint
```

后端默认监听 `http://localhost:3001`，API / Socket.IO 地址在 `src/services/` 内配置。
