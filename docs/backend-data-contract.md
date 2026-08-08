# FreeBBS V1.0 后端数据契约草案

> 任务：`TASK-2026-07-11-lbh-backend-data-contract`<br>
> 负责人：`lbh`<br>
> 方向：后端架构与数据库<br>
> 交付日期：`2026-07-11`<br>
> 文档状态：目标设计；2026-08-01 的仓库现状与实施修订见 [数据契约收口文档](backend-contract-reconciliation-2026-08-01.md)

## 1. 结论与推荐默认方案

本设计建议在现有 Express + MySQL 原型上做兼容式扩展，不在本任务中实现代码或迁移。V1.0 的默认方案是：

1. 课程、章节、规范知识点、正式资料采用“草稿—审核—发布—归档”流程，普通用户不能直接修改正式数据。
2. 全局知识点与课程语境分离；用户的学习、复习、进度和讨论知识点标签均锚定到“课程知识点”，避免跨课程语境混用。
3. 学习记录采用“不可变事件/评测事实 + 可重算进度投影”，用户和 Agent 都不能直接提交完成度星、有效复习或分数。
4. 权限采用强范围、强外键的 V1 模型：全局管理员、课程职务、版块版主分别存储；`student`、`TA`、`teacher` 是身份信息，不自动获得管理权限。
5. 匿名树洞只在前台匿名，数据库仍保存真实作者；公共 DTO 与知识讨论 DTO 分开，禁止泄露可关联身份的字段。
6. 新 API 延续现有 `/api`、camelCase 和顶层资源字段，采用加法兼容；管理面使用 `/api/admin/*`，但实际权限按 capability 和对象范围判断，不等同于只允许全局 `admin`。
7. 主数据、讨论处置、权限、学习记录均默认软删除或追加纠正记录；不可逆硬删除留待数据保留政策确定后再设计。
8. Agent 只能返回建议、标签、风险标记或判分候选；关键写入必须由后端受控接口校验、落库并审计。

本文中的“默认”是为了在产品细节缺失时让后续开发可继续推进；所有假设和仍待决定的问题集中列在第 11 节。

## 2. 范围与非目标

### 2.1 本文覆盖

- 课程、章节、全局知识点、课程知识点及知识图谱关系；
- 学习资料、资料绑定与普通用户资料投稿；
- 知识讨论、匿名树洞、评论、反应、举报和审核；
- 学习路径、学习会话、学习事件、自测记录、个人标注与进度投影；
- 用户全局角色、课程范围职务、版块范围版主和管理审计；
- 对应的公开、本人、管理和审核 API 草案；
- 写权限矩阵、状态迁移、隐私边界和实施风险。

### 2.2 本文不覆盖

- 不编写 SQL 迁移、Express 路由、前端页面或产品代码；
- 不确认迁移 017 中四门种子课程的内容是否已经获得课程负责人正式发布批准；
- 不定义完整通知、时间表、激励账本或商城；Agent 跨服务信任和 RAG 快照另见 `docs/contracts/`；
- 不给出完成度星和“有效复习”的最终业务公式；
- 不替代后续 OpenAPI、数据库迁移计划、安全测试计划和数据保留政策。

## 3. 仓库事实与兼容基线

以下事实按 `freebbs-web@11e3d6f`、`freebbs-agent@53951b5` 和 2026-08-01 的组织仓库状态修订：

- 主站仍是静态前端 + Express API + MySQL，主要 API 集中在约 4.8k 行的 `backend/server.js`。
- 主站迁移已到 018。016 增加加密系统设置；017 增加 `courses`、`course_material_managers`、`course_map_nodes` 和 `course_map_edges`；018 增加 `course_map_settings`。下一条迁移必须从 019 或真实目标库中的下一个空闲编号开始；推荐 019 先升级 legacy migration ledger，再实施业务迁移。
- 017 已写入 `math / signals / circuits / digital` 四门种子课程；这些 slug 是 legacy alias，不能替代新契约的 opaque public ID，也不代表课程内容已经通过正式审核发布。
- 当前课程地图把标题、摘要、Markdown、XY 坐标放在同一可变节点行，只有 `ordered / related` 两种边；保存后立即公开、删除会级联，尚无 revision、审核、发布、乐观锁或审计。
- `course_material_managers` 只有一个无历史、无过期的管理标记；全局 `is_admin` 自动拥有课程编辑权。`role / is_admin / course manager / moderator` 仍是并列权限来源。
- `database/schema.sql` 仍缺少讨论表；迁移、schema snapshot 和启动/请求时的 `ensure*` DDL/seed 是三套结构来源。生产实现前必须以目标库 `SHOW CREATE TABLE` 为准。
- 讨论区已有帖子、评论、反应、版主、置顶、精华和帖子软删除；评论软删除、举报案件、课程/KP 关联和匿名 DTO 仍未实现。
- Agent main 已有 RAG 和通过 UDS 读取主站模型配置；Navigation、RAG 二阶段和 Info Bridge 仍分散在非 main 分支。Web 当前把姓名、用户名和自填学号放进普通 Agent JSON，且尚无 Web→Agent 服务认证。
- `Free-bbs-Development` 是独立应用和独立数据库；其组织 `knowledge_entries` 不是学术课程知识点，只通过稳定 UID/API 与主站协作。
- 现有 API 继续使用 `/api/*`、JSON camelCase 和 Bearer JWT；部分 500 响应仍返回原始 `error.message`，新接口和跨服务代理不得复制。

因此，本文仍是目标数据契约，不代表这些能力已经实现。当前课程地图定义为 legacy compatibility model；具体差异、映射和 Agent 边界以 [2026-08-01 收口文档](backend-contract-reconciliation-2026-08-01.md) 为准。后续只使用 forward-only migration，不修改 001–018，并同步消除 schema/runtime drift。

## 4. 全局数据约定

### 4.1 ID、命名与时间

| 项目 | 推荐约定 |
| --- | --- |
| 数据库命名 | 表名和字段名使用 `snake_case`；API 字段使用现有的 `camelCase`。 |
| 内部主键 | `BIGINT AUTO_INCREMENT`（有符号），与现有 `users.id`、`discussion_*.id` 保持 FK 类型兼容；只用于数据库 FK，不进入新 URL 或公共 DTO。 |
| 公共 ID | `VARCHAR(32) NOT NULL UNIQUE`，使用不可猜测、带类型前缀的 ID，例如 `crs_`、`chp_`、`kp_`、`ckp_`、`res_`、`lsn_`。 |
| 跨服务用户主体 | `users.uid` 是 Web 内部身份根和 Development 身份契约的稳定 subject；Agent 与 Info 各使用 Web 持久化的随机 pairwise subject（例如 `aps_` / `ips_`），下游不能获得基础 UID 或彼此的 subject。 |
| 字符集 | MySQL `utf8mb4`；保持现仓库兼容排序规则，实施时统一核对。 |
| 时间 | 数据库存 UTC `DATETIME(3)`；API 输出 ISO 8601 UTC 字符串。 |
| 布尔值 | MySQL `TINYINT(1)`，并加默认值和允许值约束。 |
| 可扩展状态 | `VARCHAR(24/32)` + `CHECK` + 后端白名单，不继续扩大 MySQL `ENUM`。 |
| 外部 ID 解析 | 新实体只接受公共 ID；旧帖子 numeric ID 仅作为兼容入口保留，不推广到新实体。 |

### 4.2 内容 canonical + revision 模型

课程、章节、全局知识点、课程知识点、图关系、地图布局、正式资料、资料绑定和快速自测均使用“稳定 canonical 行 + 不可变 revision 行”，而不是把草稿和线上版本混在一行。

canonical 行只保存稳定身份、父级 FK 和版本指针：

```text
id, public_id
working_revision_id: BIGINT NULL
published_revision_id: BIGINT NULL
publication_status: unpublished | published | archived
lock_version: INT UNSIGNED
created_at, updated_at
```

对应 revision 行保存全部可变业务字段及审核状态：

```text
id: BIGINT AUTO_INCREMENT
public_id: VARCHAR(32) NOT NULL UNIQUE
entity_id: BIGINT NOT NULL
version_no: INT UNSIGNED NOT NULL
review_status: draft | pending | approved | rejected
content_checksum: CHAR(64) NOT NULL
created_by, reviewed_by: BIGINT NULL
created_at, reviewed_at: DATETIME(3)
review_note: VARCHAR(1000) NULL
<该实体的标题、正文、排序、权重、绑定属性等可变字段>
UNIQUE(entity_id, version_no)
```

通用 revision `content_checksum` 是 revision 业务 payload 的 `revisionChecksum`。固定 payload 包含 `schemaVersion`、该实体的全部版本化业务字段，以及按契约稳定排序的不可变子行；影响业务语义的关联以目标 stable public ID 表示，不能哈希环境相关的 BIGINT FK。固定排除 `id / public_id / entity_id / version_no / content_checksum`、canonical pointer/publication status/lock version、审核与审计 actor/status/note，以及创建、提交、审核时间。按该实体版本化 schema 生成 RFC 8785 canonical JSON 后，对 UTF-8 字节计算 SHA-256 小写十六进制；exact revision 身份始终另以 `(revision public_id, version_no, content_checksum)` 绑定。资料的 `checksum_sha256` 另表示源内容原始字节 checksum，不能与 revision payload checksum 混用；布局等含不可变子行的实体必须把排序后的子行纳入 payload。

推荐的强 FK revision 表包括：

```text
course_revisions
chapter_revisions
knowledge_point_revisions
course_knowledge_point_revisions
knowledge_point_relation_revisions
course_knowledge_point_relation_revisions
course_map_layout_revisions
learning_resource_revisions
course_resource_revisions
chapter_resource_revisions
course_knowledge_point_resource_revisions
self_test_revisions
```

约束与读写规则：

- 公开读取只 join `published_revision_id`；管理面读取 `working_revision_id`；
- 跨服务、审核请求、API DTO 和 citation 使用 revision 的 opaque `public_id`，不得暴露 revision 内部 BIGINT；
- 每个 revision 表增加 `UNIQUE(entity_id, id)`，canonical 的 working/published 指针使用包含 canonical ID 的复合 FK，禁止把 A 实体指向 B 实体的 revision；
- revision 的业务 payload 和 checksum 插入后不可修改；`review_status/reviewed_by/reviewed_at` 仅作白名单生命周期迁移；任何内容编辑都插入新 revision 并移动 `working_revision_id`；
- 编辑已发布内容时以 published revision 为基线创建新的 `draft`，只更新 `working_revision_id`，线上指针不变；
- 审核请求必须绑定一个不可变 revision ID、`version_no` 和 `content_checksum`；
- 发布只允许把“该 exact revision 已获 approved 决定”的 revision 赋给 `published_revision_id`，同一事务更新发布指针和审计；
- 关系、章节排序和资料绑定的可变字段同样进入 revision，管理更新不得修改 published revision 正在引用的数据；
- `publication_status = published` 时 `published_revision_id` 必须非空，且该 revision 必须有有效 approved review；
- `lock_version` 每次变更 canonical 指针时递增，管理 PATCH/发布/重排必须带 `If-Match`；
- `created_by` 等操作者 FK 使用 `ON DELETE SET NULL`，主内容 FK 默认 `RESTRICT`。

### 4.3 删除、审计与敏感数据

- 课程、章节、知识点和资料以 `archived` 代替业务硬删；
- 帖子、评论和用户学习产物使用 `deleted_at / deleted_by / delete_reason` 软删除；
- 学习事件和评测记录不原地删除或改分，错误通过 `correction` 或 `supersedes_id` 追加修正；
- 用户注销默认先停用账号并匿名化 PII，社区内容保留 tombstone；
- 审计日志不得记录密码、token、验证码、完整私人笔记、完整 AI 对话或未脱敏的自测答案；
- 受限文件只存私有 `storage_key`，下载由鉴权接口生成短时 URL，不能放入当前公开静态 `/uploads`。

## 5. 数据结构草案

### 5.1 关系概览

