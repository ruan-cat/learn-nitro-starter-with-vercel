# Nitro v3 学习项目

本仓用于练习 Nitro v3、Neon 与 Drizzle，部署目标为 Vercel 和 Cloudflare Workers。使用 `nitro` 包，Node.js `>=24.24.0`，pnpm 版本以 [package.json](package.json) 的 `packageManager` 为准。

## 接口开发

- [nitro.config.ts](nitro.config.ts) 配置 `serverDir: "server"`、禁用自动导入，并分别设定两种部署环境的兼容日期。构建脚本指定 preset。
- [server/routes/api](server/routes/api/) 使用文件路由，如 `user.get.ts` 对应 `GET /api/user`。从 `nitro/h3` 显式导入 `defineHandler`、`HTTPError` 等。业务接口复用 [server/utils/api.ts](server/utils/api.ts) 的 `defineApiHandler` 或 `defineSimpleHandler`，接口模板见 [use-nitro](.agents/skills/use-nitro/SKILL.md)。
- [tsconfig.json](tsconfig.json) 继承 `nitro/tsconfig`，`@/*` 指向 `src/*`，`server/*` 指向 `server/*`。优先使用现有 [数据库层](server/db/) 和 [共享类型](server/types/)。

## 命令与部署

- `pnpm format` 先跑 `rumdl fmt --no-cache .`（仅 MD089），再跑 `oxfmt --write .`。配置在根目录 `.oxfmtrc.json` 与 `.rumdl.toml`。
- `pnpm dev` 启动本地 8080 端口。需要生成 Nitro 类型时运行 `pnpm exec nitro prepare`，仓库 `pnpm prepare` 还会安装 Git 钩子。
- `pnpm build` 或 `pnpm build:vercel` 使用 `vercel` preset，`pnpm build:cloudflare` 使用 `cloudflare_module`。产物在 `.output/`，`pnpm preview` 运行 `.output/server/index.mjs`。
- [README 的 Vercel 说明](README.md#vercel-云部署说明) 记录当前 Git 集成。推送 `main` 会自动构建和发布生产环境，`pnpm run git:dev-2-main` 也会推送并触发发布。执行前确认授权覆盖目标和操作。
- Cloudflare Worker 名为 `learn-nitro-starter-with-vercel`，启用 Node.js 兼容。获得部署授权后，`pnpm deploy:cloudflare` 用 Wrangler 从 `.output/` 部署。
- 数据库开发见 [Drizzle 与 Neon 教程](docs/tutorials/drizzle-neon/index.md)。`pnpm env:pull` 会把 Vercel 环境变量写入本地 `.env`，凭据不得入库。运行针对远端的数据库写入命令前确认数据库目标与授权。

## Gemini 协作

- 使用 Gemini MCP 或 CLI 时，先要求 Gemini 读 [CLAUDE.md](CLAUDE.md) 和 `.claude/` 内的指导文件，跳过 `.claude/settings.json` 与 `.claude/statusline.sh`。MCP 多轮对话沿用返回的 `SESSION_ID`。
- 授权共享原始需求后，将需求原文和初步思路交给 Gemini，讨论实施方案。编码前只请它返回 unified diff 原型，禁止 Gemini 真实写入仓库或编写复杂后端逻辑。前端实施以原型为设计基点，由当前代理审核并改写。

## 仓内入口

- 已验证的事故用全局 `record-bug-fix-memory` 技能记录。首次记录时在 `docs/incidents/` 创建案例和 README.md 索引，更新根指令需另获授权。
- OpenSpec 使用全局 `openspec` 技能，仓内不复制 `openspec-*`。Markdown 报告放 [docs/reports](docs/reports/)，文件名用 `YYYY-MM-DD-英文短横线名.md`，标题含日期，开头标记 Agent 与模型，日志代码块标记 `log`。
