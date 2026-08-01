# FreeBBS Agent Gateway V1 契约草案

> 状态：`Proposed`
> 版本：`freebbs.agent-gateway.v1`
> 日期：2026-08-01
> 关联任务：`TASK-2026-08-01-lbh-backend-contract-reconciliation`
> 必需批准：Web 后端 owner、Agent owner、安全 reviewer；Info 部分另需 Info owner

## 1. 目标

本契约定义浏览器、主站后端、`freebbs-agent`、Info Sub-Agent 和 Sandbox 之间的信任边界。V1 解决以下现有问题：

- Web 当前把用户名、姓名和自填学号放入普通 Agent JSON；
- 浏览器可影响 `agent/source/channel/context`；
- Web→Agent 没有独立服务认证和受控用户委托；
- Info Bridge Draft 依赖可信请求头，但主站尚未提供且 `student_id` 未经学校验证；
- 异步 Info job 缺少浏览器侧安全代理和 owner 校验。

## 2. 调用路径

```text
Browser --user JWT--> freebbs-web --service auth + delegation--> freebbs-agent
                              |                                  |
                              +--policy gateway--> sandbox       +--> subagent-eeinfo
```

- Browser 只能访问主站 `/api/*`；不得访问 Agent、Info 或 Sandbox 内部端口。
- Agent 默认继续监听 loopback。loopback 是纵深防御，不替代服务认证。
- 主站是用户身份、账号状态和 capability 的唯一裁决者。
- V1 中 Agent 只能建议执行；由 Web policy gateway 重新鉴权、扣配额并调用 Sandbox。Agent 不持有 Sandbox Token，不直连 Sandbox。

## 3. 凭据分离

| 凭据 | 方向 | 用途 | 禁止复用为 |
| --- | --- | --- | --- |
| `FREEBBS_AGENT_INTERNAL_TOKEN` | Web→Agent | 认证调用服务 | Agent→Web 配置、Agent→Info、Sandbox |
| `AGENT_SERVICE_TOKEN` | Agent→Web UDS | 读取模型和资料根配置 | Web→Agent 用户调用 |
| `AGENT_AUTHZ_TOKEN` | Agent→Web internal authz | 读取短期过滤快照、执行受限 token exchange | 模型配置、Agent→Info、浏览器会话 |
| `INFO_AGENT_INTERNAL_TOKEN` | Agent→Info | 调用只读校园工具 | Web→Agent、官方站点凭据 |
| `SANDBOX_INTERNAL_TOKEN` | Web→Sandbox | 认证隔离执行服务 | 任一 Agent、Info 或数据库密码 |
| `FREEBBS_RAG_INDEX_CONTROL_TOKEN` | Web→Agent index-control | enqueue/poll/cancel/activate/deactivate 已签名且绑定 exact build/result 的发布索引任务 | 聊天、RAG 查询、Agent→Web 回报 |
| `RAG_INDEX_RESULT_TOKEN` | Agent→Web | `rag_indexer` principal 回报 chunk ledger、结果和健康状态 | index-control、聊天、配置读取 |
| delegation signing key | Web 签名，Agent 验证 | 只签 `freebbs.user-delegation.v1` 短期用户委托 | 长期会话、服务认证、系统取消 |
| system cancellation signing key | Web 签名，Agent 验证 | 只签 `freebbs.system-job-cancellation.v1` 缩权断言 | 用户委托、服务认证、任意 job 控制 |
| Info invocation signing key | Web 签名，Info 验证 | 只签 `freebbs.info-invocation.v1` 第二跳 token | Web→Agent 委托、系统断言、RAG index job |
| Info invocation encryption keypair | Web 持 Info 公钥加密，Info 持私钥解密 | 对 `freebbs.info-invocation.v1` inner JWS 做 sign-then-encrypt，使 Agent 只能转发 opaque JWE | 签名、Cookie 加密、服务认证 |
| RAG index-job signing key | Web 签名，Agent indexer 验证 | 只签 `freebbs.rag-index-job-assertion.v1` | 聊天委托、Info token、index result 认证 |

所有凭据由环境或 Secret Manager 提供；数据库仅记录 credential version、轮换时间和服务主体，不保存明文。

四类 signed token 的 EdDSA 公钥集按 token family 分开，由受信部署配置或 Secret Manager 以只读 JWK set 下发给对应验证方；Agent/Info 固定 issuer/audience/family、`kid` 和公钥 fingerprint，不根据 token 的 `jku/x5u/jwk` header 或请求 URL 动态取钥。Info 另通过同一受信渠道向 Web 分发 invocation-encryption 公钥，私钥只在 Info；第二跳 token 必须 inner EdDSA JWS 后再以固定 allowlist 的 authenticated JWE 加密，默认候选为 X25519 `ECDH-ES+A256KW` + `A256GCM`，最终算法只由 Node/Python 互操作 spike 确认，库不支持时阻止 Info 生产启用而不是降级为 Agent 可读 JWS。轮换必须先分发并确认所有健康验证实例已加载新签名公钥/加密公钥，再使用新 `kid`；旧验证公钥/解密私钥至少保留最长 token TTL + 时钟偏差 + 在途请求窗口（V1 默认不少于 2 分钟），确认无有效旧 token 后删除。重复 `kid`、未知 key type/curve/use/alg/enc 或 keyset 不可读时 readiness fail closed。