```mermaid
erDiagram
    USERS ||--o{ COURSE_STAFF_ASSIGNMENTS : receives
    COURSES ||--o{ COURSE_STAFF_ASSIGNMENTS : scopes
    COURSES ||--o{ COURSE_CHAPTERS : contains
    COURSES ||--o{ COURSE_KNOWLEDGE_POINTS : contextualizes
    COURSES ||--o{ COURSE_MAP_LAYOUTS : visualizes
    KNOWLEDGE_POINTS ||--o{ COURSE_KNOWLEDGE_POINTS : reused_as
    COURSE_CHAPTERS ||--o{ COURSE_KNOWLEDGE_POINTS : groups
    KNOWLEDGE_POINTS ||--o{ KNOWLEDGE_POINT_RELATIONS : connects
    COURSE_KNOWLEDGE_POINTS ||--o{ COURSE_KNOWLEDGE_POINT_RELATIONS : connects
    COURSE_MAP_LAYOUTS ||--o{ COURSE_MAP_LAYOUT_REVISIONS : versions
    COURSE_MAP_LAYOUT_REVISIONS ||--o{ COURSE_MAP_LAYOUT_NODE_POSITIONS : positions
    COURSE_KNOWLEDGE_POINTS ||--o{ COURSE_MAP_LAYOUT_NODE_POSITIONS : placed_as
    LEARNING_RESOURCES ||--o{ COURSE_RESOURCES : binds
    LEARNING_RESOURCES ||--o{ CHAPTER_RESOURCES : binds
    LEARNING_RESOURCES ||--o{ COURSE_KNOWLEDGE_POINT_RESOURCES : binds
    USERS ||--o{ DISCUSSION_POSTS : authors
    DISCUSSION_POSTS ||--o{ DISCUSSION_COMMENTS : has
    DISCUSSION_POSTS ||--o{ DISCUSSION_POST_KNOWLEDGE_POINTS : tags
    COURSE_KNOWLEDGE_POINTS ||--o{ DISCUSSION_POST_KNOWLEDGE_POINTS : links
    USERS ||--o{ LEARNING_SESSIONS : owns
    LEARNING_SESSIONS ||--o{ LEARNING_EVENTS : emits
    LEARNING_SESSIONS ||--o{ ASSESSMENT_ATTEMPTS : includes
    USERS ||--o{ USER_KNOWLEDGE_PROGRESS : owns
    COURSE_KNOWLEDGE_POINTS ||--o{ USER_KNOWLEDGE_PROGRESS : summarizes
```

### 5.2 课程、章节与知识图谱

下表列的是逻辑字段；除稳定 ID、父级 FK 和 revision 指针外，可编辑字段实际存入第 4.2 节对应 revision 表。

| 表 | 核心字段 | 关键约束与索引 | 主要写入者 |
| --- | --- | --- | --- |
| `learning_directions` | `id, public_id, slug, name, description, is_active, sort_order, lock_version` | `public_id`、`slug` 唯一；方向是结构化主数据；管理 DTO 返回 lockVersion/ETag | 平台管理员 |
| `courses` | canonical 含 `id, public_id, slug, course_code, working_revision_id, published_revision_id, publication_status`；revision 含 `name, alternate_name, summary, description_markdown, cover_path, sort_order, primary_direction_id` | `public_id`、`slug` 唯一；`course_code` 可空且非空值唯一；slug/code 在 V1 创建后稳定；017 的英文 `courses.code` 迁入 revision `alternate_name`，不能当作正式课程号；索引 `(publication_status, id)` | platform_admin 建 canonical；具备 scoped grant 的贡献者写草稿、审核者审核、课程管理员发布 |
| `course_revision_directions` | `course_revision_id, direction_id` | 主键 `(course_revision_id, direction_id)`；`course_revisions.primary_direction_id` 以复合 FK 指向同 revision 的关联，保证每个 revision 最多一个主要方向且新草稿不污染线上方向 | 同课程管理写入层 |
| `course_chapters` | canonical 含 `id, public_id, course_id, chapter_key`；revision 含 `course_id, parent_chapter_id, title, summary, sort_order` | canonical 有 `UNIQUE(course_id, id)`、`UNIQUE(course_id, chapter_key)`；revision 的 `(course_id, parent_chapter_id)` 复合 FK 指向同课程章节，且 revision.course_id 必须与 canonical 一致 | 同课程管理写入层 |
| `knowledge_points` | canonical 含 `id, public_id, origin_course_id, canonical_key`；revision 含 `title, summary, description_markdown, difficulty` | `canonical_key` 非空时唯一；候选可暂时为空；未获全局批准的候选不进入总图谱，也不能被其他课程复用 | 课程 contributor 只提候选；`knowledge_curator` 审核、合并和发布 |
| `course_knowledge_points` | canonical 含 `id, public_id, course_id, knowledge_point_id, legacy_node_key`；revision 含 `course_id, chapter_id, display_title, display_summary, course_context_markdown, learning_objectives_markdown, estimated_minutes, sort_order, primary_self_test_id` | canonical 有 `UNIQUE(course_id, id)`、`UNIQUE(course_id, knowledge_point_id)` 和 legacy key 非空时的 `UNIQUE(course_id, legacy_node_key)`；revision 的 `(course_id, chapter_id)` 复合 FK 指向同课程章节，且 revision.course_id 与 canonical 一致；primary self-test 属于该 context | 同课程管理写入层 |
| `knowledge_point_relations` | canonical 含两端全局知识点和 `relation_type`；revision 含 `weight` | `UNIQUE(from_id, to_id, relation_type)`；禁止自环；`related` 等 symmetric 类型将两端按 ID canonicalize，`prerequisite/sequence` 保留方向；反向端点索引；`prerequisite` 发布前检查环 | `knowledge_curator`；课程组只能提候选 |
| `course_knowledge_point_relations` | canonical 含 `course_id`、两端 context 和 `relation_type`；revision 含 `weight, sort_order` | `course_knowledge_points` 必须有 `UNIQUE(course_id, id)`；两端分别用复合 FK；唯一 `(course_id, from_id, to_id, relation_type)`；发布时要求 endpoint canonical 均有 published pointer，图 checksum 纳入 exact endpoint/relation revision | 同课程管理写入层 |
| `course_map_layouts` | canonical 含 `id, public_id, course_id, layout_key` 和 revision 指针；revision 含 `course_id, title, background_resource_id, background_resource_revision_id, legacy_background_url, canvas_width, canvas_height` | `UNIQUE(course_id, layout_key)`；revision 有 `UNIQUE(course_id, id)`；024 以 `(course_id, background_resource_id)` 指向资料 canonical 的 `(owner_course_id, id)`，再以 `(background_resource_id, background_resource_revision_id)` 指向 exact revision 的 `(entity_id, id)`；legacy URL 仅迁移期可用 | 同课程管理写入层 |
| `course_map_layout_node_positions` | `layout_revision_id, course_id, course_knowledge_point_id, position_x, position_y, width, height, style_json` | 主键 `(layout_revision_id, course_knowledge_point_id)`；分别以 `(layout_revision_id, course_id)` 和 `(course_id, course_knowledge_point_id)` 复合 FK 强制同课程；随 layout revision 不可变；style 只接受白名单字段 | 同课程管理写入层 |
| `content_review_requests` | `id, public_id, content_type, scope_course_id, <exact_revision_fk>, version_no, content_checksum, submitted_by, status, assigned_to, decided_by, change_summary, review_note, submitted_at, decided_at, lock_version` | 对允许的 revision FK 恰有一个非空；课程内容必须填 scope_course_id 且与 revision 所属课程一致，全局内容为 null；checksum 必须匹配；同一 revision 最多一个 pending 请求 | contributor/curator 提交；独立 reviewer/curator 决定；后端写状态与审计 |

补充规则：

- `course` 在 V1 表示稳定课程内容，不表示某学期班次；以后需要选课或教学班时新增 `course_offerings`，不复用 `courses`。
- 章节可保留 `parent_chapter_id` 支持两级目录；V1 后端限制最大深度为 2，并防止父子环。
- 总图谱使用 `knowledge_points` 和全局关系；课程图谱使用 `course_knowledge_points` 和课程关系。
- 所有学习记录指向 `course_knowledge_points.id`，不能只指向全局 `knowledge_points.id`。
- 课程贡献者可在绑定课程语境时提出带 `origin_course_id` 的全局概念候选，但候选不能进入总图谱或被其他课程复用；全局概念合并、拆分、审核和全局关系由 `knowledge_curator` 处理。课程特有正文始终写入 `course_knowledge_points`。
- 迁移 017 已创建四门 legacy 种子课程，但不能仅因存在即视为正式已发布内容；保留 slug/旧节点 ID 作为 alias，课程负责人确认后再形成首个 approved/published revision。
- legacy 节点明确映射为 `title → display_title`、`summary → display_summary`、`document_markdown → course_context_markdown`。它们可以同时产生未获全局批准的知识点候选草稿，但兼容公开 API 只能读取 course-context 的 published revision，不能借候选 working revision 补字段。
- 地图位置和背景属于视觉布局，不属于知识点语义；现有 XY 与背景迁入 `layout_key=legacy-default`，旧 `ordered` 边默认映射为 `sequence` 而不是未经确认的 `prerequisite`。
- layout revision 的 `content_checksum` 覆盖布局 header 与按 course-context public ID 排序后的全部 position 子行；使用 RFC 8785 canonical JSON，style object key 排序，并明确区分 null/空值，防止只改子行却不改变 revision checksum。
- `course_knowledge_point_revisions.primary_self_test_id` 是最终目标关系；自测表创建前的课程 migration 不预建悬空 FK，待自测 migration 再增加字段/约束。

### 5.3 学习资料

| 表 | 核心字段 | 关键约束与索引 | 主要写入者 |
| --- | --- | --- | --- |
| `resource_uploads` | `id, public_id, owner_user_id, purpose, course_id, storage_key, file_name, declared_mime_type, detected_mime_type, size_bytes, checksum_sha256, scan_status, status, expires_at, consumed_at, lock_version, created_at` | `purpose = official_resource / user_submission`；`status = initiated / uploaded / ready / rejected / expired / consumed`；storage key 私有且不进 DTO；上传只能被 owner 和同 purpose/课程流程消费一次 | owner 发起；扫描服务写检测状态 |
| `learning_resources` | canonical 含 `id, public_id, owner_course_id` 和 revision 指针；revision 含 `resource_type, title, description, content_markdown, external_url, source_upload_id, mime_type, size_bytes, checksum_sha256, source_attribution, license_code, copyright_note, access_level, rag_enabled` | canonical 增加 `UNIQUE(owner_course_id, id)`，revision 增加 `UNIQUE(entity_id, id)`；通用 `content_checksum` 是完整 revision payload checksum；这里的 `checksum_sha256` 只表示源内容原始字节；内容位置至少一种且互相兼容；URL 仅 http/https；上传必须 ready/扫描通过；索引 `(owner_course_id, publication_status, id)` | 所属课程 contributor 写草稿；reviewer 审来源/版权；course_admin 发布 |
| `resource_processing_status` | `resource_revision_id, scan_status, rag_index_status, scanner_principal_id, indexed_at, failure_code, updated_at, lock_version` | 主键 `resource_revision_id`；这是可变系统投影，不改变不可变内容 revision；只有 scanner/indexer 最小能力可写 | scanner / RAG index service |
| `rag_index_chunk_ledger` | `source_namespace, snapshot_public_id, index_job_public_id, index_result_public_id, index_profile_id, index_profile_version, index_profile_checksum, resource_id, resource_revision_id, revision_checksum, source_content_checksum, document_checksum, course_id, course_context_ids_json, access_class, chunk_id, chunk_checksum, ordinal, result_checksum, created_at` | `resource_id/resource_revision_id/course_id` 是主站内部 FK，外部 checksum/evidence 契约通过 stable public ID 映射；context ID 数组按 public ID 排序并受 result checksum 覆盖；唯一 `(index_result_public_id, resource_revision_id, chunk_id)`，并索引 `(snapshot_public_id, index_result_public_id, resource_revision_id, chunk_id)` 与授权过滤键；每个 immutable index result 只属于一个 original job/build/profile；不保存 chunk 正文；只有独立认证的 `rag_indexer` result endpoint 可按 original job 写入，激活前完整复算；用于模型注入前 read lease 和响应 evidence 验证 | RAG index result service |
| `course_resources` | canonical 含 `id, public_id, course_id, resource_id, relation_type` + revision 指针；typed revision 含 `entity_id, sort_order` | 主键 `id`；唯一 `(course_id, resource_id, relation_type)`；资源 owner_course_id 必须等于 course_id；revision 复合 FK 指回本 binding | 同课程管理写入层 |
| `chapter_resources` | canonical 含 `id, public_id, chapter_id, resource_id, relation_type` + revision 指针；typed revision 含 `entity_id, sort_order` | 主键 `id`；唯一 `(chapter_id, resource_id, relation_type)`；章节课程等于资源 owner course；revision 复合 FK 指回本 binding | 同课程管理写入层 |
| `course_knowledge_point_resources` | canonical 含 `id, public_id, course_knowledge_point_id, resource_id, usage_type` + revision 指针；typed revision 含 `entity_id, sort_order, is_rag_source` | 主键 `id`；唯一自然键，并加 `UNIQUE(course_knowledge_point_id, usage_type, id)`；资源与 context 属于同一 owner course；revision 指回本 binding | 同课程管理写入层 |
| `course_knowledge_point_primary_resources` | `course_knowledge_point_id, usage_type, working_binding_id, working_binding_revision_id, published_binding_id, published_binding_revision_id, lock_version` | 主键 `(course_knowledge_point_id, usage_type)`；binding ID 先用三列复合 FK保证同 context/usage，revision ID 再以 `(binding_id, revision_id)` 保证属于该 binding；working/published 各最多一个 | 同课程管理写入层 |
| `resource_submissions` | `id, public_id, submitter_user_id, course_id, course_knowledge_point_id, title, description, external_url, upload_id, rights_declaration, status, reviewed_by, review_note, promoted_resource_id, lock_version, created_at, reviewed_at` | 复合 FK `(course_id, course_knowledge_point_id)`；`status = submitted / accepted / rejected / withdrawn`；`accepted` 当且仅当 `promoted_resource_id` 非空；upload 必须 ready、本人所有且 purpose 匹配 | 普通用户提交；同课程审核者处理 |

