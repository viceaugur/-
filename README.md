# 通义千问 · AI 问答小项目

一个极简的 AI 问答页面：文字输入框 + 发送按钮 + 流式回复展示。
后端用 Node 做代理，隐藏 DashScope（通义千问）的 API Key，避免暴露在前端。

## 结构

```
问答小项目/
├── public/index.html   # 前端页面（原生 HTML/CSS/JS）
├── server.js           # Node 后端代理，流式转发通义千问回复
├── package.json
└── .env                # 你的 API Key（需自己创建，不会提交到 git）
```

## 使用步骤

1. 安装依赖：
   ```bash
   npm install
   ```

2. 配置 API Key：把 `.env.example` 复制为 `.env`，填入你的 Key：
   ```bash
   cp .env.example .env
   ```
   然后编辑 `.env`，把 `DASHSCOPE_API_KEY` 改成你的真实 Key。

3. 启动：
   ```bash
   npm start
   ```

4. 打开浏览器访问 http://localhost:3000

## 说明

- 默认使用 `qwen-plus` 模型，可在 `.env` 里改 `QWEN_MODEL`（如 `qwen-turbo`、`qwen-max`）。
- 前端会保存整段对话历史，实现多轮上下文问答。
- API Key 只存在于后端 `.env`，浏览器端看不到。