## 4. Web→Agent 请求

内部端点暂时沿用：

```http
POST /api/v1/chat
Content-Type: application/json
X-FreeBBS-Internal-Token: <service token>
X-FreeBBS-Delegation: <short-lived signed token>
X-Request-ID: req_...
Idempotency-Key: agent:req_...
```

JSON 白名单：

```json
{
  "schemaVersion": "freebbs.agent-gateway.v1",
  "requestId": "req_01...",
  "conversationId": "dlg_01...",
  "history": [
    { "role": "user", "content": "我刚才问了卷积的直观意义" },
    { "role": "assistant", "content": "可以把它理解为滑动加权……" }
  ],
  "message": "请解释卷积的含义",
  "stream": false,
  "agentHint": "rag"
}
```

约束：

- `message` 必填，UTF-8 编码后硬限制 32 KiB；`history` 只能由 Web 在确认 `conversationId` owner 后从服务端记录构造，最多 20 条、仅允许 `user/assistant` 文本角色、总计 48 KiB，不含 system/tool 消息、隐藏字段或原始工具结果，并执行既定 PII/secret 最小化。完整 JSON body 硬限制 96 KiB，超限返回 413；历史按最旧优先截断并记录截断标志。
- `conversationId` 可选，必须属于当前用户；Agent 不得仅凭该字段加载他人历史。
- `agentHint` 只允许 `general / rag / navigation / info`。它是提示而非授权；主站和 Agent 都要再次 allowlist。
- `stream` 默认 false；V1 只允许不调用工具、不读取受限资料的 `general` 流式响应，单次最长 60 秒。RAG、Info、Sandbox 和任何受限上下文必须先缓冲并完成授权/evidence 复核，禁止提前流出文本。
- 浏览器提交的 `history` 一律不转发；Web 必须重新加载 owner-bound 历史。JSON 中出现 `uid/user/studentId/student_no/permissions/scopes/role/system/model/source/channel/context/_trusted_context` 时必须忽略或以 400 拒绝，不能覆盖可信上下文。
- `X-Request-ID`、JSON `requestId` 和 delegation `requestId` 必须一致。相同 actor + Idempotency-Key + payload hash 返回原调用结果；相同 key、不同 payload 返回 409。
- 默认每用户最多 2 个并发 invocation、1 个交互式 Info job；更严格的路由配额由 Web 决定，Agent 不能接受浏览器提高限额。
- Agent 的模型出口、RAG source root 和下游 tool endpoint 只能来自运维 allowlist；用户、普通管理员和请求 JSON 都不能设置任意 Base URL、文件根或外部仓库 URL。URL 校验固定 scheme/host/port，逐跳重验 redirect 和 DNS 解析，拒绝 loopback、private、link-local、metadata/保留地址及 DNS rebinding；生产进程忽略非运维批准的代理环境变量。

主站面向浏览器的 `/api/ai/chat` 可以保留兼容字段，但代理前必须构造上述全新对象，禁止直接 spread 浏览器 payload。

## 5. 短期用户委托

用户委托 V1 使用 `typ=freebbs.user-delegation.v1`、带 `kid` 的 Ed25519/EdDSA JWS；主站持有私钥，Agent 只持有对应 family 的轮换公钥。不使用 HMAC 或根据 token header 动态选择算法；实现库不支持时阻止生产启用，而不是降级共享签名密钥。

必需 claims：

```json
{
  "schemaVersion": "freebbs.user-delegation.v1",
  "iss": "freebbs-web",
  "aud": "freebbs-agent",
  "azp": "freebbs-web",
  "sub": "aps_01...",
  "jti": "dlgtn_01...",
  "iat": 1785542400,
  "exp": 1785542430,
  "tokenVersion": 7,
  "scopes": ["chat:invoke", "rag:query"],
  "requestId": "req_01...",
  "method": "POST",
  "path": "/api/v1/chat",
  "bodySha256": "<sha256>",
  "authzContextId": "azc_01...",
  "authzVersion": 1
}
```

规则：

