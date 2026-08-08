# ADR-0001：FreeBBS 服务数据归属与 Agent 边界

> 状态：`Proposed`
> 日期：2026-08-01
> 决策负责人：后端架构与数据库方向（lbh）
> 关联任务：`TASK-2026-08-01-lbh-backend-contract-reconciliation`
> 必需批准：Web 后端 owner、Agent owner、发展端 owner；Info/Sandbox 边界分别另需对应 owner

## 背景

FreeBBS 已从单一 Web 原型扩展为主站、主 Agent、Info Sub-Agent、Sandbox 和发展端五类运行单元。它们分别产生课程内容、组织治理数据、检索索引、校园会话和代码执行产物。如果不先确定数据归属，后续容易出现跨库外键、共享数据库账号、Agent 直接修改业务表、同一权限在多个服务中重复定义等问题。

## 决策

采用“单一业务事实来源 + 版本化服务契约”的边界：

1. `freebbs-web` 的 `free_bbs` 数据库是用户、课程、知识图谱、正式资料、讨论、学习记录、授权和业务审计的唯一事实来源。
2. `Free-bbs-Development` 的 `free_bbs_development` 数据库只保存发展端的组织治理和部门业务数据。它通过主站身份接口取得稳定 UID，不共享主站数据库账号，不建立跨数据库外键。
3. `freebbs-agent` 负责路由、生成、检索编排和处理任务，不拥有课程或用户业务事实，不直接连接或修改主站核心数据库。
4. `subagent-eeinfo` 负责只读校园工具和按 Info 专属 pairwise subject 隔离的官方站点会话。Cookie、验证码和官方凭据不进入主站数据库、主 Agent 模型上下文或浏览器可读响应。
5. `sandbox` 负责隔离执行和短期执行产物；主站保存任务所有者、授权、配额、保留期和审计元数据。
6. 所有跨服务读取和写回都使用版本化 API、不可变快照或受控 job/outbox；禁止跨服务直接写表。

## 数据归属矩阵

| 数据 | 唯一事实来源 | 其他服务允许保存 | 禁止事项 |
| --- | --- | --- | --- |
| 用户身份、账号状态、`token_version` | 主站 | 发展端可引用基础 UID；Agent/Info 只保存各自 pairwise subject 的短期状态 | 以自填学号建立可信校园身份；向 Agent/Info 暴露基础 UID；复制密码或登录 token |
| 课程、章节、知识点、地图布局 | 主站 | Agent 可保存已发布 revision 的派生索引 | Agent 生成 canonical ID；直接更新课程表 |
| 正式资料、审核、发布和可见性 | 主站 | Agent 保存 exact revision 的 chunk/index | 索引草稿、未扫描或无权访问的资料 |
| 讨论、匿名身份、举报和处置 | 主站 | Agent 保存最小化风险建议 | Agent 自动删除内容；把树洞真实作者送入模型或索引 |
| 学习记录、评测事实和进度 | 主站 | Agent 保存未确认的建议和短期上下文 | Agent 直接改分数、完成度或个人进度 |
| 组织治理、角色、Tag 和经验库 | 发展端 | 主站只保存入口或稳定 subject 引用 | 将发展端 `knowledge_entries` 当作课程知识点；跨库 FK |
| RAG 索引和评测产物 | 主 Agent | 主站保存快照、任务和引用元数据 | 将索引当作内容事实来源；无法追溯 revision/checksum |
| 校园官方会话 | Info Sub-Agent | 主站只保存经验证的绑定状态或不透明引用 | 主站或主 Agent 保存 Cookie、密码、验证码 |
| Sandbox 运行目录与临时输出 | Sandbox | 主站保存 job 元数据和安全结果定位 | 信任客户端 UID；无限期保存用户代码或输出 |

## 身份与权限边界

- `users.uid` 是主站内部跨域身份根，也是发展端身份契约的稳定 subject；数据库内部 BIGINT 不离开所属服务。面向主 Agent 和 Info 的委托分别使用 Web 持久化的随机 pairwise subject（`aps_` / `ips_`），不能直接暴露或复用基础 UID。Info 的 `ips_` 只存在于 Web 签名后加密给 Info 的 inner token，Agent 只能转发 opaque JWE；Agent 当然知道当前受控 invocation 调用了 Info，但不能获得可与 Info 长期状态直接 join 的稳定 subject。
- 当前主站 `student_id` 仅做格式校验，默认视为**未验证声明**。在完成学校身份核验前，不得作为可信 `student_no` 传给 Agent 或 Info Sub-Agent。
- 浏览器只能提交用户意图，不能提交有效 UID、角色、permission、scope、`system` prompt 或可信上下文。
- 主站在每次调用时根据账号状态、授权范围和目标对象生成最小 capability 与短期 object-authorization context；Agent 只能消费，不能扩大或转授。
- Web→Agent、Agent→Web 配置/authz、Agent→Info、Web→Sandbox、RAG index-control/result 使用不同服务凭据；user delegation、system cancellation、Info invocation 和 RAG index-job assertion 也使用不同 EdDSA keyset/token family。全部分别轮换，禁止复用双向 Token 或把缩权取消断言当作正向授权。

## 集成规则

1. 主站读取发展端只通过 `/api/development/v1`；发展端读取主站身份只通过版本化的 `/api/auth/me` 契约。
2. Agent 读取正式资料通过 [RAG 文档清单契约](../contracts/rag-document-manifest-v1.md)，不扫描任意业务目录或数据库。
3. Web 调用 Agent 通过 [Agent 网关契约](../contracts/agent-gateway-v1.md)，浏览器不得直连 Agent、Info Sub-Agent 或 Sandbox 内部端口。
4. Agent 的建议写回主站时必须带 invocation、来源 revision/checksum 和幂等键；主站重新鉴权、校验并审计后才持久化。
5. 跨服务错误只返回稳定错误码和 request ID，不透传 SQL、路径、Cookie、Token、上游响应或堆栈。

## 影响

正面影响：

- 课程、权限和个人数据只有一个权威写入口；
- Agent 可以独立迭代算法而不拥有业务数据库权限；
- 发展端可继续使用自身细粒度权限模型，不污染主站课程权限；
- RAG 回答可追溯到准确发布版本，并能在撤回后失效。

成本与限制：

- 需要新增服务身份、调用审计、job/outbox 和契约测试；
- 现有 Web→Agent JSON 用户字段和 Info Bridge 可信请求头需要迁移；
- 现有文件目录式 RAG 需要增加不可变 manifest；
- 联调前必须先明确基础 UID/pairwise subject、capability、revision 和 checksum 的语义。

## 明确不采用

- 不让 Agent 或发展端直接连接 `free_bbs`；
- 不让主站直接读取 `free_bbs_development`；
- 不把发展端经验库与学术课程知识点合并；
- 不以一个共享管理员账号代表所有服务；
- 不在主站数据库存储下游 Cookie 或模型 API 明文密钥；
- 不将当前课程地图原型直接扩展为第三套课程主数据。

## 重新评估条件

仅在出现多组织租户、独立数据合规域、正式消息总线或需要将某服务拆为独立产品时重开本 ADR。即使重开，也必须保留单一事实来源、最小权限和可追溯版本原则。