- 推荐的 `resource_type`：`document / video / link / code / past_exam / exercise / other`。
- 推荐的 `access_level`：`public / authenticated / course_staff / platform_admin`。
资料默认 `authenticated`；往年题和版权不明资料默认不得公开，且必须经人工审核。

普通用户分享资料有两条路径：

1. 在讨论中发布资料分享帖，只形成社区内容；
2. 通过 `resource_submissions` 投稿，经审核后提升为正式资料草稿。

普通用户不能直接创建 `learning_resources` 的已发布记录，也不能修改 `scan_status`、`review_status`、`access_level` 或 `rag_index_status`。

V1 中每份正式资料必须有一个 `owner_course_id` 作为审核和授权范围，章节/课程知识点绑定必须属于该课程。V1 不直接支持跨课程绑定；另一课程需要重新投稿并创建自己的 resource canonical。后续若确需共享，再单独设计双方审核的共享关系，不能让任一课程 contributor 跨范围编辑原资源。

API DTO 将数据库 `external_url` 映射为 `sourceUrl`，将 `license_code / copyright_note` 映射为 `license / copyrightNote`；`storage_key` 永不返回。

### 5.4 讨论与社区

现有 `discussion_*` 表应增量扩展，不新建一套平行论坛。

| 表或变更 | 核心字段 | 规则 |
| --- | --- | --- |
| `discussion_boards` 扩展 | `board_type, default_identity_mode, posting_policy, lock_version` | `board_type = knowledge / treehole / system`；树洞由版块决定匿名模式；管理 DTO 返回 lockVersion/ETag，客户端不能伪造作者或越过版块策略 |
| `discussion_posts` 扩展 | 保留 `pid, board_id, user_id, title, content_markdown`；新增 `primary_direction_id, identity_mode, anonymous_key_version, moderation_status, locked_at, locked_by, lock_version, delete_reason` | `identity_mode = named / anonymous`；`moderation_status = visible / under_review / hidden / removed`；真实 `user_id` 只供受控后台使用 |
| `discussion_comments` 扩展 | 新增公共 ID、`moderation_status, deleted_at, deleted_by, delete_reason, lock_version` | 父评论必须属于同一帖子；限制回复深度；评论也使用软删除 |
| `discussion_post_likes` | 保留现表和三种反应的兼容语义 | 新 API 用幂等 PUT/DELETE，逐步淘汰 toggle `/like` |
| `discussion_post_directions` | `post_id, direction_id, created_by` | 主键 `(post_id, direction_id)`；复用 `learning_directions`；`discussion_posts.primary_direction_id` 用复合 FK 指向本帖关联，天然最多一个主要方向 |
| `discussion_post_courses` | `post_id, course_id, created_by` | 允许多课程标签；旧帖可暂时无课程 |
| `discussion_post_knowledge_points` | `post_id, course_knowledge_point_id, created_by` | 必须使用课程知识点；若同时带课程标签，二者从属必须一致 |
| `knowledge_point_featured_discussions` | `course_knowledge_point_id, post_id, featured_by, reason, created_at` | 与用户自报标签分离；只有同课程 reviewer/course_admin scoped grant 可设；版主和 platform_admin 不自动获得课程精选权限 |
| `discussion_tags` / `discussion_post_tags` | 自由主题标签及关联 | 不能用自由标签替代课程、知识点和学习方向 FK |
| `discussion_reports` | `id, public_id, reporter_user_id, post_id, comment_id, reason_code, detail, status, assigned_to, resolved_at, lock_version` | `CHECK((post_id IS NULL) <> (comment_id IS NULL))`；举报者只能创建/查看本人举报；同版块版主处理 |
| `discussion_moderation_cases` | `id, public_id, board_id, post_id, comment_id, source_type, status, assigned_to, opened_at, closed_at, lock_version` | 汇总用户举报或 Agent 风险建议；目标恰有一个；人工 case 状态与内容 `moderation_status` 分开；后端开案、同版块版主处理 |
| `discussion_risk_suggestions` | `id, public_id, case_id, service_principal_id, model_version, labels_json, confidence, rationale_summary, status, created_at` | moderation_agent service principal 只能追加建议；不能直接写帖子状态、封禁或身份；输入输出限长并脱敏 |
| `discussion_moderation_actions` | `id, actor_user_id, board_id, post_id, comment_id, action, reason_code, note, before_status, after_status, created_at` | 只追加；Agent 风险标记与人工决定分开记录 |
| `anonymous_identity_disclosures` | `id, public_id, case_id, subject_user_id, disclosed_to_user_id, reason, step_up_auth_id, disclosed_at, access_expires_at` | safety_responder 专门职责只追加；一案一人一理由；过期只终止后续服务端访问，不能“收回”已看到的信息；响应不缓存且不进普通日志 |
| `discussion_post_references` | `from_post_id, to_post_id, relation_type, created_by, created_at` | 支持引用、相似旧帖、树洞审核后整理转入知识讨论；不能暴露树洞作者身份 |

匿名默认方案：

- 数据库保存真实 `user_id`，满足后台追责；不再新增 `author_student_id` 敏感快照。
- 公共树洞 DTO 不返回内部用户 ID、UID、用户名、学号、头像路径、公开主页链接或其他可关联字段。
- 匿名别名由服务端使用“帖子 + 用户 + 版本化密钥”HMAC 派生；帖子保存 `anonymous_key_version`，密钥轮换后历史线程别名保持稳定，且跨帖不可关联。
- 普通版主不能批量查看实名。只有具备 `anonymous.identity.reveal` 的安全处置人员，针对活跃举报/安全案件填写理由后才能临时查看；每次查看写审计日志。
- 树洞内容转入知识讨论时创建经审核的派生帖子快照；公共内容不得链接回原树洞或继承可关联作者信息。
- 身份揭示响应设置 `Cache-Control: no-store`，主体 UID 不进入 access log、普通应用日志或审计 before/after JSON；审计只记案件、查看人、理由和时间。
- 监管 Agent 只能创建风险建议或审核案件，不能直接隐藏、删除、封禁、揭示实名或发放奖励。

### 5.5 学习记录

学习记录拆成事实层和投影层，避免单一进度字段被客户端覆盖。

| 表 | 核心字段 | 关键规则 | 主要写入者 |
| --- | --- | --- | --- |
| `user_course_preferences` | `user_id, course_id, is_following, last_visited_at, created_at, updated_at` | 唯一 `(user_id, course_id)` | 用户本人 |
| `learning_paths` | `id, public_id, user_id, course_knowledge_point_id, entry_mode, strategy, available_minutes, plan_json, recommendation_reason, status, source_type, source_id, lock_version, created_at, confirmed_at` | `status = draft / confirmed / completed / cancelled`；来源字段由后端从已验证 recommendation 派生；`UNIQUE(id, user_id, course_knowledge_point_id)` | 用户本人经后端确认；Agent 无直接 DB 写权限 |
| `learning_sessions` | `id, public_id, user_id, learning_path_id, course_knowledge_point_id, session_type, status, started_at, completed_at, client_idempotency_key, lock_version` | 唯一 `(user_id, client_idempotency_key)`；不能以页面停留时长直接判定完成 | 用户发起/结束；后端校验 |
| `learning_events` | `id, public_id, user_id, session_id, event_type, source_type, source_id, payload_json, occurred_at, idempotency_key, supersedes_id, created_at` | 只追加；唯一 `(user_id, idempotency_key)`；payload 必须按事件类型白名单校验和限长 | 受控后端；用户只触发允许的本人事件 |
| `self_tests` | canonical 含 `id, public_id, course_knowledge_point_id` 和 revision 指针；revision 含 `title, instructions_markdown, grading_mode, time_limit_seconds` | 正式快速自测必须审核发布；V1 每个课程知识点最多一个 active published self-test；索引 `(course_knowledge_point_id, publication_status, id)` | 同课程 contributor/reviewer/course_admin（角色不继承） |
| `self_test_questions` | `id, public_id, self_test_revision_id, question_type, prompt_markdown, options_json, answer_key_json, scoring_config_json, sort_order` | 问题属于不可变 self-test revision；公共 API 永不返回答案键；答案和评分配置仅 grader/reviewer 可读 | 同课程内容管理写入层 |
| `assessment_attempts` | `id, public_id, user_id, session_id, self_test_revision_id, course_knowledge_point_id, answers_json, score, max_score, passed, grading_source, grading_result_json, client_submission_id, submitted_at, supersedes_id` | 唯一 `(user_id, client_submission_id)`；attempt token 锁定 exact self-test revision；session/user/context 必须一致 | grader service/后端；Agent 只能提供非权威候选 |
| `user_knowledge_progress` | `user_id, course_knowledge_point_id, user_label, is_favorite, system_status, completion_stars, effective_review_count, last_session_id, last_learned_at, last_reviewed_at, next_review_at, calculation_version, lock_version, updated_at` | 唯一 `(user_id, course_knowledge_point_id)`；`user_label/is_favorite` 与系统派生字段分离 | 用户只写主观字段；其余由 projector service 写 |
| `user_course_progress` | `user_id, course_id, completion_stars, completed_point_count, total_point_count, calculation_version, derived_at` | 可重算缓存；唯一 `(user_id, course_id)`；数据量小可先查询聚合，出现性能需求再落表 | 后端投影器 |
| `learning_artifacts` | `id, public_id, user_id, course_knowledge_point_id, resource_id, artifact_type, body_markdown, locator_json, visibility, lock_version, deleted_at, deleted_by, delete_reason, created_at, updated_at` | `artifact_type = note / highlight / annotation / bookmark / wrong_answer`；默认 `visibility = private`；deleted_by 必须为 owner（未来受控清理任务例外） | 用户本人 |

六种用户学习标注在产品尚未给出完整中文定义时，推荐先固定机器码：

```text
not_started / learning / confused / learned / needs_review / reviewed
```

默认完成度星为 `0..5`，但阈值、有效复习条件和课程汇总公式必须带 `calculation_version`，以后可重算。客户端和 Agent 均不得提交 `completionStars`、`effectiveReviewCount`、`score` 或 `passed` 作为权威值。

`learning_paths.plan_json` 和 `learning_events.payload_json` 必须分别绑定版本化 JSON Schema；不能把自由文本 Agent 输出直接当业务结构入库。

为防重复字段互相矛盾，实施 DDL 必须增加以下复合键/FK（或删除可推导字段）：

- `learning_sessions` 增加 `UNIQUE(id, user_id)` 和 `UNIQUE(id, user_id, course_knowledge_point_id)`；若绑定 path，则复合 FK 指向同一 `user_id + course_knowledge_point_id` 的 path；
- `learning_events(session_id, user_id)` 指向同一用户的 session；
- `assessment_attempts(session_id, user_id, course_knowledge_point_id)` 指向同一组合的 session，且 self-test revision 属于同一 context；
- `user_knowledge_progress(last_session_id, user_id, course_knowledge_point_id)` 只能引用该投影对应的 session；
- session 标为 completed 只追加事实，不能单独增加星级或认定有效复习。

