[English](./README.md) | [简体中文](#)

# EasyEDA API Skill

供 AI 编程工具（Claude Code、OpenCode、QwenCode 等所有支持 [Agent Skills](https://agentskills.io/) 标准的工具）使用的 EasyEDA Pro API 技能包（Skill）。

这个 SKILL 不仅支持 AI 在线调试嘉立创EDA，也支持辅助开发嘉立创EDA扩展。
在开发嘉立创EDA扩展时，AI 可以使用本 SKILL 提供的扩展开发相关文档、API 参考、类型信息、调用示例以及桥接调试能力，帮助完成接口查询、代码编写与联调验证。
如果用户准备自行分析或修改嘉立创EDA文档源码，而不是通过 API 操作，文档源码格式说明已拆分到独立仓库：https://github.com/easyeda/easyeda-format-skill（本包仅在 `format/README.md` 提供指引）。

- 📚 **结构化 API 文档** — 自动从参考文档生成分层索引，便于 AI 快速查阅
- 🌐 **在线 API 文档站** — 可直接在浏览器里查阅完整 API 参考：https://easyeda.github.io/easyeda-api-skill/
- 🧾 **文档源码格式指引** — 指向独立的格式规范仓库，格式文档正文不再随包附带
- 🔌 **WebSocket Bridge** — Node.js 服务端，桥接 AI 和 EasyEDA 客户端
- 🤖 **SKILL.md** — 完整的技能指导文件

## 安装（推荐）

每个版本都会在 GitHub Releases 发布可直接使用的安装包 —— **推荐直接下载，不用 clone 本仓库**。压缩包里已经包含构建好的 API 文档和桥接服务，不需要再构建。

1. 下载最新安装包（该链接始终指向最新版本）：
   https://github.com/easyeda/easyeda-api-skill/releases/latest/download/easyeda-api-skill.zip
2. 解压后把 `easyeda-api/` 整个目录放进 AI 编程工具的 skills 目录 —— Claude Code 是 `~/.claude/skills/easyeda-api/`。
3. 安装运行时依赖（压缩包不带 `node_modules`）：

   ```bash
   cd <你的 skills 目录>/easyeda-api
   npm install
   ```

4. 按下面第 4 步在嘉立创EDA中安装 `run-api-gateway.eext` 扩展。

之后 AI 工具会自己按 `SKILL.md` 走：需要时安装依赖、后台启动桥接服务。想手动启动的话，在 `easyeda-api/` 里执行 `npm run server`。HTTP 接口见下面第 5 步。

## 快速开始（从源码构建）

只有要改动 skill 本身才需要；已经装了上面的安装包就跳过本节。

### 1. 安装依赖

```bash
npm install
```

### 2. 构建 API 文档

```bash
npm run build:docs
```

这会从 `reference/` 目录读取原始 API 文档，生成结构化文档到 `docs/` 目录。

### 3. 启动 WebSocket Bridge 服务器

```bash
npm run server
```

服务器自动在端口范围 `49620-49629` 中选择可用端口启动，等待 EasyEDA 客户端连接。

### 4. EasyEDA 端连接

在嘉立创EDA中安装 `run-api-gateway.eext` 扩展，下载地址：

- https://jlc-ext.com/item/oshwhub/run-api-gateway

扩展加载后会自动连接到 Bridge 服务器（自动扫描端口范围，验证握手后连接）。

### 5. 使用 AI 编程工具

AI 编程工具（Claude Code、OpenCode、QwenCode 等）会自动读取 `SKILL.md` 获取技能指导，通过 HTTP API 向 EDA 发送代码：

```bash
# 检查 EDA 连接状态（端口自动发现，此处假设服务在 49620）
curl http://localhost:49620/health

# 执行 EDA 代码
curl -X POST http://localhost:49620/execute \
  -H "Content-Type: application/json" \
  -d '{"code": "return await eda.dmt_Project.getCurrentProjectInfo();"}'
```

## 一键打包

```bash
npm run pack
```

这会执行以下步骤：
1. 构建 API 文档（`docs/`）
2. 将 SKILL.md、文档、服务器打包到 `dist/easyeda-api/`
3. 生成 `dist/easyeda-api-skill.zip` 用于上传

如果文档已构建好，可跳过构建步骤：

```bash
npm run pack:fast
```

### 发布到 ClawHub

```bash
npx clawhub@latest publish dist/easyeda-api/
```

或上传 zip 文件到 https://clawhub.ai/upload

## 架构

```
┌──────────────┐   HTTP/WS     ┌────────────────┐   WebSocket   ┌──────────┐
│   AI Agent   │ ◄───────────► │ Bridge Server  │ ◄───────────► │  EasyEDA │
│ (Skill Tool) │  Port Range   │   (Node.js)    │  Port Range   │ (Client) │
└──────────────┘  49620-49629  └────────────────┘  49620-49629  └──────────┘
```

## 通信协议

| 消息类型 | 方向 | 说明 |
|----------|------|------|
| `execute` | AI → EDA | 执行 JS 代码 |
| `result` | EDA → AI | 返回执行结果 |
| `error` | EDA → AI | 返回执行错误 |
| `handshake` | Server → Client | 连接验证（含 `service: "easyeda-bridge"`） |
| `ping/pong` | 双向 | 心跳检测 |

## 目录结构

```
easyeda-api-skill/
  SKILL.md              # AgentSkills 标准技能定义
  AGENTS.md              # Agent 提示指南
  package.json          # 项目配置
  reference/            # 原始 API 参考文档，英文（gitignore）
  docs/                 # 构建后的结构化文档，英文（gitignore）
  format/               # 外部格式规范仓库的指引（仅 README.md）
  guide/                # API 开发指南（人工撰写）
  user-guide/           # 用户指南（人工撰写）
  server/index.mjs      # WebSocket Bridge 服务器
  scripts/
    build-docs.mjs      # 文档构建脚本
    pack.mjs            # 打包脚本
    github-release.mjs  # GitHub Release 脚本
  dist/                 # 打包输出（gitignore）
    easyeda-api/        # 可发布的 skill 目录
    easyeda-api-skill.zip  # zip 包（GitHub Release 资产）
```