- 有效期默认 30 秒，最长 60 秒；不可刷新，不可作为浏览器登录 token。
- `sub` 是 Web 为 `freebbs-agent` 分配的随机 pairwise subject `aps_`，不是可预测/公开的 `users.uid`；Web 内部 job 仍保存 user FK。Info 使用另一个 `ips_` subject，且它只在加密给 Info 的 inner token 中出现；Agent 不能用稳定 subject 将自身长期状态与 Info 长期状态直接 join。
- 生成 pairwise subject 前，主站必须完成现有 `users.uid` 的 null/空/重复盘点、幂等回填和 `NOT NULL UNIQUE` 迁移；pairwise 映射由 Web 持久化且 API 不允许修改，不能直接把可预测的历史 `u_00000001` 作为 Agent subject。
- pairwise subject 不做周期轮换；触发条件、零重叠切换、旧 context/job 取消和 Info session 清理遵循[主数据契约 5.6](../backend-data-contract.md#56-用户权限与审计)。普通登出、密码重置、角色撤销或短暂停用不得误建新 subject。
- JWS 固定 allowlist 为 `EdDSA`，按 `kid` 取公钥；拒绝 `none`、未声明/混淆算法、超过 4 KiB 的 token 和超过 5 秒的时钟偏差。轮换只在明确重叠窗口同时接受新旧 `kid`。
- Agent 校验签名、`kid`、issuer、audience、authorized party、时间窗、request ID、method、normalized path、body SHA-256 和 scope。
- `bodySha256` 是接收方在 JSON 解析前对 exact HTTP body bytes 计算的 SHA-256 小写十六进制；只接受 UTF-8 JSON 和 `Content-Encoding: identity`。共享 parser 必须拒绝重复 object key、非法 Unicode、非规范 content type、解析后尾随字节和与已哈希 bytes 不一致的重编码；GET/无 body 请求使用空字节 SHA-256。`normalized path` 的 percent-encoding、尾斜杠和 query 处理由共享 fixture 固定，代理不得自行改写后再验签。
- `jti` 在 `exp` 前只能消费一次；网络重试只能以相同 `(sub, requestId, bodySha256)` 和 Idempotency-Key 取得原结果，不能触发第二次工具调用或重复计费。相同 request ID、不同 body 一律 409。
- 主站签发前重新检查账号 active、`token_version`、目标路由和限流；敏感能力不能仅依赖浏览器已有 JWT 中的旧角色。
- 当前 `student_id` 未经学校身份核验，不能写入委托。未来如确需校园属性，优先使用不透明 `campusIdentityRef`；只有经过正式核验且下游不可替代时才能加入最小属性。

### 5.1 对象级授权上下文

粗粒度 scopes 不能表达课程和资料范围。Web 为每次 invocation 创建短期 `authzContextId`；Agent 使用独立 `AGENT_AUTHZ_TOKEN` 读取只减不增的过滤快照：

```json
{
  "schemaVersion": "freebbs.agent-authz-context.v1",
  "contextId": "azc_01...",
  "version": 1,
  "invocationId": "ainv_01...",
  "requestId": "req_01...",
  "sourceDelegationJti": "dlgtn_01...",
  "servicePrincipalKey": "agent_orchestrator",
  "subject": "aps_01...",
  "scopes": ["chat:invoke", "rag:query"],
  "ragFilter": {
    "sourceNamespace": "academic_course",
    "allowedAccessClasses": ["public", "authenticated"],
    "coursePublicIds": null,
    "courseStaffCoursePublicIds": [],
    "allowPlatformAdmin": false,
    "resourceRevisionIds": null,
    "allowedActiveIndex": {
      "snapshotId": "rags_01...",
      "indexResultId": "ragir_01...",
      "resultChecksum": "<sha256>",
      "indexProfileChecksum": "<sha256>",
      "publicationEpoch": 42,
      "revocationEpoch": 7
    },
    "policyHash": "<sha256>"
  },
  "expiresAt": "2026-08-01T10:00:30.000Z"
}
```

- `GET /internal/v1/agent/authorization-contexts/:contextId` 只向具有 `agent.authorization.read` 的 exact service principal 开放，且请求必须绑定原 `invocationId/requestId/sourceDelegationJti/subject`；响应 `no-store`，不返回真实 UID、姓名或学号。context ID 不可猜并不足以授权，调用 principal、原 invocation 和过期时间任一不匹配都拒绝。
- `ragFilter` 缺失/null 表示没有 RAG 权限。所有字段按**交集**解释：namespace、exact active index result/checksum/profile/epoch、access class、可选课程集合、可选 exact revision 集合必须同时允许；未知/缺失字段和未知 access class 默认拒绝。
- `coursePublicIds=null` 表示没有额外课程范围收窄，`[]` 表示拒绝全部课程资料，非空数组只允许列出的课程；`resourceRevisionIds` 使用同样的 null/empty/list 语义。`allowedAccessClasses=[]` 拒绝全部资料。
- `policyHash` 是 `freebbs.agent-authz-policy-hash.v1` 对象的 RFC 8785 + SHA-256：包含 schema/policy version、service principal、pairwise subject、排序后的 scopes，以及保留 null/empty/list 区别并排序 ID 数组后的完整 `ragFilter`（含 exact active index/result/profile/epochs）；排除 context/invocation/request/delegation ID、过期时间和审计时间。job 的 initial authorization ceiling 使用同一 canonical policy 对象另算 `authorizationCeilingHash`，后续只能取当前 policy 与该 ceiling 的交集，不能通过重算扩大。
- `course_staff` 除出现在 `allowedAccessClasses` 外，还必须满足 `coursePublicId ∈ courseStaffCoursePublicIds`；`platform_admin` 除出现在 class 列表外还必须有 `allowPlatformAdmin=true`。普通 `coursePublicIds` 不能自行授予这两类访问。
- Agent 必须将实际召回约束为 delegation scopes、authz snapshot 和工具 allowlist 的交集，不能扩张 snapshot。排序、分页、空值或未知 namespace 都不能改变 deny 语义。
- Agent 不能仅靠 token 中的 `tokenVersion` 判断实时撤权。非 RAG 的已开始短调用最多接受 60 秒内部处理窗口，但 Web 在释放任何受限响应前必须重新检查当前账号/授权；失败则丢弃回答。RAG 另受 5.2 节模型注入前 lease 约束，长任务每次轮询/下游访问都获取当前授权，撤权后必须取消。

### 5.2 RAG 模型注入前授权门

响应后 evidence 复核不能阻止无权 chunk 已经进入外部模型。V1 因此增加模型注入前的强制门：

1. Web 激活 exact index result 时递增 namespace `publicationEpoch`；任何替换、撤回、归档、checksum 变化或访问收紧在同一事务递增 `revocationEpoch` 并立即把含受影响 revision 的 active result 标为 revoked。重建完成前宁可暂停该 namespace RAG，也不继续使用已经失效的旧 result；纯增量/profile build 是否可保留旧 result 由 RAG Manifest 第 5/8 节的安全分类决定。
2. Agent 只从 `allowedActiveIndex` 的 exact result 召回候选，但此时不得构造模型 prompt；它先按 Manifest 的 NFC/LF 规则对每段即将注入的 exact 文本重算 `chunkChecksum`，只保留与 immutable index metadata 一致的 candidate，再用 `AGENT_AUTHZ_TOKEN` 调用 `POST /internal/v1/agent/rag-read-leases`，提交 `authzContextId/invocationId/snapshotId/indexResultId/resultChecksum/indexProfileChecksum/publicationEpoch/revocationEpoch` 和按稳定顺序排列的完整 candidate evidence。
3. Web 重新检查当前账号、授权、active index result/checksum/profile/epochs、每个 exact published revision 和 Web 保存的 chunk ledger，返回最长 10 秒、单次消费、绑定 exact evidence digest 的 lease。`evidenceDigest` 固定为 `freebbs.rag-read-lease-evidence.v1` 对象（`schemaVersion`、exact active-index identity/epochs、`candidates[]`）的 RFC 8785 + SHA-256；candidate 只含 Manifest §7 列出的完整 evidence 字段，按 `(resourceRevisionId, chunkId, chunkChecksum)` 排序，禁止重复 key、未知字段和 null/缺失互换。lease 响应和消费请求都必须携带该 digest，Agent 不得在签发后重排、增删或替换 candidate。字段不全、snapshot/result 已 revoked、epoch 不同或任一 candidate 不可见时整批拒绝。
4. Agent 只有在 lease 成功后才能把刚才校验的同一不可变文本字节注入模型并立即消费 lease；不得重新加载、替换、增加 chunk 或在 checksum 后改变正文。撤权发生在 lease 签发前必然阻断，签发后竞态以最短 lease、撤权取消和响应释放前复核共同 fail closed。

建议 scopes：

```text
chat:invoke
rag:query
navigation:read
thu_info:read
web_learning:read
```

`web_learning:read` 默认关闭，直到校园身份绑定、Cookie 隔离、保留策略和交互登录部署形态全部通过评审。

## 6. Info 第二跳委托

Agent→Info 不能只靠一个静态 Token 携带自由拼装的 `trusted_context`，也不能转发 Web→Agent 原 delegation。默认使用受限 token exchange：

1. Agent 以 `AGENT_AUTHZ_TOKEN`、原 invocation ID、原 delegation JTI 和 `authzContextId` 调用 Web `POST /internal/v1/agent/token-exchange/info`；exchange 请求必须绑定调用 service principal、目标 method/path、exact body hash、job ID 和 idempotency key；
2. Web 重新检查当前账号、原始 delegation 上限和 Info 工具 allowlist；
3. Web 以独立 Info invocation signing key 生成最长 60 秒、`aud=subagent-eeinfo` 的 inner `freebbs.info-invocation.v1` JWS，再使用 Info invocation-encryption public key 做 sign-then-encrypt，向 Agent 返回 opaque compact JWE；
4. Agent 不解码、不记录、不按 claims 分支，只把 opaque token 转发到已经 allowlist 的 exact Info endpoint；Info 同时验证 Agent→Info 服务 Token、JWE authenticated decryption 和 inner JWS，三者缺一不可。

以上是 execute/status/lease 及 active 用户主动取消的正向授权路径。账号停用、scope 撤销、对象失效、pairwise 轮换或删除引发的系统安全取消不能要求一份已无法签发的 user delegation，必须走第 8 节独立的 `freebbs.system-job-cancellation.v1` 缩权路径。

Info 解密后验证的 inner claims 至少绑定（该 JSON 不会以明文提供给 Agent）：

```json
{
  "schemaVersion": "freebbs.info-invocation.v1",
  "authorizationKind": "user_delegation",
  "iss": "freebbs-web",
  "aud": "subagent-eeinfo",
  "azp": "freebbs-agent",
  "sub": "ips_01...",
  "jti": "info_dlgtn_01...",
  "requestId": "req_01...",
  "invocationId": "ainv_01...",
  "authzContextId": "azc_01...",
  "jobId": null,
  "scopes": ["thu_info:execute"],
  "method": "POST",
  "path": "/api/v1/info/execute",
  "bodySha256": "<sha256>",
  "idempotencyKeySha256": "<sha256>",
  "iat": 1785542400,
  "exp": 1785542430
}
```

系统安全取消使用同一 encrypted envelope、但 inner claims 是互斥的 discriminated variant：

```json
{
  "schemaVersion": "freebbs.info-invocation.v1",
  "authorizationKind": "system_cancellation",
  "iss": "freebbs-web",
  "aud": "subagent-eeinfo",
  "azp": "freebbs-agent",
  "sub": "ips_01...",
  "jti": "info_cancel_01...",
  "requestId": "req_01...",
  "jobId": "ajob_01...",
  "systemCancellationId": "scn_01...",
  "revocationEventId": "rev_01...",
  "reasonCode": "ACCOUNT_SUSPENDED",
  "scopes": ["thu_info:job.cancel"],
  "method": "POST",
  "path": "/api/v1/info/jobs/ajob_01.../cancel",
  "bodySha256": "<sha256>",
  "idempotencyKeySha256": "<sha256>",
  "iat": 1785542400,
  "exp": 1785542430
}
```

Info 将 inner schema 作为严格 tagged union 校验：`user_delegation` 必须含 `invocationId/authzContextId` 且不能含 system-cancellation 字段；`system_cancellation` 必须含 `systemCancellationId/revocationEventId/reasonCode/jobId`，只能使用 exact cancel scope/path，且必须省略 `invocationId/authzContextId`。缺失、混合、未知 variant 一律拒绝；已撤销的 authz context 不参与系统取消验证。

- `ips_` 是 Info 专属 pairwise subject，不传学号、主站 Session ID、`aps_` subject 或原 delegation；它只存在于加密给 Info 的 inner claims，Agent 不得获得、解码、记录或从响应反射该值。Agent 作为 broker 不可避免地知道当前 invocation 调用了 Info，但不能得到可与 Info 长期状态直接 join 的稳定 subject。
- 上游 delegation 的 `thu_info:read` 只是最大用户能力；token exchange 将其收窄为单一内部 endpoint scope：`thu_info:execute / thu_info:job.status / thu_info:job.lease / thu_info:job.cancel`。这些内部 scope 不能由浏览器直接请求或组合。
- 正向下游有效 scopes 必须等于“原 delegation scopes ∩ 当前 Web 授权 ∩ Info endpoint/tool allowlist”，Agent 不得扩大或转授。系统安全取消没有正向读取 scope，只能按已持久化 cancellation event 换取 exact `thu_info:job.cancel`。
- execute/status/lease/cancel 每次都签发不同的下游 token，分别绑定 exact method、normalized path、body bytes、Idempotency-Key hash 和 `jobId`；`jti` 单次消费，重试只能取回相同幂等结果，另一 subject/job/payload 返回 404 或 409。GET 使用空 body checksum。
- Info bridge 的 service principal 只能访问 versioned manifest、只读 `POST /api/v1/info/execute`、owner-bound `GET /api/v1/info/jobs/:jobId`、`POST /api/v1/info/jobs/:jobId/lease` 和幂等 `POST /api/v1/info/jobs/:jobId/cancel`；四类 endpoint capability 分离，不能访问 `/internal/auth/*`、登录/登出、模型配置或任意管理端点。若未来需要交互认证，另建最小化 session-broker principal 和用户可见流程。
- job 状态机至少为 `queued → running ↔ waiting_authorization → succeeded/failed/expired`；任一非终态可进入 `cancellation_pending → cancelling → cancelled`，下游同步接受时可直接进入 `cancelling`。`cancellation_pending` 表示取消事件已经由 Web 持久化、但尚未可靠投递到下游；此状态不可续租、不可释放结果。对终态重复 cancel 返回当前状态且不重复副作用。active 用户主动取消使用新的 Web→Agent user delegation；系统安全取消使用第 8 节的 cancel-only assertion，二者最终都只能 exchange exact Info cancel token。
- Info 在每次访问校园官方站点前都必须消费最长 10 秒、绑定 exact job/endpoint 的 authorization lease；lease 过期即进入 `waiting_authorization`，不得继续后台网络访问。Agent 只有在 Web 当前授权仍有效时才能为 `POST .../lease` exchange 新 token，因此即使 cancel 暂时不可达，撤权后的外部读取也会在短 lease 上限内停止。
- V1 保持 `auto_authenticate=false`。Cookie 必须加密存储，目录和文件权限最小化（文件至多 `0600`），并在解绑、停用、登出、过期和用户删除时清理。
- 当前 `thu_info_search` 是演示数据时必须返回 `dataKind=demo`，生产 capability 默认关闭；不得把演示结果描述成实时校园信息。
- 中央部署禁止用户或普通管理员配置任意模型/Base URL；下游地址和模型出口必须来自运维 allowlist，防止 SSRF 与数据外送。

## 7. Agent 响应

Agent→Web 使用统一内部 envelope：

```json
{
  "schemaVersion": "freebbs.agent-response.v1",
  "requestId": "req_01...",
  "invocationId": "ainv_01...",
  "status": "success",
  "agent": "rag",
  "answer": "……",
  "retrievalEvidence": [
    {
      "sourceNamespace": "academic_course",
      "snapshotId": "rags_01...",
      "indexResultId": "ragir_01...",
      "resultChecksum": "<sha256>",
      "indexProfileChecksum": "<sha256>",
      "resourcePublicId": "res_01...",
      "resourceRevisionId": "rrv_01...",
      "revisionChecksum": "<sha256>",
      "sourceContentChecksum": "<sha256>",
      "documentChecksum": "<sha256>",
      "chunkId": "chk_01...",
      "chunkChecksum": "<sha256>"
    }
  ],
  "citations": [
    {
      "sourceNamespace": "academic_course",
      "snapshotId": "rags_01...",
      "indexResultId": "ragir_01...",
      "resultChecksum": "<sha256>",
      "indexProfileChecksum": "<sha256>",
      "resourcePublicId": "res_01...",
      "resourceRevisionId": "rrv_01...",
      "revisionChecksum": "<sha256>",
      "sourceContentChecksum": "<sha256>",
      "documentChecksum": "<sha256>",
      "chunkId": "chk_01...",
      "chunkChecksum": "<sha256>"
    }
  ],
  "job": null,
  "error": null
}
```

`status` 只允许 `success / partial / pending / failed`。`pending` 必须返回 owner-bound job：

```json
{
  "id": "ajob_01...",
  "state": "queued",
  "pollAfterMs": 1500,
  "expiresAt": "2026-08-01T12:00:00.000Z"
}
```

错误对象固定为：

```json
{
  "code": "AUTHORIZATION_REVOKED",
  "retryable": false,
  "message": "当前请求已失去授权",
  "retryAfterMs": null
}
```

最小稳定错误码：

| `code` | HTTP | `retryable` | 语义 |
| --- | --- | --- | --- |
| `VALIDATION_ERROR` | 400 | false | body/字段/枚举不合法 |
| `AUTHENTICATION_FAILED` | 401 | false | 服务认证或用户认证失败；不细分密钥/token 原因 |
| `AUTHORIZATION_DENIED` | 403 | false | 当前主体无路由或对象能力 |
| `AUTHORIZATION_REVOKED` | 403 | false | 创建后撤权、停用或 object-authz 已失效 |
| `NOT_FOUND` | 404 | false | 不存在，或为防枚举而隐藏的非 owner 对象 |
| `IDEMPOTENCY_CONFLICT` | 409 | false | 相同 key/request ID 对应不同 payload |
| `EVIDENCE_REJECTED` | 409 | false | active result、revision、checksum 或当前可见性复核失败 |
| `JOB_EXPIRED` | 410 | false | owner 的 job 已过保留/授权期；非 owner 仍返回 404 |
| `PAYLOAD_TOO_LARGE` | 413 | false | token、body、history 或输出超过固定上限 |
| `RATE_LIMITED` | 429 | true | 服务端限流；可带 `retryAfterMs` |
| `UPSTREAM_UNAVAILABLE` | 502 | true | allowlisted 下游暂不可用 |
| `UPSTREAM_TIMEOUT` | 504 | true | allowlisted 下游超时，重试仍受幂等约束 |
| `PARTIAL_RESULT` | 200 | false | 只返回已完成安全复核的终态部分结果 |
| `INTERNAL_ERROR` | 500 | true | 未分类内部错误；不暴露原始 detail |

`success` 必须 `error=null, job=null`；`pending` 必须 `job!=null, error=null` 且不能携带未最终复核的 answer/evidence；`partial` 必须携带安全的部分 DTO 和 `error.code=PARTIAL_RESULT`，并作为终态令 `job=null`；`failed` 必须 `error!=null, job=null` 且不返回 answer/evidence/items。未知下游 code 一律映射为 `INTERNAL_ERROR` 并 fail closed。Token、delegation、Cookie、验证码和模型密钥在任何日志中都不得出现；只有经过 secret scrub 的 stack、供应商状态码和 request ID 可以进入受限诊断日志。`tool_message`、上游原始结果、内部路径和供应商错误正文不能进入浏览器 DTO。

RAG evidence/citation 必须符合 [RAG 文档清单契约](rag-document-manifest-v1.md)。`retrievalEvidence` 由检索层生成并完整覆盖所有送入模型的 chunk，模型不能控制；`citations` 只能是它的展示子集。主站发现任一 evidence revision 已撤回、checksum 不匹配或当前用户不可见时，应拒绝整次回答，不能只隐藏 citation 后继续泄露 answer。

不同 Agent 使用显式安全 DTO：general 只返回 answer；navigation 只返回后端 allowlisted route key；RAG 返回 answer/evidence/citations；Info 只返回 `dataKind/status/summary/items/job`。现有 Draft 的 `tool_message/result/execution/error.detail` 不得原样透传浏览器。

## 8. 异步任务

- Browser 通过主站的用户端点轮询，例如 `GET /api/ai/jobs/:jobId`；不直接调用 `/api/v1/info/jobs/get`。
- 主站 `agent_jobs` 保存内部 owner user FK、下游 pairwise subject、service principal、外部 job reference、初始 scopes/object-authz snapshot hash、状态、幂等键、过期时间和安全结果定位；不保存原 delegation。
- 每次轮询都重新校验 owner、账号状态和 scope；未知或他人 job 返回 404。
- Web→Agent 轮询使用新的短期 delegation；job 不绑定已经过期的 `jti`。有效授权始终是“任务创建时授权上限 ∩ 当前授权”，当前授权不能扩大旧任务的范围。
- 账号停用、scope 撤销、授权租约过期或对象不可见时，Web 必须向下游发取消/失效请求，阻止继续读取校园/课程数据，并丢弃或清理尚未释放的结果，不能只把结果页面隐藏。
- active 用户主动取消 Info job 时，Web 重新鉴权并通过 owner-bound `POST /internal/v1/agent/jobs/:jobId/cancel` 发送新的 user delegation；Agent 校验 service auth、delegation、数据库 owner 和幂等键后，只为 exact Info cancel 做 token exchange。
- 系统安全取消在停用/撤权/对象失效/删除事务中先持久化不可猜的 `systemCancellationId`、exact job/owner-binding hash、原授权上限 hash、`revocationEventId/reasonCode`、request/幂等键和创建时间，并把 Web job 投影置为 `cancellation_pending`。Web 随后以独立 key 签发最长 60 秒、单次 `jti` 的 `typ=freebbs.system-job-cancellation.v1` assertion，绑定 `iss/aud/azp/systemCancellationId/jobId/targetServicePrincipal/method/path/bodySha256/idempotencyKeySha256/revocationEventId/reasonCode/iat/exp`；它不含 user `sub`、正向 scope 或 authz context，不能用于创建、状态、续租、结果读取或工具执行。
- Agent 只在 `FREEBBS_AGENT_INTERNAL_TOKEN`、system assertion、exact route/body 和已存在 job 绑定全部匹配时接受系统取消；它以 `AGENT_AUTHZ_TOKEN + systemCancellationId + assertionJti` 请求 Web 的 system-cancel token-exchange。Web 重新核对持久化 cancellation event、job 和未变更的缩权 body 后，只能返回绑定既有 Info `ips_`/job、`authorizationKind=system_cancellation` 的 exact `thu_info:job.cancel` opaque JWE，不能签 execute/status/lease。安全取消不要求账号仍 active、原读取 scope 或旧 authz context 仍存在。
- Sandbox job 不经过 Agent：用户主动取消时 Web 重新鉴权，系统安全取消时复用已持久化 cancellation event；两者都只使用独立 `SANDBOX_INTERNAL_TOKEN` 调用 exact Sandbox cancel。下游不可达时 job 保持 `cancellation_pending` 并由 outbox 重试；authorization lease 到期后不得再发起外部读取或执行，任何迟到结果都丢弃。
- Agent/Info 的内存 job 只能作为开发模式；生产模式必须支持进程重启后的可恢复状态，或明确将持久状态交给主站 job/outbox。

## 9. 审计与隐私

主站至少记录：

```text
invocation_id, request_id, actor_user_id, service_principal_id,
agent_pairwise_subject_hash, agent_key, granted_scopes, authz_policy_hash,
status, duration_ms, input_bytes,
output_bytes, token_counts, stable_error_code, created_at
```

默认不保存完整 prompt、answer、个人学习明细或 Info 返回原文。需要故障样本时必须经过明确采样、脱敏、访问控制和保留期。

## 10. 迁移步骤

1. Agent owner 先完成独立 convergence task 的 branch/supersession 记录和仓库 CI guard；随后 Agent 组从当时的 `main` 单独提交 Gateway/auth/schema hardening PR，为 `/api/v1/chat` 增加服务认证与 delegation/evidence 校验，先以默认关闭的兼容 feature flag 发布，不夹带 Navigation、Info 或 RAG 算法变化。
2. Web 完成 UID 完整性、token version 和 service principal 基础，建立 pairwise subject/authz context，再重写代理 payload，只发送白名单字段并移除姓名、用户名和学号。
3. Web 增加 capability resolver、独立服务 Token、request ID、幂等、超时、安全错误映射和释放响应前的当前授权复核。
4. migration 025 的 durable job/outbox/read-lease/system-cancellation 投影完成后，由独立 Info job-proxy 任务增加 token exchange 与 owner-bound job 代理；Info 端按 endpoint capability 拆分服务身份并停止接受自由拼装 `trusted_context`。
5. 双方用共享 fixture 完成兼容测试后，按 general→RAG→navigation 分路启用；Info 仅在独立任务完成部署、job、Cookie、scope 和撤权验收后最后启用，之前不得开放 `agentHint=info` 自动路由。
6. 删除旧 `X-FreeBBS-UID/Student-No/Session-ID/Permissions` 兼容头；如短期保留，必须只在受控 feature flag 下启用并记录弃用日期。
7. 生产启动显式禁用 demo/debug/auth-bypass 路由；由版本化 route/tool catalog 列出每个 endpoint 的 service principal、capability、输入上限和是否允许生产启用，未知路由默认拒绝。

## 11. 验收测试

- 无服务 Token、错误 Token、错误 audience、过期 delegation 全部拒绝；
- `alg=none`、算法混淆、未知/重复 `kid`、错误 token family/keyset、公钥 fingerprint 不符、`jku/x5u/jwk` 动态取钥、超大 token、超出时钟偏差、method/path/body hash 不匹配全部拒绝；
- JSON 伪造 UID、权限、system、model、source、context 不生效；
- 任意 Base URL、repo URL、文件根、未知 route/tool 和 prompt 中伪造的工具指令都不能扩大后端 allowlist；生产环境没有 demo/debug/auth-bypass 入口；
- suspended 用户和旧 `tokenVersion` 不可调用或轮询；
- 相同 jti 不能二次执行；相同 request/body 幂等返回原结果；相同 request 不同 body 返回 409；
- 粗粒度 scope 不能绕过 `authzContext` 的课程、access class 或 exact resource 限制；
- `coursePublicIds/resourceRevisionIds` 的 null/empty/list、course-staff course membership、platform-admin explicit flag 和未知字段均按交集/deny 语义执行；不存在隐式 allow-all；
- authz context 被另一 invocation/service principal/subject 使用、已过期或 source delegation 不匹配时拒绝；
- 两个用户的 pairwise subject、会话、Cookie 和 job 不串号；另一 subject 轮询返回 404；
- `thu_info:read` 不能调用网络学堂，`web_learning:read` 不能自动获得其他 scope；
- Agent→Info token 必须是 sign-then-encrypt、对 Agent opaque 的 JWE，inner token 使用不同 audience/Info-only pairwise subject，不能访问认证或模型配置管理端点；Agent 日志/响应中不得出现 inner claims，demo 数据明确标记且生产 capability 关闭；
- Agent、Info、Sandbox 不接受同一共享 Token；
- Agent 无法直连 Sandbox；Web 在执行前重新鉴权、扣配额并从服务端 owner 派生执行身份；
- 超时、下游 401/429/5xx、pending、partial 均映射到固定错误对象/码表；success/pending/partial/failed 的 error/job/output 互斥规则由 Node/Python 共享 schema 验证；
- 任何日志不出现服务 Token、delegation、验证码、学号、Cookie、模型密钥或完整私人 prompt；
- 任一 retrieval evidence 的 revision/checksum/当前可见性不匹配时 fail closed；模型省略 citation 不能绕过；
- snapshot/index result/profile/epoch 已撤回或不匹配、candidate 不在 exact Web chunk ledger/result checksum 或 read lease evidence digest 不匹配时，在模型 API 被调用前拒绝；测试必须断言模型 mock 未收到 chunk；
- index metadata/ledger 合法但实际召回正文被替换、损坏或错配时，Agent 对 exact model-input 文本重算 checksum 失败，不能申请 lease 或调用模型；
- RAG/Info/受限请求即使要求 `stream=true` 也不会在最终授权复核前输出文本；
- job 创建后撤权会取消下游访问并丢弃未释放结果；即使用户已经 suspended、原 scope 已撤销，合法 system cancellation 仍可完成，但同一 assertion 不能 status/lease/read/execute 或取消另一 job；
- user delegation、system cancellation、Info invocation 和 RAG index-job assertion 使用不同 keyset/token family；Info invocation 另有独立 encryption keypair。轮换时新 key 先分发、旧 key 按明确重叠窗口退役，任一验证/解密实例缺 key 时 readiness fail closed；
- 对 delegation claims、payload allowlist、safe DTO 和 route catalog 做 schema/property fuzz；畸形 Unicode、深层 JSON、超大数组和重复字段不能造成鉴权歧义或越过字节上限。
- Info execute/status/lease/cancel token 的 authorization variant/method/path/body/idempotency 任一变化都失败；混合 user/system claims、以 system variant 请求 status/lease/execute 或依赖已撤销 authz context 的系统取消均被拒绝。撤权与续租竞态不能产生新的外部读取，重复 cancel 无副作用。
- pairwise subject 轮换后旧 subject/job 不能继续读取；解绑、停用、登出、过期和删除都会清理 Info Cookie；多实例部署共享或强一致消费 replay cache，不能在另一实例重放 `jti`/Idempotency-Key。

## 12. 开放问题与默认值

| 问题 | 推荐默认 |
| --- | --- |
| Info 部署为本地 companion 还是中央服务 | 未决定前保持 `auto_authenticate=false`，不得宣称生产自动登录可用 |
| 是否向 Agent 传学号 | 不传；当前自填 `student_id` 不可信 |
| Web assertion 签名、Info 加密与公钥分发 | user delegation、system cancellation、Info invocation 和 RAG index-job assertion 固定 Ed25519/EdDSA 且 keyset 分离；Info invocation 必须 sign-then-encrypt，默认候选 X25519 `ECDH-ES+A256KW` + `A256GCM`；公钥只由受信部署配置/Secret Manager 下发给对应方，禁止动态 `jku/x5u/jwk`；实现 spike 验证 Node/Python JWS/JWE 互操作、JWK 序列化、fingerprint/readiness 和先分发后使用流程，失败则保持 Info 关闭 |
| 是否保存完整对话 | 默认不在调用审计保存；现有对话产品数据按单独隐私策略处理 |
| 浏览器是否可指定 Agent | 只能提交 allowlisted `agentHint`，服务端保留最终路由权 |
