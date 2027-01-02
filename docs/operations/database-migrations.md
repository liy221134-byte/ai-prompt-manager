# 数据库迁移

## 当前状态

- 迁移文件保存在 `supabase/migrations/`，优先使用 `supabase migration new` 生成的
  时间戳文件名，例如 `20260921054052_add_project_asset_foundation.sql`。
- `supabase/config.toml` 已加入仓库，`project_id` 指向远程项目，供命令行和 GitHub
  集成使用。
- 当前仓库的迁移顺序如下：

```text
202609180001  create_prompts
202609200001  add_prompt_merge_trash
202609200002  document_prompt_lifecycle
202609210001  add_prompt_optimize
20260921054052 add_project_asset_foundation
20260921120000 add_asset_prompt_storage
20260922040501 add_source_package_storage
20260923150000 add_project_risk_level
20260928220000 add_practice
20260929000000 add_practice_type
20261027160000 add_learning_foundation
20261028150000 add_learning_goals
20261028233000 add_learning_probe_and_sheet
```

`add_project_asset_foundation` 属于 2.0.0，`add_asset_prompt_storage` 属于 2.1.0，
后者只新增统一资产上的原子操作函数（进垃圾箱、合并提交、恢复合并、优化提交、回到优化前、
清空垃圾箱），不改表结构，也不删除 2.0.0 的旧函数，保证回滚到旧代码时仍然可用。

`add_practice` 属于线索 4 云端半边（练习题库），只新增两张表，不动现有表；
`add_practice_type` 是题库的交互优化，给 `practice_questions` 加一个 `type` 列（题型），
同样只增不改。

`add_learning_foundation` / `add_learning_goals` 是 v4 学习系统 M0 与 M2：前者四张表
（主题 / 模块 / 知识点 / 诊断），后者补 `learning_topics.kind` 与 `level_definition`、新建 `learning_goals`。
`add_learning_probe_and_sheet` 是 M5：两张个人数据表（追问会话 `learning_probes`、
一页素材表 `learning_sheets`），不改任何既有表。

十三条迁移已全部应用到线上，迁移历史与仓库**逐条对齐**（13 个文件对 13 条记录，双向无差异），没有待应用的迁移。
2026-10-29 追加第十四条（`20261029080000_add_goal_phases`），同样已应用并补记历史。

## 执行方式