隐私默认：

- 本人可读写自己的手动记录、笔记、标注和确认后的路径；
- 课程贡献者、审核者和版主不能读取个人学习记录；
- V1 不提供管理员读取他人个人学习明细的 API；未来如确需故障 break-glass，必须另立安全设计任务定义单用户、单案件、双人批准、短时授权、近期重认证、无批量检索、告警和审计后才能开放；
- 教师或课程组只有取得显式 course analyst/admin grant 才可查看去标识聚合，并受最小样本阈值约束；不提供个人排名或能力标签；
- Agent 只获得完成任务所需的最小上下文和 opaque user key，不发送学号、实名或完整历史。

### 5.6 用户权限与审计

V1 推荐不先建设可任意配置的通用多态 RBAC。原因是当前只有全局、课程、版块三类范围，使用强类型关系表更容易由数据库保证范围外键和防止跨课程/跨版块授权。

#### 用户与账号状态

在现有 `users` 基础上推荐增加：

```text
account_status: active | suspended | deactivated
token_version: INT UNSIGNED DEFAULT 0
deactivated_at: DATETIME(3) NULL
anonymized_at: DATETIME(3) NULL
deletion_request_id: VARCHAR(32) NULL
```

- `users.role` 在兼容阶段只赋予 `student / admin` 的全局语义；`admin` 映射为 `platform_admin`。
- `ta / teacher` 迁移为身份或组织信息，不自动赋予课程写权限。
- 账号停用、密码重置或高权限撤销时递增 `token_version`，使旧会话失效。

#### 范围授权表

| 表 | 字段 | 约束 |
| --- | --- | --- |
| `course_staff_assignments` | `id, public_id, course_id, user_id, staff_role, granted_by, granted_at, expires_at, revoked_at, ended_at, grant_reason, revoke_reason, active_marker(generated)` | `staff_role = contributor / reviewer / course_admin / analyst`；唯一 `(course_id, user_id, staff_role, active_marker)`；marker 仅 ended_at 为 null 时非空；保留历次 grant 行 |
| `discussion_board_moderators` 目标形态 | `id, public_id, board_id, user_id, granted_by, granted_at, expires_at, revoked_at, ended_at, grant_reason, revoke_reason, active_marker(generated)` | 唯一 `(board_id, user_id, active_marker)`；marker 仅 ended_at 为 null 时非空；版主只在指定版块生效；需由现有复合主键表增量迁移 |
| `platform_duty_assignments` | `id, public_id, user_id, duty_key, granted_by, granted_at, expires_at, revoked_at, ended_at, grant_reason, revoke_reason, active_marker(generated)` | `duty_key = knowledge_curator / safety_responder / auditor`；唯一 `(user_id, duty_key, active_marker)`；marker 仅 ended_at 为 null 时非空；platform_admin 不自动继承 |
| `authorization_grant_events` | `id, assignment_type, assignment_public_id, subject_user_id, action, actor_user_id, reason, occurred_at, request_id` | 只追加 `granted / revoked / expired` 事件；用于重授历史与安全追踪 |
| `service_principals` | `id, public_id, principal_key, principal_type, status, credential_version, created_at, rotated_at` | `principal_type = resource_scanner / rag_indexer / rag_query / agent_orchestrator / agent_config_reader / campus_info_bridge / sandbox_executor / assessment_grader / progress_projector / moderation_agent / discussion_robot / import_job`；不复用交互式用户账号；密钥不入表 |
| `service_principal_capabilities` | `service_principal_id, capability_key` | 固定最小能力映射：`moderation_agent` 仅追加风险建议，`assessment_grader` 仅提交受控判分事实，`progress_projector` 仅重算派生进度，`rag_indexer` 仅报告发布快照处理状态，`rag_query` 仅查询授权过滤后的派生索引，`agent_orchestrator` 不直接写业务表 |
| `service_pairwise_subjects` | `id, user_id, audience_principal_key, subject_public_id, version_no, status, activated_at, retired_at, active_marker(generated)` | `subject_public_id` 全局不可猜且唯一；active 时唯一 `(user_id, audience_principal_key, active_marker)`；Web-only 映射，API 只向对应 audience 暴露其自身 subject；支持受审计轮换，不允许用户修改 |
| `agent_authorization_contexts` | `id, public_id, owner_user_id, pairwise_subject_id, service_principal_id, invocation_public_id, request_id, source_delegation_jti_hash, policy_version, policy_json, policy_hash, expires_at, revoked_at, created_at` | `public_id` 不可猜且唯一；pairwise subject 必须属于 owner + audience；`policy_json/hash` 使用 Agent Gateway 固定 canonical schema 且只减不增；不保存原 delegation；过期不晚于 source delegation；仅 Web auth gateway 写，exact Agent principal 通过窄接口读取且响应 `no-store` |
| `step_up_auth_events` | `id, public_id, user_id, purpose, authenticated_at, expires_at, revoked_at` | 敏感操作绑定 10 分钟内 step-up；只记录事件，不记录密码或 token |
| `admin_audit_logs` | `id, actor_type, actor_user_id, actor_service_principal_id, action, target_type, target_public_id, scope_type, scope_public_id, before_json, after_json, reason_code, note, request_id, occurred_at` | actor user/service 恰有一个；只追加；敏感字段脱敏；权限、发布、审核、匿名身份揭示和紧急操作必须记录 |

迁移 021 是 legacy `course_material_managers` 的唯一 import writer。每行只产生新的 contributor grant：`granted_by` 是迁移时实际批准的当前 platform administrator，`granted_at` 是实际执行时间，`grant_reason` 明确说明 legacy import，并另存 legacy source reference。缺失的历史 actor/time 保持未知，禁止为了字段完整而伪造；reviewer/course_admin 必须走新的独立授权。后续课程 backfill 只核验并消费这些 grants，不重复插入或重授。

V1 不按周期自动轮换 pairwise subject。只在确认或疑似 subject 泄露/跨 audience 错误关联、audience principal 重建或失陷、用户批准的解绑/删除/重建，或经批准的隐私事件中触发；普通登出、密码重置、角色撤销和短暂停用只撤 token/context/grant，不把 subject 当作凭据频繁轮换。轮换采用数据库事务 + outbox：原子 retire 旧映射、账号仍保留时 activate 新映射、撤销旧 authorization context、发出旧非终态 job 的系统安全取消并清理 Info session。新旧 subject 不设读取重叠窗口；旧 subject 只能作为既有 job 的取消清理关联，不能轮询、续租、读取结果或执行工具，外部读取最迟在现有 10 秒 lease 到期时停止。

#### 固定 capability

V1 在后端代码中维护版本化的固定 capability 映射，不允许客户端传角色决定授权：

```text
course.content.draft.write
course.content.review
course.content.publish
course.staff.manage
knowledge.canonical.manage
discussion.content.moderate
discussion.board.manage
discussion.feature.knowledge_point
permission.manage
audit.scope.read
audit.sensitive.read
anonymous.identity.reveal
learning.aggregate.read
resource.scan.write
resource.rag_index.write
resource.rag_query
agent.invoke
agent.job.status.write
campus.info.read
sandbox.execute
assessment.grade.write
learning.progress.project
moderation.risk.suggest
discussion.bot.post
```

逻辑角色：

- `member`：任一 `active` 登录用户；
- `course_contributor`：同课程创建、编辑草稿并提交审核；
- `course_reviewer`：同课程审核，不能审核自己最后编辑的版本；
- `course_admin`：同课程发布、归档和管理课程成员；
- `course_analyst`：同课程只读去标识聚合，不能读取个人学习明细；
- `board_moderator`：同版块处理举报、隐藏/恢复、锁帖、版内置顶/精华；
- `platform_admin`：全局账号、权限、版块、课程 canonical 创建和紧急下架；不自动获得课程 contributor/reviewer、全局知识治理、匿名身份揭示、敏感审计或私人学习记录读取权；
- `knowledge_curator`：由独立平台职责授权，治理全局知识点和全局关系；
- `safety_responder`：仅在安全案件内揭示匿名身份；
- `auditor`：读取脱敏后的敏感审计事件，不获得业务对象编辑权。

课程角色互不继承：`course_admin` 若要编辑草稿必须另有 contributor grant，若要审核必须另有 reviewer grant；无论持有哪些角色，都不能审核自己最后编辑的 exact revision。platform_admin 进行正常课程编辑/审核/发布时同样必须取得对应课程 scoped grant；其无条件能力仅限全局账号/授权、课程 canonical 创建和单独审计的紧急下架。

审计读取分级：课程 reviewer/course_admin 和版主最多通过 `audit.scope.read` 查看本 scope 的脱敏处置元数据；不得看到匿名身份揭示记录、举报人敏感信息、私人学习数据、完整 before/after 原文。`audit.sensitive.read` 仅授予 auditor，safety responder 只读当前安全案件所需的最小事件。

授权过期不能由 generated column 直接比较 `NOW()`。鉴权始终同时检查 `expires_at IS NULL OR expires_at > NOW()`；重授事务必须先把已自然过期的旧行写入 `ended_at`、追加 `expired` grant event，再插入新 grant，避免覆盖历史或被 active unique key 阻塞。

以后若出现组织、多租户、自定义角色或更多范围，再将 capability 映射正规化为 `roles / permissions / role_permissions / scoped_grants`。V1 不因预想扩展牺牲当前 FK 完整性。

## 6. API 通用契约

### 6.1 兼容原则

- 继续使用现有 `/api`，本阶段不强制引入 `/v1`；
- 继续使用 camelCase 和顶层资源字段，例如 `{ courses, pagination }`、`{ course }`；
- 新字段只做加法扩展。新课程/资料/学习端点只使用公共 ID；现有讨论端点在迁移期保留 legacy numeric `id`，同时增加 `publicId` 并双解析，前端迁移完成后再决定淘汰 numeric ID；
- `/api/admin/*` 表示管理面，不代表所有端点都只检查 `users.role === admin`；课程职务必须按实际对象 `course_id` 校验；
- 所有 owner/actor 从 JWT 推导，请求体中的 `userId`、`ownerId`、`actorId` 一律不可信。
- 树洞启用前，现有 list/detail/comments/search/cache/export/RAG 等所有读取路径必须统一切换匿名 DTO；任何尚未完成匿名化的 legacy 路径必须明确排除 `treehole` 数据，不能以“稍后迁移”为由暴露身份。

### 6.2 认证、错误、分页与并发

认证延续：

```http
Authorization: Bearer <JWT>
```

敏感管理操作另外要求短时 step-up token：用户调用 `POST /api/auth/reauth` 重新验证当前密码，获得 10 分钟、绑定 user/purpose、不可刷新且不可用于普通登录的 token；请求通过 `X-Step-Up-Token` 发送，后端验证 `auth_time`、purpose 和 `token_version`。密码只用于当次校验，不写日志。

兼容错误格式：

```json
{
  "message": "请求参数不合法",
  "code": "VALIDATION_ERROR",
  "fieldErrors": {
    "name": "不能为空"
  },
  "requestId": "req_..."
}
```

生产环境 500 不返回原始 SQL、堆栈或 `error.message`。默认状态码：

| 状态码 | 用途 |
| --- | --- |
| `200` | 查询、更新、幂等重放 |
| `201` | 创建成功 |
| `204` | 幂等删除且无响应体 |
| `400` | 格式、字段或枚举校验失败 |
| `401` | 未认证或会话失效 |
| `403` | 已知可见对象但无动作权限 |
| `404` | 不存在，或为防枚举而隐藏的私有对象 |
| `409` | 重复、幂等键冲突、非法状态迁移 |
| `410` | 已确认 owner 的短期 job/resource 已过保留或授权期；非 owner 仍返回 404 |
| `412` | `If-Match` 版本冲突 |
| `413` | 上传过大 |
| `428` | 要求 `If-Match` 或 step-up 条件但请求未提供 |
| `429` | 频率限制 |
| `500/502/504` | 服务端故障、上游不可用或上游超时，返回稳定错误码 |

列表默认使用 opaque cursor：

```json
{
  "courses": [],
  "pagination": {
    "limit": 20,
    "nextCursor": null,
    "hasMore": false
  }
}
```

