# Hermes 技能（由 Muse 技能改写）

这 10 个技能里，9 个是从 Muse / Hatch 技能快照（本仓库 `opt/hatch/skills/`，68 个技能）里挑出来、按 Hermes 的做法改写过的，另 1 个（网页看板）是原创做法。它们不是官方 Hermes 技能，也不是把 Muse 的技能原样复制过来——Muse 的技能依赖 Muse 自己的运行时工具和后端，照搬到 Hermes 上跑不起来。改写的那 9 份都已经把 Muse 专用的部分换成了 Hermes 的文件操作和工具；看板那份从一开始就是按 Hermes 的做法写的。

## 改了哪 10 个

| Muse 原版 | Hermes 版 | 给 Hermes 的能力 |
|---|---|---|
| `opt/hatch/skills/goals/SKILL.md` | `productivity/goals/SKILL.md` | 自己追踪任务：建目标、记承诺、跟进进度、到期检查是否完成或延期 |
| `opt/hatch/skills/self-awareness/SKILL.md` | `memory/self-awareness/SKILL.md` | 长时记忆的读口：根据实际文件回答自己是谁、会什么、记得什么、做过什么 |
| `opt/hatch/skills/forget/SKILL.md` | `memory/forget/SKILL.md` | 长时记忆的删改口：先计划、再确认、再执行、最后复核，不复述被忘掉的内容 |
| `opt/hatch/skills/artifacts/markdown/SKILL.md` | `artifacts/markdown/SKILL.md` | 自己保存文件：写 Markdown 交付物，交付前全文回读 |
| `opt/hatch/skills/artifacts/document/SKILL.md` | `artifacts/document/SKILL.md` | 自己保存文件：用 python-docx 生成器写 Word 文档，生成器留在 `.src/` 当可编辑源 |
| `opt/hatch/skills/artifacts/testing/SKILL.md` | `artifacts/testing/SKILL.md` | 交付前验收：重新渲染、逐页看、扫占位符，3 次修不好就停下来问人 |
| `opt/hatch/skills/skill-creator/SKILL.md` | `productivity/skill-creator/SKILL.md` | 自我成长：自己写新技能，触发条件写清楚、主文件只留操作核心 |
| `opt/hatch/skills/wide-research/SKILL.md` | `research/wide-research/SKILL.md` | 并行研究：父代理直接分批分发、统一输出契约、报告覆盖率与失败项 |
| `opt/hatch/skills/muse_db/SKILL.md` | `diagnostics/hermes-db/SKILL.md` | 只读诊断：只读查 Hermes 自己的 state.db、会话与执行记录，绝不写库 |
| —（原创，做法取自 Muse 的看板） | `artifacts/dashboard/SKILL.md` | 自己做网页：从真实台账取数，生成自包含 HTML 看板，端口访问或嵌进网站 |

没有搬连接器那堆技能（gmail、google-drive、notion 等）。它们依赖 Muse 的 CLI / MCP 和 OAuth，复制过来也跑不起来。

## 安装

Hermes 技能不需要注册或构建，写好文件就能用。`$HERMES_HOME` 从环境变量取，没有设置时默认是 `~/.hermes`，不要写死路径。

```bash
cp -r hermes-skills/* "$HERMES_HOME/skills/"
hermes skills list
```

`hermes skills list` 里能看到这 10 个就装好了，不需要重启。

## 共用约定（10 个技能都按同一套来）

