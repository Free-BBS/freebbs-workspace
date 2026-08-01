# FreeBBS 后端数据契约现状收口与实施路线

> 任务：`TASK-2026-08-01-lbh-backend-contract-reconciliation`
> 负责人：`lbh`
> 方向：后端架构与数据库
> 基线日期：`2026-08-01`
> 文档状态：设计收口已完成；跨组契约仍为 `Proposed`；不包含产品代码或数据库迁移

## 1. 结论

2026-07-11 的 [V1.0 后端数据契约](backend-data-contract.md) 仍作为目标模型，但仓库已经出现一套可运行、直接可变的课程地图原型，以及新的发展端、RAG、Navigation 和 Info Sub-Agent。后续不能继续在现有表上无计划叠加字段，也不能把 Agent 分支直接合入主线。

推荐默认方案：

1. 将当前 `courses / course_map_* / course_material_managers` 定义为 **legacy compatibility model**，保留线上读取，不作为新的最终领域模型。
2. 下一条主站迁移编号从 **019** 开始；001–018 都视为已发布历史，不修改文件内容。
3. 先完成迁移治理、账号状态、授权审计和服务主体，再实施课程 canonical/revision。
4. 坐标、背景和未来视觉分组进入独立的地图布局 revision，不能混入知识点语义 revision。
5. 主站是课程、资料、讨论、学习和权限的唯一事实来源；Agent 不持有业务数据库凭据。
6. Web 与 Agent 在功能联调前由列明的 owner 共同批准 [Agent Gateway V1](contracts/agent-gateway-v1.md) 和 [RAG Manifest V1](contracts/rag-document-manifest-v1.md)；当前两份契约均为 `Proposed`，不是已冻结接口。
7. `Free-bbs-Development` 保持独立数据库和权限域，只复用主站稳定 UID，不共享表或跨库 FK。

## 2. 已核对的仓库基线