- 默认 `limit=20`、最大 `50`；章节列表天然有界，可不分页。
- cursor 编码稳定复合排序键，如 `(sortOrder, id)` 或 `(createdAt, id)`；讨论置顶列表还要包含置顶层级。cursor 必须绑定 filters/sort/visibility 并签名或 MAC，错配返回 400。
- cursor 是版本化、经过认证的 opaque seek token，不是持久书签；默认有效 15 分钟。过期返回 `400 CURSOR_EXPIRED`，签名、版本、筛选或排序错配返回 `400 CURSOR_INVALID`。每个列表的 OpenAPI 必须冻结默认排序与包含 unique ID tie-breaker 的 seek tuple；并发写入下只保证 seek 语义，不承诺数据库快照。
- 有副作用的 POST 支持 `Idempotency-Key`；唯一范围是 `(actor, method, normalizedRoute, idempotencyKey)`，另存 payload hash 比较，至少保留 24 小时；同 key 不同 payload 返回 409。
- `POST /api/auth/reauth` 和创建短时 upload URL 不重放已经过期的 token/URL；重复请求重新执行安全校验并签发新短时凭据，不能套用普通 24 小时响应缓存。
- 反应、绑定、状态开关优先使用幂等 PUT/DELETE。
- 内容编辑、发布、章节重排和学习会话状态变更使用 `If-Match: "<lockVersion>"`。
- 学习提交、事件、投影更新和审计必须在同一事务内完成。
- 版本字段严格区分：公开内容用 `publishedVersion`，并发控制用 `lockVersion`，进度规则用 `calculationVersion`；请求不再同时混用 body `expectedVersion` 和 `If-Match`。

## 7. API 草案

下表中新领域实体和 revision 的 `id` 都是公共 ID；响应不会包含其内部 BIGINT 主键。现有 discussion 资源按第 6.1 节分阶段兼容 numeric ID，树洞的作者身份字段无论新旧端点都不得返回。

### 7.1 课程与学习资料公开读取

| 方法与路径 | 用途 | 请求 shape | 响应 shape | 认证/权限 | 备注 |
| --- | --- | --- | --- | --- | --- |
| `GET /api/learning-directions` | 学习方向主数据 | Query: `activeOnly?` | `{ directions }` | 匿名可读 active 项 | 供课程筛选和知识讨论发帖使用 |
| `GET /api/courses` | 已发布课程列表 | Query: `q?, directionId?, cursor?, limit?` | `{ courses: [CourseSummary], pagination }` | 默认匿名可读 | 仅返回 `published` |
| `GET /api/courses/:courseId` | 课程详情 | Path: `courseId` | `{ course: CourseDetail }` | 已发布匿名可读 | 草稿走管理 API |
| `GET /api/courses/:courseId/chapters` | 章节目录 | Path: `courseId` | `{ chapters: [ChapterSummary] }` | 已发布匿名可读 | 按 `sortOrder,id` |
| `GET /api/courses/:courseId/knowledge-points` | 课程知识点列表 | Query: `chapterId?, q?, cursor?, limit?` | `{ knowledgePoints: [KnowledgePointSummary], pagination }` | 已发布匿名可读 | 返回课程语境 ID |
| `GET /api/courses/:courseId/knowledge-points/:contextId` | 单知识点学习详情 | Path: course ID + course-context ID | `{ knowledgePoint: { id, canonicalId, courseId, chapterId, title, contentMarkdown, objectives, publishedVersion, resources } }` | 已发布匿名可读；资料另鉴权 | `contextId` 为 `ckp_`，且必须属于 course |
| `GET /api/courses/:courseId/knowledge-points/:contextId/self-test` | 获取当前快速自测 | Path: course + context | `{ selfTest: { id, title, instructions, questions, publishedVersion, attemptToken } }` | 登录用户 | V1 每 context 一个 active test；token 锁定 user/context/exact revision/过期时间；不返答案键 |
| `GET /api/knowledge-points/:knowledgePointId/contexts` | 总图谱选择课程语境 | Path: 全局知识点 ID | `{ contexts: [{ courseId, courseName, contextId, entryAvailable }] }` | 匿名可读 | 总图谱不能直接开始学习 |
| `GET /api/knowledge-graph` | 最新总知识图谱 | Query: `q?, cursor?, limit?` | `{ graph: { graphChecksum, nodes, edges }, pagination? }` | 匿名可读已发布节点 | 只含 curator 批准的最新组合；checksum/ETag 由 exact node/edge revision ID 有序集合计算，不提供历史版本查询 |
| `GET /api/courses/:courseId/knowledge-graph` | 最新课程图谱 | 无，或子图筛选参数 | `{ graph: { courseId, graphChecksum, nodes, edges } }` | 已发布匿名可读 | checksum/ETag 覆盖 exact context/edge published revision 集合，支持 304，不把 course revision 冒充整图版本 |
| `GET /api/courses/:courseId/resources` | 课程资料列表 | Query: `chapterId?, contextId?, type?, cursor?, limit?` | `{ resources: [ResourceSummary], pagination }` | 依 `accessLevel` | 不返回存储路径 |
| `GET /api/resources/:resourceId` | 资料元数据/受控访问 | Path: `resourceId` | `{ resource: { id, title, type, description, accessLevel, license, sourceUrl, contentUrl?, ragEnabled, updatedAt } }` | 依 `accessLevel` | `contentUrl` 为短时 URL |

图谱若启用分页，单页返回诱导子图：每条 edge 的两个端点都必须出现在同一响应的 nodes 中；跨页邻接只以 `hasMoreNeighbors`/后续子图查询提示，不能返回悬空内部 ID。

示例：

```json
{
  "courses": [
    {
      "id": "crs_01...",
      "slug": "signals-and-systems",
      "code": null,
      "name": "信号与系统",
      "summary": "...",
      "publishedVersion": 3
    }
  ],
  "pagination": {
    "limit": 20,
    "nextCursor": null,
    "hasMore": false
  }
}
```

### 7.2 课程内容管理与审核

| 方法与路径 | 用途 | 请求 shape | 响应 shape | 认证/权限 | 备注 |
| --- | --- | --- | --- | --- | --- |
| `POST /api/admin/learning-directions` | 创建方向主数据 | `{ slug, name, description?, sortOrder? }` | `201 { direction }` | platform_admin | 方向是全局配置；写审计 |
| `PATCH /api/admin/learning-directions/:directionId` | 编辑/停用方向 | 可编辑字段 + `If-Match` | `{ direction }` | platform_admin | 不硬删已使用方向 |
| `POST /api/admin/courses` | 创建课程 canonical 和首个草稿 revision | `{ slug, code?, name, summary, directionIds?, primaryDirectionId? }` | `201 { message, course, workingRevision }` | platform_admin | `code` 未知时为 null；初始 draft/unpublished |
| `PATCH /api/admin/courses/:courseId` | 编辑课程工作 revision | `{ name?, summary?, descriptionMarkdown?, coverPath?, directionIds?, primaryDirectionId?, sortOrder? }` + `If-Match` | `{ course, workingRevision, lockVersion }` | 同课程 contributor | slug/code 在 V1 稳定；已发布时克隆 draft，不改 published pointer |
| `POST /api/admin/courses/:courseId/chapters` | 新建章节草稿 | `{ parentChapterId?, chapterKey, title, summary, sortOrder }` | `201 { chapter }` | 同课程 contributor | 校验父章节同课程 |
| `PATCH /api/admin/chapters/:chapterId` | 编辑章节草稿 | 可编辑字段 + `If-Match` | `{ chapter }` | 同课程 contributor | 已发布内容产生新草稿版本 |
| `PUT /api/admin/courses/:courseId/chapters/order` | 原子重排章节 | `{ chapterIds: [...] }` + `If-Match` | `{ chapters, lockVersion }` | 同课程 contributor | If-Match 对 course structure aggregate lock；完整、无重复、同课程 |
| `POST /api/admin/courses/:courseId/knowledge-points` | 新建或绑定课程知识点 | `{ canonicalKnowledgePointId?, canonicalKey?, title, chapterId, contextMarkdown, objectives, estimatedMinutes }` | `201 { knowledgePoint }` | 同课程 contributor | 未给 canonical ID 时创建 origin-course 候选；候选获 curator 批准前 context 不可发布 |
| `PATCH /api/admin/course-knowledge-points/:contextId` | 编辑课程知识点 | 可编辑课程语境字段 + `If-Match` | `{ knowledgePoint }` | 同课程 contributor | 不允许通过 body 改 courseId |
| `PUT /api/admin/courses/:courseId/knowledge-point-relations/:sourceContextId/:relationType/:targetContextId` | 幂等创建课程图关系草稿 | `{ weight?, sortOrder? }` + `If-Match` | `{ relation, workingRevision }` | 同课程 contributor | 两端均为同课程 `ckp_`；relation revision 不改线上版本 |
| `DELETE /api/admin/courses/:courseId/knowledge-point-relations/:sourceContextId/:relationType/:targetContextId` | 归档工作关系 | `If-Match` | `204` | 同课程 contributor | 仅更新 working revision |
| `GET /api/admin/knowledge-point-candidates` | 全局知识候选队列 | Query: `originCourseId?, status?, cursor?, limit?` | `{ candidates, pagination }` | `knowledge.canonical.manage` | 只含未进入总图谱的候选 |
| `PATCH /api/admin/knowledge-points/:knowledgePointId` | 编辑/合并全局知识点 revision | `{ title?, summary?, canonicalKey?, mergeIntoId? }` + `If-Match` | `{ knowledgePoint }` | `knowledge.canonical.manage` | 合并需保存 redirect 和审计 |
| `PUT /api/admin/knowledge-point-relations/:sourceKnowledgePointId/:relationType/:targetKnowledgePointId` | 创建全局关系 revision | `{ weight? }` + `If-Match` | `{ relation }` | `knowledge.canonical.manage` | 两端为 `kp_`，禁止自环和先决环 |
| `DELETE /api/admin/knowledge-point-relations/:sourceKnowledgePointId/:relationType/:targetKnowledgePointId` | 归档全局关系 revision | `If-Match` | `204` | `knowledge.canonical.manage` | 不直接硬删已发布图关系 |
| `POST /api/admin/course-knowledge-points/:contextId/self-tests` | 创建快速自测草稿 | `{ title, instructionsMarkdown, gradingMode, timeLimitSeconds?, questions }` | `201 { selfTest }` | 同课程 contributor | 答案键只进入受限字段；服务端强制 draft |
| `PATCH /api/admin/self-tests/:selfTestId` | 编辑快速自测草稿 | 可编辑字段 + `If-Match` | `{ selfTest }` | 同课程 contributor | 已发布自测产生新版本，不覆盖旧 attempt 对应版本 |
| `POST /api/admin/resource-uploads` | 创建受控上传 | `{ courseId, fileName, mimeType, sizeBytes, checksumSha256 }` | `201 { uploadId, uploadUrl, expiresAt }` | 同课程 contributor | 文件和元数据创建分离；上传后扫描；uploadId 绑定课程范围 |
| `POST /api/admin/resources` | 创建正式资料草稿 | `{ courseId, title, type, description, accessLevel, sourceUrl?, uploadId?, sourceAttribution, copyrightNote, ragEnabled, bindings }` | `201 { resource }` | 同课程 contributor | 服务端强制 draft；上传和全部绑定必须属于该课程 |
| `PATCH /api/admin/resources/:resourceId` | 编辑资料草稿 | 可编辑字段 + `If-Match` | `{ resource }` | 资料所属课程 contributor | 上传者不能写扫描/审核结果 |
| `PUT /api/admin/resources/:resourceId/bindings/:bindingType/:targetId` | 幂等更新资料工作绑定 | `{ usageType?, sortOrder?, isPrimary?, isRagSource? }` + `If-Match` | `{ binding, workingRevision, lockVersion }` | 同课程 contributor | bindingType 白名单 course/chapter/courseKnowledgePoint；只改 working pointer |
| `DELETE /api/admin/resources/:resourceId/bindings/:bindingType/:targetId` | 归档资料工作绑定 | `If-Match` | `204` | 同课程 contributor | 不修改 published binding revision |
| `POST /api/admin/content/:contentType/:contentId/review-submissions` | 提交 exact revision 审核 | `{ revisionId, contentChecksum, changeSummary? }` + `Idempotency-Key` | `201 { review }` | 同课程 contributor；全局内容 curator | revision 不可变且必须是当前 working pointer |
| `PATCH /api/admin/content-reviews/:reviewId` | 审核决定 | `{ decision: approved or rejected, reviewNote }` + `If-Match` | `{ review, content }` | 独立 course reviewer；全局内容 curator | 禁止审核自己最后编辑的 revision；不允许 course_admin/platform_admin 普通覆盖 |
| `PUT /api/admin/content/:contentType/:contentId/publication` | 发布已批准 revision 或归档 | `{ revisionId, status: published or archived, reason? }` + `If-Match` | `{ content, publishedVersion, lockVersion }` | 同课程 course_admin；全局内容 curator | revision/checksum 必须与 approved review 完全相同；同事务改 pointer/审计 |
| `POST /api/admin/content/:contentType/:contentId/emergency-unpublish` | 紧急下架 | `{ reason }` + `X-Step-Up-Token` + `Idempotency-Key` | `{ content, lockVersion }` | platform_admin | 只能下架，不能把未审核内容发布或标记 approved；单独告警和审计 |