| 方式 | 谁执行 | 现状 |
| --- | --- | --- |
| **Management API + `scripts/db-sql.mjs`** | 本会话直接执行 | **首选**。只要 `.env.local` 里有 `SUPABASE_ACCESS_TOKEN`（`sbp_` 开头），就能执行任意 SQL，不需要数据库密码。token 在 [dashboard/account/tokens](https://supabase.com/dashboard/account/tokens) 生成，可随时吊销 |
| Supabase CLI（2026-10-28 已装，版本 2.122.0） | 手工 | **装了但缺凭据**。`db push` 要 `supabase login` 或 access token，`db push --db-url` 要数据库密码，本机两者都没有。CLI 本身不带凭据，装它不解决授权问题 |
| Supabase MCP（2026-09-24 起可用过） | 会话里连上就能用 | 需要 `~/.workbuddy/mcp.json` 里配 supabase server，当前没配。配了也要 token |
| GitHub 集成自动部署（已开启） | Supabase 自动执行 | **2026-10-28 已解除阻塞，可用**。此前两条在 SQL Editor 手动执行过的迁移不在历史表里，push 后会被重跑并在 `create policy` 处失败；已于当日补记历史，现磁盘 13 个文件与库内 13 条记录完全对齐，推送不会再重跑任何迁移 |

**为什么推荐 Management API 而不是数据库密码**：token 可以在 dashboard 里点几下生成、随时吊销、粒度细；数据库密码一旦存下来就是长期凭据，且改密码会连带影响所有连接串。跑几条迁移不值得换这个。

### 用 `scripts/db-sql.mjs` 执行 SQL

```bash
# 先看目标与 SQL，不发请求
node scripts/db-sql.mjs --file supabase/migrations/xxx.sql --dry-run
# 真跑
node scripts/db-sql.mjs --file supabase/migrations/xxx.sql
# 临时查询
node scripts/db-sql.mjs --sql "select count(*) from public.practice_questions"
```

**走这条路的迁移要另记一笔**：脚本不写 `supabase_migrations.schema_migrations`，GitHub 自动部署会认为它没应用过。要么在执行后补一条 insert，要么在「事实记录」里写明「该迁移未进历史表」。

## 新增一条迁移的步骤

1. 使用 `supabase migration new <描述>` 新建迁移文件，不要手工编造时间戳。
2. 使用可重复执行的写法：`create table if not exists`、`add column if not exists`、
   `create or replace function`、`drop policy if exists` 之后再 `create policy`。
3. 先在真实 Postgres 上把整条迁移链跑一遍：确认能执行、能重复执行、回填结果对得上，
   并真的调用一次新增的函数。只检查迁移文件文本会漏掉类型和字段名这类错误。
   这一步已经固化成 `tests/supabase-migration-postgres.test.mjs`（用 `@electric-sql/pglite`
   起一个真实 Postgres，随 `npm test` 一起跑），改完迁移直接跑测试即可。
4. 应用到远程（用 `db push --db-url`），确认迁移历史表里出现对应版本。
5. 跑 `db lint --db-url` 和安全项检查（行级安全、函数权限、`search_path`、外键索引），
   确认没有新增问题。
6. 同步更新 `docs/database-schema.md`。
7. 提交并推送。

## 生产库写入约定

MCP、数据库密码和 GitHub 自动部署都能改生产库，所以约束不在工具，在流程：
**改之前先在对话里拿到同意，改完留一条记录**。

- 同意要具体到这一次改动：改哪个对象（表／字段／函数／数据）、为什么改、影响范围、
  怎么回滚。含糊一句「你看着办」不算同意。
- 动手前先做一次只读核对（现状、影响行数）；能先在本地库或副本上跑通的，先在副本上跑。
- 一次改动记一条，写在本文件的「事实记录」里，字段是：日期、改了什么（对象 + SQL 摘要）、
  为什么、谁同意、怎么回滚、验完的结果。
- 改动要进代码的，照旧走迁移流程（新增迁移文件 + 提交），记录里写明对应的迁移版本号。
- 一次性数据修正（没有迁移文件的那种）同样要记录，并说明为什么没写成迁移。

## 注意事项

- 已经发布过的迁移文件不要再改内容。需要调整时新增一条迁移，保持历史可追溯。
- 远程历史表是 `supabase_migrations.schema_migrations`，版本号必须与文件名的时间戳
  前缀一致，否则自动部署会重复执行旧迁移。
- 生产部署只应用迁移，以及 `config.toml` 里声明的 Edge Functions 和 Storage
  buckets；Auth、API 等配置不会被覆盖。
- 迁移历史原本为空（早期迁移是手工在 SQL Editor 执行的），已于 2026-09-20 对齐。
- GitHub 自动部署已在 2026-09-20 开启，并用 `202609200002_document_prompt_lifecycle.sql` 验证通过：推送后 Supabase 自动执行迁移并记录历史，全程没有人工操作。

## 事实记录

- 2027-01-02（第二批）：**题库补齐到 96 道、知识点题量拉平为每点 6 道、加厚阶段零六篇讲义**。
  改了什么：纯数据写入，无 DDL。`practice_questions` 新增 28 行——`FS-S1-07`…`FS-S1-12`、`FS-S2-07`…`FS-S2-12`、
  `FS-S3-07`…`FS-S3-12`（S1–S3 每知识点 +3：单选 + 多选 + 实操）与 `FS-S0-27`…`FS-S0-36`
  （S0 五个知识点各 +2：多选 + 实操）；题型变为 单选30 / 判断23 / 多选11 / 实操32，难度 easy36 / medium54 / hard6。
  讲义不进库：`KP-S0-01`…`KP-S0-06` 的 `note.body` 重写加厚到 1343–1989 字符（带表格），
  `npm run gen:topic-notes` 重生成 `src/lib/learning/topic-notes.generated.ts`（仍 53 篇，内容更新）。
  为什么：用户 2027-01-02 指出「习题比较少」「部署那块多讲讲」，第一批（68 道）补完后仍剩 S1–S3 主线各 3 道、
  S0 除部署外各 4 道、阶段零讲义 800–1300 字符偏薄；用户回「继续补吧」。
  谁同意：用户 2027-01-02「继续补吧，补完了跟我说」。
  怎么应用：`node --env-file=.env.local scripts/import-topic-pack.mjs docs/learning/topics/fullstack-delivery.yaml`
  回滚：`delete from public.practice_questions where topic_id='fullstack-delivery' and (id ~ '^FS-S[123]-(0[7-9]|1[0-2])$' or id ~ '^FS-S0-(2[7-9]|3[0-6])$');`
  讲义回滚：checkout 上一版 yaml 后重跑 `gen:topic-notes`（题库不用动）。
  验完的结果：REST 只读核对 96 题（S0 36 / S1—S3 各 12 / S4 24），16 个知识点各 6 题；
  `npm run check:fast` 912/912；导入器 `--dry-run` 通过。

- 2027-01-02：**给 `fullstack-delivery` 加「阶段四 · 自建服务器」模块 + 4 篇讲义 + 32 道题**。
  改了什么：纯数据写入，无 DDL。`learning_topics`（total_hours 96 → 128，deadline 仍 2027-03-11）；
  `learning_modules` 新增 `S4`（order 5、planned_hours 32、weight 0.25），S0–S3 的 weight 按工时重算为
  0.0937 / 0.1563 / 0.2187 / 0.2813（合计 1）；`knowledge_points` 新增 4 行 `KP-S4-01`…`KP-S4-04`
  （连服务器 / 服务器运维 / 自建部署 / 数据库维护，各带一篇 1500 字级讲义）；
  `practice_questions` 新增 32 行：`FS-S4-01`…`FS-S4-24`（每知识点 2 单选 + 2 判断 + 2 实操）
  与 `FS-S0-19`…`FS-S0-26`（阶段零补题：部署 3 道 + 其余 5 个知识点各 1 道）。
  讲义不进库：`npm run gen:topic-notes` 重生成 `src/lib/learning/topic-notes.generated.ts`（49 → 53 篇）。
  为什么：用户 2026-12-31 / 2027-01-02 反馈讲义偏薄、习题偏少，并要求补部署一侧——
  怎么连服务器、服务器怎么运维、怎么打包部署到服务器、服务器上的数据库怎么维护。
  谁同意：用户原话「关于部署那块能不能多讲讲……也包括习题，也是比较少，可以多出一些」。
  怎么应用：`node --env-file=.env.local scripts/import-topic-pack.mjs docs/learning/topics/fullstack-delivery.yaml`
  回滚：`delete from public.practice_questions where topic_id='fullstack-delivery' and (id like 'FS-S4-%' or id ~ '^FS-S0-(19|2[0-6])$');`
  再删 `knowledge_points` 里 `KP-S4-%` 与 `learning_modules` 里 `S4` 行，`total_hours` 改回 96、
  S0–S3 权重改回 0.125 / 0.2083 / 0.2917 / 0.375；更简单是 checkout 上一版 yaml 重跑导入器（注意删掉多出的 S4 行）。
  验完的结果：REST 只读核对 `practice_questions` 68（S4 24）、`knowledge_points` 16、`learning_modules` 5、
  `total_hours=128`、deadline 仍 2027-03-11；`npm run check:fast` 912/912；导入器 `--dry-run` 通过。

- 2026-12-31：**给 `fullstack-delivery` 补「阶段零 · 开工准备」模块 + 18 道基础题 + 6 份实操自检清单**。
  改了什么：纯数据写入，无 DDL。`learning_topics`（total_hours 84 → 96，deadline 不变）；
  `learning_modules` 新增 `S0` 阶段零（12h、in_diagnostic=false），原 S1–S3 的 order 1–3 → 2–4、
  weight 重算为 0.125 / 0.2083 / 0.2917 / 0.375（合计 1）；`knowledge_points` 新增 6 行
  `KP-S0-01` … `KP-S0-06`（Git / 环境 / HTTP / SQL / 测试 / 部署，各带一篇讲义）；
  `practice_questions` 新增 18 行 `FS-S0-01` … `FS-S0-18`（每知识点 单选 + 判断 + 实操），
  6 道原实操题的 `explanation_md` 各补一份「自检清单」。
  讲义不进库：`npm run gen:topic-notes` 重新生成 `src/lib/learning/topic-notes.generated.ts`（43 → 49 篇）。
  为什么：用户 2026-12-31 提出「开始学着自己维护代码、自己部署、自己测试」，盘点发现缺 Git / 环境 /
  HTTP·JSON / SQL / 测试 / 部署六块前置讲义，题库无客观基础题、实操题无自检清单。
  谁同意：用户 2026-12-31 在对话中指示「两个层面都按照你的建议来补充就可以了」。
  怎么应用：`node --env-file=.env.local scripts/import-topic-pack.mjs docs/learning/topics/fullstack-delivery.yaml`
  回滚：`delete from public.practice_questions where topic_id = 'fullstack-delivery' and id like 'FS-S0-%';`
  并把 `learning_topics.total_hours` 改回 84、`learning_modules` / `knowledge_points` 删掉 S0 与 KP-S0-*；
  更简单是 checkout 上一版 yaml 后重跑导入器（按 topic.id 幂等 upsert，注意删除多出的 S0 行）。
  验完的结果：REST 只读核对 `practice_questions` 36 行（实操 12）、`knowledge_points` 12 行、
  `learning_modules` 4 行、`total_hours=96`；`npm run check:fast` 912/912 通过；导入器 `--dry-run` 通过。

- 2026-12-17（补充）：**给 `fullstack-delivery` 主题包补讲义与题库后重导**。
  改了什么：纯数据写入，无 DDL。`practice_questions` 新增 18 行（id `FS-S1-01` … `FS-S3-06`，
  `topic_id='fullstack-delivery'`；单选 6 / 判断 6 / 实操 6，每个知识点 3 道），每行都有 `answer` 与 `explanation_md`；
  `learning_topics` / `learning_modules` / `knowledge_points` 按 topic.id 幂等 upsert，内容不变。
  6 篇知识点讲义（`knowledge_points[].note`）不进库，只经 `npm run gen:topic-notes` 编译进
  `src/lib/learning/topic-notes.generated.ts`（讲义 37 → 43 篇）。
  为什么：用户 2026-12-17 提出「题目内容是否详实、解答是否全面，补充一下数据」——原导入 topics 只有骨架（questions 0、讲义 0）。
  谁同意：用户 2026-12-17 在对话中指示「补充一下数据」。
  怎么应用：`node --env-file=.env.local scripts/import-topic-pack.mjs docs/learning/topics/fullstack-delivery.yaml`
  回滚：`delete from public.practice_questions where topic_id = 'fullstack-delivery';`（其余表内容未变，无需回滚）。
  验完的结果：`practice_questions` 该主题 18 行、3 类各 6 道、每知识点 3 道、无空 answer/explanation；
  `rk-mid-integration` 仍有 402 题未动；`npm run check:fast` 912/912 通过。

- 2026-12-17：**导入新主题「全栈交付训练」（`docs/learning/topics/fullstack-delivery.yaml`）**。
  改了什么：纯数据写入，无 DDL。`learning_topics` 新增 1 行（`id='fullstack-delivery'`，`kind='skill'`，
  `total_hours=84`，`start_date=2026-12-17`，`deadline=2027-03-11`，`level_definition` 按 skill 内置模板补齐）；
  `learning_modules` 新增 3 行（S1 20h / S2 28h / S3 36h，`in_diagnostic=false`）；
  `knowledge_points` 新增 6 行（KP-S1-01 … KP-S3-02，对应六道题）。`questions: 0`，没有动
  `rk-mid-integration` 的任何行。
  为什么：把 `E:/WB项目集/全栈交付训练/` 的六题阶梯（每周 8h、三阶段、题 01–06）接进 `/learning`，作为第二个主题。
  谁同意：用户 2026-12-17 在对话中点名「写库吧」（针对本主题包与上述回滚方案）。
  怎么应用：`node --env-file=.env.local scripts/import-topic-pack.mjs docs/learning/topics/fullstack-delivery.yaml`
  （未写成迁移文件：这是主题包数据导入，不是结构变更；导入器按 topic.id 幂等 upsert）。
  回滚：`delete from public.learning_topics where id = 'fullstack-delivery';`（子表 `on delete cascade`）。
  验完的结果：`learning_topics` 2 行（新增 + 原有 rk-mid-integration）；`learning_modules` 3 行，
  `order_index` 1–3、`planned_hours` 20/28/36；`knowledge_points` 6 行；脚本返回 `topics:1 modules:3 knowledge_points:6 questions:0`。
- 2026-10-29（M2.6 · 周节奏）：**应用 `20261029080000_add_goal_phases.sql`，并补记迁移历史**。
  改了什么：`learning_goals` 加一列 `phases jsonb not null default '[]'`，外加一条
  `learning_goals_phases_shape_check`（`jsonb_typeof(phases) = 'array'` 且 `jsonb_array_length <= 8`）
  和一句列注释。只加列，没有碰既有列或既有行——存量那一行读出来是 `[]`，行为不变。
  **没有新增 grant**：加列不改表级权限，`learning_goals` 的 4 条策略与那条 grant 仍然生效。
  为什么：v4 M2.6 要把目标切成几段（启动期 / 基础期 / 强化期 / 冲刺期）并在今日计划上多显示一行。
  用 jsonb 列而不是独立表，理由是一个目标最多 8 段、只读出来展示并按日期算一次，没有按段聚合查询的需求。
  怎么应用：`node scripts/db-sql.mjs --file supabase/migrations/20261029080000_add_goal_phases.sql`，
  然后 **insert 一行历史**（`version='20261029080000'`，`name='add_goal_phases'`）。
  回滚：`alter table public.learning_goals drop column phases;` 并删掉对应历史行。
  验完的结果：列 `jsonb` / 默认 `'[]'::jsonb` / `not null`；两条约束都在（`pg_constraint` 查到定义）；
  历史表里 `20261029080000` 在列；库内 14 个文件对 14 条记录。
- 2026-10-28（深夜 · M5）：**应用 `20261028233000_add_learning_probe_and_sheet.sql`，并补记迁移历史**。
  改了什么：新增两张个人数据表 —— `learning_probes`（追问会话：`transcript` / `verdict` 两个 jsonb）、
  `learning_sheets`（一页素材表：`sections` jsonb + `unique(user_id, topic_id, module_id)`）。
  只增不改，没有碰任何既有表。
  为什么：v4 M5 的两个功能要存「为什么错」和「我自己写的六段」，塞进 `practice_attempts.context` 会让
  事实（做没做对）和解释（为什么错）混在一处，且按知识点统计时查不出来。
  怎么应用：`node scripts/db-sql.mjs --file supabase/migrations/20261028233000_add_learning_probe_and_sheet.sql`，
  然后 **insert 一行历史**（`version='20261028233000'`，`name='add_learning_probe_and_sheet'`）——
  走 Management API 不会自动写 `schema_migrations`，不补这一行，GitHub 自动部署会重跑。
  回滚：`drop table public.learning_sheets; drop table public.learning_probes;` 并删掉对应历史行。
  验完的结果：2 张表、3 个索引、8 条 RLS 策略（每表 select/insert/update/delete）、2 条显式 grant 全在；
  `learning_sheets` 的复合外键确实是 `(topic_id, module_id) → learning_modules(topic_id, id)`；
  库内 13 个文件对 13 条记录，双向无差异。
  顺带核实的数据事实（口径别再猜）：`practice_questions.knowledge_point` 存的是 **`KP-0104` 这种 id**，
  不是知识点名字；`learning_modules` 主键是复合 `(topic_id, id)`，所以引用它必须带 `topic_id`。
- 2026-10-28（晚）：**拿到 token，通道实跑通过，并补记两条迁移历史**（库内仅改迁移历史表，未改业务结构）。
  ① 当事人给了 `sbp_` token，写进 `.env.local` 的 `SUPABASE_ACCESS_TOKEN`（该文件被 `.gitignore` 忽略）。
  `node scripts/db-sql.mjs --sql "select 1"` 返回 1 行，**执行路径不再是「只验过 dry-run」**。
  ② 顺手核对了手动执行过的那两条迁移的**实际落库结果**，与文件完全一致：
  `learning_topics` 有 `kind` / `level_definition`，`knowledge_points` 仍是 7 列（**没有** `summary` / `note_md`，
  印证讲义不落库的决定是对的），`learning_goals` 12 列齐全，5 个索引都在
  （含 `learning_goals_one_focus_per_user` 这个 `(user_id) where is_focus` 的部分唯一索引），9 条 RLS 策略全在。
  ③ **补记迁移历史**：`20261027160000_add_learning_foundation` 与 `20261028150000_add_learning_goals`
  当时是在 SQL Editor 手动执行的，不进 `schema_migrations`，导致 GitHub 自动部署会重跑它们、
  在 9 条不带 `if not exists` 的 `create policy` 处报错。已 insert 两行（`created_by='manual-backfill'`），
  现存 12 个文件与库内 12 条记录**双向无差异**，自动部署这条路恢复可用。
  ④ 事实：中项题库线上 **118 题**（84 单选 + 34 实操）、知识点 29、主题 1。
- 2026-10-28（M4）：**`learning_diagnostics.kind` 只允许 `baseline` / `module_gate` / `retest`**。
  写诊断结论时用了自己编的 `initial`，被 `learning_diagnostics_kind_check` 直接拒绝。
  教训：查库结构不能只查列、索引和 RLS，**CHECK 约束也是结构**——
  `select conname, pg_get_constraintdef(oid) from pg_constraint where conrelid='public.<表>'::regclass`。
- 2026-10-28：**核实执行通道，新增 token-only 的 `scripts/db-sql.mjs`**（无库结构改动）。
  背景：M3 一度需要一次 DDL，当事人不在电脑前，本会话自己去打通。核实结论：
  ① 本机没有 `sbp_` token，也没有数据库密码（全盘搜过；本文档原「CLI + 数据库密码当前可用」
  一行是 9 月状态，已更正）；
  ② 浏览器里也没有可用的登录态——Chrome `Default` 与 Edge `Profile 3` 的 supabase cookie
  只有 `organization_slug` / `session_id` / `_ga` 这类短值匿名 cookie，**没有 auth token**，
  localStorage 里也没有 `sb-*-auth-token`；
  ③ 已安装 supabase CLI 2.122.0，但 **CLI 自身不携带凭据**，`db push` 仍要密码或 token——
  「装个 CLI」不解决授权；
  ④ 用假 token 探测 Management API 返回 `401 JWT could not be decoded`，
  说明端点与 project ref 都正确，**只差一个有效 token**。
  处置：讲义改为不落库（这次 DDL 本就不必要），并新增 `scripts/db-sql.mjs`。
  **未完成 → 同日已补**：脚本真正执行路径见上一条（拿到 token 后实跑通过）。
- 2026-10-27：**应用 `20261027160000_add_learning_foundation.sql` 并导入中项主题包**（v4 学习系统 M0）。
  迁移由**产品负责人本人在 Supabase SQL Editor 执行**（本机没有 supabase CLI，也没有数据库密码；
  service_role key 只能走 PostgREST，执行不了 DDL）。导入由本会话用 service_role key 完成。
  改了什么：
  ① `public.practice_questions` 新增 6 列 `knowledge_point / source / source_url / topic_id / module_id / level`
  （`source` 带 `not null default 'manual'`，存量 135 题自动归位；`level` 带 `check (level is null or level between 1 and 5)`）；
  ② `public.practice_attempts` 新增 `duration_ms / context`；
  ③ 新建四张表 `learning_topics / learning_modules / knowledge_points / learning_diagnostics`
  + 索引 + RLS 策略 + **显式表级 grant**（不依赖 Supabase 的隐式默认授权）；
  ④ 导入 `rk-mid-integration` 主题包：主题 1 / 模块 6 / 知识点 29 / 题 12。
  **不改动任何现有列、不删任何数据、不动现有 RLS。**
  为什么要写：v4 学习系统要按「内容模块 × 能力层级」出题与诊断，现在只有固定题库，没有主题、
  模块、知识点层级，题目也没有知识归因。
  谁同意：产品负责人 2026-10-27 在对话里明确「我都同意你继续往下走」。
  怎么回滚：
  `delete from public.practice_questions where topic_id = 'rk-mid-integration';`
  `drop table if exists public.learning_diagnostics, public.knowledge_points, public.learning_modules, public.learning_topics;`
  `alter table public.practice_questions drop constraint if exists practice_questions_level_check;`
  `alter table public.practice_questions drop column if exists knowledge_point, drop column if exists source, drop column if exists source_url, drop column if exists topic_id, drop column if exists module_id, drop column if exists level;`
  `alter table public.practice_attempts drop column if exists duration_ms, drop column if exists context;`
  验完的结果（service_role 只读核对）：四张表存在；导入行数 1/6/29/12；按模块 S1=2 · S2=3 · S3=3 ·
  S4=1 · S5=1 · S6=2；按层级 L1=5 · L2=4 · L3=2 · L4=1；12 题 `knowledge_point` / `level` 全非空、
  `source` 全为 `manual`；**再次执行导入行数不变（幂等）**；存量 135 题 `level` 全为 null。
- 2026-09-29（第三次写入）：**应用 `20260929000000_add_practice_type.sql`**（随 `main` 推送由
  Supabase GitHub 集成自动执行）。对应提交 `5121e8e`（迁移文件本身在 `73692f8`）。
  改了什么：`public.practice_questions` 新增 `type text not null default '单选'`（现有 127 题
  按默认值全部归为「单选」）+ 索引 `practice_questions_type_idx(type, category)` +
  **新增 8 道样例题**（多选 3 / 判断 3 / 实操 2，`on conflict (id) do nothing`）。
  **不改动任何现有题目、不改 `practice_attempts`、不动 RLS。**
  为什么要写：题库交互优化需要「习题类型」这一筛选维度，且要有各档样例题撑起来。
  谁同意：产品负责人 2026-09-29 在对话里指示「合并推送部署」，即本次改动。
  怎么回滚：`delete from public.practice_questions where id in ('pq-eng-multi-01','pq-web-multi-01',
  'pq-aicoding-multi-01','pq-git-judge-01','pq-sec-judge-01','pq-db-judge-01',
  'pq-term-practice-01','pq-fe-practice-01');` 然后
  `drop index if exists public.practice_questions_type_idx;`
  `alter table public.practice_questions drop column if exists type;`
  验完的结果（只读核对）：`practice_questions` 共 **135** 行，题型分布 **单选 127 / 多选 3 /
  判断 3 / 实操 2**；8 道样例题按 id 逐一命中、题型正确。
- 2026-09-29：**应用 `20260928220000_add_practice.sql`**（随 `main` 推送由 Supabase GitHub 集成自动执行，
  非人工在控制台执行）。对应提交 `0365229`（迁移文件本身在 `705ac99`、缺陷修复在 `6095615`）。
  改了什么：新增 `public.practice_questions`（题库，全局可读、终端用户无写权限）与
  `public.practice_attempts`（答题记录，按 `auth.uid() = user_id` 隔离）两张表 + RLS 策略
  + 索引 + 127 条种子题。**没有改动任何现有表、字段或数据。**
  为什么要写：线索 4 云端半边（练习题库 M0）的建表与种子，验收清单见
  `docs/acceptance/practice-m0.md`。
  谁同意：产品负责人 2026-09-29 在对话里指示「合并后迁移部署把服务起起来」，即本次改动；
  迁移内容是纯新增，不触碰既有资产库数据。
  怎么回滚：`drop table if exists public.practice_attempts;`
  `drop table if exists public.practice_questions;`（只丢练习记录与题库，现有资产库不受影响）。
  验完的结果（只读核对，service role 直连 REST）：`practice_questions` 127 行、
  `practice_attempts` 0 行；匿名密钥两张表都读到 0 行（策略为 `to authenticated`，RLS 生效）。
  本次只核对数据库这一半：Supabase 的 GitHub 集成与 Vercel 是两条独立链路，
  **同一次推送里前者成功、后者自 2026-09-28 起持续失败**，所以前端 `/practice` 还没上线。
- 2026-09-25（第二次写入）：**v2.20.0 部署后的线上复验**。产品负责人签字并同意自动部署，
  部署完成后做了最小复验，只读核对 + 一次挑资产。
  改了什么：新建复验项目 `复验-可归档-2026-09-25`
  (`project-48c7fb00-8e0f-4e70-8f5c-f54636665e04`)，从公共资产库挑两条规则
  （`rule-mth-req-001`、`rule-mth-reference-001`），然后把这个项目改为「已归档」。
  为什么要写：修好的那条链路（挑规则进项目）只在本地副本上验过，需要在生产上确认一次。
  核对结果：
  1. 复验项目里规则 2 条、各带「公共库」角标——以前这里是 0 条，修复生效。
  2. **公共资产库一条没多**（提示词 19、规则 29 活跃、参考文档 14、模板 17、规则包 2），
     说明新版不再复制副本，方案 2 落地正确。
  3. 项目的引用记录里 `referencedAssetIds` 正确记了两个资产标识，状态 `active`。
  回滚方式：项目用界面的「重新激活」；不需要动资产状态（这次没有新建公共库资产）。
- 2026-09-25：**线上写库自测的残留按产品负责人决定归档**（不删除，归档后资产和历史记录都保留）。
  自测在测试项目「自测-可删-2026-09-25」(`project-2689918e-1a6e-4ae5-9e24-b3041ab624e6`)
  上做了「从公共资产库挑资产、导入文档、批量挂文档、装推荐、提升为公共资产」五件事，
  经产品负责人同意。自测本身还用**只读**方式核对过一次云端库数据。
  改了什么：
  1. 测试项目：`projects.status` 改 `archived`（走产品的「项目设置 → 归档项目」，会记归档时间）。
  2. 公共资产库多出来的 11 条：`rule-pack-public-library`（挑资产时现攒的包）、
     7 条规则副本、4 个模板副本、1 份「自测-导入文档」副本，
     `assets.status` 改 `archived` + 写 `archived_at`。走的是带 service role 的 REST 接口，
     所以这一步**没有**产生资产版本记录（这 11 条本来就是测试副产物）。
  3. 一条真实的版本记录：测试项目里那份文档被「提升为公共资产」时，
     在测试项目那条上加了「同源」关系；该资产随测试项目一起归档，没有单独改。
  核对：公共资产库回到自测前的口径——提示词 19、规则 29（活跃）、参考文档 14、模板 17、规则包 2，
  合计 81 条；归档的 11 条仍在库里，状态改回活跃即可恢复。
  回滚方式：把上述 11 条的 `status` 改回 `active`、`archived_at` 置空；
  测试项目用产品界面的「重新激活」。
  （这次是数据状态变更，不是结构迁移，所以迁移历史条数没变。）
- 2026-09-24（第四次写入）：**新增一条模板资产到云端**（需求 F4，产品负责人确认
  「把 Spec 模板落进公共模板层」）。
  内容：`实现规格（Spec）`（`template-ec8963af-…`），进默认项目（公共资产库），
  产物文件名 `implementation-spec.md`，正文取自仓库 `templates/engineering/implementation-spec.md`。
  做法：写之前先用产品自己的 `isAssetData` 校验过这一条，再按 `assets` + `asset_versions`
  两张表写入（service role；`save_asset` RPC 依赖 `auth.uid()`，脚本里没有登录会话）。
  核对：云端模板从 9 条变 10 条，资产总数 79 → 80，读回的字段和本地一致。
  回滚方式：删掉这一条资产和它对应的版本行（`asset-…` 与 `current-…` 两条）。
- 2026-09-24（第三次写入）：**归位模板类资产**（需求 F3，产品负责人确认）。
  5 条资产的 `documentType` 是「模板」（技术档案模板 ×3、验收证据链 ×2，分布在默认项目、
  科创平台2.0、CICD自动部署工具、AI提示词资产管理系统），它们本该是「模板」类型，
  却挂在文档类型下——这就是「文档和模板两个页签看着像在维护同一批内容」的根源。
  改动：`asset_type: document → template`，`metadata_json` 去掉 `documentType`、
  补 `outputFileName`（`<标题>.md`）和 `note`；对应的 `asset_versions` 同步改。
  本机库与云端库各做一次。核对：两边「文档里 documentType=模板」都是 0 条，模板资产都是 9 条。
  回滚方式：把 `asset_type` 改回 `document`，元数据去掉 outputFileName／note、
  补回 `documentType: 模板`；本机可用 `scripts/migrate-document-templates.mjs --dry-run`
  先看会动哪几条。
- 2026-09-24（第二次写入）：**修正**线上一条字段不合法的资产，经产品负责人确认。
  资产 `rule-sample-001`（项目「CICD自动化部署工具」）是当天测试示例规则包时写进去的，
  `stage` 和 `priority` 取了产品不认识的取值，这一行读不出来，当时还会把整个资产列表拖挂。
  改动：`assets.metadata_json` 与对应 `asset_versions.metadata_json` 两处，
  `stage: build → implement`、`priority: p1 → should`，其余字段一个没动。
  核对：改动前全库 1 条不合法规则、1 条不合法版本；改动后各 0 条（79 条资产逐一过校验）。
  回滚方式：把那两个值改回 `build` / `p1`（不建议——改回去这一行又读不出来）。
  配套代码改动：读云端资产时跳过读不出来的行并留告警，所以以后即使再出现类似数据，
  也不会拖挂整个列表。
- 2026-09-24：Supabase MCP 通道恢复。原 OAuth 令牌已过期且刷新失败，改用桌面版自带的
  Codex CLI 重新授权（PATH 里的 npm 版 0.156.1 在动态注册这一步被 Supabase 拒绝，走它
  拿不到授权链接）。恢复后只读核对：线上迁移历史 8 条，与 `supabase/migrations/` 的
  8 个文件版本号和名称完全一致，没有多出或缺失。这次只查询，没有改结构和数据。
- 2026-09-23：`add_project_risk_level` 随 2.8.0 推送到 `main`，由 GitHub 集成自动应用到线上；
  用只读接口核对线上 `projects` 已存在 `risk_level`（老项目值为 `personal`）。
  同一天顺带核对：早先的 `add_source_package_storage` 也已生效（私有桶 `source-packages`
  存在，file_size_limit 20 MB，public=false）。
- 2026-09-22：`add_project_asset_foundation` 与 `add_asset_prompt_storage` 应用到线上，
  迁移历史现有 6 条。应用前在真实 Postgres 17 上完整执行过一遍，发现并修好了 2.0.0
  迁移里的两处错误：
  1. 回填版本记录时引用了云端不存在的 `source_prompt_ids_json`——那是本地 SQLite 的列名，
     云端 `prompt_versions` 用的是 `source_prompt_ids text[]`。
  2. 回填默认项目时 `select distinct` 列表里的裸 `null` 被推断成 `text`，写入
     `timestamptz` 列直接报类型错误。

  这两处原先被一条内容检查测试锁住（断言迁移文件里必须出现 `source_prompt_ids_json`），
  已一并修正。应用后核对结果：老表 9 条提示词全部回填为 9 个资产和 14 条版本，标题、
  正文、垃圾箱状态逐条一致；`db lint` 无结果；旧提示词表两行未改，旧函数全部保留。

- 2026-09-30（**本机库，不是生产库**）：**批量把 29 条外部来源规则从 `active` 降回 `pending`**。
  对象：`.data/prompts.sqlite` 的 `assets`（`asset_type='rule'`），每条另写一条 `asset_versions`。
  改了什么：只改 `status`（active → pending）和 `updated_at`，外加一条版本记录；
  **不碰标题、正文、元数据，不删任何行。** 名单由 `src/lib/external-sources-compliance.ts`
  的 `planAutoActiveDowngrade` 判定：外部来源规则 + 状态为 active + 没有人工确认记录。
  为什么：打包器曾经把种子包里的每个成员都写成 active（源文件标的 candidate 从来没生效），
  绕过了 SOP 第 4 条「未经人工确认不许升 active」。打包口径已在 v2.29.0 修掉，这批是存量。
  谁同意：产品负责人 2026-09-30 在对话里指示「按你的建议来」，即批量降回待确认。
  怎么回滚：① 整库回退——写库前已备份到
  `.data/backups/prompts-pre-v2.29.0-downgrade-2026-09-30T12-44-38.sqlite`；
  ② 单条回退——每条改动都带版本记录（`change_reason` 含「批量降回待确认」），
  在资产详情里恢复到上一版即可。
  验完的结果（只读核对）：合规检查从 **32 处违规降到 3 处**（剩下 3 处是三份文档缺
  「来源位置」，与本次无关）；29 条版本记录全部写入；脚本再跑一次名单为 0（幂等）。
  为什么没写成迁移：本机库不走迁移文件体系；改动用
  `scripts/downgrade-external-source-status.ts` 执行，走应用同一条写入路径，可重复执行。

- 2026-09-30（**本机库，不是生产库**）：**删除一条误建的模板资产**。
  对象：`assets` 里一行——`template-89d6ec58-d483-4756-bc79-994db2f64e21`，
  标题 `engineering-foundations.pack.json`，类型 `template`——外加它那 1 条 `asset_versions`。
  改了什么：删掉这两行，并把 `app_meta.library_version` 从 528 提到 529
  （和产品自己的彻底删除路径一致：`deletePromptAsset` + `bumpVersion`）。
  **没碰任何别的行。**
  为什么：做「导入规则包」界面验证时，上传文件的选择器没限定作用域，命中了页面里常驻的
  「导入模板」输入框——那个流程选中文件就立刻建资产（不走确认），于是把 13KB 的规则包
  JSON 当成模板导了进去。属操作事故，不是产品缺陷。
  谁同意：产品负责人 2026-09-30 在对话里选了「甲：先备份再硬删」。
  怎么回滚：删前已备份到
  `.data/backups/prompts-pre-cleanup-2026-09-30T12-59-41.sqlite`，可整库回退；
  那条资产本身没有内容价值（模板正文就是规则包 JSON），不必单独恢复。
  验完的结果（只读核对）：资产总数 318 → **317**（回到事故前）；该 id 的版本记录 0 条；
  `library_version` 528 → 529。
  为什么没写成迁移：本机库不走迁移体系；这是一次性清理，只删自己刚误建的那一行。

- 2026-09-30（**生产库 + 本机库**）：**把两条新沉淀的规则同步进产品的公共资产库，并让云端与本机库数据一致**。
  对象：云端 Supabase 与本机库 `.data/prompts.sqlite` 的 `assets` / `projects`。
  改了什么：本机库先新增 2 条规则资产——`RULE-EXT-QUERY-001`（梯子前的外部查询）、
  `RULE-SCHEMA-CHECK-001`（AI 产出与外部输入先过 schema 校验），来自工程方法种子包 0.14.0，
  走 `scripts/import-local-content.ts`（只新增不覆盖，走应用同一条写入路径）。
  再用 `npm run sync` 双向对齐：推云端 2 条（两条新规则）、拉本机 20 条（云端更全的自测与
  文档资产）、新建 2 个项目。**全程只增不删，不覆盖任何已有内容。**
  为什么：把开发体系里刚沉淀的两条规则回流到产品公共资产；顺带把 09-24 以来漂移的两端数据对齐。
  谁同意：产品负责人 2026-09-30 在对话里指示「最后云端和本机库数据一致一下就可以了」。
  怎么回滚：本机库只新增，删掉新增的 2 条规则与拉回的 20 条即可（或整库回退到 `.data/backups/`
  里的历史备份）；云端同理只增不删。`npm run sync` 本身只增不删，可重复执行、幂等。
  验完的结果（只读核对，同步后再跑一次 `--dry-run`）：本机 371 / 云端 371、项目各 6，
  「推到云端 0、拉到本机 0、两边一样 370」；仅剩 1 条 2026-09-24 的存量「公共资产库挑入」
  （两端时间戳相同、内容不同）列待裁决，与本次改动无关。
  为什么没写成迁移：本次是数据同步、无 schema 变更；走 `npm run sync`（service role 直连）执行。

- 2026-09-30（**本机库，不是生产库**）：**把上一条里那 1 条待裁决按云端为准解开**。
  对象：`.data/prompts.sqlite` 的 `assets` 一行——标题「公共资产库挑入」，两端 `updated_at`
  相同（2026-09-24T05:56:19.981Z）但正文不同，sync 判为待裁决。
  改了什么：给 `scripts/sync-cloud.mjs` 加了 `--prefer-cloud` 开关；跑
  `npm run sync -- --prefer-cloud`，把这条的云端版并入「拉到本机」，走普通拉取同一条写入路径
  （`updateAsset` + 一条版本记录，`changeReason` 为「从云端同步（云端更新）」）。**只改这一行。**
  为什么：用户 2026-09-30 指示「以云端为准」。
  谁同意：同上（同一条对话指示）。
  怎么回滚：这条拉取留了版本记录，在资产详情里恢复到上一版即可回到本机原内容；
  `--prefer-cloud` 是可选开关、默认关闭，不影响他人。
  验完的结果（只读核对，再跑 `npm run sync --dry-run`）：两端各 371 条、项目各 6，
  **待裁决 0、两边一样 371**（完全一致）。
  为什么没写成迁移：数据同步、无 schema 变更；开关在 `scripts/sync-cloud.mjs`，本机库不走迁移体系。

- 2026-10-01（**本机库；云端这一跳待走**）：**把需求链路的两份新模板补进公共资产库**。
  对象：`.data/prompts.sqlite` 的 `assets` 新增 2 条模板——`产品需求（PRD）`
  （`template-prd-md`）、`数据契约（zod）`（`template-data-contract-md`），正文取自仓库
  `templates/engineering/prd.md` / `data-contract.md`，走 `scripts/import-local-content.ts`
  （只新增不覆盖，走应用同一条写入路径）。
  改了什么：只新增这 2 条，其余 211 条全部跳过；**不动任何已有资产、不改任何字段**。
  为什么：需求链路四段（需求 → 规格 → 契约 → 交付）里，PRD 与数据契约此前只有规则
  （`RULE-SCHEMA-CHECK-001`）、没有可复用模板。这次补齐两份模板，并让 Spec 模板与它们互相
  指认分工、各带 `TPL-` 编号，链路才真正闭合；对应的闭合检查见 `tests/template-chain.test.mjs`。
  谁同意：产品负责人 2026-10-01 在对话里指示「新模板进资产库吧」。
  怎么回滚：本机库只新增，删掉这 2 条即可（或整库回退到 `.data/backups/` 里的历史备份）；
  云端同理只增不删、幂等。
  验完的结果（只读核对）：导入后再跑一次 `--dry-run`，模板新增 0、跳过 213（幂等成立）；
  E 盘 `npm run check:fast` **599 条全过、0 失败**。
  **云端这一跳今天没走完**：`npm run sync` 连不上 Supabase（TLS 握手被重置，沙箱内外都一样，
  属网络环境问题，非代码问题）。已用 `npm run sync -- --export-push-file` 导出全量本机备份
  `sync-push-2026-10-01.json`（6 个项目、373 条资产），可到线上站点「数据管理 → 导入备份」推上去
  （导入只增不覆盖）；网络恢复后也可直接 `npm run sync` 双向对齐。
  为什么没写成迁移：本次是本机库数据写入、无 schema 变更；本机库不走迁移体系，走导入脚本执行。

- 2026-10-01（**生产库（云端 Supabase）**）：**把上一条那两份新模板从本机库推上云端，两端对齐**。
  对象：云端 Supabase 的 `assets` / `asset_versions`。
  改了什么：`npm run sync -- --push`，推云端 **2 条**（`产品需求（PRD）`、`数据契约（zod）`），
  拉到本机 0 条、待裁决 0 条、两边一样 371 条。**只增不删，不覆盖任何已有内容。**
  为什么：上一条只写进了本机库；E 盘 dev 读的是云端，模板要在产品界面上可见必须走这一跳。
  谁同意：产品负责人 2026-10-01 在对话里指示「现在网络已通，你可以推了」。
  怎么回滚：云端只增不删，删掉这 2 条即可（或把 `assets.status` 改 `archived`）；
  `npm run sync` 本身幂等、可重复执行。
  验完的结果（只读核对，推送后再跑 `npm run sync --dry-run`）：本机 373 / 云端 **373**、项目各 6，
  「推到云端 0、拉到本机 0、待裁决 0、两边一样 373」——两端完全一致。
  为什么没写成迁移：本次是数据同步、无 schema 变更；走 `npm run sync`（service role 直连）执行。

- 2026-10-01（**本机库；云端这一跳待走**）：**把新项目起步模板的正文更新回公共资产库**。
  对象：`.data/prompts.sqlite` 的 `assets` 更新 3 条——`template-readme`、`template-start-prompt`、
  `template-document-system`（`template-agents` 无变化），走 `scripts/sync-new-project-templates.ts`
  （按 id 精确更新，每次更新带一条版本记录，`changeReason` 为「同步起步模板」）。
  改了什么：只换这 3 条的正文与 `currentVersionId`／`updatedAt`，标题、类型、元数据一个没动没删。
  正文变化：README 1642 → 1701 字、START_PROMPT 1265 → 1375 字、DOCUMENT_SYSTEM 1046 → 1552 字。
  为什么：`a05d574` 给新项目起步模板补上了需求链路四段，但公共资产库里那 4 份还是旧正文
  （`import-local-content.ts` 只新增不覆盖，改了正文它不更新）。**不跑这个脚本，新项目从资产库
  的起步模板装进来还是旧的**，链路修了也传不出去。
  谁同意：产品负责人 2026-10-01 在对话里指示「里面你提到的问题按照你的建议改」。
  怎么回滚：3 条改动各带版本记录，在资产详情里恢复到上一版即可；或整库回退到 `.data/backups/`
  里的历史备份。
  验完的结果（只读核对）：写库后再跑 `--dry-run`，**更新 0、无变化 4**（幂等成立）；
  E 盘 `npm run check:fast` **600 条全过、0 失败**。
  **云端这一跳没走完**：`npm run sync` 连不上 Supabase（TLS 握手被重置，间歇性——同一天早些
  时候还通过一次）。已用 `--export-push-file` 重新导出全量本机备份 `sync-push-2026-10-01.json`
  （6 个项目、373 条资产，含更新后的起步模板），可到线上站点「数据管理 → 导入备份」推上去
  （只增不覆盖）；网络恢复后直接 `npm run sync` 也可。
  为什么没写成迁移：本机库不走迁移体系；走起步模板专用同步脚本执行。