- **记忆**：`$HERMES_HOME/MEMORY.md` 是整理过的长期记忆，没有就新建；`$HERMES_HOME/memories/<YYYY-MM-DD>.md` 是每日笔记；`$HERMES_HOME/memory/people/<名字>.md` 和 `$HERMES_HOME/memory/groups/<名字>.md` 只记用户亲口说过的人和群。
- **目标/任务**：`$HERMES_HOME/tasks/goals.json` 是唯一事实来源，是一个 JSON 数组，每条有 `id`、`title`、`category`、`status`、`created`、`updated`、`notes`。状态只能是 `active`、`paused`、`completed`、`cancelled`。回答目标问题前先用 `read_file` 读它，改它用 `write_file` 或 `patch`。聊天里的待办清单不是目标记录。
- **交付物**：在项目里就用当前工作区根目录，否则用 `$HERMES_HOME/deliverables/`。交付物放在 `<根目录>/deliverables/<slug>/<文件>`。没有回读验证过的文件，不要声称已经交付；返回时给绝对路径。
- **密钥**：只放在 `$HERMES_HOME/.env` 里，绝不写进技能文件、绝不进 git、绝不在聊天里贴出来。`$HERMES_HOME/config.yaml` 里不放密钥。
- **不要直接改数据库**：`$HERMES_HOME/state.db` 是 Hermes 的会话存储，绝不直接改；看板数据库也一样，Hermes 有自己的看板工具。查库只有 `diagnostics/hermes-db` 这一条路：永远用 `mode=ro` 的只读连接、只发 SELECT，绝不碰 `state.db-wal` / `state.db-shm`，绝不读 `.env` 和 `auth.json`，绝不删改任何记录——`hermes sessions delete` 这类 CLI 也不行。
- **Hermes 技能里能用的工具**：`read_file`、`write_file`、`patch`、`search_files`、`terminal`、`delegate_task`（wide-research 用它分发子代理），以及用 `hermes skills list` 做验证。

## 特意改掉的地方

- **Muse 的运行时工具换成了文件操作**：原来调专门接口记目标、做遗忘、读写记忆的地方，现在改成读/写 `goals.json`、`MEMORY.md`、`memories/` 这些文件，用 `read_file` / `write_file` / `patch` / `search_files` / `terminal` 完成。
- **Muse 的空间/产物运行时换成了工作区交付物 + 回读验证**：原来由产物接口负责保存和返回链接的地方，现在是写到 `deliverables/<slug>/`，交付前全文回读，Word 文档有条件就渲染成 PDF 逐页看。
- **查内部数据库的那部分改成了 Hermes 原生只读版**：原来有个查 Muse 内部数据库的技能（`muse_db`），Hermes 没有这个数据库；现在它变成了 `diagnostics/hermes-db`，只读查 Hermes 自己的 `state.db`、会话与执行记录（先看 `schema_version` 和表结构，SELECT 加 `mode=ro`，绝不写库），日常问题还是先用 `search_files` 在自己的文件和日志里找。
- **遗忘流程改成手工计划-确认**：原来是两个专用工具一键做计划和执行，Hermes 版改成先搜索、写一份通俗的计划、问一次明确确认、确认后才动手，沉默、含糊、只批一部分都不算同意。
- **技能格式按 Hermes 的来**：每份 `SKILL.md` 开头都是 Hermes 风格的 frontmatter（`name`、`description`、`version`、`author`、`license`、`platforms`、`metadata.hermes` 的 `tags` 和 `related_skills`），安装路径是 `$HERMES_HOME/skills/<分类>/<名字>/SKILL.md`。

## 限制

- 只复制 Markdown 不会获得 Muse 的后端能力。这 10 份是按 Hermes 现有能力写的操作说明（其中 9 份由 Muse 技能改写，1 份看板技能是原创做法），不是把 Muse 的记忆库、目标库、产物系统搬过来。
- 连接器技能没有搬，Hermes 想接 gmail、Google Drive 这类服务要另外按 Hermes 的方式接。
- Word 文档的目视检查需要装 LibreOffice（`soffice`）和 `pdftoppm`。没装的话，技能会明说没做目视检查，只做回读和结构检查，绝不谎称检查过。
- 每个技能都尽量控制在 120 行以内，写的是“什么时候用、按什么步骤做、有什么硬规则”，不是领域教程。细节如果以后变多，再拆到 `references/` 里。