`/api/admin/content/*` 是有限白名单管理面模板，不允许客户端构造任意表名。白名单覆盖 course、chapter、knowledgePoint、courseKnowledgePoint、relation、resource、resourceBinding、selfTest；后续 OpenAPI 可展开为显式路由。

### 7.3 普通用户资料投稿

| 方法与路径 | 用途 | 请求 shape | 响应 shape | 认证/权限 | 备注 |
| --- | --- | --- | --- | --- | --- |
| `POST /api/me/resource-submission-uploads` | 初始化隔离投稿上传 | `{ courseId, fileName, mimeType, sizeBytes, checksumSha256 }` | `201 { uploadId, uploadUrl, expiresAt }` | active member | owner/purpose/course 绑定；私有 quarantine、配额和扫描；不可转作正式上传 |
| `POST /api/resource-submissions` | 提交资料候选 | `{ courseId, contextId?, title, description, sourceUrl?, uploadId?, rightsDeclaration }` | `201 { submission }` | active member | upload 必须 ready 且本人所有；不创建已发布资料 |
| `GET /api/me/resource-submissions` | 查看本人投稿 | Query: `status?, cursor?, limit?` | `{ submissions, pagination }` | owner | 只返回本人 |
| `DELETE /api/me/resource-submissions/:submissionId` | 撤回待处理投稿 | 无 | `204` | owner | 仅 submitted 可撤回；实际为状态变更 |
| `GET /api/admin/resource-submissions` | 审核队列 | Query: `courseId?, status?, cursor?, limit?` | `{ submissions, pagination }` | 同课程 reviewer | 范围过滤必须落在 SQL 查询层 |
| `PATCH /api/admin/resource-submissions/:submissionId` | 接受/拒绝投稿 | `{ decision, reviewNote, accessLevel? }` + `If-Match` | `{ submission, promotedResource? }` | 同课程 reviewer | 接受时事务创建正式资料草稿，不直接发布 |

### 7.4 讨论 API

以下以现有路由为基础做加法兼容。

| 方法与路径 | 用途 | 请求 shape | 响应 shape | 认证/权限 | 备注 |
| --- | --- | --- | --- | --- | --- |
| `GET /api/discussion/boards` | 版块列表 | 无 | `{ boards }` | 匿名可读 active 版块 | capabilities 仅作 UI 提示，后端仍复核 |
| `GET /api/discussion/posts` | 帖子列表/搜索 | Query: `board?, directionId?, courseId?, contextId?, q?, sort?, cursor?, limit?` | 兼容 `{ hash?, notModified?, posts, pagination }` | 依版块可见性 | legacy hash 只对无 cursor 第一页；treehole 必须匿名 DTO |
| `GET /api/discussion/posts/:postId` | 帖子详情 | Path: `postId` | `{ post }` | 依可见性 | 树洞使用独立匿名 DTO |
| `POST /api/discussion/posts` | 发帖 | `{ boardSlug, title, contentMarkdown, directionIds?, courseIds?, contextIds? }` | `201 { message, post }` | active member + board posting policy | knowledge board 至少一个 direction；treehole 不强制；system/changelog 延续 admin-only 策略 |
| `PATCH /api/discussion/posts/:postId` | 编辑本人帖子 | `{ title?, contentMarkdown?, directionIds?, courseIds?, contextIds? }` + `If-Match` | `{ post }` | owner only | 版主不能改写作者正文；只能走显式 moderation/redaction |
| `DELETE /api/discussion/posts/:postId` | 软删本人帖子 | `{ reason? }` | `{ ok: true }` | owner；moderator/admin 走处置接口 | 不硬删评论链 |
| `GET /api/discussion/posts/:postId/comments` | 评论列表 | Query: `cursor?, limit?` | legacy 无分页 `{ comments }`；新模式 `{ comments, pagination }` | 依帖子可见性 | 无 cursor/limit 暂保全量旧行为直到 UI 迁移；新模式按 `(createdAt,id)`，回复不能跨页丢父节点；treehole 匿名 DTO |
| `POST /api/discussion/posts/:postId/comments` | 评论/回复 | `{ parentCommentId?, contentMarkdown }` | `201 { message, comment }` | active member | 父评论必须属于同帖；锁帖禁止写 |
| `PATCH /api/discussion/comments/:commentId` | 编辑本人评论 | `{ contentMarkdown }` + `If-Match` | `{ comment }` | owner | 保留编辑时间；可设置编辑窗口 |
| `DELETE /api/discussion/comments/:commentId` | 软删本人评论 | `{ reason? }` | `{ ok: true }` | owner | 返回 tombstone，保留回复结构 |
| `PUT /api/discussion/posts/:postId/reactions/:type` | 幂等添加反应 | 无 | `{ reactions, reactedByMe }` | active member | `type` 白名单；不得触发重复奖励 |
| `DELETE /api/discussion/posts/:postId/reactions/:type` | 幂等取消反应 | 无 | `204` | owner of reaction | 旧 `/like` toggle 标记 legacy |
| `POST /api/discussion/posts/:postId/reports` | 举报帖子 | `{ reasonCode, detail? }` + `Idempotency-Key` | `201 { report }` | active member | 同一用户/目标/未结案原因去重 |
| `POST /api/discussion/comments/:commentId/reports` | 举报评论 | 同上 | `201 { report }` | active member | 同上 |
| `GET /api/admin/discussion/reports` | 审核队列 | Query: `boardId?, status?, cursor?, limit?` | `{ reports, pagination }` | 同版块 moderator / platform_admin | SQL 层按 board scope 过滤 |
| `PATCH /api/admin/discussion/reports/:reportId` | 处理举报 | `{ decision, action?, reasonCode, note? }` + `If-Match` | `{ report, moderationAction? }` | 同版块 moderator / platform_admin | 处置、状态和审计同事务 |
| `POST /api/internal/discussion/risk-suggestions` | 监管 Agent 提交风险建议 | `{ targetType, targetId, modelVersion, labels, confidence, rationaleSummary? }` + `Idempotency-Key` | `201 { suggestion, moderationCase }` | moderation_agent service principal | 只能建 suggestion/case；不能改变内容状态；mTLS/服务凭证且限流 |
| `PUT /api/admin/discussion/posts/:postId/moderation` | 隐藏/恢复/锁定 | `{ status?, locked?, reasonCode, note? }` + `If-Match` | `{ post }` | 同版块 moderator / platform_admin | Agent 无权调用 |
| `PUT /api/admin/discussion/comments/:commentId/moderation` | 隐藏/恢复/显式脱敏评论 | `{ status?, redactionRanges?, reasonCode, note? }` + `If-Match` | `{ comment, moderationAction }` | 同版块 moderator / platform_admin | 原文不可变保存；公开 DTO 显示脱敏版本；写审计 |
| `PATCH /api/admin/discussion/boards/:boardId/settings` | 修改版块策略 | `{ descriptionMarkdown?, postingPolicy?, isActive? }` + `If-Match` | `{ board }` | platform_admin | 替代散落的 admin-only 配置判断 |
| `PUT /api/admin/discussion/posts/:postId/featured-knowledge-points/:contextId` | 精选到知识点 | `{ reason }` | `{ featuredLink }` | 同课程 reviewer/course_admin scoped grant | 帖子必须可见且已关联该课程；版主/平台管理员不自动获得课程精选权 |
| `DELETE /api/admin/discussion/posts/:postId/featured-knowledge-points/:contextId` | 取消精选 | `{ reason? }` | `204` | 同上 | 写审计 |
| `POST /api/admin/discussion/reports/:reportId/identity-disclosures` | 案件内一次性揭示匿名身份 | `{ reason }` + `X-Step-Up-Token` | `{ disclosureId, subject: { userId }, accessExpiresAt }` | active `safety_responder` + `anonymous.identity.reveal` | userId 是 opaque UID；`Cache-Control: no-store`；不写普通日志或审计 before/after；过期只终止再次访问 |

现有置顶、精华、版块说明和版主任命路由可暂时保留，但实现时应切到统一 capability 检查，并修正“能力标记与真实接口权限不一致”的现有问题。

### 7.5 学习记录 API

| 方法与路径 | 用途 | 请求 shape | 响应 shape | 认证/权限 | 备注 |
| --- | --- | --- | --- | --- | --- |
| `GET /api/me/learning-records` | 本人学习事件 | Query: `courseId?, contextId?, eventType?, cursor?, limit?` | `{ learningRecords, pagination }` | owner | 只读自己的 append-only 事件 |
| `PUT /api/me/courses/:courseId/preference` | 关注/取消关注课程 | `{ isFollowing }` | `{ preference }` | owner | 幂等 upsert；actor 从 token |
| `POST /api/me/learning-paths` | 保存学习路径草稿 | `{ courseId, contextId, entryMode, strategy, availableMinutes, plan, recommendationId? }` + `Idempotency-Key` | `201 { learningPath: { status: "draft", ... } }` | owner | recommendationId 必须签名、属本人/同 context；source 字段由服务端派生 |
| `PATCH /api/me/learning-paths/:pathId` | 编辑/确认/取消路径 | `{ plan?, status }` + `If-Match` | `{ learningPath }` | owner | 只允许白名单状态迁移 |
| `POST /api/me/learning-sessions` | 开始学习/复习 | `{ courseId, contextId, mode, learningPathId? }` + `Idempotency-Key` | `201 { learningSession }` | owner | header key 存为 client_idempotency_key；course/context/path 从属校验 |
| `PATCH /api/me/learning-sessions/:sessionId` | 完成或放弃会话 | `{ status: completed or abandoned, selectedStepIds?, clientCompletedAt? }` + `If-Match` | `{ learningSession, knowledgePointState }` | owner | completed 只记事实，不直接加星/认定有效复习 |
| `PATCH /api/me/courses/:courseId/knowledge-points/:contextId/state` | 写本人主观状态 | `{ userLabel?, isFavorite? }` + `If-Match` | `{ knowledgePointState }` | owner | partial update；不接受星级、分数、有效复习字段 |
| `POST /api/me/self-tests/:selfTestId/submissions` | 提交快速自测 | `{ learningSessionId, attemptToken, answers }` + `Idempotency-Key` | `201/200 { submission, knowledgePointState }` | owner；grader service 判分 | header key 存为 client_submission_id；attemptToken 锁定 exact revision，重放原响应 |
| `GET /api/me/courses/:courseId/progress` | 本人课程进度 | Path: `courseId` | `{ courseProgress: { derivedAt, completionStars, totalStars, knowledgePoints } }` | owner | 明确为系统派生值 |
| `GET /api/me/learning-artifacts` | 本人笔记/标注 | Query: `courseId?, contextId?, resourceId?, type?, cursor?, limit?` | `{ artifacts, pagination }` | owner | 默认私有 |
| `POST /api/me/learning-artifacts` | 创建笔记/标注 | `{ courseId, contextId, resourceId?, type, bodyMarkdown?, locator? }` | `201 { artifact }` | owner | locator 结构按资源类型校验 |
| `PATCH /api/me/learning-artifacts/:artifactId` | 编辑本人学习产物 | 可编辑字段 + `If-Match` | `{ artifact }` | owner | 不能改 owner |
| `DELETE /api/me/learning-artifacts/:artifactId` | 软删本人学习产物 | 无 | `204` | owner | 不进入普通管理后台 |

自测示例：

```json
{
  "learningSessionId": "lsn_01...",
  "attemptToken": "signed-attempt-token",
  "answers": [
    {
      "questionId": "q_01...",
      "answer": "..."
    }
  ]
}
```

