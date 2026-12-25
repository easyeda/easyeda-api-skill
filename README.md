[English](#) | [简体中文](./README.zh-Hans.md)

# EasyEDA API Skill

An EasyEDA Pro extension-development skill package for AI coding tools such as Claude Code, OpenCode, QwenCode, and any other tool that supports the [Agent Skills](https://agentskills.io/) standard.

Built for **extension developers**: let AI help you write and check EasyEDA Pro extension code, look up the API reference quickly, and browse the same reference online. This skill provides the API reference, type information and extension-development documentation; AI agents use it to look up APIs, write extension code, and check statements against the real signatures.
If you want to analyze or modify EasyEDA document source files directly instead of operating through the API, the source file format specifications live in a separate repository: https://github.com/easyeda/easyeda-format-skill (this package only ships a pointer at `format/README.md`).

> **Run API Gateway is self-contained now.** The latest `run-api-gateway` extension ships its own MCP/HTTP server, startup script and SKILL. This package no longer contains a bridge server and does not need to work together with the extension — to operate EasyEDA, just install the latest version of the extension from the extension marketplace.

- 📚 **Structured API documentation** — Automatically builds hierarchical indexes from reference docs for fast AI lookup
- 🛠️ **Extension-development guides** — Extension structure, runtime constraints, i18n and packaging
- 🌐 **Online API docs** — Browse the full API reference in the browser: https://easyeda.github.io/easyeda-api-skill/
- 🧾 **Document source format pointer** — Points to the separate format specifications repository; the format documents themselves are no longer bundled
- 🤖 **SKILL.md** — A complete skill instruction file

## Install (recommended)

Every version is published as a ready-to-use package on GitHub Releases — **download it instead of cloning this repository**. The archive already contains the built API documentation, so there is nothing to build.

1. Download the latest package (this link always points to the newest release):
   https://github.com/easyeda/easyeda-api-skill/releases/latest/download/easyeda-api-skill.zip
2. Unzip it and put the `easyeda-api/` folder into your AI coding tool's skills directory — for Claude Code that is `~/.claude/skills/easyeda-api/`.

**Version note:** `v2.x` is the developer-focused release line — it no longer includes a bridge server; live operation is handled by the `run-api-gateway` extension itself. `v1.x` is the legacy line that still bundled the bridge server and the old startup flow — use it only if you need that old setup.

**Need an older version?** Open the [Releases page](https://github.com/easyeda/easyeda-api-skill/releases), pick the version you need (tags are `v<version>`; `v1.x` tags are the legacy bridge-included packages), and download `easyeda-api-skill.zip` from its Assets.

That's all — the package has no runtime dependencies, so there is no `npm install` step.

## Quick Start (build from source)

Only needed when you want to modify the skill itself — if you installed the release package above, skip this section.

### 1. Install dependencies

```bash
npm install
```

### 2. Build API documentation

```bash
npm run build:docs
```

This reads the raw API documentation from the `reference/` directory and generates structured docs into the `docs/` directory.

## One-Command Packaging

```bash
npm run pack
```

This performs the following steps:
1. Build API documentation (`docs/`)
2. Package `SKILL.md`, documentation, and the guides into `dist/easyeda-api/`
3. Generate `dist/easyeda-api-skill.zip` for upload

If the documentation has already been built, you can skip that step:

```bash
npm run pack:fast
```

### Publish to ClawHub

```bash
npx clawhub@latest publish dist/easyeda-api/
```

Or upload the zip file at https://clawhub.ai/upload

## Directory Structure

```text
easyeda-api-skill/
  SKILL.md              # AgentSkills standard skill definition
  AGENTS.md             # Agent prompt guide
  package.json          # Project configuration
  reference/            # Raw API reference docs, English (gitignored)
  docs/                 # Built structured docs, English (gitignored)
  format/               # Pointer to the external source format specs (README.md only)
  guide/                # API development guides
  user-guide/           # User guides
  scripts/
    build-docs.mjs      # Documentation build script
    pack.mjs            # Packaging script
    github-release.mjs  # GitHub Release script
  dist/                 # Packaging output (gitignored)
    easyeda-api/        # Publishable skill directory
    easyeda-api-skill.zip  # Zip archive (GitHub Release asset)
```
