# UC-01 笔记新建与编辑

| 项目 | 内容 |
| --- | --- |
| 负责人 | 徐铭 |
| 互审人 | 吴政泓 |
| 阅读与运行基线 | 26.11.0 |
| 完整源码提交号 | `b40d8a7b573774c52b022c8d6537d6baf2129dc0` |
| 本人运行环境 | Windows 11，官方发布二进制 `memos_26.11.0_windows_amd64.zip`（SQLite 驱动，本地监听 `http://127.0.0.1:5230`） |
| 当前状态 | 已按互审意见完成修订，互审通过 |
| 组内收尾日期 | 2026-11-29 |
| 最后更新日期 | 2026-11-25 |

## 一、本页任务清单

- [x] 创建内容含 SE-EDIT-v1 的笔记，记录操作和创建请求。
- [x] 编辑同一条笔记为 SE-EDIT-v2，记录更新请求和结果。
- [x] 刷新页面确认保存状态，并核对同一条笔记的标识。
- [x] 观察空内容、取消编辑或保存失败等边界，按实际支持情况选择可安全验证的场景。
- [x] 写清实际功能与需求，保留正常场景和边界场景证据。
- [x] 串联界面、实际请求或本地处理、服务端、存储或返回。
- [x] 完成真实代码标注，分别说明要塞与雷区。
- [x] 提交有依据的质量观察与维护候选，填写阅读收获。
- [x] 完成互审修正，向组长报告可汇总。

## 二、功能与需求还原

本页关注的用户目标为创建并更新一条笔记，使保存后的内容能够被再次读取。以下各项由负责人依据实际操作和源码补齐。

| 项目 | 当前版本的实际行为 |
| --- | --- |
| 目标用户与角色 | 已登录的活跃用户（`row_status = NORMAL`）。新建笔记需具备当前账号登录态；编辑已有笔记仅限笔记创建者本人或实例管理员（`access.CanManageMemo`）。 |
| 业务目的 | 让用户能够在首页或列表卡片内快速记录新笔记，并对已保存笔记的内容、可见性、空间归属、附件、关联关系、位置或时间戳进行原地修改并持久化。 |
| 操作入口 | 1. **新建笔记**：首页顶部的内联编辑器 `MemoEditor`（`draft={{ scope: "home", ... }}`，占位符 `Any thoughts...`），提交按钮为 `Save`（或快捷键 `Ctrl+Enter` / `Cmd+Enter`）。<br>2. **编辑笔记**：已有笔记卡片右上角更多菜单（`...`）-> `Edit`，在原卡片位置切换为 `MemoEditor`（`mode="edit"`，`frameless`），提交按钮为 `Update`，并配有 `Cancel` 按钮。 |
| 前置条件 | 1. 实例已完成初始化并存在有效登录会话。<br>2. 编辑器处于非加载/非上传/非转写/非录音/非保存中状态。<br>3. 新建或编辑时需满足：正文非纯空（`state.content.trim()` 非空），或至少包含 1 个已关联附件/待上传本地文件，且不包含非法受管附件链接、未超出用户内容配额。 |
| 输入 | Markdown/富文本内容（`content`）、可见性（`visibility`，默认 `PRIVATE`）、可选空间（`space`）、附件（`attachments` / `localFiles`）、引用关系（`relations`）、地理位置（`location`）及自定义创建/更新时间（`createTime` / `updateTime`）。 |
| 主要操作流程 | 1. **新建**：用户输入内容 -> `EditorToolbar` 实时调用 `validationService.canSave` 解锁 `Save` -> 点击 `Save` 或按 `Ctrl+Enter` -> `useMemoSave` 调用 `memoService.save` -> `useCreateMemo` 发送 `POST /memos.api.MemoService/CreateMemo` -> 服务端 `CreateMemo` 校验配额与构建 Payload 后开启 SQLite 事务写入 `memo` 表 -> 返回新建 `Memo`（含服务端生成的 `name` 如 `memos/<uid>`）-> 前端更新详情缓存并失效列表缓存，清空编辑器并刷新时间线。<br>2. **编辑**：点击卡片 `Edit` -> `MemoEditorEdit` 使用已有缓存渲染 `EditSession`（不持久化本地草稿）-> 修改内容后点击 `Update` -> `useMemoSave` 先调用 `GetMemo` 拉取服务端最新副本 -> `buildUpdateMask` 逐字段比对生成最小 `updateMask` -> 若有变更则发送 `POST /memos.api.MemoService/UpdateMemo` -> 服务端校验权限、空间归属与写入策略后更新数据库 -> 前端短暂显示 `Saved`（900ms）后关闭编辑态并更新卡片展示。 |
| 输出与成功后的状态 | 新建/更新成功后，服务端返回完整 `apipb.Memo` 对象（`200 OK`）；前端通过 TanStack Query 更新 `detail` 缓存并刷新 `lists` 缓存，使卡片在时间线中即时呈现最新内容，且刷新页面后通过 `ListMemos` 读取到同一 `name`（UID）与最新 `content`。若编辑时未改动任何字段，提示 `"No changes detected"` 并直接退出编辑态，不发送 `UpdateMemo`。 |
| 权限、异常和使用边界 | 1. **权限控制**：未登录返回 `Unauthenticated`；非创建者且非管理员返回 `PermissionDenied`；若笔记为 `SPACE` 可见性或跨空间移动时需校验目标空间存在性及成员资格。<br>2. **空内容校验**：完全为空时 `Save`/`Update` 按钮禁用，快捷键提交提示 `"Content, attachment, or file required"`，不发请求。<br>3. **空白字符边界（实测发现）**：在富文本编辑器中连续输入三个空格 `"   "` 时，序列化结果为 `&#32; &#32;\n`（`\n` 表示末尾换行），因包含字符实体而绕过前端 `trim()` 校验，使 `Save` 按钮被激活并可通过 `Ctrl+Enter` 创建视觉空白的笔记；在源码模式下输入同样三个空格时，`Save` 保持禁用。<br>4. **取消编辑**：点击 `Cancel` 直接退出编辑态并丢弃本次未保存修改，不发送网络请求。 |
| 与其他功能或模块的关系 | 依赖认证会话（`AuthContext`）、TanStack Query 缓存层（`useMemoQueries`）、附件上传与绑定（`uploadService` / `memo_attachment_service.go`）、Markdown 解析与 Payload 构建（`memopayload.RebuildMemoPayload`）、权限策略（`core/access/memo.go`）以及事件广播（`SSEHub` / Webhook / Mention 通知）。 |