```json
{
  "submission": {
    "id": "att_01...",
    "score": 8,
    "maxScore": 10,
    "passed": true
  },
  "knowledgePointState": {
    "lockVersion": 5,
    "completionStars": 3
  }
}
```

### 7.6 权限、账号与审计 API

| 方法与路径 | 用途 | 请求 shape | 响应 shape | 认证/权限 | 备注 |
| --- | --- | --- | --- | --- | --- |
| `POST /api/auth/reauth` | 获取 step-up token | `{ password, purpose }` | `{ stepUpToken, expiresAt }` | active member + 当前密码 | 10 分钟、purpose-bound、不可刷新；密码不记录 |
| `GET /api/auth/me/permissions` | 当前对象范围能力 | Query: `scopeType, scopeId` | `{ permissions, assignments, scope }` | active member | 只供 UI；后端每次写仍重新鉴权 |
| `GET /api/admin/courses/:courseId/staff` | 课程职务列表 | Query: `cursor?, limit?` | `{ staff, pagination }` | 同课程 course_admin / platform_admin | platform_admin 是授权管理例外；不因此获得课程内容编辑权 |
| `PUT /api/admin/courses/:courseId/staff/:userId/:staffRole` | 幂等授予课程职务 | `{ expiresAt?, reason }`；授 course_admin 时加 `X-Step-Up-Token` | `{ assignment }` | 同课程 course_admin 或 platform_admin | course_admin 只能管理 contributor/reviewer/analyst；course_admin 自身仅 platform_admin 可授予；防自授和锁死 |
| `DELETE /api/admin/courses/:courseId/staff/:userId/:staffRole` | 撤销课程职务 | `{ reason }`；撤 course_admin 时加 `X-Step-Up-Token` | `204` | 同上 | 撤销后旧 token 不能缓存权限 |
| `GET /api/admin/discussion/boards/:boardId/moderators` | 版主列表 | Query: `cursor?, limit?` | `{ moderators, pagination }` | platform_admin | 可兼容现有 slug 路由 |
| `PUT /api/admin/discussion/boards/:boardId/moderators/:userId` | 幂等任命版主 | `{ expiresAt?, reason }` + `X-Step-Up-Token` | `{ moderator }` | platform_admin | 版主不能自行转授 |
| `DELETE /api/admin/discussion/boards/:boardId/moderators/:userId` | 撤销版主 | `{ reason }` + `X-Step-Up-Token` | `204` | platform_admin | 写审计 |
| `PATCH /api/admin/users/:userId/status` | 停用/恢复账号 | `{ status, reason }` + `X-Step-Up-Token` | `{ user }` | platform_admin | 递增 tokenVersion；不能停用最后一个管理员 |
| `GET /api/admin/platform-admins` | 平台管理员列表 | Query: `cursor?, limit?` | `{ administrators, pagination }` | platform_admin | 不返回秘密；至少保留一个 active 管理员 |
| `PUT /api/admin/platform-admins/:userId` | 授予平台管理员 | `{ reason }` + `X-Step-Up-Token` | `{ administrator }` | platform_admin | 禁止无理由、自我提权和绕过审计；递增目标 tokenVersion |
| `DELETE /api/admin/platform-admins/:userId` | 撤销平台管理员 | `{ reason }` + `X-Step-Up-Token` | `204` | platform_admin | 不能撤销最后一个 active 管理员；不能用 legacy 用户 PATCH 绕过 |
| `GET /api/admin/platform-duties` | 独立平台职责列表 | Query: `dutyKey?, cursor?, limit?` | `{ dutyAssignments, pagination }` | platform_admin | duties 不由 admin 自动继承 |
| `PUT /api/admin/platform-duties/:dutyKey/assignees/:userId` | 授予 curator/safety/auditor | `{ reason, expiresAt? }` + `X-Step-Up-Token` | `{ dutyAssignment }` | platform_admin | 幂等授予；职责白名单；写 grant event |
| `DELETE /api/admin/platform-duties/:dutyKey/assignees/:userId` | 撤销独立职责 | `{ reason }` + `X-Step-Up-Token` | `204` | platform_admin | 写 grant event；旧 step-up/session 重新校验 |
| `GET /api/admin/audit-logs` | 范围审计查询 | Query: `actorId?, action?, targetType?, scopeType?, scopeId?, cursor?, limit?` | `{ auditLogs, pagination }` | scoped `audit.scope.read` 或 `audit.sensitive.read` | scoped DTO 排除身份揭示、举报人 PII、学习隐私和完整原文；敏感视图仅 auditor |

现有 `PATCH /api/admin/users/:id` 在新权限模型启用前必须停止直接接受任意 `role` 变更，或在内部委托给上述显式平台管理员接口；不得绕过 step-up、理由、最后管理员保护、grant event 和审计。

## 8. 写权限矩阵

符号：`本人` 表示只能操作自己的记录；`同课程`/`同版块` 表示授权范围必须与数据库中对象真实范围一致；`—` 表示无直接写权限。

| 数据/动作 | 普通用户 member | 课程贡献者 | 课程审核者 | 课程管理员 | 版块版主 | 平台管理员 | 独立平台职责 | 受控系统服务 | Agent |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 课程 canonical 创建 | — | — | — | — | — | 全局创建 | — | import job 仅按已批准任务 | 仅建议 |
| 全局知识点/全局关系 | —，可通过讨论纠错 | 候选 only | — | — | — | 不自动获得 | knowledge_curator 管理 | import job 可导入候选 | 仅建议/检索 |
| 课程/章节/课程知识点草稿 | —，可通过讨论纠错 | 同课程创建/编辑/提交 | —，另有 contributor grant 才可编辑 | —，另有 contributor grant 才可编辑 | — | —，另有 scoped grant 才可编辑 | — | import job 按任务写草稿 | 不直写 |
| 内容审核决定 | — | — | 同课程独立审核；禁止自审 | —，另有 reviewer grant 且非自审才可 | — | —，另有 reviewer grant 且非自审才可 | knowledge_curator 审全局内容 | — | 仅给建议 |
| 内容发布/归档 | — | — | — | 同课程发布已批准 revision | — | 仅单独接口紧急下架；正常发布需 scoped course_admin | knowledge_curator 发布全局内容 | 发布任务只执行已批准 revision | — |
| 正式资料草稿与绑定 | 只能投稿 | 同课程写草稿/绑定 | —，审核走上一行 | —，另有 contributor grant 才可编辑 | — | —，另有 scoped grant 才可编辑 | — | scanner/indexer 只写处理状态 | 不直写 |
| 资料投稿 | 本人创建/撤回 | 本人亦可 | 同课程接受/拒绝 | —，另有 reviewer grant 才可处理 | — | —，另有 reviewer grant 才可处理 | — | scanner 处理隔离文件 | 不投稿 |
| 讨论发帖/评论 | 本人创建、编辑、软删 | 仅以 member/owner 身份 | 同左 | 同左 | 同左 | 同左 | 同左 | 专用机器人服务可发明确标识内容 | 不能直接写 DB，经机器人网关 |
| 反应/举报创建 | 本人增删反应、创建举报 | 仅以 member 身份 | 同左 | 同左 | 同左 | 同左 | 同左 | 去重/开案服务可写 case | 只能写 risk suggestion |
| 隐藏/恢复/锁定/版内置顶精华 | — | — | — | — | 同版块处置 | 全局紧急处置 | safety_responder 不等于版主 | moderation service 只执行人工决定 | 无最终处置权 |
| 精选讨论到课程知识点 | — | — | 同课程 | 同课程 | — | —，除非另有同课程 grant | — | — | — |
| 版块配置与版主任命 | — | — | — | — | — | 全局 | — | — | — |
| 私人路径/会话/标签/笔记 | 本人 | 仅本人 | 仅本人 | 仅本人 | 仅本人 | 仅本人 | 仅本人 | 只执行用户已确认的事件 | 只给路径草稿 |
| 自测分数、完成度星、有效复习 | 不可直接写 | 不可直接写 | 不可直接写 | 不可直接写 | 不可直接写 | 不可直接写 | 不可直接写 | grader/projector 按证据写 | 候选结果不直接生效 |
| 个人学习明细读取 | 本人 | 仅本人 | 仅本人 | 仅本人 | 仅本人 | 仅本人 | V1 无任何职责可扩权 | 最小化任务内访问 | 仅最小上下文 |
| 去标识课程学习聚合 | — | — | — | 同课程；或单独 analyst grant | — | 不自动获得 | — | 聚合服务生成并做小样本抑制 | 仅可读获授权聚合 |
| 课程职务授权 | — | — | — | 同课程授 contributor/reviewer/analyst；不能授 course_admin | — | 全局，包括 course_admin | — | — | — |
| 全局管理员、账号状态、平台职责 | — | — | — | — | — | 全局，需 step-up/理由/审计 | duty holder 不能转授自己 | 生命周期服务只执行批准动作 | — |
| 审计日志 | — | — | 同课程 scoped 脱敏元数据 | 同课程 scoped 脱敏元数据 | 同版块脱敏元数据 | 不自动读敏感视图 | auditor 读敏感脱敏视图；safety 仅当前案件 | 只追加最小审计事件 | 不可修改/读取敏感审计 |

必须在所有写接口按以下顺序检查：

1. 认证：只信 token/session，actor 不取请求体；
2. 账号状态：只有 `active` 可写，检查 `token_version` 和敏感操作近期重认证；
3. 对象状态：版块 active、内容未删除/未锁、课程处于允许的工作流状态；
4. owner：从数据库查询，不能信 `ownerId`；
5. capability：检查未撤销、未过期的授权；
6. scope：授权课程/版块必须覆盖对象真实范围，并验证父子从属，防 IDOR；
7. 状态迁移：只允许白名单边；
8. 并发与幂等：`If-Match`、唯一键和 `Idempotency-Key`；
9. 内容与配额：长度、MIME sniff、哈希、URL、重复提交、频率限制；
10. 事务与审计：业务写和审计同事务，失败全部回滚。

## 9. 状态迁移默认方案

### 9.1 课程内容

```text
working revision: draft -> pending -> approved
                         \-> rejected

canonical publication: (approved revision, unpublished)
                    -> (same approved revision, published)
                    -> (same approved revision, archived)

edit published: clone published revision -> new draft working revision
                published_revision_id remains unchanged until the new revision is approved and published
```

- contributor：working revision `draft -> pending`；
- independent reviewer：同一个不可变 revision `pending -> approved/rejected`；rejected 内容通过新 revision 回到 draft，不能原地改成 approved；
- course_admin：把 exact approved revision 从 unpublished 指向 published，或将 published canonical 归档；
- platform_admin：只能通过独立、step-up、带理由的接口紧急下架，不能在普通审核/发布接口绕过职责分离；
- 已发布内容的修改以新版本回到 `draft`，旧发布版本继续服务直至新版本发布。

### 9.2 讨论内容

- 正常内容默认为 `visible`；举报和 Agent 标记创建 case，不自动删除；
- 版主可 `visible <-> hidden`、`under_review -> visible/hidden/removed`；
- `removed` 仍保留审计和 tombstone，恢复必须写原因；
- 作者删除与版主处置分开记录；作者不能覆盖 moderation action；
- 匿名身份揭示不是帖子状态，而是案件内、限时、单独审计的读取动作。

### 9.3 学习记录

- 路径：`draft -> confirmed -> completed`，或 `draft/confirmed -> cancelled`；
- 会话：`active -> completed/abandoned`，不能从 completed 回到 active；纠错追加事件；
- 自测提交成功后，attempt、learning event 和进度投影同事务写入；
- `user_label` 是用户主观状态，不能作为系统完成度的唯一证据；
- 页面停留、普通聊天和 Agent 自报结果都不能单独触发“已完成”或有效复习。

## 10. 数据完整性、索引与安全要求

### 10.1 重点约束

