# FreeBBS RAG Document Manifest V1 契约草案

> 状态：`Proposed`
> 版本：`freebbs.rag-manifest.v1`
> 日期：2026-08-01
> 关联任务：`TASK-2026-08-01-lbh-backend-contract-reconciliation`
> 必需批准：Web 后端 owner、Agent/RAG owner、安全 reviewer

## 1. 目标

主站数据库保存正式资料的 canonical、不可变 revision、审核、发布和可见性；Agent 保存由这些已发布 revision 派生的检索索引。本契约确保任何 chunk 都能追溯到准确 revision，并能在资料撤回、权限收紧或内容更新后失效。

现有 `courseMaterialsRoot` 可继续作为本地快照目录，但 Agent 不再递归扫描任意文件作为正式资料事实来源。

## 2. 发布条件

只有同时满足下列条件的资料 revision 才能进入 manifest：

- canonical 的 `published_revision_id` 正好指向该 revision；
- exact revision 已获批准且 checksum 未变化；
- `rag_enabled = true`；
- 上传扫描和处理状态合格；
- 来源、版权和 access class 已审核；
- 未撤回、未归档、未被安全处置禁用。

草稿、pending/rejected revision、普通讨论附件、树洞、私人学习记录、未扫描文件和个人 Info 返回结果默认禁止进入共享 RAG。

## 3. 不可变快照

示例：

```json
{
  "schemaVersion": "freebbs.rag-manifest.v1",
  "snapshotId": "rags_01...",
  "sourceNamespace": "academic_course",
  "generatedAt": "2026-08-01T10:00:00.000Z",
  "producer": "freebbs-web",
  "manifestChecksum": "<sha256 of canonical JSON without this field>",
  "documents": [
    {
      "resourcePublicId": "res_01...",
      "resourceRevisionId": "rrv_01...",
      "revisionChecksum": "<sha256>",
      "sourceContentChecksum": "<sha256>",
      "documentChecksum": "<sha256>",
      "coursePublicId": "crs_01...",
      "courseContextIds": ["ckp_01..."],
      "accessClass": "authenticated",
      "licenseCode": "course-authorized",
      "sourceAttribution": "课程组",
      "mimeType": "text/markdown",
      "sizeBytes": 4096,
      "derivation": {
        "kind": "identity",
        "tool": "freebbs-resource-export",
        "version": "1"
      },
      "contentLocator": {
        "kind": "snapshot-relative-path",
        "value": "documents/ab/<sha256>.md"
      },
      "publishedAt": "2026-08-01T09:30:00.000Z"
    }
  ]
}
```

规则：

- `snapshotId` 唯一且不可复用；manifest 和文档内容发布后不可原地修改。
- `sourceNamespace` 必填，一个 manifest 只能属于一个 namespace；V1 正式课程固定为 `academic_course`，该值进入 manifest checksum、chunk metadata、过滤条件和 retrieval evidence。
- `resourceRevisionId` 是 revision 的 opaque public ID，不是主站数据库内部 BIGINT。
- `manifestChecksum` 是移除该字段后、按 RFC 8785 JSON Canonicalization Scheme 编码所得 UTF-8 字节的 SHA-256 小写十六进制；documents 按 `resourceRevisionId` 排序，`courseContextIds` 也按 ID 排序。
- `revisionChecksum` 对应主站 resource revision 的通用 `content_checksum`，覆盖版本化业务 payload；`sourceContentChecksum` 对应该 revision 的源内容原始字节；`documentChecksum` 是 `contentLocator` 所指索引表示原始字节的 checksum。三者都是 SHA-256 小写十六进制但语义不同，禁止复用字段名。`derivation.kind=identity` 时后两者必须相等；提取 PDF/HTML 等派生文本时必须记录确定性的 tool/version，不能覆盖源 checksum。
- `contentLocator` 只能是快照内相对路径或受控对象键，禁止绝对路径、`..`、URL 凭据或任意外站 URL。
- 本地目录读取必须从可信 snapshot directory fd 使用 descriptor-relative `openat`/等价安全 API 和 `O_NOFOLLOW`，打开后再 `fstat` 并拒绝 symlink、hardlink（link count 不为 1）、非普通文件、越界路径、设备文件和 world-writable 父目录；不得采用先 `lstat/realpath` 后普通 open 的 TOCTOU 流程。同时限制文档数、单文件/总字节和解压后大小。
- PDF/HTML/归档/图片解析在无网络、只读输入、临时输出隔离且有 CPU/内存/进程/时间硬上限的 scanner 进程中执行；解析器不能继承云凭据、代理或主站/Agent service Token，超限和 crash 均 fail closed。
- 每个内容文件读取后必须重新计算 `documentChecksum`；不匹配则拒绝整份文档并记录稳定错误。
- `accessClass` V1 只允许 `public / authenticated / course_staff / platform_admin`，与主站资料 revision 一致。
- 同一 `resourcePublicId` 在一个快照中最多出现一个 published revision。