## 三、实际操作与证据

测试账号：`xuming`（首次启动初始化创建的实例管理员，Role: `ADMIN`）；实例地址与版本：`http://127.0.0.1:5230`（Memos `26.11.0`）；测试日期：`2026-11-24`。

> 协议说明：Memos `26.11.0` 前端与服务端之间通过 Connect-RPC over HTTP `POST` 通信（`connect-protocol-version: 1`，`content-type: application/proto` 二进制载荷），以下记录来自浏览器实测的网络监控与页面 DOM/渲染结果。

| 场景 | 操作提示 | 预期结果及依据 | 实际结果 | 证据 |
| --- | --- | --- | --- | --- |
| 新建笔记 | 输入 `SE-EDIT-v1` 并保存，记录创建请求与结果 | 依据 `EditorToolbar` 与 `useMemoSave`，输入非空内容后 `Save` 按钮解锁，点击后应触发 `CreateMemo` 请求并生成带唯一 `name` 的笔记卡片。 | 输入 `SE-EDIT-v1` 后 `Save` 变为可用，点击后发送 `POST /memos.api.MemoService/CreateMemo`（`200 OK`，请求 `content-length: 66`，响应 `content-length: 118`），随后触发 `ListMemos` 刷新（`200 OK`）。时间线立即渲染出内容为 `SE-EDIT-v1`、可见性 `Private` 的卡片，标识为 `memos/gSayHa8xZfhSnQtWXbRF4W`。 | ![新建笔记结果](images/uc01-create-v1.png) |
| 编辑已有笔记 | 将同一条笔记改为 `SE-EDIT-v2`，记录更新请求 | 依据 `useMemoSave` 与 `memoService.save`，点击 `Update` 时应先通过 `GetMemo` 拉取最新服务端状态并比对 `updateMask`，再发送 `UpdateMemo` 更新内容并返回同一 `name`。 | 点击 `...` -> `Edit` 展开原地编辑器（打开时不发 `GetMemo`），修改为 `SE-EDIT-v2` 并点击 `Update` 后依次触发：`GetMemo`（`200 OK`，响应 `118` 字节）-> `UpdateMemo`（`200 OK`，请求 `69` 字节，响应 `118` 字节）-> `ListMemos`（`200 OK`）。按钮短暂显示 `Saved ✓` 后关闭编辑态，卡片内容更新为 `SE-EDIT-v2`，标识仍为 `memos/gSayHa8xZfhSnQtWXbRF4W`。 | ![编辑已有笔记结果](images/uc01-edit-v2.png) |
| 刷新后读取 | 刷新页面，查看同一条笔记的实际保存内容 | 依据数据库持久化与 `useInfiniteMemos`，整页刷新后应通过 `ListMemos` 从 SQLite 重新读取数据，同一标识的笔记内容应保持为 `SE-EDIT-v2`。 | 执行整页刷新后，页面发送 `POST /memos.api.MemoService/ListMemos`（`200 OK`，响应 `120` 字节），时间线中仍显示 `SE-EDIT-v2`，链接标识仍为 `/memos/gSayHa8xZfhSnQtWXbRF4W`，持久化正常。 | ![刷新后读取结果](images/uc01-reload-v2.png) |
| 边界验证 | 选择空内容、纯空格、无修改保存与取消编辑，记录真实行为 | 依据 `validationService.canSave` 与 `memoService.save`：空内容/纯空格应被拦截；无修改点击 `Update` 应提示无变更且不发 `UpdateMemo`；点击 `Cancel` 应放弃修改且不发请求。 | 1. **空内容**：`Save` 按钮禁用，按 `Ctrl+Enter` 弹出 `"Content, attachment, or file required"`，发送 `0` 次 `CreateMemo`。<br>2. **纯空格 `"   "`**：在富文本模式下连续按三次空格后，`Save` 按钮意外变为可用，按 `Ctrl+Enter` 触发 `CreateMemo`（`200 OK`，请求 `18` 字节），解码后的 `Memo.content` 为 `&#32; &#32;\n`（其中 `\n` 表示末尾换行），最终在时间线生成一条视觉空白卡片（`/memos/HYommiGN47P738z2W9EJk9`）；对照实测源码模式下输入同样三个空格，`Save` 保持禁用且不发请求。<br>3. **无修改点击 `Update`**：先请求 `GetMemo`（`200 OK`），随后提示 `"No changes detected"` 并关闭编辑态，未发送 `UpdateMemo`。<br>4. **修改为 `SE-EDIT-cancel-test` 后点击 `Cancel`**：发送 `0` 次请求，卡片与重新打开编辑框均保持 `SE-EDIT-v2`。 | ![无修改保存提示](images/uc01-boundary-nochange.png)<br>![空内容校验与纯空格空白卡片](images/uc01-boundary-empty-and-whitespace.png) |

