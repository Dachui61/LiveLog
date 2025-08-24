# 个人任务管理系统与轻量级博客/知识库系统

这是一个集成的个人生产力平台，包含任务管理系统和博客/知识库系统。

## 项目结构

- `backend/` - 后端服务（Node.js + Egg.js）
- `web-ui/` - 前端界面（Vue 3 + Element Plus）
- `架构设计文档.md` - 详细的架构设计文档

## 技术栈

### 后端
- Node.js
- Egg.js框架
- PostgreSQL数据库
- Redis缓存
- Elasticsearch搜索引擎
- RabbitMQ消息队列

### 前端
- Vue 3
- Element Plus UI组件库
- Pinia状态管理
- Vue Router路由管理
- Vite构建工具
- qiankun微前端框架

## 快速开始

### 后端服务

```bash
# 进入后端目录
cd backend

# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

### 前端界面

```bash
# 进入前端目录
cd web-ui

# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

## 架构设计

详细的架构设计请参考 [架构设计文档.md](架构设计文档.md)