| 仓库 | 核对 ref | 2026-07-11 后的关键变化 | 对数据契约的影响 |
| --- | --- | --- | --- |
| `freebbs-web` | [`11e3d6f`](https://github.com/Free-BBS/freebbs-web/tree/11e3d6febedac0c96f4aa7cdfdc6196bd0e6d0e4) | 迁移 016 加密系统设置；017 课程地图和课程负责人；018 地图背景；管理员 UI 与 Agent 配置代理 | 课程已部分落地；原契约“没有课程表、从 016 开始”已过期 |
| `freebbs-agent/main` | [`53951b5`](https://github.com/Free-BBS/freebbs-agent/tree/53951b5269af4bfde18480dad64da25e84c40658) | 本地 RAG、自动路由、通过 UDS 读取主站模型配置 | 需要正式资料 revision、可见性和 citation 契约 |
| `freebbs-agent/rag_dev` | [`6d6e5e4`](https://github.com/Free-BBS/freebbs-agent/tree/6d6e5e47415180a5636d4719a0da8d9497b565a4) | Navigation Agent；与 main 已分叉，并跟踪模型与生成索引 | 不能整体合入 main；每个 replacement PR 独立从当时的 main 新建 |
| `freebbs-agent/rag-pr` | [`464a22f`](https://github.com/Free-BBS/freebbs-agent/tree/464a22fe065f9daf869bbb355ced9fe781c18ab6) | RAG 二阶段评测候选，历史中还包含可选择吸收的 hybrid/eval 变化 | 评测与生产算法分 PR；禁止把任意仓库 URL 直接提升为可信资料源 |
| Info Bridge Draft | [`44ab6fc`](https://github.com/Free-BBS/freebbs-agent/tree/44ab6fca68770aff42df21998c60587951c6e3ef) | 增加 Web→Agent 可信头和 Agent→Info 工具桥 | 主站尚未发送服务身份或可信委托；现有自填学号不能标为可信 |
| `subagent-eeinfo` | [`ed607d0`](https://github.com/Free-BBS/subagent-eeinfo/tree/ed607d0d7204698f3f97370cc67919f1a790d561) | 只读校园工具、UID/Cookie/job 隔离 | 需要明确本地 companion/中央服务部署形态和 owner-bound job 代理 |
| `Free-bbs-Development` | [`86119b2`](https://github.com/Free-BBS/Free-bbs-Development/tree/86119b2caed0a4e6d0e9f958e789d30ea9bd792f) | 独立发展端、MySQL Store、范围权限、审计和 checksum 迁移 | 可借鉴工程模式；其组织经验库不是课程知识点 |
| `sandbox` | [`6228707`](https://github.com/Free-BBS/sandbox/tree/62287071dcec3dabe9e6fdb757e46e0315e8e2b1) | 隔离执行服务和临时结果 | V1 固定由 Web policy gateway 调用；Agent 不持有 Sandbox 凭据 |
| `freebbs-workspace` | [`c4af763`](https://github.com/Free-BBS/freebbs-workspace/tree/c4af7635894a05edd4d4c71749458b3c7ccd671b) | 已合入 2026-07-11 后端数据契约 | 本文在该基线上修订，不把旧 review 结论自动套用于新版本 |

重要的 GitHub 协作事实：

- Web 的课程地图、编辑器和用户管理曾直接进入 main；GitHub 可见记录中未找到对应的跨方向契约评审载体；
- Agent 的 Navigation 在 `rag_dev`，RAG 二阶段在 `rag-pr`，Info Bridge Draft 仍以 `rag_dev` 为 base；
- 六个组织仓库在本次盘点时均没有 Open Issue，跨组依赖没有正式载体；
- [Development PR #2](https://github.com/Free-BBS/Free-bbs-Development/pull/2) 正在恢复被删除的长期运维文档；
- [Agent PR #6](https://github.com/Free-BBS/freebbs-agent/pull/6) 和 [Info 文档 PR #1](https://github.com/Free-BBS/subagent-eeinfo/pull/1) 仍为 Draft。

2026-08-01 通过 GitHub repository-ruleset API 读取到的**当前**默认分支规则如下；它们是外部可变事实，实现/合并前必须重查：

| 仓库 | 当前 active repository ruleset | 本文处置 |
| --- | --- | --- |
| `freebbs-web` | 默认分支禁止删除/非快进；必须经 PR 且至少 1 次批准 | 满足最低门槛后仍需后端/安全领域 reviewer |
| `freebbs-agent` | `main` 禁止删除/非快进；必须经 PR 且至少 1 次批准 | Agent owner 决定 replacement PR 和 reviewer |
| `Free-bbs-Development` | 默认分支禁止删除/非快进；必须经 PR；批准数为 0；要求 `verify/mysql-integration/e2e-memory/e2e-production` 四项检查 | 发展端 owner 决定是否增加批准要求，本任务不改规则 |
| `freebbs-workspace` / `subagent-eeinfo` | repository-ruleset API 未返回 active ruleset | 合并前采用人工 reviewer gate；由项目负责人/仓库管理员决定是否建规则 |
| `sandbox` | 默认分支只禁止删除/非快进，没有 PR 规则 | 涉及执行安全的改动仍需 PR 与安全 review；由仓库管理员配置强制规则 |

历史提交/PR 中存在直接进入主线或零批准合并的记录，但当前 API 不能证明当时的规则、管理员 bypass 或其他合入机制，本文不推断原因。保护规则的新增、变更和例外只由项目负责人/对应仓库管理员决定，后端设计任务只提出验收门槛。

## 3. 主站结构差异

### 3.1 三套结构来源仍不一致

| 来源 | 当前事实 | 风险 | 推荐处理 |
| --- | --- | --- | --- |
| `database/migrations/001..018` | 包含用户、讨论、AI、经济、系统设置和课程地图 | 历史迁移只有文件名 ledger，无 checksum；SQL 与 ledger insert 分两次执行 | 019 先升级 ledger 元数据；升级 runner、加 advisory lock/readiness 和真实 MySQL 测试 |
| `database/schema.sql` | 包含课程地图、经济和 AI，但缺少五张讨论表 | fresh schema 与完整迁移结果不同 | 由迁移生成或测试验证 snapshot；禁止手工形成第四套结构 |
| 后端启动 `ensure*` | 启动时建表、改列、写课程及信号系统节点种子 | 应用账号需 DDL；掩盖漏迁移；每次请求也可能执行 DDL | 迁移完成后只做 schema readiness，逐步删除 runtime DDL/seed |
| 目标数据契约 | canonical/revision、审核、发布、范围权限、学习与资料 | 尚未实现，部分命名与原型冲突 | 通过 019 之后 forward-only migration 增量实现 |

本次只能核对仓库定义，没有生产数据库访问权。首个实现 PR 合并前必须在受控环境只读采集 `SHOW CREATE TABLE`、索引、FK、字符集及 `schema_migrations`，不能把仓库快照假定为生产真实结构。

### 3.2 领域实现差异

| 领域 | 当前实现 | 与目标的主要差距 | 当前处置 |
| --- | --- | --- | --- |
| 课程 | 4 门固定课程：`math / signals / circuits / digital` | 无公共 ID、revision、审核/发布状态 | 保留 slug 作为 alias；新增不可猜 public ID |
| 课程人员 | `course_material_managers(course_id,user_id)` | 一个 grant 同时获得全部编辑效果；无角色、历史、过期和理由 | 回填为明确 scoped grants；不得自动授 reviewer |
| 地图节点 | 标题、摘要、Markdown、XY 同一可变行 | 语义、正文和布局耦合；覆盖写；硬删除 | 分解为全局 KP 候选、课程 context revision 和布局 position |
| 地图边 | `ordered / related`，直接可变 | 无 revision、审核、发布、环检测 | `related` 原样映射；`ordered` 暂映射 `sequence`，不得自动推断为 prerequisite |
| 地图背景 | 一个公开 `background_url` | 无 revision、扫描、版权和私有存储 | 迁入布局 revision；旧 URL 只作临时 compatibility 字段 |
| 正式资料 | 仅节点 Markdown、公开图片和 RAG 目录 | 无资料 canonical、投稿、扫描、版权、绑定和访问级别 | 不把任意目录文件提升为正式资料；先建资源工作流 |
| 讨论 | 帖子软删、评论/反应/版主已存在 | 评论软删、举报案件、课程/KP 关联、匿名 DTO、幂等不足 | 增量扩展原表，不另建第二个论坛 |
| 学习记录 | 未实现 | path/session/event/attempt/progress 全缺 | 在课程 revision 稳定后实现 |
| 账号与权限 | `role`、`is_admin`、课程负责人、版主并列 | 无 status/token version/step-up/授权事件/服务主体 | 先于课程内容实施权限基础 |
| 稳定 UID | `users.uid` 是 `VARCHAR(32) NULL UNIQUE`；启动时只回填空值 | 跨服务 subject 仍可能为空；DB 未强制不可变 | 盘点、幂等回填、改为 `NOT NULL UNIQUE`；应用禁止修改并补契约测试 |
| Agent 网关 | Web 发送 PII JSON，无服务认证 | 浏览器字段可影响路由和上下文；Info Bridge 无法直接接通 | 采用短期 delegation、服务身份和请求白名单 |

## 4. 数据与服务归属

详细决策见 [ADR-0001](adr/0001-service-data-ownership.md)。整体关系如下：

```mermaid
flowchart LR
    Browser["Browser"] -->|"user JWT"| Web["freebbs-web"]
    Web -->|"stable UID only"| Dev["Development API"]
    Web -->|"service auth + short delegation"| Agent["freebbs-agent"]
    Web -->|"authorized job"| Sandbox["sandbox"]
    Agent -->|"versioned read-only tool call"| Info["subagent-eeinfo"]
    WebDB[("free_bbs\nsource of truth")]
    DevDB[("free_bbs_development")]
    Index[("RAG derived index")]
    Web <--> WebDB
    Dev <--> DevDB
    Agent <--> Index
    Web -.->|"published manifest"| Index
```

边界规则：

- 无跨数据库 FK、共享数据库账号或 Agent 直连主站核心表；
- 主站 `users.uid` 是内部身份根，并作为 Development 身份契约的稳定 subject；Gateway 启用前必须完成 null/空/重复盘点、幂等回填、`NOT NULL UNIQUE` 和不可修改测试。Agent/Info 委托只向各自 audience 暴露随机 pairwise subject 与短期 object-authz context，不暴露基础 UID；Info subject 只在签名后加密给 Info 的 token 内，Agent 只转发 opaque JWE；内部 BIGINT 留在本服务；
- 当前 `student_id` 是自填声明，不是已验证校园身份；
- 下游 Cookie、Token、验证码和完整私人数据不进入主 Agent 模型；
- 所有 Agent 写回都作为 suggestion/job result，经主站重新校验后落库。

## 5. Legacy 课程地图迁移设计

### 5.1 字段映射

| 当前字段/表 | 目标实体 | 迁移规则 |
| --- | --- | --- |
| `courses.id` | 保留为内部 course canonical ID | 不重建主键；新增 `public_id`、working/published pointer 和状态 |
| `courses.slug` | course 稳定 alias | 保留 `math/signals/circuits/digital`；不作为跨服务 canonical ID |
| `courses.name/summary/description/sort_order` | 首个 `course_revision` | 生成 version 1；是否标为已发布必须由课程负责人确认并留审计 |
| `courses.code` | `course_revision.alternate_name` 兼容字段 | 现有值是 `Signals and Systems` 等英文展示名，不写入稳定 `course_code`；`course_code` 先为 null，待负责人确认正式课程号 |
| `courses.board_slug` | legacy course→board alias/projection | 迁移期保留旧 GET 的 `boardSlug`；不推断课程与讨论版一对一，正式关联需单独审核 |
| `courses.is_active` | canonical publication/cutover visibility | `0` 默认迁为 `unpublished` 且不进入兼容列表，不擅自声称曾发布后归档；`1` 在 cutover 前仍由 legacy adapter 展示，只有 exact revision 审核发布后才转为 target `published` |
| `course_map_nodes.node_id` | `legacy_node_key` | 保留 `SS-01-01` 等值用于旧 API 和导入追踪；生成新的 `kp_`/`ckp_` public ID |
| 节点 `title/summary` | course context revision 的 `display_title/display_summary`；另可生成 origin-course 全局 KP 候选草稿 | 兼容公开读取只用 published course context；候选未经 curator 不进入全局总图谱，也不能作为旧 DTO 的公开补值 |
| `document_markdown` | course context revision 的 `course_context_markdown` | 计算 checksum；不得继续原地覆盖已发布正文 |
| `position_x/position_y` | layout revision 的 node position | 与知识语义分离；旧坐标全部进入默认布局 `legacy-default` |
| `course_map_settings.background_url` | layout revision 背景 | 临时保存为 legacy URL；扫描和版权确认后才可提升为正式资源 revision |
| edge `related` | symmetric course relation `related` | 迁移时按 binary node ID 排序为 unordered canonical endpoints，不保留方向；正反向/重复行先分组，完全相同则只保留一条并写 dedupe 报告，任何属性冲突都阻断该课程 cutover；发布前校验两端同课程且均有 published pointer，graph checksum 绑定 exact endpoint/relation revision 集合 |
| edge `ordered` | course relation `sequence` | 只表示展示/学习顺序；不得自动当作 `prerequisite` |
| `course_material_managers` | scoped staff assignments | 由 021 权限迁移作为唯一 writer，只回填 `contributor`，不自动授予可管理成员的 `course_admin` 或 `reviewer`；每条导入授权由当前平台管理员批准，记录实际 `granted_by`、执行时 `granted_at`、明确理由和 legacy source reference，不伪造历史 actor/time；023 只核验/消费映射，首次发布另由课程负责人确认 |

### 5.2 独立地图布局模型

目标表：

| 表 | 核心字段 | 说明 |
| --- | --- | --- |
| `course_map_layouts` | `id, public_id, course_id, layout_key, working_revision_id, published_revision_id, publication_status, lock_version` | 稳定布局 canonical；一个课程可有多个布局 |
| `course_map_layout_revisions` | `layout_id, course_id, version_no, title, legacy_background_url, canvas_width, canvas_height, review_status, content_checksum`；资料阶段再加 `background_resource_id, background_resource_revision_id` | 不可变布局版本；022 不创建指向尚不存在资料表的 FK；024 用 `(course_id, background_resource_id)→learning_resources(owner_course_id,id)` 和 `(background_resource_id, background_resource_revision_id)→learning_resource_revisions(entity_id,id)` 保证同课程 exact revision |
| `course_map_layout_node_positions` | `layout_revision_id, course_id, course_knowledge_point_id, position_x, position_y, width, height, style_json` | 用两组复合 FK 保证 layout revision、position 和 context 同课程；位置不写回知识点 revision |

默认只迁移一个 `layout_key=legacy-default`。V1 暂不设计自由多态组件；未来需要视觉分组时新增 typed group 表，不把任意 HTML/CSS 写入 `style_json`。

layout `content_checksum` 覆盖布局 header 与按 course-context public ID 排序后的全部 position 子行，使用 RFC 8785 canonical JSON；style object key 排序，null/空值严格区分。任何 position/style 变化都必须产生新 layout revision 和新 checksum。

### 5.3 API 兼容策略

- 每门课程增加 migration/cutover 状态。兼容 adapter 同时覆盖现有 `GET /api/courses`、`GET /api/courses/:slug/map` 和 `GET /api/courses/:slug/map/nodes/:nodeId`：课程列表合并未 cutover 的 active legacy 行与已 cutover 的 published 行并按 slug 去重；节点详情在 cutover 后通过 `legacy_node_key` 投影；target `sequence` 在旧 map DTO 中反投影为 `ordered`；
- 先在不切流时从 legacy 高水位预回填 working revisions 和映射报告；随后在短维护窗口冻结该课程 legacy 写，记录 row counts/`MAX(updated_at)`/`legacy-map-v1` checksum，补齐尾差，若 payload 改变则生成新的 exact revisions，再完成全量 checksum 对账；
- 独立 reviewer 对冻结后的 exact revision/checksum 作最终批准，course_admin 发布这些 exact revisions；全部成功后才原子切换 list/map/node-detail 的读源。若窗口内无法完成对账和人审，必须解冻并在下个窗口重新预回填，不能先发布未经最终对账的版本；
- 新管理 API 只写 working revision；旧写路由必须委托给同一个领域服务，禁止双写 legacy 与新表；
- 在新编辑器完成 working revision 支持前，旧地图继续作为兼容原型，但不得新增新的领域字段；切换高水位后 legacy 写必须保持冻结，不能出现未捕获的尾部更新；
- 切换采用 read adapter + 对账，不采用一次性删表；所有节点、边、Markdown 和布局 checksum 对齐后再退役旧表；
- 在切流后尚未接受任何新系统写入的有限观察窗口内，可只切回冻结的 legacy snapshot；一旦新系统已有新 revision/授权写入，必须先从当前 published revisions 重建并核对只读 legacy projection，不能盲切到过期 snapshot。回滚不删除已写入的新 revision。

`legacy-map-v1` checksum 使用 RFC 8785 canonical JSON：课程内节点按 binary `node_id`、边按 source/target/type 排序；明确区分 null 与空字符串；Markdown、标题和摘要按数据库读出的 Unicode 字符串原样参与计算，不 trim、不折叠空白；坐标按整数编码；排除 `created_at/updated_at`。冻结前后的 row counts、`MAX(updated_at)`、聚合 checksum 和逐行 checksum 都写入迁移报告。

## 6. 迁移与实现顺序

建议的依赖关系：

```mermaid
flowchart TD
    A["真实 Schema 基线与迁移 runner"] --> B["账号状态、审计、step-up"]
    B --> C["scoped grants 与 service principals"]
    J["Agent 分支收敛"] --> K["Agent Gateway 实现"]
    C --> K
    C --> D["课程、章节、KP canonical/revision"]
    D --> E["legacy map backfill + compatibility adapter"]
    D --> L["自测内容 revision 与发布"]
    E --> F["资料、投稿、扫描与 RAG manifest"]
    D --> G["讨论课程/KP 关联与匿名治理"]
    L --> H["学习 session/event/attempt/progress"]
    K --> I["Agent/RAG 联调与索引切流"]
    F --> I
```

建议迁移编号是实现规划，不代表本任务已经创建 SQL：

| 阶段 | 建议迁移/改动 | 退出条件 |
| --- | --- | --- |
| Gate 0 | 只读生产基线；采集 database engine/version/`sql_mode`/collation；设计 ledger adoption、019 单 migrator 维护窗口、advisory lock、readiness 和生产版本匹配的 fresh/upgrade CI | 迁移、schema snapshot、runtime schema 和目标库差异可解释；重复/并发/部分失败有测试；019 rollout 可阻止并发旧 runner |
| 019 | `migration_ledger_v2` | 维护窗口内只由一个旧 runner 执行；只给 ledger 增加向后兼容的 nullable checksum/provenance 字段并可安全重试，不宣称历史 migration 已验证 |
| Runner V2 adoption | 锁定后核对 001–019 文件名、结构 postcondition 和基线报告，再把当前仓库 hash 标为 `adopted`；未来新 migration 标为 `verified` | readiness 拒绝空 checksum、未知文件、hash drift 和未签署 adoption；记录 adopted hash 不能证明当年实际执行字节 |
| 020 | `account_security_audit_and_principal_identity` | UID `NOT NULL UNIQUE` 且不可由 API 修改；account status/token version/request ID/step-up；先建最小 service principal identity、Web-only pairwise subject mapping 和短期 object-authorization context persistence，再让 audit FK 支持 user/service actor |
| 021 | `scoped_capabilities_and_service_principals` | 增加 principal capabilities、课程/平台/版块授权；作为 legacy manager→contributor grant 的唯一 import writer，范围、历史、过期、实际批准者和理由完整 |
| 022 | `course_content_revisions` | 课程、章节、全局 KP、课程 context、关系和布局支持 draft/review/publish；布局暂只保存 legacy 背景字段 |
| 023 | `course_map_legacy_backfill` | 逐课程冻结、高水位、节点/边/正文/坐标/背景 checksum 对账和 legacy/published read cutover 可用 |
| 024 | `learning_resources_and_submissions` | 私有上传、扫描、版权、资料 revision/绑定和投稿审核；此时再给 layout 增加 `background_resource_revision_id` FK |
| 025 | `agent_jobs_and_processing_status` | manifest、outbox、独立认证的 idempotent index job、批准的 index profile、immutable index result、chunk ledger、snapshot/result epochs/read leases、system cancellation event、citation 和失效闭环 |
| 后续 | 自测内容 revision/审核发布及 `primary_self_test_id` FK；讨论治理；学习事件和进度；旧路径退役 | 各任务在真实基线后另取不冲突编号；权限/隐私/MySQL 集成测试通过，生产应用账号取消 DDL 权限 |

如果真实数据库基线显示 019 已被部署或存在未登记 DDL，必须选择下一个空闲编号；不得覆盖、改名或重写已执行文件。

020 只承载 Gateway 启用前必需的 identity/pairwise/authz-context 基础；invocation、异步 job、index result/read lease 和取消投递投影统一进入预期 025。Gateway 的 contract/fixture 与 Agent 侧默认关闭实现可以先行，但 Info/job-backed 路由必须等 025 生效。若实现评审确认还需要独立 Gateway migration，必须在任何并行 PR 开始前由 Web owner 统一预约下一个空闲编号并整体顺延后表，禁止与预期 022–025 各自抢号。

迁移守则：

- historical migration 文件只读；001–018 首次只能在结构 postcondition 和人工基线报告通过后“采纳当前仓库 hash”，不能声称证明了当初执行的字节；019 之后由 V2 runner 在执行时记录并验证 checksum；
- MySQL DDL 可能隐式提交，不能把 `beginTransaction/rollback` 当作多条 DDL 的原子保证；
- migration 必须可在部分 DDL 已成功、ledger 未写入的情况下安全重试，并核对结构而非只忽略错误；
- 业务启动只做 readiness，不自动 CREATE/ALTER/seed；
- fresh install、001–018 upgrade、生产形状 snapshot upgrade 三条路径分别测试；
- 任何 backfill 先 dry-run 数量/checksum，再小批执行并保留可恢复映射表。

分阶段 FK 规则：022 不创建指向尚未存在的 `learning_resource_revisions` 或 `self_tests` 的 FK。024 资料表就绪后同时增加 `background_resource_id/background_resource_revision_id` 及两组同课程/exact-revision 复合 FK；`primary_self_test_id` 由独立自测内容任务在 canonical/revision 表就绪后增加。目标模型可以描述最终关系，但每个 migration 必须只引用当前已经存在并已验证的表。

## 7. Web 与 Agent 的联合契约

### 7.1 Agent Gateway

以 [Agent Gateway V1](contracts/agent-gateway-v1.md) 为默认：

- 浏览器只交用户意图和 allowlisted `agentHint`；
- Web 使用独立服务 Token + 默认 30 秒、最长 60 秒的短期 delegation；
- delegation 只含 Agent 专属 pairwise subject、request/body 绑定、token version、最小 scopes 和短期 `authzContextId`；基础 UID 只留在 Web；
- 当前自填学号、姓名、用户名和任意 JSON context 不进入 Agent 可信上下文；
- Info/Sandbox job 由 Web 做 owner-bound 代理；Info 第二跳 token 必须 sign-then-encrypt，Agent 不得看到 `ips_` inner claims；active 用户操作使用短期 delegation 交集，停用/撤权后的取消使用独立 keyset、exact job-bound、只能缩权的 system cancellation assertion；
- Web、Agent、Info、Sandbox、RAG index-control/result 的服务 Token 不复用；user delegation、system cancellation、Info invocation 和 RAG index-job assertion 的 keyset 也不复用。

### 7.2 RAG Manifest 与 citation

以 [RAG Manifest V1](contracts/rag-document-manifest-v1.md) 为默认：

- 只有已批准、已发布、已扫描且 `rag_enabled` 的 exact revision 进入不可变快照；
- Agent 分别保存批准的 index profile、immutable index result、resource revision checksum、源内容 checksum、索引文档 checksum、chunk ID/checksum 和 access class；
- 查询前过滤，回答后主站复核 citation 与当前可见性；
- 撤回或权限收紧即时 fail closed，不能等待下一次索引完成；
- 学术课程、发展端组织经验、校园实时信息和私人数据使用不同 source namespace。

### 7.3 建议新增的主站投影表

| 表 | 用途 | 隐私默认 |
| --- | --- | --- |
| `agent_invocations` | 调用主体、Agent/version、状态、耗时、字节/token 和稳定错误码 | 不保存完整 prompt/answer |
| `agent_tool_executions` | 工具、下游服务、状态和外部 job reference | 不保存 Cookie/Token/原始凭据 |
| `agent_jobs` | owner、scope、幂等键、外部 job、状态、过期和安全结果定位 | owner-only；过期清理 |
| `rag_index_chunk_ledger` | active/built result 的 original job、index profile/result、source namespace、snapshot、resource/revision/checksum、chunk ID/checksum/ordinal 和 result checksum | 不保存 chunk 正文；chunk identity 为 exact result + revision + local chunk ID；仅供模型注入前 lease 与响应 evidence 复核 |
| `agent_source_citations` | source namespace、exact resource revision、revision/source/document/chunk checksum | 只记录业务 ID 与摘要元数据 |
| `agent_recommendations` | Agent 候选、上下文版本、来源和用户确认状态 | 候选不直接变成业务事实 |

这些表由主站拥有。Agent 只通过窄接口报告状态和结果，不获得表级凭据。本节是逻辑投影清单，不伪造尚未核对真实 MySQL 基线的 DDL；024/025 实现 PR 在写 migration 前必须补齐每张表的字段类型、内部/公共 ID、FK、唯一约束、查询索引、状态机、保留期和 writer capability matrix，并由 Web/Agent owner 共同批准。

## 8. Agent 分支收敛与协作顺序

Agent 分支收敛是 [独立任务](tasks.md#task-2026-08-01-agent-branch-convergence)，只交付 branch inventory、supersession 记录和仓库 CI guard，不实现 Gateway、Navigation、RAG 或 Info 产品代码。默认顺序由 Agent owner 确认：

1. 每个 replacement PR 都从当时的 `main` 新建；不合并 `rag_dev`，不把一个长期“集成分支”当作新的事实主线；
2. convergence task 先登记每个现有 branch/PR 的 replacement task、owner、base 与 superseded/retained/closed 处置，并单独提交大文件/Secret CI guard；
3. Gateway task 再提交只含 auth/schema hardening 的 Agent PR，不夹带 Navigation、Info 或 RAG 算法变化；
4. Navigation 以 `a3315cf` 为行为参考单独适配，不整体 cherry-pick 其中超出 Navigation 范围的 smart-chunking 代码/产物或静态配置密钥模式；
5. RAG 将 `464a22f` 的评测候选与生产算法分开；只选择性吸收 `159c0a4` 的 hybrid/eval 内容，禁止任意 `--repo-url` 抓取进入正式知识源；
6. Info 在第二跳 token exchange、endpoint capability 和部署形态获批后重新实现，不仅把 `44ab6fc` Draft 换 base。Backend/DB 组不代替 Agent owner 合并、关闭或重写这些分支。

协作分工：

| 事项 | 后端/数据库组 | Agent 组 | Info/Sandbox/发展端 | 共同验收 |
| --- | --- | --- | --- | --- |
| 身份与权限 | 唯一裁决、基础 UID、pairwise subject、delegation、capability | 校验且不扩大 | Info 按 `ips_` 隔离；发展端只消费基础 UID | 伪造、过期、跨 subject/job、撤权测试 |
| 正式资料 | exact published revision、可见性、manifest | chunk/index/retrieve | 发展端使用独立 namespace | checksum、撤回、访问收紧 |
| 学习路径/自测 | 保存草稿/确认和最终事实 | 返回候选 | Sandbox 只执行受控 job | 幂等、版本绑定、owner-only |
| 讨论与机器人 | 匿名化、限流、审计、持久化 | 生成文本/风险建议 | — | treehole 无身份泄露、重放安全 |
| 异步任务 | owner、scope、状态和保留元数据 | 执行状态和稳定结果 | Info Cookie/job 按 `ips_` 隔离；Sandbox 配额 | 重启、超时、取消、跨 subject/job |
| 契约 | 维护业务语义和发布规则 | 维护消费端与 response envelope | 维护工具 manifest | JSON Schema/OpenAPI fixture + E2E |

推荐 PR 顺序：

1. workspace：本收口文档、ADR、契约和任务拆分；
2. Agent：确认分支收敛任务和 supersession 关系；每项实现继续从 main 独立开 PR；
3. Web：迁移 runner/readiness 与真实 MySQL CI；
4. Web：账号状态、授权和服务主体；
5. Web + Agent：批准 Gateway 契约，先共享 fixture，再分别提交 main-based、默认关闭的 service-auth/delegation/general Gateway 实现 PR；该阶段只依赖 020/021，不启用 Info/job-backed 路由；
6. Web：课程 canonical/revision 和 legacy adapter；
7. Web + Agent：完成 024/025 后联调 RAG manifest、index profile/result、index job、read lease 和 citation；
8. Web + Agent + Info：在 025 的 job/outbox/system-cancellation 投影就绪后单独实现 owner-bound Info execute/status/lease/cancel，不回塞 Gateway foundation PR。

## 9. 验收门槛

任何迁移、权限或 Agent 集成 PR 都必须至少满足：

- 有正式 task/Issue、依赖、owner、回滚方式和验收条件；
- 至少一名后端/安全方向 reviewer；不得管理员绕过后直接推 main；
- migration fresh/upgrade/retry/concurrency/checksum 测试；
- 权限拒绝路径覆盖 anonymous、suspended、过期 grant、跨 scope、伪造 actor 和旧 token；
- Agent 覆盖错误服务 Token、伪造 JSON 身份、跨 UID job、超时、pending、partial、撤回 citation；
- 生产错误不泄露 SQL、路径、Token、Cookie、学号或上游原始结果；
- 监控至少包含 migration/readiness、Agent 延迟/错误、job 积压、索引版本和审计写失败；
- 文档、OpenAPI/Schema fixture、代码和部署配置在同一变更内保持一致。

## 10. 假设、开放问题与推荐默认

| 主题 | 已知/未知 | 推荐默认 | 何时重开 |
| --- | --- | --- | --- |
| 生产真实 schema | 本次没有数据库访问 | 首个实现 PR 前只读盘点，不据仓库快照猜生产结构 | 获取目标环境只读连接时 |
| 4 门课程 | 017 已落地固定 slug 和中文名 | 保留为 legacy alias；内容需课程组确认后才算正式 published | 课程负责人确认初始发布时 |
| 节点 ID | Web 使用 `SS-*`，Agent 规划还出现其他 key | 主站 opaque public ID 权威；旧 key 都是 alias/import key | 完成 ID 映射 fixture 后 |
| `ordered` 含义 | 可能是布局顺序，也可能暗示先修 | 默认映射 `sequence`，不自动转 prerequisite | 课程组逐边确认时 |
| 地图背景 | 当前是公开 URL | 迁入布局 revision 的临时 legacy 字段；正式化前扫描/版权审核 | 资源工作流上线时 |
| Info 部署 | 本地伴随或中央服务未定 | `auto_authenticate=false`；不承诺生产自动登录 | 运维和隐私方案确定时 |
| Info 数据真实性 | 当前 `thu_info_search` 可能返回演示数据 | 明确返回 `dataKind=demo` 且生产 capability 默认关闭，不宣称实时校园数据 | Info owner 提供真实来源、部署和验收证据时 |
| 学号可信度 | 当前仅格式校验 | 视为 unverified，不传 Agent | 官方 CAS/学籍核验完成时 |
| Agent 持久 job | Info 当前主要为内存状态 | 主站持久 owner/auth 状态；下游需可恢复或可重新调度 | 生产联调前 |
| migration ledger 升级 | 当前只有 filename | 先设计兼容 backfill/checksum，再强制 readiness；不改历史 SQL | 真实 ledger 盘点后 |
| 实施语言/模块化 | Web 后端仍是大型 CommonJS 文件 | 先按 JS 领域模块抽取，不以 TypeScript 全量重写阻塞安全基础 | 单独重构任务获批时 |

以上默认方案允许设计和测试先行，不需要等待新的产品说明；凡涉及生产数据库实际结构、学校身份核验或部署拓扑的事实，必须在实现前用环境证据确认。

## 11. 本轮交付边界

本任务完成的是仓库事实收口、目标修订、迁移顺序、数据归属和跨仓契约草案，不执行：

- SQL migration、backfill 或数据库连接；
- Web、Agent、Info、Sandbox 产品代码；
- 分支合并、Secret 配置、部署或生产数据读取；
- 将任何 Draft PR 标记 ready 或代替仓库负责人批准。

后续实施任务以 [任务台账](tasks.md) 中的依赖顺序为准。