> 图片说明：本页截图已随 Wiki 仓库保存在 `images/` 目录；已在本次整合中同步归档至团队主仓库 `docs/phase-1/assets/`。

## 四、功能与代码的对应关系

源码查找线索为 `CreateMemo`、`UpdateMemo`、`MemoEditor`、`useMemoSave`，以下均为在 `26.11.0`（`b40d8a7b573774c52b022c8d6537d6baf2129dc0`）中核对后的真实路径与符号。

| 环节 | 实际文件 | 函数或组件 | 输入与输出 | 与下一环节的关系 | 固定源码链接 |
| --- | --- | --- | --- | --- | --- |
| 界面入口 | `web/src/pages/Home.tsx`<br>`web/src/components/MemoView/components/MemoBody.tsx`<br>`web/src/components/MemoEditor/MemoEditor.tsx`<br>`web/src/components/MemoEditor/edit/EditSession.tsx`<br>`web/src/components/MemoEditor/edit/Toolbar/EditorToolbar.tsx` | `Home` / `MemoBody`<br>`MemoEditor`<br>`EditSession`<br>`EditorToolbar` | 输入：用户键盘输入、工具栏元数据选择、`Save`/`Update`/`Cancel` 点击或 `Ctrl+Enter`。<br>输出：通过 `EditorProvider` 维护 `EditorState`，校验通过后触发 `handleSave`（即 `useMemoSave` 返回的回调）。 | `EditSession` 将 `handleSave` 同时传给 `EditorContent`（快捷键 `onSubmit`）和 `EditorToolbar`（按钮 `onSave`），触发请求构造与保存事务。 | [MemoEditor.tsx#L118-L238](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/MemoEditor.tsx#L118-L238) |
| 请求构造或本地处理 | `web/src/components/MemoEditor/edit/services/validationService.ts`<br>`web/src/components/MemoEditor/edit/hooks/useMemoSave.ts`<br>`web/src/components/MemoEditor/edit/services/memoService.ts`<br>`web/src/hooks/useMemoQueries.ts` | `validationService.canSave`<br>`useMemoSave`<br>`memoService.save` / `buildUpdateMask`<br>`useCreateMemo` / `useUpdateMemo` | 输入：`EditorState`、`memoName`（区分新建/编辑）。<br>输出：新建时构造 `Memo` Protobuf 对象调用 `memoServiceClient.createMemo`；编辑时先 `getMemo` 再由 `buildUpdateMask` 生成 `update` 与 `FieldMask` 调用 `memoServiceClient.updateMemo`。 | 通过 Connect-RPC 客户端发起 HTTP `POST /memos.api.MemoService/CreateMemo` 或 `UpdateMemo` 请求至 Go 服务端。 | [useMemoSave.ts#L38-L189](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/hooks/useMemoSave.ts#L38-L189) |
| 服务端处理 | `server/api/memo_service.go`<br>`server/api/memo_create_helpers.go`<br>`server/api/memo_attachment_service.go` | `APIService.CreateMemo`<br>`prepareMemoCreate`<br>`createMemoWithMutation`<br>`APIService.UpdateMemo`<br>`applyMemoMutation` | 输入：Connect-RPC 解析后的 `CreateMemoRequest` 或 `UpdateMemoRequest`（含 `UpdateMask`）。<br>输出：校验身份、限流/配额、权限（`access.CanManageMemo`）、重构 Markdown Payload（标签/属性），构造 `store.Memo` 或 `store.UpdateMemo` / `store.MemoMutation`。 | 调用存储层 `s.Store.ApplyMemoMutation`（或无内容/附件/关系变更时调用 `s.Store.UpdateMemo`）执行持久化。 | [memo_service.go#L25-L83](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L25-L83) |
| 存储、查询或返回 | `store/memo.go`<br>`store/db/sqlite/memo.go`<br>`store/db/sqlite/memo_attachment.go` | `Store.CreateMemo`<br>`DB.ApplyMemoMutation`<br>`insertSQLiteMemo`<br>`applyMemoUpdate`<br>`DB.ListMemos` | 输入：`store.MemoMutation` 或 `store.UpdateMemo`。<br>输出：在 `BEGIN IMMEDIATE` 事务中校验写策略，并将当前库内 `creator_id`、`content` 与本次 `UpdateMemo` 服务端先前读取到的 `MemoCreatorID`、`ExpectedMemoContent` 比对（仅防护服务端读取至事务校验之间的并发修改），随后写入 `memo` / `attachment` / `memo_relation` 表并返回 `apipb.Memo`。 | 服务端返回 `apipb.Memo` 给前端；`useCreateMemo` / `useUpdateMemo` 更新 TanStack Query 缓存并触发界面重渲染。 | [memo_attachment.go#L15-L155](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo_attachment.go#L15-L155) |

### 4.1 调用过程说明

1. **编辑态初始化（本地处理）**：用户在首页顶部通过 `MemoEditor` 进入草稿模式，或点击卡片菜单 `Edit` 通过 `MemoBody` 渲染 `MemoEditor(mode="edit")`。`MemoEditor` 使用 `useMemoByName` 直接复用列表查询中已缓存的 `Memo` 数据初始化 `EditorProvider`（编辑已有笔记时不启用本地 `localStorage` 草稿自动保存，新建笔记启用）。
2. **输入与前端拦截（本地处理）**：用户输入时，`EditorToolbar` 订阅 `validationService.canSave(s)`。点击 `Save`/`Update` 或按 `Ctrl+Enter` 后，`useMemoSave` 再次执行 `canSave` 校验，若失败直接弹出 Toast 提示并终止，不发请求；点击 `Cancel` 则记录光标后直接回调 `onCancel` 关闭编辑态。
3. **差异比对与请求发送（前后端交互）**：通过校验后，`memoService.save` 先上传本地待传文件；若是新建则直接构造 `Memo` 调用 `CreateMemo`；若是编辑则先调用 `GetMemo` 获取服务端当前最新副本，经 `buildUpdateMask` 逐字段比较，若 `mask.size === 0` 则不发 `UpdateMemo` 并提示 `"No changes detected"`，否则仅将变更字段与 `updateMask` 发送给 `UpdateMemo`。
4. **服务端校验、原子落库与返回**：Go 服务端 `APIService.CreateMemo` / `UpdateMemo` 完成鉴权（`fetchCurrentUser`、`access.CanManageMemo`）、配额检查、空间与可见性联合校验以及 `memopayload.RebuildMemoPayload`（解析标签、任务列表等衍生结构）后，通过 `DB.ApplyMemoMutation` 在 SQLite `BEGIN IMMEDIATE` 事务中原子写入 `memo` 及其附件、引用关系，并发送 SSE 与 Webhook 通知，最终将最新 `apipb.Memo` 返回前端。前端在 `onSuccess` 中更新 `detail` 缓存并失效 `lists` 缓存，使时间线立即刷新。

### 4.2 源码链接记录

- `web/src/components/MemoEditor/MemoEditor.tsx` — `MemoEditor`、`MemoEditorView`、`MemoEditorEdit`、`MemoEditorDraft`、`EditingSession`（`L118-L238`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/MemoEditor.tsx#L118-L238
- `web/src/components/MemoEditor/edit/hooks/useMemoSave.ts` — `useMemoSave`（`L38-L189`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/hooks/useMemoSave.ts#L38-L189
- `web/src/components/MemoEditor/edit/services/memoService.ts` — `buildUpdateMask`、`memoService.save`（`L21-L139`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/services/memoService.ts#L21-L139
- `web/src/components/MemoEditor/edit/services/validationService.ts` — `validationService.canSave`（`L11-L56`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/services/validationService.ts#L11-L56
- `web/src/hooks/useMemoQueries.ts` — `useCreateMemo`、`useUpdateMemo`（`L304-L388`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoQueries.ts#L304-L388
- `server/api/memo_service.go` — `APIService.CreateMemo`（`L25-L83`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L25-L83
- `server/api/memo_service.go` — `APIService.UpdateMemo`（`L287-L487`，含服务端读取当前笔记 `L287-L303`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L287-L487
- `server/api/memo_attachment_service.go` — `applyMemoMutation` 构造事务输入与 `ExpectedMemoContent`（`L228-L243`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_attachment_service.go#L228-L243
- `store/db/sqlite/memo_attachment.go` — `DB.ApplyMemoMutation`（`L15-L155`，含事务内 `ExpectedMemoContent` 比对 `L67-L84`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo_attachment.go#L15-L155
- `store/db/sqlite/memo_attachment.go` — `applyMemoUpdate`（`L191-L234`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo_attachment.go#L191-L234

## 五、代码标注

### ANN-UC01-01 要塞

| 项目 | 内容 |
| --- | --- |
| 原文件与函数 | `web/src/components/MemoEditor/edit/services/memoService.ts` — `buildUpdateMask`、`memoService.save` |
| 完整提交号与原始行范围 | `b40d8a7b573774c52b022c8d6537d6baf2129dc0`，`L21-L85`、`L112-L123` |
| 固定源码链接 | [memoService.ts#L21-L123](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/services/memoService.ts#L21-L123) |
| 关键实现解决的问题 | 在保存编辑前先向服务端获取最新快照再按字段生成最小 `updateMask`：1）避免前端仅靠陈旧列表缓存对**未修改字段**做全量覆盖；2）当用户未实际修改任何字段时自动识别为空变更并拦截无效 `UpdateMemo` 请求；3）将 `space` 与 `visibility` 变更绑定校验，防止跨空间移动时泄漏空间专属可见性。<br>注：并发边界方面，前端 `GetMemo + buildUpdateMask` 不阻止编辑态打开后、点击 `Update` 前被其他会话修改的同一字段发生覆盖；后端 `ExpectedMemoContent`（[服务端读取](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L287-L303) -> [构造事务输入](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_attachment_service.go#L228-L243) -> [SQLite 比对](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo_attachment.go#L67-L84)）仅防护服务端本次读取至 SQLite 事务校验之间的并发修改。 |
| 与本功能的关系 | 是 UC-01“编辑已有笔记”与“无修改边界”的核心调度逻辑，直接决定了何时发送 `UpdateMemo` 以及发送哪些字段。 |

```ts
function buildUpdateMask(
  prevMemo: Memo,
  state: EditorState,
  allAttachments: typeof state.metadata.attachments,
): { mask: Set<string>; patch: Partial<Memo> } {
  // 初始化待更新字段掩码集合与最小补丁对象，固定携带资源标识 name
  const mask = new Set<string>();
  const patch: Partial<Memo> = {
    name: prevMemo.name,
    content: state.content,
  };

  // 逐项比对正文、可见性、空间归属、附件、引用关系与位置，仅将实际变化的字段加入 mask
  if (!isEqual(state.content, prevMemo.content)) {
    mask.add("content");
    patch.content = state.content;
  }
  if (!isEqual(state.metadata.visibility, prevMemo.visibility)) {
    mask.add("visibility");
    patch.visibility = state.metadata.visibility;
  }
  // 空间归属变化时必须同时携带 visibility，确保服务端能够联合校验空间与可见性约束
  if ((state.metadata.space || undefined) !== (prevMemo.space || undefined)) {
    mask.add("space");
    mask.add("visibility");
    patch.space = state.metadata.space ?? "";
    patch.visibility = state.metadata.visibility;
  }
  if (!isEqual(allAttachments, prevMemo.attachments)) {
    mask.add("attachments");
    patch.attachments = toAttachmentReferences(allAttachments);
  }
  const previousReferenceRelations = getEditorReferenceRelations(prevMemo.relations, prevMemo.name);
  const nextReferenceRelations = getEditorReferenceRelations(state.metadata.relations, prevMemo.name);
  if (!isEqual(nextReferenceRelations, previousReferenceRelations)) {
    mask.add("relations");
    patch.relations = nextReferenceRelations;
  }
  if (!isEqual(state.metadata.location, prevMemo.location)) {
    mask.add("location");
    patch.location = state.metadata.location;
  }

  // 内容、附件、关系或位置任一变更时，自动追加 update_time 刷新更新时间
  if (["content", "attachments", "relations", "location"].some((key) => mask.has(key))) {
    mask.add("update_time");
  }
  // ...（自定义 create_time / update_time 比对省略）
  return { mask, patch };
}

    // 2. Update existing memo
    if (options.memoName) {
      // 先通过 GetMemo 拉取服务端最新实体，避免基于过期缓存误判差异
      const prevMemo = await operations.getMemo(options.memoName);
      const { mask, patch } = buildUpdateMask(prevMemo, state, allAttachments);

      // 若掩码集合为空，直接返回 hasChanges: false，由上层提示并跳过 UpdateMemo RPC
      if (mask.size === 0) {
        return { memoName: prevMemo.name, hasChanges: false };
      }

      const memo = await operations.updateMemo(patch, Array.from(mask));
      return { memoName: memo.name, hasChanges: true, moved: mask.has("space") };
    }
```

### ANN-UC01-02 雷区

| 项目 | 内容 |
| --- | --- |
| 原文件与函数 | `web/src/components/MemoEditor/edit/services/validationService.ts` — `validationService.canSave`<br>对照：`server/api/memo_create_helpers.go` — `prepareMemoCreate` |
| 完整提交号与原始行范围 | `b40d8a7b573774c52b022c8d6537d6baf2129dc0`，`validationService.ts:L12-L21`、`memo_create_helpers.go:L42-L67` |
| 固定源码链接 | [validationService.ts#L12-L21](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/services/validationService.ts#L12-L21) |
| 边界或风险点 | **已复现问题 + 源码边界**：1）前端虽然写了 `!state.content.trim()`，但在富文本模式下连续输入三个空格 `"   "` 时，序列化结果为 `&#32; &#32;\n`（`\n` 表示末尾换行），因包含字符实体 `&#32;` 导致 `state.content.trim()` 返回非空从而绕过 `validationService.canSave`，使 `Save` 按钮可用并成功提交（对照实测：源码模式下同样输入三个空格时，`Save` 保持禁用）；2）服务端 `prepareMemoCreate` 仅检查配额 `checkMemoContentQuota`（上限），**未做非空或实体空白校验**，导致空白或纯空格实体内容一旦绕过前端即可直接落库生成空白笔记卡片。 |
| 触发条件与影响 | 用户在富文本模式下仅输入三个空格 `"   "`（序列化为 `&#32; &#32;\n`）后点击 `Save` 或按 `Ctrl+Enter`，会直接触发 `CreateMemo`（`200 OK`）并在时间线生成一条高度极窄、内容视觉为空的笔记卡片（实测生成 `/memos/HYommiGN47P738z2W9EJk9`），污染时间线。 |
| 已有保护或约束 | 仅在前端 `validationService.canSave` 中存在基于 `state.content.trim()` 与附件数量的校验；后端 `prepareMemoCreate` 与 `UpdateMemo` 对 `content` 均无最小有效内容校验。 |
| 验证状态 | 已实测复现并经互审复测确认（见第三节边界验证截图，解码请求 `Memo.content` 为 `&#32; &#32;\n`，且已对照确认源码模式输入三个空格时 `Save` 保持禁用） |

```ts
export const validationService = {
  canSave(state: EditorState): ValidationResult {
    // 正在加载初始内容时禁止保存
    if (state.ui.isLoading.loading) {
      return { valid: false, reason: "editor.validation.loading-content" };
    }

    // 仅在前端检查 trim() 后是否为空：富文本模式下输入三个空格会序列化为 "&#32; &#32;\n"，
    // 因包含字符实体而绕过此处拦截，且后端 CreateMemo 未做兜底空内容校验，最终落库为视觉空白卡片。
    if (!state.content.trim() && state.metadata.attachments.length === 0 && state.localFiles.length === 0) {
      return { valid: false, reason: "editor.validation.content-required" };
    }
```

## 六、质量观察与维护候选

| 项目 | 内容 |
| --- | --- |
| 候选名称 | 纯空格/空白笔记防呆校验缺失（前后端一致校验） |
| 当前行为与证据 | 在 `26.11.0` 实测与互审复测中，完全为空时 `Save` 禁用且 `Ctrl+Enter` 提示 `"Content, attachment, or file required"`；在源码模式下输入三个空格 `"   "` 时 `Save` 保持禁用；但在富文本模式下连续输入三个空格 `"   "` 后，`Memo.content` 被序列化为 `&#32; &#32;\n`（`\n` 表示末尾换行），`Save` 按钮变为可用，按 `Ctrl+Enter` 发送 `POST /memos.api.MemoService/CreateMemo` 返回 `200 OK`，时间线出现视觉空白卡片（`/memos/HYommiGN47P738z2W9EJk9`）。 |
| 观察类型 | 缺陷 / 易用性 |
| 影响用户与发生条件 | 所有可新建或编辑笔记的用户；在富文本模式下误触连续空格后按 `Ctrl+Enter` 或点击 `Save`/`Update` 时触发。 |
| 期望维护后的具体行为 | 输入纯空格、不可见空白字符或空白 HTML 字符实体（如 `&#32;`、`&nbsp;`）且无附件时，`Save`/`Update` 按钮应保持禁用状态；若通过快捷键提交，应统一拦截并提示 `"Content, attachment, or file required"`；服务端在无附件时也应拒绝纯空白及仅空白实体内容的创建/更新请求（`InvalidArgument`）。 |
| 输入、操作、输出和异常边界 | 输入：仅含空格/换行/零宽空白或 `&#32; &#32;\n`、`&nbsp;` 等空白实体的 `content`，且 `attachments` 与 `localFiles` 均为空。输出：前端阻止提交并给出 Toast；若直接调用 API 传入纯空白或仅空白实体且无附件，服务端返回 `codes.InvalidArgument`。需注意：若笔记带有至少 1 个附件，允许正文为空或空白，不应误杀。 |
| 预计涉及模块 | `web/src/components/MemoEditor/edit/services/validationService.ts`、`web/src/components/MemoEditor/MemoMarkdown.tsx`（或底层编辑器序列化）、`server/api/memo_create_helpers.go`、`server/api/memo_service.go` |
| 完成后的检查条件 | 1）在富文本与源码两种模式下连续输入三个空格 `"   "`（覆盖富文本序列化为 `&#32; &#32;\n` 的实体形式）或输入 `&nbsp;` 等空白实体时，`Save`/`Update` 保持禁用且 `Ctrl+Enter` 弹出校验提示、不发网络请求；2）带附件但正文为空或仅空白时仍可正常保存；3）服务端单元测试覆盖无附件时传入纯空格、仅换行以及 `&#32; &#32;\n` 等空白实体形式的 `CreateMemo`/`UpdateMemo` 均返回 `InvalidArgument`。 |
| 实现成本、兼容性或数据影响 | 改动范围小（前后端各增加规范化空白判断函数），对历史已存在的空白笔记数据无破坏性影响，向后兼容。 |
| 当前状态 | 待组内评审 |

## 七、阅读收获与待核实问题

| 类型 | 具体内容 | 依据或已查到的位置 | 下一步 |
| --- | --- | --- | --- |
| 阅读收获 | 1. **按需懒加载与缓存复用**：`MemoEditor` 将重型编辑会话 `EditSession` 拆分为异步 chunk 懒加载，编辑态复用 `useMemoByName` 缓存立即渲染。<br>2. **最小差异更新与写事务窗口校验**：前端通过 `GetMemo + buildUpdateMask` 精准计算变更字段；后端在 `UpdateMemo` 处理时读取当前笔记正文构造 `ExpectedMemoContent`，在 SQLite `BEGIN IMMEDIATE` 事务内与当前数据库正文比对，从而防护服务端读取至事务校验之间的并发修改（不涵盖前端编辑态打开到提交之间的窗口）。 | `web/src/components/MemoEditor/MemoEditor.tsx`、`web/src/components/MemoEditor/edit/services/memoService.ts`、[服务端读取](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L287-L303)、[构造事务输入](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_attachment_service.go#L228-L243)、[SQLite 比对](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo_attachment.go#L67-L84) | 在后续复现或维护任务中沿用其 `UpdateMask` 与事务校验模式，并在涉及整段编辑期并发时额外补充乐观锁设计。 |
| 待核实问题 | 1. **编辑器打开后、提交前发生并发保存的行为**：同一条笔记在编辑态打开后、点击 `Update` 前被另一会话保存修改时，前端 `GetMemo + buildUpdateMask` 与后端 `ExpectedMemoContent` 在真实交互中的覆盖或冲突表现。<br>2. **编辑保存失败时的附件恢复交互**：网络断开或服务端返回错误时，`keepUploadedFiles()` 对已上传附件的恢复交互表现。 | [memoService.ts#L112-L123](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/services/memoService.ts#L112-L123)、[memo_service.go#L287-L303](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L287-L303)、[memo_attachment_service.go#L228-L243](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_attachment_service.go#L228-L243)、[sqlite/memo_attachment.go#L67-L84](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo_attachment.go#L67-L84)、[useMemoSave.ts#L73-L84](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/hooks/useMemoSave.ts#L73-L84) | 后续可补充双会话并发保存实测与断网/错误注入实测（纯空格富文本载荷 `&#32; &#32;\n` 及源码模式对照已完成核实）。 |

## 八、互审与交付记录

| 互审人 | 日期 | 发现的问题 | 负责人修正结果 | 是否通过 |
| --- | --- | --- | --- | --- |
| 吴政泓 | 2026-11-24 | 独立复测通过新建、编辑、刷新及取消。需补入纯空格请求的实际正文，收窄并发保护说明，并拆分第 4.2 节源码链接。 | 2026-11-25 已按全部三项意见完成修订：1）第三、五、六、七节已补入纯空格实测载荷 `&#32; &#32;\n` 及源码模式对照，删除推测与旧待核实项，并在维护候选验收条件中覆盖该实体形式；2）第四、五、七节已将 `ExpectedMemoContent` 并发保护范围收窄至 `UpdateMemo` 服务端读取至 SQLite 事务校验之间，并将「编辑器打开后、提交前发生其他保存」列为待验证项；3）第 4.2 节已为 `CreateMemo`（`L25-L83`）与 `applyMemoUpdate`（`L191-L234`）分别拆分并补齐准确固定链接。 | 通过 |

### 吴政泓互审意见

在 Windows、SQLite 的独立实例上用 Memos `26.11.0` 复测。新建后编辑再刷新，始终读取到同一个 `name` 和更新后的正文。更新请求掩码包含 `content` 和 `update_time`。无改动点击 Update 仅发出 `GetMemo`，取消编辑未发送更新请求，空正文未发送创建请求。

1. **第三、五、六、七节的纯空格证据。** 在富文本模式连续按三次空格再按 Ctrl+Enter，`CreateMemo` 返回 200。解码后的 `Memo.content` 为 `&#32; &#32;\n`，其中 `\n` 表示末尾换行。源码模式下同样输入三个空格，Save 保持禁用。请用实测的序列化值更新「推测」及待核实项，并在维护候选的验收条件中覆盖这种实体形式。 [前端保存校验](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/services/validationService.ts#L12-L21)
2. **第五、七节的并发保护。** `ExpectedMemoContent` 来自本次 `UpdateMemo` 处理时服务端读到的正文。SQLite 在事务中与当前数据库正文比对，保护范围限于服务端读取与事务校验之间。请据此收窄「防止并发覆盖」的表述。编辑器打开后、提交前发生其他保存的情况，可列为待验证。 [服务端读取](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L287-L303) · [构造事务输入](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_attachment_service.go#L228-L243) · [SQLite 比对](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo_attachment.go#L67-L84)
3. **第 4.2 节的固定链接。** 同一条记录中的 `CreateMemo` 和 `applyMemoUpdate` 目前分别链接到了 `UpdateMemo` 和 `ApplyMemoMutation` 的行段。请为两个函数各自补上准确的定位链接。 [CreateMemo](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L25-L83) · [applyMemoUpdate](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo_attachment.go#L191-L234)

- 与张凯硕核对功能链路和模块名称，记录确认日期。
- 归档文件名按本页英文标题命名（`uc-01-memo-editing.md`），放入 `docs/phase-1`。
- 图片放入 `docs/phase-1/assets`，保留可以对应到本页的文件名（`uc01-*.png`）。
- 完成后在群里发送本人页面链接、待核实事项和交付状态。

## 最终复核记录

| 项目 | 记录 |
| --- | --- |
| 执行人 | Codex 工具辅助复核，按组长委托 |
| 日期 | 2026-11-29 |
| 依据与处理 | 核对新建编辑调用链、五张原图、空白实体边界与两处标注；另复验创建及更新。维护申请采用 MNT-01。 |
| 结论 | 本页第一阶段材料复核完成，作为本次定稿内容 |
| 验证边界 | 原始实测、源码推导与新增隔离实例结果分别保留，扩展测试范围见最终复核记录 |

[最终复核与补测明细](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/final-review.md)
