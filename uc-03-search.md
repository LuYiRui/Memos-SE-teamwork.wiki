# UC-03 关键词与日期检索
| 项目 | 内容 |
| --- | --- |
| 负责人 | 宋佳辉 |
| 互审人 | 宗锌城 |
| 阅读与运行基线 | 26.11.0 |
| 完整源码提交号 | `b40d8a7b573774c52b022c8d6537d6baf2129dc0` |
| 本人运行环境 | Windows 11，Docker Desktop 29.9.3，镜像 `ghcr.io/usememos/memos:26.11.0`（容器 `memos-course`），本地监听 `http://127.0.0.1:5230`，SQLite（schemaVersion 26.10.1，Access mode: private），浏览器时区 Asia/Shanghai（UTC+8） |
| 当前状态 | 操作记录、调用链与两处标注已整合，2026-11-29 完成工具辅助最终复核 |
| 组内收尾日期 | 2026-11-29 |
| 最后更新日期 | 2026-11-28 |
## 一、本页任务清单
- [x] 准备两条关键词样本（一条含 `SESEARCHALPHA`），正文互不相同，并记录创建时间与界面显示时间。
- [x] 关键词命中共抓 Network，记录请求名、搜索条件与展示结果；补充全小写与含 `%` 两个边界。
- [x] 搜 `SESEARCHNONE` 截取空结果，并记录清空筛选后是否重新发起 `ListMemos`。
- [x] 日期筛选覆盖有样本日、无样本日与跨时区（`America/Los_Angeles`）三种口径，写清创建时间、更新时间与界面日期。
- [x] 组合关键词与日期条件，确认两者为 `&&` 关系，交集与预期一致。
- [x] 串联界面入口、前端条件构造、`ListMemos`、服务端校验与存储层排序，形成四段链路。
- [x] 完成 `ANN-UC03-01` 要塞与 `ANN-UC03-02` 雷区两条真实代码标注，均附原始行范围与固定链接。
- [x] 提交两条质量观察与维护候选，填写阅读收获与待核实问题。
- [ ] 由组员宗锌城完成审核并把结论填入第八节。
## 二、功能与需求还原
本页关注的用户目标为：用一个词或一个日期把时间线缩小到目标笔记，并且能分清「条件没命中」与「本来就没有数据」这两种空。以下各项由负责人依据实际操作与源码补齐。
| 项目 | 当前版本的实际行为 |
| --- | --- |
| 目标用户与角色 | 已登录的笔记作者（`row_status = NORMAL`）。检索结果只包含当前用户有权查看的笔记：自己的私有笔记、他人公开或受保护笔记（视实例访客设置）、本人所属空间内的空间笔记。未登录时按实例是否允许公开访问决定放行或返回 `Unauthenticated`。 |
| 业务目的 | 笔记数量增长后，按正文关键词、按创建/更新日期或两者组合快速定位目标笔记，避免逐页翻时间线；同时用统一的空状态提示告诉用户「当前条件没有匹配」，而不是让用户怀疑数据丢失。 |
| 操作入口 | 1. **文字检索**：侧栏或顶部的快速搜索（`QuickFindDialog`，占位文本模式下输入关键词回车，筛选条出现关键词 chip）。<br>2. **表达式检索**：同一对话框切到「表达式」页签，输入 CEL 片段（如 `created_ts >= timestamp("2026-11-12T00:00:00+08:00")`）。<br>3. **日期筛选**：筛选条上的日历入口，或直接访问 `?filter=displayTime:2026-11-12`，或在统计视图点某个日期（唯一图形化入口）。<br>4. **组合检索**：先加关键词再叠加日期条件，或在表达式页签一次写完整条件。 |
| 前置条件 | 1. 实例容器 `memos-course` 处于 `Up`，网页可登录，接口可访问。<br>2. 浏览器未修改时区（本页实测均为 Asia/Shanghai；跨时区场景例外，见第三节场景五）。<br>3. 实例内存在可命中的样本笔记；本页使用同一账号 `dog` 名下的 4 条 11-12 创建的私有笔记。 |
| 输入 | 关键词文本（可含空格、中文、`%`、`_`、`\`、引号）；日期（界面上的本地日历日，或 `timestamp("RFC3339")` / epoch 秒字面量）；CEL 表达式片段；分页参数 `page_size`（默认 50、上限 1000）与 `page_token`；排序字段 `order_by`（默认 `create_time` 倒序）。 |
| 主要操作流程 | 1. **输入**：用户在 `QuickFindDialog` 输入关键词或表达式，`buildSearchFilters` 产出 `MemoFilter[]`（文字模式 → `contentSearch`，表达式模式 → `celSearch` 原样）。<br>2. **前端构造**：`buildMemoFilter` 把筛选项拼成 CEL：关键词 → `content.contains("值")`，标签 → `tag in ["值"]`，日期 → `created_ts >= timestamp(...) && created_ts < timestamp(...)`，多项之间用 `&&` 组合，同时保留 `creator`/`visibility` 条件，并写入地址栏 `?filter=`。<br>3. **请求**：`useInfiniteMemos` 通过 Connect-RPC 发出 `POST /memos.api.MemoService/ListMemos`（二进制 protobuf，`content-type: application/proto`）。<br>4. **服务端**：`APIService.ListMemos` 先 `validateMemoFilterForUser`（编译 + 渲染校验，非法即 `InvalidArgument`），再把 filter 追加进 `store.FindMemo`，调用 `s.Store.ListMemos`。<br>5. **存储层**：`filter.AppendConditions` 把 CEL 渲染成方言 SQL 片段与参数数组，拼进 `WHERE`，再叠加可见性谓词、排除评论、按 `created_ts` 倒序并取 `limit+1` 判断是否有下一页。<br>6. **返回**：服务端批量补齐 reactions/attachments/creators 后返回 `{memos, nextPageToken}`，前端渲染列表、关键词高亮与筛选 chip；无命中时渲染空状态。 |
| 输出与成功后的状态 | 命中时返回 `200` 与 `memos` 数组（按 `created_ts` 倒序），界面渲染卡片并在关键词处高亮；翻页时返回非空 `nextPageToken`，滚动到底继续请求下一页。无命中时返回 `200` + `{"memos":[],"nextPageToken":""}`，界面显示 `No matching memos · Clear filters`。清空筛选后前端重新发起一次不带检索条件的 `ListMemos`，列表恢复为 4 条。 |
| 权限、异常和使用边界 | 1. **未登录**：`GET /api/memos` 返回 `401` `{"code":16,"message":"authentication required"}`。<br>2. **表达式非法**：返回 `400` `{"code":3,"message":"invalid filter: failed to compile filter: ..."}`，例如缺右括号时报 `missing ')' at '<EOF>'`；界面提示错误而不是返回空列表。<br>3. **大小写**：关键词等值匹配大小写不敏感（`sesearchalpha` 命中 `SESEARCHALPHA`），与标签的二进制比较不同。<br>4. **元字符**：`%`、`_`、`\` 按字面匹配，不做通配符解释。<br>5. **日期口径**：界面按浏览器本地日历日换算成 epoch 秒，比较为左闭右开 `[startTs, endTs)`；CEL 访问器（`getDate()` 等）按 UTC 取字段，与本地日历日不一致，属已知雷区。<br>6. **分页**：默认 50、上限 1000，超过上限按 1000 处理。<br>7. **可见性**：检索条件与访问谓词在 SQL 中 `AND` 组合，他人私有笔记不会出现在结果里，直接按 ID 读取返回 `403 permission denied`。 |
| 与其他功能或模块的关系 | 与 UC-02 标签分类共用同一个 `ListMemos` 与 CEL→SQL 机制，机制描述只在本页展开，遇到标签问题时引用本页即可；与 UC-04 附件上传的关系在于 `ListMemos` 返回后统一批量补齐附件信息，而不是逐条查询；与 UC-05 可见性分享的关系在于 `sqliteMemoAccessPredicate` 生成的访问谓词与本页检索条件同级 `AND`。此外依赖认证会话（`AuthContext`）、Connect 传输层、过滤器引擎（`filter` 包）与 SQLite 存储层。 |
## 三、实际操作与证据
测试账号：`dog`（实例内唯一用户，Role: `ADMIN`，本次按普通用户视角操作，浏览范围为本人的时间线）；实例地址与版本：`http://127.0.0.1:5230`（Memos `26.11.0`）；样本与测试日期：`2026-11-12`。
**样本数据**（同一账号、可见性均为 `PRIVATE`）
| 编号 | 笔记标识 | 正文 | 创建时间（本地） | 更新时间（本地） |
| --- | --- | --- | --- | --- |
| A | `memos/eb4sCSUW52mef77QNzeG48` | SESEARCHALPHA 关键词命中样本，用于 UC-03 检索验收，这是我等待一生的巨浪啊 | 14:52:37 | 同创建 |
| B | `memos/5AJGpqd5GBMpH424QEt6NE` | SESEARCH BETA，电脑连接手机哦哦哦 | 14:53:28 | 同创建 |
| C | `memos/nUHYXR2X4tbyH6vQC7gZpn` | 普通笔记哈哈哈哈，这是我等待的东西啊 | 14:53:49 | 同创建 |
| D | `memos/V67UyMTzxZQAPdRjriECNn` | sesearchalpha这是什么啊 哈哈哈哈 | 14:54:16 | 14:57:04 |
> 协议说明：Memos `26.11.0` 前端与服务端之间通过 Connect-RPC over HTTP `POST` 通信（`content-type: application/proto`，二进制载荷），浏览器 Network 面板里 `ListMemos` 的请求体不可直接阅读，需借助页面筛选 chip、地址栏条件或 `GET /api/memos?filter=...` 文本接口取证。以下记录同时使用了网络监控、界面结果与 REST 交叉验证三种来源。
| 场景 | 操作提示 | 预期结果及依据 | 实际结果 | 证据 |
| --- | --- | --- | --- | --- |
| 关键词命中 | F12 → Network 勾选 Fetch/XHR 并清空，输入 `SESEARCHALPHA` 回车，只观察新增的 `ListMemos` | 依据 `useMemoFilters` 与 `ListMemos`：应生成 `content.contains("SESEARCHALPHA")` 条件，命中 A、D 两条并高亮关键词，B、C 不命中。 | `ListMemos` 返回 `200`，界面出现 2 条卡片且关键词高亮，筛选条出现关键词 chip。REST 复核 `filter=content.contains("SESEARCHALPHA")` 同为 2 条（A、D）。 | ![关键词命中与 ListMemos 请求](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc03-keyword-hit.png?raw=true) |
| 无结果与清空恢复 | 清空 Network → 搜 `SESEARCHNONE` → 记录结果与请求 → 清除筛选条件再看 Network | 依据 `memo_service.go` 的空结果分支：服务端返回 `200` + 空数组，界面渲染空状态；清除条件后应重新请求并恢复原列表。 | `ListMemos` 返回 `200`、响应 364 B，界面显示 `No matching memos · Clear filters`；清除条件下出现新的 `ListMemos`（794 B），列表恢复 4 条。 | ![无结果](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc03-keyword-none.png?raw=true)　![清空后恢复列表](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc03-clear-restore.png?raw=true) |
| 大小写边界 | 清空 Network → 输入全小写 `sesearchalpha` → 观察条数与高亮 | 依据 `foldedLike`：SQLite 下两侧都过 `memos_unicode_lower()`，应大小写不敏感，结果为 2 条。 | 2 条，A（全大写）与 D（全小写）均命中并高亮。源码依据见第五节 `ANN-UC03-01`。 | ![小写关键词](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc03-lowercase.png?raw=true) |
| 元字符边界 | 输入 `SESEARCHALPHA%` → 观察结果 | 依据 `escapeFilterValue` 与 `escapeLikeLiteral`：`%` 被转义为字面量，应 0 条。 | 0 条，显示空状态。说明前端对输入整体加引号、后端渲染时又做 LIKE 转义，双重处理下通配符不生效。 | ![百分号按字面匹配](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc03-percent.png?raw=true) |
| 日期筛选与跨时区 | 表达式页签输入 `created_ts >= timestamp("2026-11-12T00:00:00+08:00") && created_ts < timestamp("2026-11-13T00:00:00+08:00")`；再换 11-13；然后用 F12 → 传感器把时区改成 `America/Los_Angeles` 并刷新看日历 | 依据 `getLocalDayTimestampRange` 与 `getTimeBasisField`：11-12 应筛出 4 条，11-13 应为空；时区西移后同一批 epoch 秒会落到前一个本地日历日。 | 11-12 → 4 条；11-13 → 0 条（`No matching memos`）；洛杉矶时区下左侧日历高亮 11 号，改回上海恢复 12 号。 | ![11-12 有结果](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc03-date-hit.png?raw=true)　![11-13 空结果](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc03-date-empty.png?raw=true)　![洛杉矶时区为 11 号](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc03-timezone-la.png?raw=true)　![上海时区为 12 号](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc03-timezone-sh.png?raw=true) |
| 条件组合 | 先加关键词 `SESEARCHALPHA`，再叠加 11-12 的日期区间，观察结果与地址栏条件 | 依据 `combineCELFilters`：两个条件以 `&&` 连接，交集应为 A、D 两条。 | 2 条（A、D）。地址栏 `?filter=` 保留了完整组合条件，可直接截图或复制复现。 | 组合条件可由地址栏文本完整呈现，界面结果同场景一、场景五 |
> 补充口径说明：界面选日期时前端把「本地日历日」换算成 epoch 秒区间（`calendar-utils.ts:44`），后端按 `created_ts` 比较（`getTimeBasisField` 默认 `created_ts`，可在视图设置里切到 `updated_ts`）。接口返回的 `createTime` 是 UTC（如 `06:52:37Z`），界面显示的是本地时间（`14:52:37`），两者相差 8 小时——这是本功能最容易记错的一处。
> 图片说明：本页截图随页面保存在 `docs/phase-1/assets/`，文件名以 `uc03-` 开头，与正文引用一一对应。
## 四、功能与代码的对应关系
源码查找线索为 `ListMemos`、`content.contains`、`filter`、`buildMemoFilter`，以下均为在 `26.11.0`（`b40d8a7b573774c52b022c8d6537d6baf2129dc0`）中核对后的真实路径与符号。
| 环节 | 实际文件 | 函数或组件 | 输入与输出 | 与下一环节的关系 | 固定源码链接 |
| --- | --- | --- | --- | --- | --- |
| 界面入口 | `web/src/components/AppSidebar/QuickFindDialog.tsx`<br>`web/src/contexts/MemoFilterContext.tsx`<br>`web/src/components/MemoFilters.tsx` | `buildSearchFilters`<br>`parseFilterQuery` / `stringifyFilters`<br>`MemoFilters`（chip 渲染） | 输入：用户输入的文本或表达式、当前筛选集合。<br>输出：`MemoFilter[]`（`contentSearch` / `celSearch` / `displayTime` 等），并同步到地址栏 `?filter=`。 | 筛选项交给 `buildMemoFilter` 拼成 CEL 文本，作为 `ListMemos` 的 `filter` 字段。 | [QuickFindDialog.tsx#L22-L26](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/AppSidebar/QuickFindDialog.tsx#L22-L26) |
| 请求构造或本地处理 | `web/src/hooks/useMemoFilters.ts`<br>`web/src/lib/calendar-utils.ts`<br>`web/src/hooks/useMemoQueries.ts` | `buildMemoFilter`<br>`getLocalDayTimestampRange` / `getTimeBasisField` / `buildTimestampRangeFilter`<br>`useInfiniteMemos` | 输入：`MemoFilter[]`、`timeBasis`、分页参数。<br>输出：CEL 字符串（含 `content.contains(...)`、`created_ts >= timestamp(...) && created_ts < timestamp(...)`）；日期经本地日历日换算为 epoch 秒；再由 Connect-RPC 客户端发送 `ListMemos`。 | 通过 Connect-RPC 发出 `POST /memos.api.MemoService/ListMemos`，`filter` 以 protobuf 字段传输。 | [useMemoFilters.ts#L31-L89](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoFilters.ts#L31-L89) |
| 服务端处理 | `server/api/memo_service.go`<br>`server/api/filter_access.go` | `APIService.ListMemos`<br>`validateMemoFilterForUser` / `validateFilterSpaceAccess` | 输入：`ListMemosRequest`（`filter`、`order_by`、`page_size`、`page_token`）。<br>输出：校验通过的 filter 追加到 `store.FindMemo.Filters`；非法表达式返回 `InvalidArgument`（`400`，`code=3`）。 | 调用存储层 `s.Store.ListMemos(ctx, memoFind)`；随后批量补齐 reactions/attachments/relations/creators 并转 `apipb.Memo`。 | [memo_service.go#L85-L237](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L85-L237) |
| 存储、查询或返回 | `filter/helpers.go`<br>`filter/render.go`<br>`store/db/sqlite/memo.go`<br>`store/db/sqlite/functions.go` | `AppendConditions`<br>`renderTextMatch` / `foldedLike` / `likePattern` / `escapeLikeLiteral`<br>`(*DB).ListMemos`<br>`ensureUnicodeLowerRegistered` | 输入：filter 文本列表、方言（`DialectSQLite`）。<br>输出：`where[]` 与 `args[]`（参数分离，无字符串拼接）；`memos_unicode_lower(content) LIKE memos_unicode_lower(?) ESCAPE '\'`；叠加可见性谓词、排除评论、`created_ts` 倒序、`limit+1` 分页。 | 返回 `[]*store.Memo` 给服务端组装响应；空集合即 `200` + 空数组。 | [helpers.go#L9-L25](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/helpers.go#L9-L25) · [memo.go#L118-L279](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo.go#L118-L279) |
### 4.1 调用过程说明
1. **输入与筛选项构造（本地处理）**：`QuickFindDialog` 的 `buildSearchFilters` 按当前页签把输入转成筛选项——文字模式按键值切分并生成 `contentSearch`，表达式模式直接生成 `celSearch` 且不做转义。`MemoFilterContext` 负责把筛选项与地址栏 `?filter=` 双向同步，因此同一组条件既能通过点击产生，也能通过 URL 直接复现。
2. **CEL 拼装与日期换算（本地处理）**：`buildMemoFilter` 遍历筛选项，关键词拼成 `content.contains("值")`（`escapeFilterValue` 用 `JSON.stringify` 加引号并转义），日期经 `getLocalDayTimestampRange` 取本地 0 点与次日 0 点、`Math.floor(ms/1000)` 转成 epoch 秒，再由 `buildTimestampRangeFilter` 生成左闭右开区间；所有条件用 `combineCELFilters` 以 `&&` 连接，并附带 `creator` 与 `visibility` 条件。
3. **请求发送与服务端校验（前后端交互）**：`useInfiniteMemos` 发送 `ListMemos`；服务端 `APIService.ListMemos` 先设置 `ExcludeComments: true` 与访问范围，再对非空 `filter` 调用 `validateMemoFilterForUser`——内部用过滤器引擎 `Compile` + 按方言 `Render` 做语法与字段校验，失败直接返回 `InvalidArgument`，因此非法表达式不会静默变成空结果。
4. **条件落地为 SQL 与返回（服务端 + 存储）**：`(*DB).ListMemos` 用 `filter.AppendConditions` 生成 `where` 片段与参数，再追加 `sqliteMemoAccessPredicate` 可见性谓词与排除评论条件，按 `pinned`、`created_ts`、`id` 排序并取 `limit+1`；命中为空时不报错，返回空数组与 `nextPageToken`，由前端渲染空状态。
### 4.2 源码链接记录
- `web/src/components/AppSidebar/QuickFindDialog.tsx` — `buildSearchFilters`（`L22-L26`）、`buildQuickFindFilters`（`L28-L37`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/AppSidebar/QuickFindDialog.tsx#L22-L37
- `web/src/contexts/MemoFilterContext.tsx` — `parseFilterQuery`（`L26-L41`）、`stringifyFilters`（`L43-L47`）、与 URL 同步逻辑（`L84-L100`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/contexts/MemoFilterContext.tsx#L26-L47
- `web/src/hooks/useMemoFilters.ts` — `buildMemoFilter`（`L31-L89`），其中 `contentSearch`（`L53-L54`）、`celSearch`（`L55-L56`）、`tagSearch`（`L57-L58`）、`displayTime`（`L75-L79`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoFilters.ts#L31-L89
- `web/src/lib/calendar-utils.ts` — `getLocalDayTimestampRange`（`L44-L58`）、`getTimeBasisField`（`L60-L62`）、`buildTimestampRangeFilter`（`L64-L72`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/lib/calendar-utils.ts#L44-L72
- `web/src/hooks/useMemoQueries.ts` — `useInfiniteMemos`（`L250-L270`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoQueries.ts#L250-L270
- `server/api/memo_service.go` — `APIService.ListMemos`（`L85-L237`），`filter` 校验与追加（`L123-L127`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L85-L237
- `server/api/filter_access.go` — `validateMemoFilterForUser`（`L15-L21`）、`validateFilterSpaceAccess`（`L31-L62`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/filter_access.go#L15-L62
- `filter/helpers.go` — `AppendConditions`（`L9-L25`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/helpers.go#L9-L25
- `filter/render.go` — `renderTextMatch`（`L550-L558`）、`foldedLike`（`L580-L593`）、`likePattern`（`L595-L607`）、`escapeLikeLiteral`（`L609-L611`）、`timestampAccessorExpr`（`L285-L310`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L580-L611
- `store/db/sqlite/memo.go` — `(*DB).ListMemos`（`L118-L279`），`AppendConditions` 调用（`L125`），可见性谓词（`L177`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo.go#L118-L279
- `store/db/sqlite/functions.go` — `ensureUnicodeLowerRegistered`（`L25-L40`），注册 `memos_unicode_lower`（`L32`）：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/functions.go#L25-L40
- `store/migration/sqlite/LATEST.sql` — `memo` 表建表语句（`L55` 起），索引仅 `idx_memo_creator_id` 与 `idx_memo_space_id`：https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/migration/sqlite/LATEST.sql#L55
**链路配图**（按实际请求顺序绘制：用户 → 界面 → 前端拼装 → 服务端 → 过滤器 → 存储）
- 关键词检索：![关键词检索顺序图](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc03-seq-keyword.png?raw=true)
- 日期筛选：![日期筛选顺序图](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc03-seq-date.png?raw=true)
- 用例图：![用例图](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/system-usecases.png?raw=true)
- 概念类图（交架构负责人张凯硕合并）：![概念类图](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/system-concepts.png?raw=true)
## 五、代码标注
### ANN-UC03-01 要塞
| 项目 | 内容 |
| --- | --- |
| 原文件与函数 | `filter/render.go` — `(*renderer).foldedLike`；对照 `store/db/sqlite/functions.go` — `ensureUnicodeLowerRegistered` |
| 完整提交号与原始行范围 | `b40d8a7b573774c52b022c8d6537d6baf2129dc0`，`render.go:L580-L593`、`functions.go:L25-L40` |
| 固定源码链接 | [render.go#L580-L593](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L580-L593) · [functions.go#L25-L40](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/functions.go#L25-L40) |
| 关键实现解决的问题 | 关键词检索的「大小写不敏感」并不是 SQLite 自带能力：SQLite 原生 `LIKE` 只对 ASCII 做折叠，中文与全角字符不会正确折叠。本函数按方言选择比较方式——SQLite 下两侧都套 `memos_unicode_lower()`（由 `ensureUnicodeLowerRegistered` 注册的自定义标量函数），并显式 `ESCAPE '\'`，因为 SQLite 没有默认的 LIKE 转义字符；Postgres 用 `ILIKE`；MySQL 依赖默认大小写不敏感排序规则。同时 `likePattern`（`L595-L607`）负责把关键词包成 `%值%`，`escapeLikeLiteral`（`L609-L611`）转义 `\`、`%`、`_`，保证用户输入的通配符按字面匹配。 |
| 与本功能的关系 | 是 UC-03「关键词检索」命中判定的核心：决定了 `sesearchalpha` 能否命中 `SESEARCHALPHA`（第三节场景三）、`%` 是否被当通配符（场景四），也是关键词检索无法走普通索引、只能全表扫描的直接原因（见第六节候选一）。 |
```go
// [要塞] 关键词检索的"大小写不敏感"不是 SQLite 自带能力，而是本函数按方言选择了比较方式：
// SQLite 下两侧都过 memos_unicode_lower()（自定义标量函数），并用 ESCAPE 指定转义符。
// 这段真实代码支撑的业务行为：输入 sesearchalpha 也能命中正文中的 SESEARCHALPHA（第三节场景三）。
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
### ANN-UC03-02 雷区
| 项目 | 内容 |
| --- | --- |
| 原文件与函数 | `filter/render.go` — `(*renderer).timestampAccessorExpr`；对照 `web/src/lib/calendar-utils.ts` — `getLocalDayTimestampRange` |
| 完整提交号与原始行范围 | `b40d8a7b573774c52b022c8d6537d6baf2129dc0`，`render.go:L285-L310`、`calendar-utils.ts:L44-L58` |
| 固定源码链接 | [render.go#L285-L310](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L285-L310) · [calendar-utils.ts#L44-L58](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/lib/calendar-utils.ts#L44-L58) |
| 边界或风险点 | **源码边界（部分实测）**：日期访问器在 SQLite 上生成 `CAST(strftime('%s', col, 'unixepoch') AS INTEGER)` 后按 offset 调整，在 Postgres 上显式 `AT TIME ZONE 'UTC'`，即**按 UTC 取字段分量**；而界面日期筛选走的是「浏览器本地日历日 → 本地 0 点 epoch 秒」的区间比较。同一批笔记，`created_ts.getDate()` 与界面选日期会落到不同日期桶，且不报错、只静默返回不同集合。界面实现见 `getLocalDayTimestampRange` 与 `buildTimestampRangeFilter`（左闭右开）。 |
| 触发条件与影响 | 用户手写 `created_ts.getDate()`、`getHours()` 一类表达式，且样本创建时间落在东八区 00:00–07:59（UTC 日期比本地早一天）时，日期判断会整体偏一天；跨时区（如把浏览器时区改为 `America/Los_Angeles`）时，同一批 epoch 秒也会落到不同的本地日历日。当前 4 条样本创建于本地 14:5x（UTC 06:5x），**未触发跨日**，因此这部分标注为待核实。 |
| 已有保护或约束 | 界面的日期筛选不依赖访问器，而是显式换算成本地日区间并写成 `>= && <`，因此普通用户点日历不受影响；受影响的是表达式模式下使用访问器的写法，文档与界面均未提示该口径差异。 |
| 验证状态 | 部分实测：已实测「时区改为 `America/Los_Angeles` 后同一批笔记的日历日为 11 号」（第三节场景五，`uc03-timezone-la.png`）；凌晨 00:00–07:59 样本的跨日表现待构造样本后补测。 |
```go
// [雷区] 提取按 UTC 进行：SQLite 用 strftime(..., 'unixepoch') 取时间后再按 offset 调整，
// Postgres 显式 AT TIME ZONE 'UTC'。因此 getDate()/getHours() 得到的是 UTC 分量，
// 与界面上"本地某一天"不是同一个概念。要按本地日历日筛，必须像界面那样用 epoch 区间写法。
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
## 六、质量观察与维护候选
**候选一：关键词检索的大数据量性能评估**
| 项目 | 内容 |
| --- | --- |
| 候选名称 | 为 `content` 关键词检索引入索引或全文检索（FTS5 / ngram） |
| 当前行为与证据 | 界面搜索生成的 `content.contains("值")` 被渲染为 `memos_unicode_lower(content) LIKE memos_unicode_lower(?) ESCAPE '\'`（`filter/render.go:580-593`），`content` 列无索引（`LATEST.sql:55` 起的建表语句仅有 `idx_memo_creator_id`、`idx_memo_space_id`）。实测 64 条数据检索耗时 4–6 ms。 |
| 观察类型 | 性能 / 可扩展性 |
| 影响用户与发生条件 | 长期积累大量笔记的用户可能受影响。当前仅有 64 条数据下 4–6 ms 的记录，尚无大数据量压测或查询计划，不能据此确认性能瓶颈或线性退化。扫描范围还受作者条件、索引、排序、LIMIT 与命中分布影响。 |
| 期望维护后的具体行为 | 先以查询计划及大数据量实验确认瓶颈，再评估索引或检索方案。FTS5 的词项匹配与现有子串匹配存在语义差异，方案需验证兼容性。目标保留：包含匹配、Unicode 大小写不敏感、`%`/`_`/`\` 按字面、与他人不可见笔记的访问谓词仍然 `AND` 生效。 |
| 输入、操作、输出和异常边界 | 输入：任意关键词（含中文、空格、引号、通配符字符）。输出：与改造前完全一致的笔记集合与排序。异常边界：索引与正文不一致时需回填/重建迁移；空关键词不应触发检索。 |
| 预计涉及模块 | `filter/render.go`、`store/db/sqlite/memo.go`、`store/migration/sqlite/`（新增迁移与索引）、可能的 `store/memo.go` 查询构造。 |
| 完成后的检查条件 | 1）同一批查询在改动前后返回集合与顺序完全一致；2）1 万条数据下检索 P95 明显下降；3）`%`、`_`、`\`、中文与全角字符的命中结果不变；4）访问谓词仍生效（他人私有笔记不可见）。 |
| 实现成本、兼容性或数据影响 | 中：需要新增迁移、回填历史数据，并处理中文分词策略（FTS5 默认分词对中文不理想，需 ngram 或 trigram）；对现有表结构改动较大但可灰度。 |
| 当前状态 | 待组内评审 |
**候选二：日期访问器与界面日期口径不一致**
| 项目 | 内容 |
| --- | --- |
| 候选名称 | 统一日期语义：为访问器提供时区参数，或在界面与文档中明示「按 UTC 取日」 |
| 当前行为与证据 | `timestampAccessorExpr`（`filter/render.go:285-310`）在 SQLite/Postgres 上按 UTC 提取分量；界面日期筛选按本地日历日换算区间（`calendar-utils.ts:44-58`）。两者对同一批数据可落在不同日期桶，且不报错。 |
| 观察类型 | 易用性 / 一致性 |
| 影响用户与发生条件 | 使用表达式模式手写日期条件的高级用户；东八区凌晨创建的笔记、或把浏览器时区切到其他时区时触发。 |
| 期望维护后的具体行为 | 访问器支持显式时区（如 `created_ts.getDate("Asia/Shanghai")`），或在表达式帮助与界面提示中明确「访问器按 UTC 取日，按本地日期请用区间写法」。 |
| 输入、操作、输出和异常边界 | 输入：带访问器的日期表达式与带 `+08:00` 偏移的区间表达式。输出：两种写法在说明清晰后应可预期；若实现时区参数，则同一笔记在两种写法下结果一致。异常边界：非法时区应返回明确错误，而不是静默按 UTC 处理。 |
| 预计涉及模块 | `filter/render.go`（访问器渲染）、`filter/parser.go`（参数解析）、前端日期筛选文案与帮助文档。 |
| 完成后的检查条件 | 1）东八区 00:30 创建的样本，`getDate()` 与区间写法结果的差异被告知或被消除；2）跨时区切换到 `America/Los_Angeles` 后行为符合文档描述；3）错误时区返回 `InvalidArgument` 而非静默结果。 |
| 实现成本、兼容性或数据影响 | 低（仅文档与提示）至中（改渲染器与解析器，需兼容旧表达式）；不涉及数据迁移。 |
| 当前状态 | 待组内评审 |
> 以上两条仅作为维护候选，编号待组内评审通过后由组长统一编 `MNT` 号。
## 七、阅读收获与待核实问题
| 类型 | 具体内容 | 依据或已查到的位置 | 下一步 |
| --- | --- | --- | --- |
| 阅读收获 | 1. **一次检索被拆成四段职责**：前端只负责把用户意图写成 CEL 文本，服务端只负责校验与转交，过滤器负责编译成方言 SQL 并分离参数，存储层负责可见性与排序。排错时先判断问题落在哪一段，比从界面往下猜快得多。<br>2. **「空结果」是正常返回值，不是异常**：`ListMemos` 命中为空时返回 `200` + 空数组，异常只出现在表达式非法（`400`、`code=3`）时。这决定了界面怎么提示、截图怎么取证。<br>3. **大小写不敏感来自自定义函数**：SQLite 的 `LIKE` 只折叠 ASCII，中文与全角依赖 `memos_unicode_lower`。这类「以为框架自带、其实自己实现」的点最容易漏读。 | `server/api/memo_service.go:85-237`、`filter/render.go:580-593`、`store/db/sqlite/functions.go:25-40`、`web/src/hooks/useMemoFilters.ts:31-89` | 后续维护任务中沿用「先定位阶段、再读该阶段实现」的排查顺序，并把 CEL→SQL 的方言差异写成检查项。 |
| 待核实问题 | 1. **地址栏 `?filter=displayTime:2026-11-12` 是否与点日历完全等价**：`parseFilterQuery` 会把 URL 还原成筛选项，但本页未在本实例上亲自复做一次并截图。<br>2. **凌晨样本的跨日表现**：需要一条东八区 00:00–07:59 创建的笔记，才能实测 `getDate()` 与区间写法的差异。<br>3. **大数据量下的检索耗时**：当前仅 64 条数据实测 4–6 ms，缺少上万条数据的压测。<br>4. **MySQL / Postgres 方言的实际表现**：源码按方言分支实现，但本组只在 SQLite 上运行验证。 | `web/src/contexts/MemoFilterContext.tsx:26-47`、`filter/render.go:285-310`、`filter/render.go:580-611`、`store/db/sqlite/memo.go:118-279` | 1）用地址栏入口复做并截图；2）构造一条凌晨样本补测；3）用脚本批量造 1 万条后压测；4）如条件允许，在容器中切换数据库驱动验证方言分支。 |
## 八、互审与交付记录
| 互审人 | 日期 | 发现的问题 | 负责人修正结果 | 是否通过 |
| --- | --- | --- | --- | --- |
| 工具辅助最终复核 | 2026-11-29 | 图示引用与性能结论修正 | 已修正并整合 | 完成 |
### 宗锌城审核意见
原分配互审未留记录，本次由工具辅助最终复核覆盖，详见文末。
- 与张凯硕核对功能链路与模块名称（`ListMemos`、`filter` 包、`store/db/sqlite`），记录确认日期。
- 归档文件名按本页英文标题命名（`uc-03-search.md`），放入 `docs/phase-1`。
- 图片放入 `docs/phase-1/assets`，保留可对应到本页的文件名（`uc03-*.png`）。
- 完成后在群里发送本人页面链接、待核实事项和交付状态。
---
### 附：图表源码（供修改后重新导出，不参与正文编号）
本页两张顺序图已归档。系统用例与概念图采用张凯硕整理的 system-usecases.png、system-concepts.png，相应 Graphviz 源码为同名 .dot 文件。原文提及的 uc03-usecase.png、uc03-class.png 和 uc-03-diagrams.md 未在本次快照找到，已将引用改到实际存在的系统图。

## 最终复核记录

| 项目 | 记录 |
| --- | --- |
| 执行人 | Codex 工具辅助复核，按组长委托 |
| 日期 | 2026-11-29 |
| 依据与处理 | 核对关键词与日期筛选源码、原图及顺序图。修正缺失图引用，移除由 64 条样本外推线性性能瓶颈的结论；另复验大小写关键词检索。 |
| 结论 | 本页第一阶段材料复核完成，作为本次定稿内容 |
| 验证边界 | 原始实测、源码推导与新增隔离实例结果分别保留，扩展测试范围见最终复核记录 |

[最终复核与补测明细](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/final-review.md)