- 新公共 ID 从第一天 `NOT NULL UNIQUE`；
- 新 FK 到现有表沿用有符号 `BIGINT`；除非另立全库迁移，不得把单侧改为 `UNSIGNED`；
- canonical 的 working/published revision 指针必须以复合 FK 指回自身 revision，公开查询绝不能误读 working revision；
- review 和 publication 必须匹配同一不可变 revision ID + checksum；批准后替换内容必须产生新 revision；
- 所有课程子实体必须验证 course scope，关系表优先使用真实 FK，不使用任意 `target_type + target_id` 多态绑定；
- `course_knowledge_point_relations` 使用复合 FK 保证两端同课程；关系绑定 endpoint canonical，发布时要求两端均有 published pointer，图 checksum/snapshot 再纳入 exact endpoint 和 relation revision ID；
- 章节父级、课程知识点章节、资料投稿 context、学习 path/session/attempt/progress 均使用第 5 节定义的复合键保证父子和 owner 一致；
- 每个 revision 的主要方向、主要自测和每个 usage 的主资料通过单一 FK/主键槽表达，不使用“先查再写”的竞态检查；
- 先决关系禁止自环和明显环，`related` 等允许环的关系类型单独白名单；
- 讨论知识点标签必须指向 `course_knowledge_points`；
- 反应唯一 `(post_id, user_id, reaction_type)`；
- 学习幂等唯一 `(user_id, idempotency_key/client_submission_id)`；
- 通用幂等记录唯一 `(actor, method, normalized_route, idempotency_key)`，payload hash 只用于冲突比较；
- 所有上传必须校验实际 MIME、大小、哈希、病毒扫描状态和授权声明；
- Markdown 保存原文，但渲染必须使用服务端/前端统一安全清洗策略；
- 列表、搜索、导出、统计和 RAG 检索与详情使用相同可见性规则，不能只保护写接口。
- 授权查询必须同时检查 subject 账号 active、grant 未撤销、未过期和对象 scope；服务 principal 与 Agent 不共享 capability；
- 树洞的所有读取/缓存/导出/RAG 路径必须使用匿名 DTO；无法保证时在 SQL 层排除 treehole；
- 去标识学习聚合默认最小样本数 `k=10`，任何筛选或交叉分组低于阈值均抑制结果，避免差分反识别。

### 10.2 推荐索引

```text
courses(publication_status, id)
course_revisions(entity_id, review_status, version_no)
course_chapters(course_id, publication_status, id)
chapter_revisions(entity_id, review_status, version_no)
course_knowledge_points(course_id, publication_status, id)
course_knowledge_point_revisions(course_id, chapter_id, review_status, version_no)
knowledge_point_relations(to_knowledge_point_id, relation_type)
course_knowledge_point_relations(course_id, to_course_knowledge_point_id, relation_type)
content_review_requests(scope_course_id, status, submitted_at, id)
resource_uploads(owner_user_id, purpose, status, expires_at, id)
learning_resources(owner_course_id, publication_status, id)
learning_resource_revisions(entity_id, review_status, access_level, version_no)
resource_processing_status(scan_status, rag_index_status, updated_at)
resource_submissions(course_id, status, created_at, id)
discussion_posts(board_id, moderation_status, is_deleted, created_at DESC, id DESC)
discussion_post_courses(course_id, post_id)
discussion_post_knowledge_points(course_knowledge_point_id, post_id)
discussion_reports(status, assigned_to, created_at, id)
discussion_moderation_cases(board_id, status, opened_at, id)
discussion_risk_suggestions(case_id, status, created_at, id)
learning_sessions(user_id, started_at DESC, id DESC)
learning_sessions(user_id, course_knowledge_point_id, started_at DESC, id DESC)
learning_events(user_id, occurred_at DESC, id DESC)
assessment_attempts(user_id, course_knowledge_point_id, submitted_at DESC, id DESC)
user_knowledge_progress(user_id, updated_at DESC)
course_staff_assignments(course_id, user_id, staff_role, active_marker)
platform_duty_assignments(user_id, duty_key, active_marker)
admin_audit_logs(scope_type, scope_public_id, occurred_at DESC, id DESC)
```

### 10.3 权限与隐私测试边界

后续实现至少覆盖：

- anonymous / member / suspended；
- owner / non-owner；
- course contributor in-scope / other-course；
- reviewer self-review / independent review；
- course_admin/platform_admin 无 contributor/reviewer grant 时必须被拒绝；knowledge_curator/safety_responder/auditor 互不继承；
- moderator same-board / other-board；
- draft / pending / published / archived；
- 审核 revision/checksum 与发布 revision 不一致、批准后新建 working revision、旧 published revision 继续可读；
- visible / hidden / removed / locked；
- treehole 的列表、详情、评论、搜索、缓存、导出和 RAG DTO 均不含可关联作者字段；
- 管理员默认不能读取他人的私人学习明细；
- resource scanner/grader/projector/moderation Agent 的 service capability 互相隔离；
- 同一幂等键重放、不同 payload 冲突；
- 版本冲突、跨父子对象挂载、重复绑定和先决关系环；
- legacy discussion numeric/public 双解析和评论分页迁移不丢数据；
- 上传伪 MIME、超限、未扫描和受限资料静态 URL 泄露；
- 聚合样本量低于 10 及交叉筛选后的结果被抑制；
- 生产错误响应不包含 SQL、路径、堆栈或上游秘密。

## 11. 假设、开放问题与推荐默认

| 主题 | 当前假设/未知 | 推荐默认方案 | 后续何时重开 |
| --- | --- | --- | --- |
| 组织模型 | V1 只有一个组织，无多租户 | 不加 `tenant_id`；权限仍保留全局/课程/版块范围 | 出现第二组织或隔离要求时 |
| 课程与学期 | `course` 是稳定课程，不清楚是否有教学班 | V1 不建 offering；以后新增 `course_offerings` | 需要选课、班级或学期数据时 |
| 四门正式课程 | 迁移 017 已落地 `math / signals / circuits / digital` 和初始描述，但未见正式内容审核记录 | 保留 slug 为 legacy alias；课程负责人确认后生成首个 approved/published revision，不因 seed 自动发布 | 课程组确认初始内容与代码时 |
| 课程地图布局 | 现有节点已包含 XY，018 已增加背景 URL | 使用独立 layout canonical/revision；XY 不进入知识点语义 revision；旧 URL 只作迁移字段 | 新地图编辑器接入 working revision 时 |
| 旧 `ordered` 边 | 无法证明表示先修还是展示顺序 | 默认迁为 `sequence`，不自动映射 `prerequisite` | 课程组逐边确认时 |
| 全局知识点 | 同一概念可能跨课程复用 | 全局 `knowledge_points` + `course_knowledge_points` 课程语境 | 课程组确认完全不复用时仍可保持模型 |
| 已发布内容可见性 | 是否必须登录未知 | 课程目录和已发布正文默认匿名可读；个人化和写入需登录 | 校园限定或版权政策确定时 |
| 资料可见性 | 版权范围未知 | 默认 authenticated；往年题/版权不明资料人工审核且不得公开 | 上线前法律/课程组审核 |
| 普通用户贡献资料 | 是否可直传正式资料未知 | 只能 `resource_submissions` 或讨论分享，经审核提升为草稿 | 贡献工作流确定时 |
| 六种学习标注 | 规划称六种，但仅明确部分名称 | `not_started / learning / confused / learned / needs_review / reviewed` | 产品给出正式中文和迁移映射时 |
| 星级与有效复习 | 公式未定 | 星级 0..5，全部系统派生并带 calculationVersion；先占位不猜公式 | 课程组给出评测标准时 |
| 课程审核分工 | 课程组与总管理员边界未完全细化 | contributor 写草稿；独立 reviewer 审 exact revision；course_admin 发布；角色不继承；platform_admin 只建课程 canonical/授权/紧急下架，不在普通接口绕过审核 | 实际课程组人员和 SLA 确定时 |
| 树洞别名 | 每帖稳定或全版稳定未知 | 默认同一帖子线程内稳定，跨帖不可关联 | 社区规则确认时 |
| 树洞实名查看 | 谁能看未定 | platform_admin/普通版主均不自动可看；仅 active safety_responder 在安全案件内 step-up + 理由 + no-store + 审计 | 安全处置流程确定时 |
| 教师学习分析 | 是否可看个人明细未知 | 仅显式 course analyst/admin grant 可看去标识聚合；默认 `k=10` 小样本抑制；无个人明细、排名或能力标签 | 隐私政策和教学授权明确时 |
| 删除与保留期 | 具体期限未知 | V1 不自动不可逆硬删；软删/停用/匿名化 | 上线前完成保留与注销政策 |
| 旧讨论回填 | 旧帖子无可靠课程/KP 映射 | 允许旧帖无关联，由管理员逐步补标，不按 board 自动猜课程 | 迁移实施阶段 |
| Agent 用户身份 | Web 当前会发送用户名、姓名和自填学号；Info Bridge Draft 期望可信头 | 采用独立服务认证 + 短期 delegation；Agent/Info 只接收各自 pairwise subject、最小 scope 和短期 object-authz context，基础 UID 留在 Web；自填学号视为未验证且不传 | Gateway 联合实现前 |
| Info 自动登录 | 本地 companion 与中央服务部署形态未定 | 默认 `auto_authenticate=false`；Cookie/密码/验证码不进入主站或主 Agent | 运维和隐私方案确定时 |
| RAG 内容来源 | Agent 当前主要从文件目录生成索引 | 只消费主站发布的 immutable manifest；citation 必须带 exact revision/checksum | 正式资料与 RAG 联调时 |

这些开放问题均不阻塞当前数据结构和 API 草案；推荐默认值可直接作为下一阶段实现输入。

## 12. 实施顺序与迁移提醒

本任务不执行实现。后续实现任务建议按以下顺序拆分：

1. 对目标数据库执行只读基线盘点，比较 `schema.sql`、001—018 迁移、运行时 `ensure*` 和真实 `SHOW CREATE TABLE`；
2. 019 或目标库下一个空闲编号优先升级 migration ledger；历史 001–018 只可在真实结构 postcondition/基线报告通过后将当前仓库 hash 标记为 adopted，不能声称证明了当初执行字节；
3. 升级 runner 的 advisory lock/readiness，并按生产数据库实际版本运行 fresh/upgrade/retry CI，逐步移除 runtime DDL/seed；
4. 后续迁移增加 UID `NOT NULL UNIQUE`/不可修改、账号状态、token version、step-up、审计、scoped capability 和 service principal；
5. 增加课程、章节、知识点、关系及地图布局的 canonical/revision；以 017–018 表为 legacy source 做逐课程冻结、高水位、checksum 对账和兼容读 cutover；
6. 新增资料私有存储、投稿、扫描、绑定和 RAG manifest/job/citation，禁止受限资料进入公开 `/uploads`；
7. 增量扩展现有讨论表和 API，先完成匿名 DTO、评论软删除、举报/处置审计，再接课程标签；
8. 新增学习事件、会话、自测和进度投影，所有多表写入使用事务和幂等；
9. 逐步将新 API 从 4.8k+ 行单文件拆为领域模块，并补 OpenAPI、跨服务 fixture、集成测试和迁移测试；
10. 同步维护可验证的全新初始化 schema；不要修改已执行的 001–018 历史迁移。

主要兼容风险：

- 现有 schema 快照、迁移和运行时建表逻辑漂移；
- `users.role` 数据库取值与实际管理 API 语义不一致；
- 现有用户硬删和讨论级联可能破坏内容/审计；
- 当前讨论 DTO 不满足匿名树洞；
- 当前静态上传、通配 CORS、localStorage JWT 和 raw error detail 不可复制到受限资料与隐私接口；
- 现有讨论 `/like` 是 toggle，网络重试不幂等；
- 旧帖子与课程/知识点无法可靠自动匹配；
- 当前后端缺少权限集成测试，且授权逻辑分散在单文件中。
- 当前课程地图是直接可变且立即公开的 legacy model，若继续扩展会形成与 canonical/revision 并行的第二写源；
- Web→Agent 缺少服务认证和最小委托，现有普通 JSON 会传用户名、姓名和未验证学号；
- Agent 的 main、`rag_dev`、`rag-pr` 分叉，不能把含模型二进制和生成索引的分支整体并入生产主线；
- 目录式 RAG chunk 缺少业务 revision、checksum 和 access class，无法可靠撤回或执行查询期可见性过滤。

## 13. 设计验收结论

本草案已覆盖任务要求的七类核心数据：课程、章节、知识点、资料、讨论、学习记录和用户权限；给出了兼容现仓库的 API 草案、普通用户与各类管理员的写权限矩阵、明确假设、开放问题和不阻塞开发的推荐默认方案。

后续进入实现前必须另建实现任务，并先完成真实数据库基线盘点与迁移/回滚计划；不得把本文视为已执行的数据库变更。2026-08-01 的 legacy 映射、跨服务归属、Agent Gateway 和 RAG Manifest 以 [收口文档](backend-contract-reconciliation-2026-08-01.md) 及其链接契约为准。
