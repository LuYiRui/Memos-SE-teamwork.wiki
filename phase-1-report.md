# Memos 系统代码泛读 标注和维护申请

## Memos 系统代码泛读 标注和维护申请

本组围绕 Memos 26.11.0 还原已有功能、部署架构与模块调用关系，结合操作证据和固定版本源码完成标注，并提出维护申请。本文汇总第一阶段成果，功能页与原始图片作为附件保留。

| 项目 | 信息 |
| --- | --- |
| 小组 | 中门有狙别队 |
| 组长 | 陆奕睿 |
| 组员 | 徐铭、吴政泓、宋佳辉、宗锌城、谢宇轩、张凯硕 |
| 研究版本 | Memos 26.11.0 |
| 源码提交 | b40d8a7b573774c52b022c8d6537d6baf2129dc0 |
| 整合日期 | 2026 年 11 月 29 日 |
| 任务范围 | 代码泛读、需求与架构还原、代码标注、短板分析和维护申请 |

### 成果与覆盖范围

五项核心功能均已形成需求说明、调用链与代码标注。架构材料覆盖运行环境、模块依赖和主要数据对象，共整合 11 处标注及 3 项正式提交维护申请。

在成员原始记录基础上，2026 年 11 月 29 日完成文档与固定源码复核，并在独立 Docker 实例补做 18 项检查。附件保存刷新、文件实际下载、LOCAL 存储位置及重启后读取均已补证。

