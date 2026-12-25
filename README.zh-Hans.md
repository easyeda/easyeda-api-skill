[English](./README.md) | [简体中文](#)

# EasyEDA API Skill

面向嘉立创EDA专业版**扩展开发者**的技能包（Skill），适用于 Claude Code、OpenCode、QwenCode 等所有支持 [Agent Skills](https://agentskills.io/) 标准的 AI 编程工具。

主要用途：让 AI 辅助编写和核对扩展代码、快速查询 API、以及在浏览器里查阅完整 API 参考。本包提供 API 参考、类型信息和扩展开发文档，AI 用它完成接口查询、扩展代码编写与签名核对。
如果用户准备自行分析或修改嘉立创EDA文档源码，而不是通过 API 操作，文档源码格式说明已拆分到独立仓库：https://github.com/easyeda/easyeda-format-skill（本包仅在 `format/README.md` 提供指引）。

> **Run API Gateway 现在已经自带完整能力**：最新版 `run-api-gateway` 扩展自带 MCP/HTTP 服务、启动脚本和 SKILL，本技能包不再包含桥接服务，也不需要与扩展协同——要操作嘉立创EDA，直接在扩展商城里安装最新版扩展即可。

- 📚 **结构化 API 文档** — 自动从参考文档生成分层索引，便于 AI 快速查阅
- 🛠️ **扩展开发指南** — 扩展结构、运行时约束、多语言与打包
- 🌐 **在线 API 文档站** — 可直接在浏览器里查阅完整 API 参考：https://easyeda.github.io/easyeda-api-skill/
- 🧾 **文档源码格式指引** — 指向独立的格式规范仓库，格式文档正文不再随包附带
- 🤖 **SKILL.md** — 完整的技能指导文件

## 安装（推荐）

每个版本都会在 GitHub Releases 发布可直接使用的安装包 —— **推荐直接下载，不用 clone 本仓库**。压缩包里已经包含构建好的 API 文档，不需要再构建。

1. 下载最新安装包（该链接始终指向最新版本）：
   https://github.com/easyeda/easyeda-api-skill/releases/latest/download/easyeda-api-skill.zip
2. 解压后把 `easyeda-api/` 整个目录放进 AI 编程工具的 skills 目录 —— Claude Code 是 `~/.claude/skills/easyeda-api/`。

**版本说明：** `v2.x` 是面向扩展开发者的版本线 —— 不再包含桥接服务，实时操作由 `run-api-gateway` 扩展自己提供；`v1.x` 是旧版本线，仍包含桥接服务和旧的启动流程，仅在需要兼容旧用法时使用。

**需要旧版本？** 打开 [Releases 页面](https://github.com/easyeda/easyeda-api-skill/releases)，选择需要的版本（tag 为 `v<版本号>`，`v1.x` 即包含桥接的旧版安装包），在其 Assets 中下载 `easyeda-api-skill.zip` 即可。

就这两步 —— 技能包没有运行时依赖，不需要执行 `npm install`。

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

## 一键打包

```bash
npm run pack
```

这会执行以下步骤：
1. 构建 API 文档（`docs/`）
2. 将 SKILL.md、文档、指南打包到 `dist/easyeda-api/`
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
  scripts/
    build-docs.mjs      # 文档构建脚本
    pack.mjs            # 打包脚本
    github-release.mjs  # GitHub Release 脚本
  dist/                 # 打包输出（gitignore）
    easyeda-api/        # 可发布的 skill 目录
    easyeda-api-skill.zip  # zip 包（GitHub Release 资产）
```
