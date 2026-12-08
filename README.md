[English](#) | [简体中文](./README.zh-Hans.md)

# EasyEDA API Skill

An EasyEDA Pro API skill package for AI coding tools such as Claude Code, OpenCode, QwenCode, and any other tool that supports the [Agent Skills](https://agentskills.io/) standard.

This skill supports both online debugging of EasyEDA Pro through AI and extension development for EasyEDA Pro.
When developing EasyEDA extensions, AI can use the extension-development documentation, API references, type information, usage examples, and bridge debugging capabilities provided by this skill to help with API lookup, code generation, and integration debugging.
If you want to analyze or modify EasyEDA document source files directly instead of operating through the API, the source file format specifications live in a separate repository: https://github.com/easyeda/easyeda-format-skill (this package only ships a pointer at `format/README.md`).

- 📚 **Structured API documentation** — Automatically builds hierarchical indexes from reference docs for fast AI lookup
- 🌐 **Online API docs** — Browse the full API reference in the browser: https://easyeda.github.io/easyeda-api-skill/
- 🧾 **Document source format pointer** — Points to the separate format specifications repository; the format documents themselves are no longer bundled
- 🔌 **WebSocket Bridge** — A Node.js server that bridges AI tools and the EasyEDA client
- 🤖 **SKILL.md** — A complete skill instruction file

## Install (recommended)

Every version is published as a ready-to-use package on GitHub Releases — **download it instead of cloning this repository**. The archive already contains the built API documentation and the bridge server, so there is nothing to build.

1. Download the latest package (this link always points to the newest release):
   https://github.com/easyeda/easyeda-api-skill/releases/latest/download/easyeda-api-skill.zip
2. Unzip it and put the `easyeda-api/` folder into your AI coding tool's skills directory — for Claude Code that is `~/.claude/skills/easyeda-api/`.
3. Install the runtime dependency (the archive ships without `node_modules`):

   ```bash
   cd <your skills dir>/easyeda-api
   npm install
   ```

4. Install the `run-api-gateway.eext` extension in EasyEDA as described in step 4 below.

After that the AI tool follows `SKILL.md` on its own: it installs dependencies when needed and starts the bridge server in the background. To start the server yourself, run `npm run server` inside `easyeda-api/`. The HTTP API is described in step 5 below.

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

### 3. Start the WebSocket Bridge server

```bash
npm run server
```

The server automatically chooses an available port in the `49620-49629` range and waits for the EasyEDA client to connect.

### 4. Connect from EasyEDA

Install the `run-api-gateway.eext` extension in EasyEDA. Download:

- https://jlcext.com/item/oshwhub-official/run-api-gateway

After the extension is loaded, it connects to the Bridge server automatically by scanning the port range and verifying the handshake.

### 5. Use from an AI coding tool

AI coding tools such as Claude Code, OpenCode, and QwenCode automatically read `SKILL.md` for instructions, then use the HTTP API to send code to EasyEDA:

```bash
# Check EasyEDA connection status (assuming the service is on port 49620)
curl http://localhost:49620/health

# Execute EasyEDA code
curl -X POST http://localhost:49620/execute \
  -H "Content-Type: application/json" \
  -d '{"code": "return await eda.dmt_Project.getCurrentProjectInfo();"}'
```

## One-Command Packaging

```bash
npm run pack
```

This performs the following steps:
1. Build API documentation (`docs/`)
2. Package `SKILL.md`, documentation, and the server into `dist/easyeda-api/`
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

## Architecture

```
┌──────────────┐   HTTP/WS     ┌────────────────┐   WebSocket   ┌──────────┐
│   AI Agent   │ ◄───────────► │ Bridge Server  │ ◄───────────► │  EasyEDA │
│ (Skill Tool) │  Port Range   │   (Node.js)    │  Port Range   │ (Client) │
└──────────────┘  49620-49629  └────────────────┘  49620-49629  └──────────┘
```

## Communication Protocol

| Message Type | Direction | Description |
|--------------|-----------|-------------|
| `execute` | AI → EDA | Execute JavaScript code |
| `result` | EDA → AI | Return execution result |
| `error` | EDA → AI | Return execution error |
| `handshake` | Server → Client | Connection verification (includes `service: "easyeda-bridge"`) |
| `ping/pong` | Bidirectional | Heartbeat |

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
  server/index.mjs      # WebSocket Bridge server
  scripts/
    build-docs.mjs      # Documentation build script
    pack.mjs            # Packaging script
    github-release.mjs  # GitHub Release script
  dist/                 # Packaging output (gitignored)
    easyeda-api/        # Publishable skill directory
    easyeda-api-skill.zip  # Zip archive (GitHub Release asset)
```