[团队仓库](https://github.com/LuYiRui/Memos-SE-teamwork)

[协作 Wiki](https://github.com/LuYiRui/Memos-SE-teamwork/wiki)

[上游固定提交](https://github.com/usememos/memos/tree/b40d8a7b573774c52b022c8d6537d6baf2129dc0)


## 一 代码泛读

### 1.1 系统定位与功能需求

Memos 是可自托管的笔记记录应用，用户通过浏览器记录 Markdown 或富文本内容，利用标签和检索整理信息，并在权限范围内上传附件与分享笔记。本组选择笔记新建与编辑、标签分类、关键词及日期检索、附件上传与查看、可见性及分享五条核心流程。

| 编号 | 用户目标 | 主要输入与输出 |
| --- | --- | --- |
| UC-01 | 记录并更新笔记 | 正文、元数据 → 持久化笔记 |
| UC-02 | 按主题组织和筛选 | 正文标签、所选标签 → 匹配笔记集合 |
| UC-03 | 按内容或日期查找 | 关键词、本地日期 → 有权限的结果列表 |
| UC-04 | 保存与访问附件 | 文件、附件引用 → 关联及可访问的文件 |
| UC-05 | 控制受众和外部分享 | 可见性、分享令牌 → 受限读取结果 |

主要参与者包括活跃登录用户、笔记作者、实例管理员，以及持有效分享链接的访问者。管理员、实例公开配置、空间成员资格和目标笔记状态会参与授权，不能仅凭菜单文字判断匿名访问能力。

![图 1 当前系统用例图  张凯硕整理](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/system-usecases.png?raw=true)


## 1.2 部署与运行架构

团队统一复核方案采用 Windows 11 与 Docker Desktop，发布本机 5230 端口，命名卷 memos-course-data 挂载到 /var/opt/memos。成员实际运行还包括 Windows 发布二进制和 macOS 原生程序，各 UC 页保留本人的环境。

![图 2 整体运行架构](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/architecture-runtime.png?raw=true)

浏览器通过同源 Connect RPC 调用 Go 服务，服务同时提供前端资源、API 与文件路由。Store 调用数据库驱动，默认 SQLite 在服务进程中执行 SQL。浏览器通过服务端访问数据库。

源码原生默认端口为 8081，Docker 镜像配置为 5230。SQLite 未显式指定 DSN 时生成数据目录下的 memos_prod.db。默认附件存储为 LOCAL，相对路径依据数据目录解析，也支持 DATABASE 与 S3。数据库类型不能单独证明某个实例的附件字节实际位置。

健康检查 /healthz 在数据库 Ping 成功时返回 200，失败时返回 503。容器启动与功能成功需要分别确认，持久化应通过保存、刷新及重启后读取验证。

[部署及固定版本证据索引](https://github.com/LuYiRui/Memos-SE-teamwork/wiki/deployment-architecture)


## 1.2.1 模块职责与依赖

![图 3 模块关系](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/architecture-modules.png?raw=true)

| 模块 | 主要职责 |
| --- | --- |
| cmd/memos 与 internal/profile | 读取配置、校验数据目录并组装服务 |
| web | 界面、编辑状态、筛选条件、请求与缓存 |
| server/api | 请求接入、身份上下文、业务编排 |
| core/access 与 core/memopayload | 访问策略、标签及 Markdown 派生属性 |
| filter | 筛选表达式编译和方言 SQL |
| store 与 store/db/sqlite | 实体读写、查询及事务 |
| server/fileserver 与 proto | 文件访问与前后端数据契约 |

界面负责表达用户意图，API 完成业务校验与编排，Store 处理持久化。附件上传、笔记关联和文件访问分属相互协作的接口，排查问题时应先定位发生阶段。


## 1.2.2 数据结构与接口

![图 4 主要数据对象及关系](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/architecture-data.png?raw=true)

memo 通过 creator_id 关联作者，uid 用于对外资源标识。标签由正文解析到 memo.payload.tags，未设置独立 tag 或 memo_tag 表。attachment 记录元数据与存储定位，memo_id 可空。memo_share 保存目标笔记、分享标识与到期时间。

图中实线对应已声明数据库外键，虚线表达业务关联。笔记关联不会自动授予读取权限。附件移除会删除对应附件行并随后清理外部存储，数据库事务与文件删除具有不同的一致性边界。

| 接口 | 主要作用 |
| --- | --- |
| CreateMemo / UpdateMemo | 保存正文、元数据并处理相应关联 |
| ListMemos | 按权限、条件和排序返回笔记集合 |
| UploadAttachment | 接收规格和分块并返回附件资源 |
| GetSharedMemo | 检查令牌后读取限定目标笔记 |
| 文件内容路由 | 校验访问并返回实际文件字节 |


## 1.3.1 UC-01 笔记新建与编辑

负责人为徐铭。活跃登录用户创建和修改笔记，并能在刷新后读取保存结果。修改已有笔记需通过作者或管理员权限检查。

### 操作与调用过程

在编辑器输入内容并保存，经 CreateMemo 返回笔记标识。编辑同一笔记时构造更新掩码并调用 UpdateMemo，返回后更新缓存与卡片。

MemoEditor → useMemoSave → memoService.save / buildUpdateMask → CreateMemo / UpdateMemo → Store.ApplyMemoMutation → SQLite。

![图 5 同一笔记更新后刷新仍显示 SE-EDIT-v2  原图见对应功能页](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc01-reload-v2.png?raw=true)

### 已有验证

作者记录 SE-EDIT-v1 新建成功，改为 SE-EDIT-v2 后同一 UID 刷新保持。无修改时不发 UpdateMemo，取消编辑未发送保存请求。

### 边界与维护观察

空内容被阻止，但富文本三个空格可生成字符实体并保存视觉空白笔记。已作为 MNT-01 的依据。并发覆盖的完整编辑会话尚未专门测试。

关键源码文件为 `web/src/components/MemoEditor/edit/services/memoService.ts`、`server/api/memo_service.go`、`store/db/sqlite/memo_attachment.go`。详细行号及证据见对应功能页。

[功能完整材料](https://github.com/LuYiRui/Memos-SE-teamwork/wiki/uc-01-memo-editing)


## 1.3.2 UC-02 标签分类与筛选

负责人为吴政泓。用户通过正文标签组织笔记并从侧栏筛选。标签由 Markdown 正文派生，父级可包含子级主题笔记。

### 操作与调用过程

保存含 #se 或 #se/backend 的笔记，服务端重建 Payload。侧栏将用户选择转为筛选表达式，ListMemos 通过标签集合成员判断返回结果。

TagsSection / useTagNavigation → buildMemoFilter → ListMemos → SQL；正文 → RebuildMemoPayload → ExtractAll → memo.payload.tags。

![图 6 父标签 se 包含直接标签与子主题笔记  原图见对应功能页](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc02-filter-se.png?raw=true)

### 已有验证

se 返回 A 与 B，se/backend 仅返回 B，se-next 仅返回 C。将 A 从 #se 改为 #course 后，course 返回 A，se 保留 B。行内代码里的 #se 未作为标签提取。

### 边界与维护观察

父级 se 与独立标签 se-next 具有不同语义。大小写边界有负责人补测文字记录，独立截图与请求记录的覆盖需区分。父级范围说明列为 MNT-02。

关键源码文件为 `core/memopayload/runner.go`、`markdown/markdown.go`、`filter/render.go`。详细行号及证据见对应功能页。

[功能完整材料](https://github.com/LuYiRui/Memos-SE-teamwork/wiki/uc-02-tags)


## 1.3.3 UC-03 关键词与日期检索

负责人为宋佳辉。用户按关键词或本地日历日缩小可访问笔记集合，组合条件共同约束查询。

### 操作与调用过程

QuickFindDialog 和筛选上下文生成表达式，ListMemos 校验并交给 filter 编译为方言 SQL，存储层查询并返回列表。

QuickFindDialog / MemoFilterContext → useMemoFilters / calendar-utils → ListMemos → filter 编译 → Store / SQLite。

![图 7 关键词命中结果与查询证据  原图见对应功能页](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc03-keyword-hit.png?raw=true)

### 已有验证

作者记录关键词大小写样本均命中 A 与 D，无匹配返回空，清空条件恢复列表。日期样本在东八区 11 月 12 日命中四条，13 日为空，切换时区后显示日历日变化。

### 边界与维护观察

主要运行账号为管理员，不能据此外推多用户权限实测。UTC 访问器与本地日历区间可能跨日。64 条数据的 4–6 ms 记录不足以确认大数据量瓶颈。

关键源码文件为 `web/src/hooks/useMemoFilters.ts`、`filter/render.go`、`store/db/sqlite/memo.go`。详细行号及证据见对应功能页。

[功能完整材料](https://github.com/LuYiRui/Memos-SE-teamwork/wiki/uc-03-search)


## 1.3.4 UC-04 附件上传与查看

负责人为宗锌城。用户给笔记上传 PNG、PDF 等附件，保存关联后通过文件服务查看或下载。

### 操作与调用过程

编辑器上传文件规格与分块，UploadAttachment 保存附件资源。CreateMemo 或 UpdateMemo 另行绑定附件，查看时走经过鉴权的文件内容路由。

uploadService → UploadAttachment → 按配置保存内容与 attachment 行 → Memo API 绑定 → fileserver 读取字节。

![图 8 PDF 元数据显示及图片移除后的界面  原图见对应功能页](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc04-04-remove-after.png?raw=true)

### 已有验证

保留原作者 PNG 上传、PDF 元数据及移除操作记录。11 月 29 日在独立 Docker 实例通过界面上传 PNG 和 PDF、保存并刷新，实际下载后 SHA-256 与原文件一致，PDF 正文标记可读取，容器重启后文件仍可读取。

### 边界与维护观察

补测实例经 STORAGE 接口与附件数据库行确认使用 LOCAL，实际文件位于数据卷 assets 目录。原作者 macOS 实例的存储配置保留为未知。清理失败分支有源码及既有测试依据，最终复验未执行故障注入。

关键源码文件为 `server/api/attachment_upload.go`、`server/api/memo_attachment_service.go`、`server/fileserver/fileserver.go`。详细行号及证据见对应功能页。

[功能完整材料](https://github.com/LuYiRui/Memos-SE-teamwork/wiki/uc-04-attachments)


## 1.3.5 UC-05 可见性与分享

负责人为谢宇轩。作者设置笔记受众并创建、撤销带独立授权的分享链接。普通地址、分享令牌与实例公开配置共同影响读取结果。

### 操作与调用过程

普通读取走访问策略。创建分享后持久化 memo_share，访问分享令牌时检查有效期与目标笔记，再构建限定目标的读取上下文。

MemoSharePanel / useMemoShareQueries → CreateMemoShare / GetSharedMemo → core/access → memo_share 与 memo。

![图 9 分享面板与链接状态证据  原图见对应功能页](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc05-share-panel.png?raw=true)

### 已有验证

私人实例下 A 可读自己的 PRIVATE 笔记，B 返回 403，匿名普通读取返回 401。有效分享可匿名读取，撤销或过期后为 404。归档记录共有 50 项预期状态码断言且与记录一致。

### 边界与维护观察

50 项为原归档状态码断言，本次另复验管理员创建分享、匿名有效访问与撤销后 404。附件下载另在认证用户场景验证。分享附件授权与并发撤销保留为扩展验证边界。过期分享面板状态列为 MNT-03。

关键源码文件为 `server/api/memo_share_service.go`、`core/access/memo.go`、`store/db/sqlite/memo_share.go`。详细行号及证据见对应功能页。

[功能完整材料](https://github.com/LuYiRui/Memos-SE-teamwork/wiki/uc-05-sharing)


## 1.4 阅读收获与 1.5 存在的问题

### 按用户行为追踪跨层流程

一次保存或筛选会跨越界面状态、Connect 请求、API 校验、SQL 编译和事务。将界面行为逐一映射到函数和数据对象，能区分请求未发送、业务拒绝、数据库变更与缓存展示等不同问题。

### 派生数据与权限具有独立语义

标签来自 Markdown 解析并在更新时重建，层级父标签并非简单字符串前缀查询。普通笔记地址、实例匿名设置和分享令牌共同影响访问，分享授权限定到目标笔记。

### 需要保留一致性边界

笔记与附件关联可放在数据库事务内，文件系统或 S3 清理另行执行。事务成功后清理失败可能返回错误，阅读时必须解释已提交的数据状态。默认部署配置也需要与成员实际环境区分。

### 当前存在的产品问题与候选

已有记录支持视觉空白笔记可保存、父标签包含范围缺少直观说明，以及分享面板未清晰区分过期链接。附件清理恢复与日期口径也是维护候选，关键词性能需进一步实验确认。

### 验证覆盖及尚存问题

附件保存刷新、PNG/PDF 字节下载、存储设置及重启读取已补证。检索凌晨跨日、大数据量、其他数据库方言、附件清理故障注入及分享并发撤销属于后续扩展测试，相关分析继续保留验证边界。

本次完成文档、固定源码路径与行范围、资源文件、归档断言及文件摘要的静态检查，另新增隔离实例运行复验。成员原实测、源码推导和新增运行结果分别记载。


## 1.6 最终复核与附件补测

2026 年 11 月 29 日，按组长委托完成工具辅助最终复核。在独立 Docker 实例运行 18 项检查全部通过，包含界面上传保存刷新、真实文件下载、存储设置以及笔记、标签、关键词、分享和撤销的基础复验。

![补测图 A PNG 保存并刷新后仍显示](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/final-uc04-png-refresh.png?raw=true)

![补测图 B PDF 保存并刷新后仍保留附件](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/final-uc04-pdf-refresh.png?raw=true)

PNG 和 PDF 实际下载均返回 200，SHA-256 与上传字节相同。PDF 正文标记可解析。STORAGE 接口、附件数据库行及容器文件路径确认新实例使用 LOCAL。容器停止再启动后，两份附件仍可读取。

本次隔离环境采用 127.0.0.1:15236 与独立数据卷。原作者 macOS 实例的存储配置保留未知，成员原记录与新增实测分别归档。

[完整最终复核与运行记录](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/final-review.md)


## 二 开源软件代码标注

全部摘录基于 Memos 26.11.0 的固定提交 b40d8a7b573774c52b022c8d6537d6baf2129dc0。要塞解释关键实现职责，雷区说明权限、数据或一致性边界。下列代码为明确标识范围的节选，中文注释用于解释已有逻辑。

| 编号 | 类别 | 主题 | 负责人 |
| --- | --- | --- | --- |
| ANN-UC01-01 | 要塞 | 按字段构造更新掩码 | 徐铭 |
| ANN-UC01-02 | 雷区 | 字符串非空与视觉非空的差异 | 徐铭 |
| ANN-UC02-01 | 要塞 | 正文保存时重建派生标签 | 吴政泓 |
| ANN-UC02-02 | 雷区 | 层级标签派生父级 | 吴政泓 |
| ANN-UC03-01 | 要塞 | 按 SQL 方言执行不区分大小写的匹配 | 宋佳辉 |
| ANN-UC03-02 | 雷区 | 日期访问器的 UTC 口径 | 宋佳辉 |
| ANN-UC04-01 | 要塞 | 分块上传完成后的安全重试 | 宗锌城 |
| ANN-UC04-02 | 雷区 | 数据库提交与外部文件清理的边界 | 宗锌城 |
| ANN-UC05-01 | 要塞 | 分享令牌授权限定到目标笔记 | 谢宇轩 |
| ANN-UC05-02 | 雷区 | 私有可见性与独立分享授权 | 谢宇轩 |
| ANN-ARCH-01 | 要塞 | 按配置条件补默认 SQLite 路径 | 张凯硕 |

实际统计为 11 处，其中要塞 6 处、雷区 5 处，覆盖 10 个原文件。统计按条目计数，原始行号跨度不代表新增注释行数。成员页保留更长的原始分析及补充代码。

[完整标注归档](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/annotations.md)


## 2.1 代码标注摘录

### ANN-UC01-01 要塞 按字段构造更新掩码

徐铭标注。原文件 `web/src/components/MemoEditor/edit/services/memoService.ts`，原始 21–34 行。

```
// 中文标注 只把发生变化的字段加入掩码，正文变更加入 content，减少无关字段覆盖。此处为函数节选。
function buildUpdateMask(
  prevMemo: Memo,
  state: EditorState,
  allAttachments: typeof state.metadata.attachments,
): { mask: Set<string>; patch: Partial<Memo> } {
  const mask = new Set<string>();
  const patch: Partial<Memo> = {
    name: prevMemo.name,
    content: state.content,
  };

  if (!isEqual(state.content, prevMemo.content)) {
    mask.add("content");
    patch.content = state.content;
```

服务端最新副本比对与事务内检查各有作用范围，仍需区分整个编辑会话中的并发覆盖风险。

[固定版本代码](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/services/memoService.ts#L21-L34)

### ANN-UC01-02 雷区 字符串非空与视觉非空的差异

徐铭标注。原文件 `web/src/components/MemoEditor/edit/services/validationService.ts`，原始 12–21 行。

```
// 中文标注 trim 仅判断序列化后的字符串，附件或待上传文件也能满足保存条件。此处为函数节选。
canSave(state: EditorState): ValidationResult {
  // Cannot save while loading initial content
  if (state.ui.isLoading.loading) {
    return { valid: false, reason: "editor.validation.loading-content" };
  }

  // Must have content, attachment, or local file
  if (!state.content.trim() && state.metadata.attachments.length === 0 && state.localFiles.length === 0) {
    return { valid: false, reason: "editor.validation.content-required" };
  }
```

富文本空格可序列化为字符实体并绕过字符串 trim。维护时应保护合法代码、实体文本和纯附件笔记。

[固定版本代码](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/services/validationService.ts#L12-L21)


## 2.2 代码标注摘录

### ANN-UC02-01 要塞 正文保存时重建派生标签

吴政泓标注。原文件 `core/memopayload/runner.go`，原始 155–169 行。

```
// 中文标注 同一次 Markdown 解析生成标签与属性，并覆盖旧派生值。
func RebuildMemoPayload(_ context.Context, memo *store.Memo, markdownService markdown.Service) error {
    if memo.Payload == nil {
        memo.Payload = &storepb.MemoPayload{}
    }

    // Use goldmark service to extract all metadata in a single pass (more efficient)
    data, err := markdownService.ExtractAll([]byte(memo.Content))
    if err != nil {
        return errors.Wrap(err, "failed to extract markdown metadata")
    }

    memo.Payload.Tags = data.Tags
    memo.Payload.Property = data.Property
    return nil
}
```

若只更新正文而未重建 Payload，标签筛选可能继续读取旧结果。

[固定版本代码](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/core/memopayload/runner.go#L155-L169)

### ANN-UC02-02 雷区 层级标签派生父级

吴政泓标注。原文件 `markdown/markdown.go`，原始 156–165 行。

```
// 中文标注 每个斜杠前的祖先标签会被加入集合，最后加入完整标签。
func appendTagHierarchy(tags []string, value string) []string {
    for offset := 0; ; {
        separator := strings.IndexByte(value[offset:], '/')
        if separator < 0 {
            return append(tags, value)
        }
        offset += separator + 1
        tags = append(tags, value[:offset-1])
    }
}
```

#se/backend 同时贡献 se 与 se/backend，独立的 se-next 不属于 se。前端提示应说明该语义。

[固定版本代码](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/markdown/markdown.go#L156-L165)


## 2.3 代码标注摘录

### ANN-UC03-01 要塞 按 SQL 方言执行不区分大小写的匹配

宋佳辉标注。原文件 `filter/render.go`，原始 580–592 行。

```
// 中文标注 SQLite 使用 Unicode 小写函数和显式转义，其他方言使用各自匹配语法。此处为函数节选。
func (r *renderer) foldedLike(colExpr, pattern string) string {
    switch r.dialect {
    case DialectSQLite:
        // memos_unicode_lower gives Unicode-aware folding; ESCAPE '\' is required
        // because SQLite has no default LIKE escape character.
        return fmt.Sprintf(`memos_unicode_lower(%s) LIKE memos_unicode_lower(%s) ESCAPE '\'`, colExpr, r.addArg(pattern))
    case DialectPostgres:
        // ILIKE is case-insensitive; backslash is the default escape character.
        return fmt.Sprintf("%s ILIKE %s", colExpr, r.addArg(pattern))
    default: // MySQL: default collation is case-insensitive; backslash is the default escape.
        return fmt.Sprintf("%s LIKE %s", colExpr, r.addArg(pattern))
    }
}
```

参数绑定与转义共同处理特殊字符。查询计划及大数据量耗时仍需实验确认。

[固定版本代码](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L580-L592)

### ANN-UC03-02 雷区 日期访问器的 UTC 口径

宋佳辉标注。原文件 `filter/render.go`，原始 285–299 行。

```
// 中文标注 日期访问器按数据库方言构造 UTC 时间分量，前端本地日历筛选采用时间区间。此处为函数节选。
func (r *renderer) timestampAccessorExpr(field Field, accessor string) (string, error) {
    spec, ok := accessorSpecs[accessor]
    if !ok {
        return "", errors.Errorf("unsupported timestamp accessor %q", accessor)
    }
    col := qualifyColumn(r.dialect, field.Column)
    var base string
    var off int
    switch r.dialect {
    case DialectSQLite:
        base = fmt.Sprintf("CAST(strftime('%s', %s, 'unixepoch') AS INTEGER)", spec.sqlite, col)
        off = spec.off[0]
    case DialectPostgres:
        base = fmt.Sprintf("CAST(EXTRACT(%s FROM to_timestamp(%s) AT TIME ZONE 'UTC') AS INTEGER)", spec.pg, col)
        off = spec.off[1]
```

UTC 分量与浏览器本地日期可跨日。现有时区截图不能代替东八区凌晨样本的专门复验。

[固定版本代码](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L285-L299)


## 2.4 代码标注摘录

### ANN-UC04-01 要塞 分块上传完成后的安全重试

宗锌城标注。原文件 `server/api/attachment_upload.go`，原始 69–83 行。

```
// 中文标注 会话锁保护写入，已完成的会话重新检查附件访问，避免重复创建。此处为函数节选。
defer upload.mu.Unlock()
if err := ctx.Err(); err != nil {
    return nil, status.FromContextError(err).Err()
}
if err := upload.write(request.WriteOffset, request.Data, request.FinishWrite); err != nil {
    return nil, err
}
var attachment *apipb.Attachment
if upload.complete {
    // Recheck access and existence; a completed upload must not resurrect a
    // deleted attachment or disclose metadata after access is revoked.
    attachment, err = s.GetAttachment(ctx, &apipb.GetAttachmentRequest{Name: "attachments/" + upload.state.uid})
} else if request.FinishWrite {
    if upload.committedSize != upload.totalSize {
        return nil, status.Errorf(codes.FailedPrecondition, "upload is incomplete")
```

UploadAttachment 成功之后仍需 CreateMemo 或 UpdateMemo 将附件关联到笔记。

[固定版本代码](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/attachment_upload.go#L69-L83)

### ANN-UC04-02 雷区 数据库提交与外部文件清理的边界

宗锌城标注。原文件 `server/api/memo_attachment_service.go`，原始 245–256 行。

```
// 中文标注 先完成数据库事务，再删除外部文件，清理错误明确返回。此处为函数节选。
    }
    if referenceRelations != nil {
        mutation.ReferenceRelations = *referenceRelations
    }
    if err := s.Store.ApplyMemoMutation(ctx, mutation); err != nil {
        return mapMemoWriteError(err, "failed to apply memo mutation")
    }
    if err := s.cleanupDeletedAttachmentStorage(ctx, prepared.removed); err != nil {
        return status.Errorf(codes.Internal, "memo was updated but attachment storage cleanup failed: %v", err)
    }
    return nil
}
```

源码和已有故障注入测试支持提交后清理失败的边界，成员本轮未实际执行该异常测试。

[固定版本代码](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_attachment_service.go#L245-L256)


## 2.5 代码标注摘录

### ANN-UC05-01 要塞 分享令牌授权限定到目标笔记

谢宇轩标注。原文件 `server/api/memo_share_service.go`，原始 172–188 行。

```
// 中文标注 先获取有效分享，再取目标笔记，归档或空间笔记统一拒绝。此处为函数节选。
func (s *APIService) GetSharedMemo(ctx context.Context, request *apipb.GetSharedMemoRequest) (*apipb.Memo, error) {
    ms, err := s.getActiveMemoShare(ctx, request.ShareToken)
    if err != nil {
        return nil, err
    }

    memo, err := s.Store.GetMemo(ctx, &store.FindMemo{ID: &ms.MemoID})
    if err != nil {
        return nil, status.Errorf(codes.Internal, "failed to get memo")
    }
    // Treat archived or missing memos the same as an invalid token — no information leakage.
    if memo == nil || memo.RowStatus != store.Normal || memo.Visibility == store.SpaceAudience {
        return nil, status.Errorf(codes.NotFound, "not found")
    }
    readContext, err := s.buildMemoReadContext(ctx, memo, &ms.MemoID)
    if err != nil || !access.CheckMemoReadContext(readContext).Allowed() {
        return nil, status.Error(codes.NotFound, "not found")
```

分享令牌应限制到对应笔记，并继续经过访问策略检查，不能沿关联笔记扩大权限。

[固定版本代码](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_share_service.go#L172-L188)

### ANN-UC05-02 雷区 私有可见性与独立分享授权

谢宇轩标注。原文件 `core/access/memo.go`，原始 113–122 行。

```
// 中文标注 有效分享上下文在普通可见性分支前判定，分享只适用于指定目标。
viewerActive := IsActiveUser(ctx.Viewer)
viewerIsAuthor := viewerActive && ctx.Viewer.ID == memo.CreatorID
if memo.RowStatus == store.Archived && !viewerIsAuthor {
    return MemoReadDecision{Denial: MemoReadDenialNotFound}
}

shareApplies := ctx.SharedMemoID != nil && memo.ID == *ctx.SharedMemoID && memo.Visibility != store.SpaceAudience
if shareApplies {
    return MemoReadDecision{Class: MemoReadClassPrivate}
}
```

PRIVATE 笔记可以有独立分享授权。普通地址与专门分享地址需要分别检验。

[固定版本代码](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/core/access/memo.go#L113-L122)


## 2.6 代码标注摘录

### ANN-ARCH-01 要塞 按配置条件补默认 SQLite 路径

张凯硕标注。原文件 `internal/profile/profile.go`，原始 113–122 行。

```
// 中文标注 只在 SQLite 且 DSN 为空时使用数据目录生成 prod 或 demo 数据库文件名。
p.Data = dataDir
if p.Driver == "sqlite" && p.DSN == "" {
    mode := "prod"
    if p.Demo {
        mode = "demo"
    }
    dbFile := fmt.Sprintf("memos_%s.db", mode)
    p.DSN = filepath.Join(dataDir, dbFile)
}

```

无条件覆盖 DSN 会改变已有实例的数据位置，应保留显式配置优先级。

[固定版本代码](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/internal/profile/profile.go#L113-L122)


## 三 维护内容与申请列表

根据已有操作证据与源码分析，汇总 3 项正式提交维护申请。按组长委托确定入选项，优先级依据用户影响、现有证据和改动成本制定。

| 编号 | 维护申请 | 建议优先级 | 成本 |
| --- | --- | --- | --- |
| MNT-01 | 视觉空白笔记的保存校验 | 建议优先 | 中等 |
| MNT-02 | 父标签筛选包含范围提示 | 建议纳入 | 低 |
| MNT-03 | 分享面板区分有效与已过期链接 | 建议优先 | 低至中 |

![图 10 拟维护功能用例图](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/maintenance-usecases.png?raw=true)

检索大数据量性能、UTC 日期口径说明、附件清理恢复和私有实例受众文案继续保留在候选池。前三项申请分别聚焦保存有效性、标签语义提示与分享状态表达。


## 3.1 MNT-01 视觉空白笔记的保存校验

### 现状与目标

UC-01 记录富文本输入三个空格后内容序列化为 &#32; &#32;\n，CreateMemo 返回 200 并生成视觉空白卡片。相同空格在源码模式中被拦截，存在校验口径差异。

只有视觉空白且无有效附件的笔记应收到明确反馈。附件笔记、正常 Markdown 与代码内容仍可保存。

### 具体维护需求

- 明确有效内容判定规则，覆盖普通空白、换行、编辑器生成的空白实体。前端按钮与快捷键采用一致的判定。

- 服务端建立与前端相容的有效内容约束，直接调用 API 同样适用，并返回可识别的错误。

- 附件或待上传文件确实有效时允许无正文保存。上传失败时反馈错误并保持编辑内容。

- 避免通过粗暴删除实体或全量解码破坏代码块、字面实体、正常 Unicode 文本及历史笔记。

### 完成后的检查条件

- 富文本三个空格与源码三个空格均被合理拦截，无新增空白记录。

- 空白实体、换行和组合空白按明确规则处理，界面和直接 API 结果一致。

- 纯附件笔记、正常文字、代码示例及字面实体文本可保存并刷新读取。

- 现有笔记仍可读取。修改既有笔记时应用同一规则，并提示具体原因。

### 模块与成本风险

validationService.ts、富文本序列化、memo_create_helpers.go、UpdateMemo 对应校验、国际化提示。

需明确语义性空白与用户真实输入的区别，前后端重复实现易产生分歧。预计无需数据库迁移，历史视觉空白记录的清理需单独征得授权。

来源为徐铭 UC-01。建议类型为纠错性维护，成本中等。证据位置为 uc-01-memo-editing.md；assets/uc01-boundary-empty-and-whitespace.png；ANN-UC01-02。


## 3.2 MNT-02 父标签筛选包含范围提示

### 现状与目标

含 #se/backend 的笔记派生出 se 与 se/backend，父级筛选会包含子主题。对照样本证明 se-next 未被包含，当前行为有一致的实现依据。

用户在选择父标签前能够理解结果包含子标签笔记，减少把正常层级行为误认为筛选错误的情况。

### 具体维护需求

- 在侧栏存在子级的父标签上增加简短说明，表达该标签筛选会包含子级主题笔记。

- 提示支持鼠标悬停、键盘聚焦和触屏可达的帮助入口，屏幕阅读器可读取。

- 叶子标签、空列表及折叠树状态均有合理表现，避免遮挡标签选择与计数。

- 标签计数与查询语义沿用既有派生集合，保持大小写与独立标签的原有边界。

### 完成后的检查条件

- 样本 A 为 #se，B 为 #se/backend，C 为 #se-next，选择 se 仍仅得到 A 与 B。

- 把 A 改为 #course 后，se 仍包含 B 且提示准确，course 得到 A。

- 键盘聚焦可获知说明，触屏入口可用，叶子标签不会错误说明存在子级。

- 中英文提示可读，既有标签跳转、计数和折叠展开保持一致。

### 模块与成本风险

TagsSection、TagTree、useTagNavigation 相关展示、国际化与无障碍说明。

主要成本为界面与提示验证，预计无需数据迁移。若提示出现在整个标签树而非选定节点，需避免让叶子标签产生错误含义。

来源为吴政泓 UC-02。建议类型为完善性维护，成本低。证据位置为 uc-02-tags.md；assets/uc02-filter-se.png；assets/uc02-after-se.png；ANN-UC02-02。


## 3.3 MNT-03 分享面板区分有效与已过期链接

### 现状与目标

归档记录显示短时分享过期后 GetSharedMemo 返回 404，ListMemoShares 仍列出记录，面板在 Active share links 中显示该条目并保留复制入口。

作者能辨识有效、永久和已过期的分享，避免重复复制不可用链接。服务端继续独立判定授权。

### 具体维护需求

- 按到期时间分类显示有效、永久和已过期条目，已过期条目给出清晰文本标记。

- 过期条目禁用复制，保留撤销或清理入口。永久条目不因缺失到期字段而误判。

- 面板打开期间跨越到期时间应更新状态，重新获取数据时同步分类。

- 撤销失败时保留条目并显示原因。状态提示和禁用原因支持键盘及辅助阅读。

- 考虑客户端与服务器时钟偏差，服务端结果保持最终依据，沿用原有管理权限。

### 完成后的检查条件

- 永久、未来和过去三种到期状态均正确展示，过期条目不可复制。

- 打开面板后跨越到期时间，展示随之更新，匿名读取过期链接仍返回 404。

- 撤销成功后条目移除，撤销失败可重试，其他用户无法管理该笔记分享。

- 小幅客户端时钟偏差下反馈合理，界面不把权限扩大到关联笔记。

### 模块与成本风险

MemoSharePanel.tsx、useMemoShareQueries.ts、国际化与前端时间状态处理。

优先采用兼容既有 API 的前端分类，预计无需数据库迁移。前端时钟可能偏移，管理状态与服务器授权需保持职责清晰。

来源为谢宇轩 UC-05。建议类型为完善性维护，成本低至中。证据位置为 uc-05-sharing.md；assets/uc05-share-panel.png；assets/uc05-requests.json。


## 四 协作与交付信息

| 成员 | 任务 | 实际材料与审核记录 |
| --- | --- | --- |
| 陆奕睿 | 组长 | 选题与基线、协作组织、总报告、维护申请和最终提交 |
| 徐铭 | UC-01 | 笔记新建与编辑、5 张截图、2 处标注、空白笔记候选 |
| 吴政泓 | UC-02 | 标签层级与筛选、6 张截图、请求记录、2 处标注 |
| 宋佳辉 | UC-03 | 关键词与日期筛选、截图与顺序图、2 处标注 |
| 宗锌城 | UC-04 | 附件链路、5 张截图、2 处标注、清理边界分析 |
| 谢宇轩 | UC-05 | 权限矩阵、7 张截图、50 项归档断言、2 处标注 |
| 张凯硕 | 架构 | 部署、架构与数据图、系统模型、跨模块核对、1 处标注 |

### 材料归档

主仓库 docs/phase-1 保存总报告 Markdown、五项功能页、部署架构、代码标注、维护申请、贡献及证据索引。assets 保存截图、图源和原始请求记录。协作 Wiki 同步展示，Word 为可编辑的报告版本。

### 定稿事项

材料复核、附件补测及三项维护申请选择已完成，详见最终复核记录。主仓库与 Wiki 分别保存本次成果。后续按课程要求同步并提交；如平台要求贡献比例，应依据真实投入填写。

整合输入为主仓库 0c483ed2c729 与 Wiki af5c06a5d00b。详细审核状态见分工归档，证据摘要核对及覆盖范围见证据索引。

[维护申请完整页](https://github.com/LuYiRui/Memos-SE-teamwork/wiki/maintenance)

[证据索引与验证范围](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/evidence-index.md)