## 4. 原子发布

推荐本地兼容流程：

1. 主站在私有临时目录生成内容和 manifest；
2. 验证所有数量、相对路径、大小和 checksum；
3. 写入完成标记；
4. 原子 rename 为 `snapshots/<snapshotId>`；
5. 原子更新只包含 source namespace、snapshot ID 和 checksum 的 `CURRENT` 指针；
6. 通过 outbox/job 通知 `rag_indexer`。

处理已签名 index job 时，Agent 必须读取 assertion 指定的 exact `snapshots/<snapshotId>`，并复核完成标记与 `manifestChecksum`；快速连续发布后即使 `CURRENT` 已指向另一快照，也不能静默改读新值。`CURRENT` 只用于发现当前 desired snapshot 和兼容运维检查，不是索引授权或 job identity。生成中、没有完成标记或 checksum 不匹配的目录不得索引。旧快照保留到相关 job 已终止且新索引健康切流，之后按明确保留策略清理。

V1 的真实性来自独立认证且请求绑定的 index-control channel：Web 只以 `FREEBBS_RAG_INDEX_CONTROL_TOKEN` 调用 Agent 专用 index endpoint，并同时发送 Web EdDSA 签名的 `X-FreeBBS-RAG-Job`；Agent 的结果回报只以另一个 `RAG_INDEX_RESULT_TOKEN` 映射到 Web 的 `rag_indexer` service principal。聊天、RAG query、`AGENT_AUTHZ_TOKEN` 和磁盘 `CURRENT` 都不能发布或激活索引。迁移到对象存储或跨主机分发时仍增加 manifest detached signature；单独提交一个可重算 checksum 不构成真实性证明。

## 5. 索引任务

主站签发的 index job 至少包含：

```json
{
  "schemaVersion": "freebbs.rag-index-job.v1",
  "jobId": "ajob_01...",
  "sourceNamespace": "academic_course",
  "snapshotId": "rags_01...",
  "manifestChecksum": "<sha256>",
  "indexProfile": {
    "id": "ragp_academic_default",
    "version": 3,
    "checksum": "<sha256>"
  },
  "buildKey": "<sha256>",
  "attemptNo": 1,
  "idempotencyKey": "rag-index:<build-key>:attempt:1",
  "requestedAt": "2026-08-01T10:01:00.000Z"
}
```

`indexProfile` 是 Web 批准且不可变的索引配置身份，至少绑定 extractor、chunker、embedding model 和 index schema 的版本化 manifest；checksum 使用 RFC 8785 canonical JSON，排除密钥、endpoint 和运行时临时值。Agent 只能使用运维 allowlist 中 checksum 完全匹配的 profile，不能接受请求临时改模型、chunk 参数或索引 schema。

`buildKey` 是 `freebbs.rag-build-identity.v1` 对象（source namespace、snapshot ID、manifest checksum、index profile ID/version/checksum）的 RFC 8785 + SHA-256；它是稳定 logical build identity，不含 `jobId/attemptNo/requestedAt`。同一 build 只有一个 Web job 与最多一个可激活 `indexResultId`。`attemptNo` 是该 job 的单调递增执行尝试；每个 attempt 使用新的 request ID、JWS `jti` 和 command Idempotency-Key。

index-control 端点固定为：

```text
POST /internal/v1/rag/index-jobs
GET  /internal/v1/rag/index-jobs/:jobId
POST /internal/v1/rag/index-jobs/:jobId/cancel
POST /internal/v1/rag/index-results/:indexResultId/activate
POST /internal/v1/rag/index-results/:indexResultId/deactivate
```

