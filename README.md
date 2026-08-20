# Civil-LLM

土木工程 / 交通基础设施分板块智能助手（单文件版） · Discipline-based AI assistant for civil & transport infrastructure engineering (single-file app).

**在线体验（启用 GitHub Pages 后）**：`https://<你的用户名>.github.io/<仓库名>/`

## 功能 Features

- 两级结构：8 类项目类型（房建/公路/铁路/城轨/市政/机场/港航/水利）→ 24 个专业/通用板块
- 接入任意 OpenAI 兼容 API（DeepSeek / 通义千问 / Kimi / 智谱 GLM / 私有网关）即可真实问答，流式输出
- 回答自动附规范条文引用卡片（强条标注）与图表（对比柱状图 / 占比图 / 限值核查表）
- 板块自建知识库（本地迷你 RAG）：粘贴规范条文，提问时自动检索注入上下文
- 中英双语界面、深/浅色主题、多轮对话、对话导出 Markdown、停止生成、移动端适配

## 使用 Usage

直接用浏览器打开 `index.html`（或访问 GitHub Pages 地址）→ 左下角「⚙️ 接入模型 API」填入 Base URL / API Key / 模型名 → 任意板块提问。

**隐私**：纯前端单文件应用，无任何后端。API Key、知识库条目、语言与主题偏好全部只保存在访问者本机浏览器（localStorage），请求直连所填服务商。

## 免责声明 Disclaimer

回答由 AI 生成，仅供参考。工程设计、计价与安全决策请以现行有效规范及正式文件为准。演示数据（文档数、命中率等）为占位示意。

## License

MIT