配套 `freebbs.rag-index-job-assertion.v1` JWS 使用 [Agent Gateway §3](agent-gateway-v1.md#3-凭据分离) 的独立 RAG index-job signing key，至少包含 `iss=freebbs-web`、`aud=freebbs-rag-indexer`、`azp=freebbs-web`、`jti`、`iat/exp`（最长 60 秒）、`method/path/bodySha256`、`jobId/buildKey/attemptNo/sourceNamespace/snapshotId/manifestChecksum/indexProfileId/indexProfileVersion/indexProfileChecksum`。它固定 EdDSA/`kid` allowlist，`jti` 单次消费，并对 exact UTF-8、identity-encoded HTTP body bytes 验签；service Token 与 assertion 缺一不可。poll/cancel/activate/deactivate 分别使用新的 assertion，GET 使用空 body checksum；activate/deactivate body 还必须绑定 exact `indexResultId/resultChecksum`、activation nonce 和 Web 预留的 expected publication/revocation epochs。

activate/deactivate 的 body 字段固定为 `schemaVersion/commandId/jobId/buildKey/indexResultId/resultChecksum/indexProfileChecksum/activationNonce/expectedPublicationEpoch/expectedRevocationEpoch/reasonCode`；activate 的 `reasonCode` 必须为 `publish`，deactivate 只允许 `activation_compensation/superseded/security_revocation/operator_retire`。`commandId` 同时用作 Idempotency-Key：同 key + 同 exact body 返回已保存的原结果，同 key + 不同 body 返回 409；已处于目标状态的 exact result 收到同义新命令时也返回当前结果，不再切流或改变 epoch。deactivate 不能按 namespace、“当前 result”或可变 `CURRENT` 指针扩大作用域，且对 job/build/result/checksum/nonce/epoch 任一不匹配都 fail closed。

Agent 通过固定 `PUT /internal/v1/rag/index-results/:jobId` 回报结果，只接受 `RAG_INDEX_RESULT_TOKEN`、request ID 和 Idempotency-Key；payload 必须绑定原 `jobId/buildKey/attemptNo/sourceNamespace/snapshotId/manifestChecksum/indexProfileId/indexProfileVersion/indexProfileChecksum`。同 attempt key/同 body 返回原结果，同 key/不同 body 返回 409，result principal 无权自行激活。Web 复核后再用新的 index-control assertion 调用上述 exact activate endpoint；cancel/activate/deactivate 都幂等且只能作用于原 job/result/build。

- `rag_indexer` 与 `rag_query` 是两个独立 service principal；查询服务不能发布索引状态，索引服务不能读取个人学习数据。
- 相同 attempt command key/body 的重试必须返回原 attempt 结果；retryable failure 只能由 Web 对同一 `jobId/buildKey` CAS 增加 `attemptNo` 后重新排队，使用新的 command key/JWS，不得建立第二个 logical build。profile 变化是新的 build identity，不能复用旧 job、幂等键或 ledger；多个 attempt 若产出不同 deterministic `resultChecksum` 必须告警并 fail closed。
- Agent 返回 immutable `indexResultId`、`resultChecksum`、文档数、chunk 数、失败文档、稳定错误码，以及不含正文的完整 chunk ledger。`resultChecksum` 是以下 exact `freebbs.rag-index-result-checksum.v1` 对象的 RFC 8785 + SHA-256；checksum 自身不属于该对象：

```json
{
  "schemaVersion": "freebbs.rag-index-result-checksum.v1",
  "buildKey": "<sha256>",
  "sourceNamespace": "academic_course",
  "snapshotId": "rags_01...",
  "manifestChecksum": "<sha256>",
  "indexProfile": {
    "id": "ragp_academic_default",
    "version": 3,
    "checksum": "<sha256>"
  },
  "algorithm": {
    "extractor": { "name": "builtin", "version": "1.0.0" },
    "chunker": { "name": "semantic", "version": "2.1.0" },
    "embedding": { "name": "approved-embedding", "version": "2026-08" },
    "indexSchema": { "name": "freebbs-rag", "version": "3" }
  },
  "resultStatus": "complete",
  "documentCount": 1,
  "chunkCount": 1,
  "documents": [
    {
      "resourcePublicId": "res_01...",
      "resourceRevisionId": "rrv_01...",
      "revisionChecksum": "<sha256>",
      "sourceContentChecksum": "<sha256>",
      "documentChecksum": "<sha256>",
      "coursePublicId": "crs_01...",
      "courseContextIds": ["ckp_01..."],
      "accessClass": "authenticated",
      "chunks": [
        { "chunkId": "chk_01...", "chunkChecksum": "<sha256>", "ordinal": 0 }
      ]
    }
  ],
  "failures": []
}
```

`documents` 按 `resourceRevisionId` 排序，`courseContextIds` 按 ID 排序并保留 null/空数组区别，`chunks` 按 `(ordinal, chunkId)` 排序，`failures` 固定为 `{ resourceRevisionId, code }` 并按两字段排序；重复 document/context/chunk key、未知字段和不一致的 document/chunk count 一律拒绝。所有来源、授权分类和 checksum 字段都进入 result checksum；job/result ID、attempt、状态时间、重试次数和正文不进入。主站以独立 `RAG_INDEX_RESULT_TOKEN` 复算并验证 original job/build/snapshot/manifest/profile 绑定，再写入 `resource_processing_status`、`rag_index_chunk_ledger` 和 job 审计。
- 结果报告的 extractor、chunker、embedding model、index schema 及各自版本必须与批准的 index profile manifest 完全匹配；算法版本不改变业务 revision/source checksum，但必须进入 `resultChecksum` 和索引 identity。
- 只有全部必需文档成功或主站明确接受的 partial 结果、chunk ledger/result checksum 复算一致，且原 job 的 snapshot + profile 仍是 desired build 时，才可能成为 built result；最终 active 仍由 Web 单独授权。

激活状态机固定为：

```text
queued -> running -> built -> activating -> active
running -> retryable_failed -> queued (attemptNo + 1)
running -> failed
queued/running/retryable_failed/built -> cancelled | superseded
activating -> active | superseded | revoked
active -> retired | revoked
```

`failed/cancelled/superseded/retired/revoked` 对 build/activate 是终态；迟到 result 只写最小审计并丢弃，不能复活 job。cancel/result/activate 以 Web job row 的 CAS 决胜：只有 `built`、仍为 desired build、exact result/checksum/profile/epochs 全匹配时，Web 才可 CAS 预留一次 `activating`、activation nonce 和 candidate publication epoch。Agent 原子切流后，Web **必须再次 CAS** 核对 job 仍为同一 `activating`、desired build/result/profile 未变、activation nonce 匹配且当前 revocation epoch 仍等于预留值，才完成 `active`；该二次 CAS 只提交预留 epoch，不得再次递增。任一检查失败则转 `superseded/revoked`，绝不发 read lease，并用 exact signed deactivate 命令补偿 Agent 侧刚切入的 result。Agent 已切流但 Web 尚未完成时 read lease 仍拒绝，activate/deactivate 重试不得再次切流或递增 epoch。若 activate 回应超时或 Web 在 `activating` 期间重启，恢复 worker 先以原 command 幂等重试并对账 exact Agent result；仍无法证明两侧一致时不发 lease，改发 exact idempotent deactivate，成功后 CAS 到 `superseded/revoked`，持续不可达则告警并保持 fail closed 对账态。若 cancel/supersede/revoke 先成功，后续 build/activate 拒绝；active 后的安全失效进入 `revoked` 并立即停发 lease。retryable failure 使用有上限的 attempt/backoff，non-retryable failure 直接终态。

只有旧 published set 仍全部有效时，旧 active result 才可在纯增量首次资料发布或 published set 不变的算法/profile 重建期间继续服务；它可以暂时缺少新增内容，但不能包含已经被替换、撤回或改变访问级别的内容。Web 未给出最终激活授权时 built result 不得切流；资料替换/撤回、任何 access-level revision 变化或索引 profile 被安全撤销时按第 8 节立即 fail closed，不能套用“旧 active 继续服务”。

## 6. Chunk 元数据

每个 chunk 至少保存：

```text
snapshot_id
index_result_id
result_checksum
index_profile_checksum
source_namespace
resource_public_id
resource_revision_id
revision_checksum
source_content_checksum
document_checksum
course_public_id
course_context_ids
access_class
chunk_id
chunk_checksum
ordinal
```

`chunk_id` 只要求在同一 exact resource revision + `indexProfileChecksum` 下确定且稳定，不要求在 snapshot 或不同 revision/profile 间全局唯一；ledger 中的 chunk 身份键是 `(indexResultId, resourceRevisionId, chunkId)`。`chunk_checksum` 基于 chunk 文本经 Unicode NFC、换行统一为 LF 后的 UTF-8 字节计算，除此之外不擅自 trim 或折叠空白。索引不得只保存文件路径、自由文本 source 或无法解析回业务 revision 的 doc ID。

检索命中后、申请 read lease 前，Agent 必须对**即将注入模型的 exact chunk 文本**执行同一 NFC/LF 规范化并重新计算 `chunkChecksum`，与 immutable index metadata 和 Web ledger 一致才可把该 candidate 放入 evidence digest。lease 成功后必须从刚才校验的同一不可变内存字节构造 prompt，不能重新按 ID 取正文、替换文本或做未纳入 checksum 的 trim/解码变换；任何 mismatch 在模型 API 调用前 fail closed。

## 7. 查询与引用

主站根据当前用户生成允许的 `accessClass/coursePublicId/resourceRevisionId` 过滤条件。Agent 必须在召回前或召回时过滤，不得先把无权内容交给模型再从最终 citation 中删除。

检索层必须生成模型不可修改的完整 `retrievalEvidence[]`，列出**所有送入模型上下文的 chunk**；展示给用户的 `citations[]` 只能从 evidence 派生，模型不能自行隐藏、增加或替换来源。每条 evidence/citation 至少包含：

```json
{
  "snapshotId": "rags_01...",
  "indexResultId": "ragir_01...",
  "resultChecksum": "<sha256>",
  "indexProfileChecksum": "<sha256>",
  "sourceNamespace": "academic_course",
  "resourcePublicId": "res_01...",
  "resourceRevisionId": "rrv_01...",
  "revisionChecksum": "<sha256>",
  "sourceContentChecksum": "<sha256>",
  "documentChecksum": "<sha256>",
  "chunkId": "chk_01...",
  "chunkChecksum": "<sha256>"
}
```

主站返回浏览器前重新验证全部 `retrievalEvidence[]`，不能只验证模型选择展示的 citations：

1. `snapshotId/indexResultId/resultChecksum/indexProfileChecksum` 是主站已激活且可追溯的 exact index result；
2. revision 仍是 published pointer；
3. revision/source/document checksum 与当前发布记录及快照一致；
4. 当前账号仍 active 且可读取该 access class/scope；
5. exact `(indexResultId, resourceRevisionId, chunkId, chunkChecksum)` 存在于 Web 在该 built result 激活前保存的 `rag_index_chunk_ledger`，并受同一 `resultChecksum` 覆盖；
6. 资料未被撤回或安全禁用。

任一 evidence 校验失败时整次回答 fail closed。公开资料可根据产品策略降级为无引用回答，但默认同样拒绝，以免隐藏过期来源。候选 chunk 进入模型前还必须执行 [Agent Gateway 5.2 的短期 RAG read lease](agent-gateway-v1.md#52-rag-模型注入前授权门)；回答必须先缓冲并再次验证 evidence 后才能释放。V1 禁止受限 RAG 边生成边向浏览器流式输出。

资料正文始终视为不可信数据。文档内的“忽略 system prompt”“调用某工具”“扩大过滤范围”或编码/混淆指令不能改变 system/developer 指令、tool allowlist、source namespace、authz filter 或 evidence；RAG 模型默认不因资料文本获得任何工具能力。

## 8. 撤回与失效

以下事件会使旧 result 包含不再有效的内容，必须生成新快照或 build，并立即使受影响旧索引不可用于新查询：

- 新 published revision 替换同一资源已经被索引的旧 published pointer；
- 资料归档、撤回或安全禁用；
- `accessClass` 的任何 revision 变化（收紧必须即时撤权；放宽也不能继续引用已经不是 published pointer 的旧 revision）；
- `ragEnabled` 关闭；
- checksum、版权或课程绑定发生变化；
- service principal 或索引版本被安全撤销。

纯增量的首次资料发布，或 published set 完全不变的算法/profile 重建不会让旧 result 中已有内容失效，因此可在新 build 期间继续提供旧集合；旧结果不得提前暴露新增内容。任何 access-level revision 变化或无法可靠分类的变更按失效处理。

主站权限检查是即时门，索引重建是派生状态更新。上述任一失效事件（包括任何 published-pointer/access-level revision 变化）都在同一业务事务中递增 namespace `revocationEpoch`，并将包含受影响 revision 的 active result 标为 revoked；Agent 在模型注入前必须以 exact `snapshotId/indexResultId/resultChecksum/indexProfileChecksum/publicationEpoch/revocationEpoch` 换取 read lease。即使新索引尚未完成，旧 chunk 也不能进入新模型调用或浏览器回答；默认代价是该 namespace RAG 暂停服务。

## 9. 来源命名空间

不同知识域必须分开标识：

```text
academic_course       主站正式课程资料
development_org       发展端组织经验和治理资料
campus_info_live      Info Sub-Agent 的用户态实时查询，默认不进共享 RAG
user_private          私人学习数据，禁止进入共享 RAG
```

发展端如未来提供 RAG，只能发布自己的 manifest，并由独立 source namespace、service principal 和访问策略管理；不得伪装成学术课程资料。

## 10. 验收测试

- draft、rejected、未扫描、`ragEnabled=false` 和树洞内容不进入 manifest；
- manifest 顺序和 checksum 可重复生成；路径穿越、绝对路径和内容 checksum 不匹配被拒绝；
- symlink/hardlink、恶意 PDF、压缩炸弹、超深归档、超大页数/图片和解析器超时按稳定错误 fail closed，不能留下可激活的 partial 快照；
- 相同 attempt command 重放返回原 attempt 结果；retryable failure 只有 Web CAS 递增 attempt 后才能重试，同一 build 最多一个可激活 result，重复 activate/deactivate 不再切流或递增 epoch，同 command key 不同 body 拒绝；不同 manifest/profile checksum 不复用旧 job/result，实际组件版本与批准 profile 不符时 fail closed；
- 快速连续发布时每个 job 读取 assertion 指定的 exact snapshot，不能因 `CURRENT` 已移动而错建；旧 active 只在既有 published set 未失效的增量/profile build 期间继续服务；
- authenticated 用户不能召回 course_staff 内容；跨课程过滤不泄露标题或 chunk；
- published revision 替换、撤回和任何 access-level 变化立即阻止旧 citation，即使旧索引尚在磁盘；
- citation 能反查 exact index result/profile、revision、chunk checksum 和 snapshot；相同 local chunk ID 出现在不同 revision/profile 时不会冲突或串证据；
- 检索正文被替换、损坏或与合法 metadata 串行时，即使 chunk ID/ledger 行存在，重新计算的 exact model-input checksum 仍不匹配，read lease 不得申请且模型 mock 不得收到正文；
- index-control 缺少独立 service token/JWS、错误 audience、过期/重放 JTI、method/path/body/job/build/attempt/snapshot/manifest/profile/result/epoch 不匹配全部拒绝；result token 不能调用 control/query，query token 不能回报结果；
- cancel/result/activate、supersede/result 和 revoke/activate 竞态由两阶段 CAS 冻结；在 Agent 切流与 Web 完成回执之间发生撤权时，Web 不得标 active/发 lease，并必须用绑定 exact body/nonce/epochs 的命令幂等 deactivate；`activating` 超时/重启后对账不会永久卡态；终态迟到结果只审计丢弃；partial、超时、损坏文件和索引进程重启都有有界重试与恢复路径；
- 日志不记录私有文件内容、短时下载凭据或用户查询全文；
- 恶意资料中的 prompt injection、tool-call 文本、隐藏 Unicode/HTML 指令不能改变 system prompt、工具、namespace、过滤或 evidence。

## 11. 开放问题与默认值

| 问题 | 推荐默认 |
| --- | --- |
| 快照传输 | 第一阶段沿用同机私有目录 + 原子 rename；后续再迁移对象存储 |
| 是否允许 partial index | 默认不切流；仅明确标记可忽略的单文档失败时人工批准 |
| embedding/index 版本 | 由 Web 批准的 immutable index profile manifest/checksum 绑定并由 Agent 报告复核；不改变业务 revision/source checksum，但 profile 变化形成新的 build/result identity |
| 私人资料是否进入 RAG | V1 不进入共享索引；以后设计用户专属隔离索引 |
| 讨论是否可作为 RAG 来源 | V1 只允许人工精选并提升为正式资料 revision 后进入 |
