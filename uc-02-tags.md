# UC-02 标签分类

| 项目 | 内容 |
| --- | --- |
| 负责人 | 吴政泓 |
| 互审人 | 宋佳辉 |
| 阅读与运行基线 | Memos `26.11.0`，[官方发布页](https://github.com/usememos/memos/releases/tag/26.11.0) |
| 完整源码提交号 | [`b40d8a7b573774c52b022c8d6537d6baf2129dc0`](https://github.com/usememos/memos/commit/b40d8a7b573774c52b022c8d6537d6baf2129dc0) |
| 本次运行环境 | Windows x64（24H2），Chrome 157.0.8103.80，Memos 官方 Windows 发行版，SQLite，私有实例 |
| 当前状态 | 已按互审意见修订，复测通过 |
| 组内收尾日期 | 2026-11-29 |
| 最后更新日期 | 2026-11-28（UTC+8） |

原始证据采集于 Windows 发行版 `memos.exe`（`127.0.0.1:15233`），大小写补测使用独立的 Windows 实例（`127.0.0.1:15235`）。组内 Docker 容器 `memos-course`（`127.0.0.1:5230`）与本页均采用 Memos `26.11.0`（`b40d8a7`）和 SQLite。两种启动方式使用相同的标签识别与筛选源码。本页的运行证据均来自 Windows 实例。 [组内 Docker 环境记录](https://github.com/LuYiRui/Memos-SE-teamwork/wiki/uc-03-search)

## 一、本页任务清单

- [x] 准备 `#se`、`#se/backend`、`#se-next`、无标签和行内代码测试数据。
- [x] 保存测试笔记，核对标签识别、界面筛选及请求结果。
- [x] 将 `#se` 改为 `#course`，刷新后复核标签与命中集合。
- [x] 验证行内代码中的 `#se`，保留对照证据。
- [x] 还原功能与需求，定位界面、请求、服务端、存储及响应。
- [x] 完成要塞和雷区代码标注，提交质量观察、维护候选及阅读收获。
- [ ] 由宋佳辉互审，负责人按意见修正。与张凯硕核对模块名称后，由负责人向组长提交页面链接和状态。

## 二、功能与需求还原

| 项目 | 26.11.0 的实际行为 |
| --- | --- |
| 目标用户与角色 | 需要组织和查找笔记的用户。登录后可在自己有写入权限的笔记中录入标签，通过标签查找当前页面和访问范围内的笔记。 |
| 业务目的 | 把散落在时间线中的笔记按主题关联起来，支持以 `/` 组织子主题。 |
| 操作入口 | 首页笔记编辑器、笔记的更多菜单 → 编辑、侧栏 Tags、渲染后的正文标签。 |
| 前置条件 | 实例已启动并完成初始化。创建或编辑需要有效账号和写权限。侧栏有可见标签数据时显示 Tags。 |
| 输入 | 笔记 Markdown 正文，例如 `#se`、`#se/backend` 和 `#se-next`。标签筛选使用所选标签的完整值。 |
| 主要操作流程 | 在正文写入标签 → 保存 → 点侧栏或正文标签 → 查看列表。编辑正文并保存后可清除筛选或选中新标签。 |
| 输出与成功后的状态 | 正文显示可点击标签。侧栏显示计数。列表按派生标签成员资格筛选。`#se/backend` 贡献 `se` 和 `se/backend` 两个值。更新正文后服务端重算标签。 |
| 权限、异常和使用边界 | `ListMemos` 先应用访问范围，归档单独处理。`UpdateMemo` 检查笔记写权限和内容约束。行内代码中的井号保留为代码文本。`se` 与 `se-next` 按完整值区分。 |
| 与其他功能或模块的关系 | 编辑器录入正文，Markdown 服务解析标签及派生属性。笔记列表、标签统计、可见性和归档共同决定显示范围。正文搜索使用独立的 `content.contains(...)` 条件。 |

行为依据见 [`buildMemoFilter`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoFilters.ts#L31-L90)、[`ListMemos`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L85-L148)、[`UpdateMemo`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L287-L321) 和 [`ExtractAll`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/markdown/markdown.go#L426-L513)。

## 三、实际操作与证据

2026-11-21（UTC+8）在 `http://127.0.0.1:15233` 的空白 SQLite 实例中验证。测试账号 `uc02review` 是初始化时创建的实例管理员，五条笔记均为 `PRIVATE`。使用 Playwright 操作 Chrome 中的实际页面并记录 Connect 请求。先按源码写出预期，再执行下表操作。

本地启动方式（PowerShell，使用解压出的 `memos.exe`）

```powershell
New-Item -ItemType Directory -Force .\uc02-data
.\memos.exe --addr 127.0.0.1 --port 15233 --data .\uc02-data --config-apply off
```

打开页面、创建首个账号并跳过欢迎引导。首页编辑器从「Add → Markdown mode」进入源码输入模式，再依次创建下列笔记。发行包 SHA-256 已与 GitHub 发布资产校验值核对。 [官方资产与校验值](https://github.com/usememos/memos/releases/expanded_assets/26.11.0)

### 测试数据

| 编号 | 保存时输入的完整正文 | 预期派生标签 |
| --- | --- | --- |
| A | `UC02-A #se` | `se` |
| B | `UC02-B #se/backend` | `se`、`se/backend` |
| C | `UC02-C #se-next` | `se-next` |
| D | `UC02-D se plain` | 空 |
| E | ``UC02-E `#se` `` | 空，Markdown 属性 `hasCode` 为真 |

### 验证记录

| 场景 | 操作 | 预期结果与依据 | 实际结果 | 证据 |
| --- | --- | --- | --- | --- |
| 标签识别 | 逐条保存 A–E，查看正文及侧栏 | A、B、C 正文各显示一个可点击标签。侧栏 `se=2`、`se/backend=1`、`se-next=1`。依据 [`ExtractAll`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/markdown/markdown.go#L426-L449) 和 [`appendTagHierarchy`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/markdown/markdown.go#L156-L165)。 | 通过。侧栏计数为 2、1、1。A、B、C 的正文标签可点击，五次 `CreateMemo` 均返回 200，标签数组与预期一致。 | [识别界面](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc02-recognition.png) · [请求记录](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc02-requests.json) |
| 标签筛选 | 分别点击侧栏 `se`、`se/backend`、`se-next` | 命中集合依次为 `{A,B}`、`{B}`、`{C}`。依据 [`buildMemoFilter`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoFilters.ts#L52-L58) 和 [`renderJSONListContains`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L514-L516)。 | 通过。浏览器可见集合与 `ListMemos` 回包一致，依次为 `{A,B}`、`{B}`、`{C}`。 | [`se`](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc02-filter-se.png) · [`se/backend`](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc02-filter-backend.png) · [`se-next`](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc02-filter-se-next.png) |
| 修改标签 | 清除筛选，编辑 A 为 `UC02-A #course`，保存并刷新。分别选 `course` 和 `se` | `course` 命中 `{A}`，`se` 仍命中 `{B}`，计数由 2 变成 1。依据 [`UpdateMemo`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L375-L396)。 | 通过。`UpdateMemo` 返回 200，同一笔记 ID 的 `tags` 变为 `["course"]`。刷新后 `course` 命中 `{A}`，`se` 命中 `{B}`，侧栏计数均为 1。 | [`course` 刷新结果](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc02-after-course.png) · [`se` 刷新结果](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc02-after-se.png) · [请求与落库快照](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc02-requests.json) |
| 边界验证 | 查看 D 的普通 `se`、E 的行内代码 `#se`，与 C 的近似标签对照 | D、E 的派生标签为空，C 仅有 `se-next`，三条均不进入 `se` 结果。依据 [`ExtractAll`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/markdown/markdown.go#L442-L486) 和 [`scanTagSegment`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/markdown/parser/tag.go#L97-L168)。 | 通过。D 保留普通文本，E 显示为行内代码。E 回包 `tags: []`、`hasCode: true`。D、E 和 C 均未命中 `se`。 | [对照界面](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc02-recognition.png) · [`se` 命中集合](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc02-filter-se.png) · [请求记录](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc02-requests.json) |

下图为五条笔记保存后的原始浏览器截图。截图编号对应本节测试数据。

![保存五条样本后的时间线与标签统计](https://raw.githubusercontent.com/LuYiRui/Memos-SE-teamwork/main/docs/phase-1/assets/uc02-recognition.png)

请求记录保留实际 POST 路径、HTTP 状态及从 Protobuf 请求与响应解码的相关字段。`ListMemos` 的筛选条件同时带账号范围，例如 `((creator == "users/uc02review")) && ((tag in ["se"]))`。`UpdateMemo` 的 `updateMask` 含 `content`，可按相同资源名对照创建与更新返回。`ListUserStats` 的标签计数与刷新后的界面一致。`sqliteAfterReload` 列出验证结束后只读核对的持久化正文和派生标签。 [浏览器请求与数据库快照](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc02-requests.json)

### 大小写边界补测（2026-11-28）

在独立的 Windows SQLite 测试实例 `127.0.0.1:15235` 中，用 Chrome 和管理员测试账号 `uc02case` 创建两条私有笔记。分别点击侧栏的 `se` 和 `SE`，核对界面与解码后的 Connect 回包。

| 样本 | 正文 | `CreateMemo` 回包的 `tags` |
| --- | --- | --- |
| 小写 | `UC02-CASE-A #se` | `["se"]` |
| 大写 | `UC02-CASE-F #SE` | `["SE"]` |

| 操作 | 预期 | 界面与 `ListMemos` 实测 |
| --- | --- | --- |
| 点击 `se` | 只命中小写样本 | HTTP 200，筛选条件含 `tag in ["se"]`，仅返回 `UC02-CASE-A #se`（`memos/ASEtiND9DTKTuN5cwtbL3n`）。 |
| 点击 `SE` | 只命中大写样本 | HTTP 200，筛选条件含 `tag in ["SE"]`，仅返回 `UC02-CASE-F #SE`（`memos/fPigwKV2utjY3UJYHXZ4WH`）。 |

标签解析保留原有大小写，前端传入所选标签值，SQLite 分支用 `COLLATE BINARY` 比较标签元素。因此 `#SE` 不会进入 `se` 的筛选结果。正文搜索 `content.contains(...)` 使用不区分大小写的 `foldedLike`，适用于正文匹配。 [标签提取](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/markdown/markdown.go#L447-L449) · [前端筛选](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoFilters.ts#L57-L58) · [标签等值比较](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L683-L697) · [正文匹配](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L550-L557) · [大小写折叠](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L578-L596)

## 四、功能与代码的对应关系

| 环节 | 实际文件 | 函数或组件 | 输入与输出 | 与下一环节的关系 | 固定源码链接 |
| --- | --- | --- | --- | --- | --- |
| 界面入口 | `web/src/pages/Home.tsx`、`web/src/components/AppSidebar/TagsSection.tsx`、`web/src/components/MemoEditor/view/useTagNavigation.ts` | `Home`、`TagsSection` 的 `handleTagClick`、`useTagNavigation` | 点击标签得到 `tagSearch` 条件。点同一个标签可清除，点另一个可切换。 | 更新筛选上下文，首页重新计算列表条件。 | [首页](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/pages/Home.tsx#L21-L75) · [侧栏](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/AppSidebar/TagsSection.tsx#L81-L102) · [正文](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/view/useTagNavigation.ts#L11-L30) |
| 请求构造 | `web/src/hooks/useMemoFilters.ts`、`web/src/hooks/useMemoQueries.ts`、`web/src/components/MemoEditor/edit/services/memoService.ts` | `buildMemoFilter`、`useInfiniteMemos`、`memoService.save`、`buildUpdateMask`、`useUpdateMemo` | 标签值变为 `tag in ["se"]`。修改正文时生成含 `content` 的字段掩码和新正文。 | 调用 Connect 的 `ListMemos`、`CreateMemo` 或 `UpdateMemo`。 | [列表条件](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoFilters.ts#L31-L90) · [列表请求](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoQueries.ts#L250-L269) · [保存差异](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/services/memoService.ts#L21-L47) · [保存分流](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/services/memoService.ts#L96-L138) · [更新请求](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoQueries.ts#L326-L388) |
| 服务端处理 | `server/api/memo_service.go`、`core/memopayload/runner.go`、`markdown/markdown.go` | `CreateMemo`、`UpdateMemo`、`ListMemos`、`RebuildMemoPayload`、`ExtractAll` | 正文解析为标签及属性。列表请求产生带访问范围、筛选条件和分页参数的 `FindMemo`。 | 写入 `Content` 和 `Payload`，或把查询条件交给 Store。 | [创建](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L25-L82) · [更新](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L375-L396) · [重建](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/core/memopayload/runner.go#L155-L169) · [查询](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L85-L148) |
| 存储、查询与返回 | `store/db/sqlite/memo.go`、`store/db/sqlite/memo_attachment.go`、`filter/render.go`、`server/api/memo_service_converter.go` | `insertSQLiteMemo`、`applyMemoUpdate`、SQLite `ListMemos`、`renderTagInList`、`renderTagComprehension`、`convertMemoFromStoreWithCreators` | 正文和标签 payload 序列化入库。查询展开 JSON 标签数组并对元素做等值判断。响应由 payload 填充 `Memo.tags`。 | 前端用 `memos` 刷新列表，统计请求更新侧栏计数。 | [新增落库](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo.go#L34-L68) · [更新落库](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo_attachment.go#L191-L233) · [列表查询](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo.go#L118-L133) · [标签 SQL](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L629-L706) · [返回转换](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service_converter.go#L34-L99) |

### 4.1 调用过程说明

**保存链路。** 编辑器提交草稿，`memoService.save` 对比服务器中的原笔记并构造字段掩码。`UpdateMemo` 收到 `content` 后对新正文执行 `RebuildMemoPayload`。Markdown AST 中的合法标签经过层级展开和去重，再随正文写入 SQLite。普通正文编辑经 `applyMemoMutation` 进入事务。落库后服务端返回更新后的笔记，前端更新缓存并刷新列表和统计。 [事务入口](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L448-L486) · [SQLite 事务](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo_attachment.go#L15-L96) · [前端缓存](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoQueries.ts#L326-L388)

**筛选链路。** 点击标签后的选择状态、筛选表达式构造、侧栏统计汇总都在浏览器中完成。命中集合由服务器查询。SQLite 驱动将 CEL 条件编译成 SQL，展开 `payload` 中的标签数组，对元素进行区分大小写的等值比较。B 能进入 `se` 是因为其数组已经包含独立元素 `se`。首页时间线侧栏通过 `ListUserStats` 取得可见笔记的分组计数，`useFilteredMemoStats` 在浏览器合并后交给 `TagsSection`。 [查询入口](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo.go#L118-L131) · [等值判断](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L629-L706) · [服务端统计](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/user_service_stats.go#L56-L194) · [浏览器汇总](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useFilteredMemoStats.ts#L41-L95)

### 4.2 源码链接记录

本页源码链接固定到 `b40d8a7b573774c52b022c8d6537d6baf2129dc0`，标有实际路径、函数名及原始行号。运行基线见文首官方发布页。

## 五、代码标注

### ANN-UC02-01 要塞

| 项目 | 内容 |
| --- | --- |
| 原文件与函数 | `core/memopayload/runner.go` · `RebuildMemoPayload` |
| 完整提交号与原始行范围 | `b40d8a7b573774c52b022c8d6537d6baf2129dc0`，155–169 行 |
| 固定源码链接 | [`RebuildMemoPayload`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/core/memopayload/runner.go#L155-L169) |
| 关键实现解决的问题 | 用同一份 Markdown 解析结果同步生成标签和属性。更新时覆盖旧派生值。 |
| 与本功能的关系 | 修改正文 `#se` 为 `#course` 后，A 的保存结果和后续筛选都基于新标签集合。 |

```go
func RebuildMemoPayload(_ context.Context, memo *store.Memo, markdownService markdown.Service) error {
	// UC-02 标注：输入是已装入新 Markdown 正文的笔记记录。先保证有可写的派生字段容器。
	if memo.Payload == nil {
		memo.Payload = &storepb.MemoPayload{}
	}

	// Use goldmark service to extract all metadata in a single pass (more efficient)
	// UC-02 标注：一次提取标签和 Markdown 属性。解析失败时交给调用者处理。
	data, err := markdownService.ExtractAll([]byte(memo.Content))
	if err != nil {
		return errors.Wrap(err, "failed to extract markdown metadata")
	}

	// UC-02 标注：用新派生结果替换旧标签与旧属性，供调用者和正文一并保存。
	memo.Payload.Tags = data.Tags
	memo.Payload.Property = data.Property
	return nil
}
```

### ANN-UC02-02 雷区

| 项目 | 内容 |
| --- | --- |
| 原文件与函数 | `markdown/markdown.go` · `appendTagHierarchy` |
| 完整提交号与原始行范围 | `b40d8a7b573774c52b022c8d6537d6baf2129dc0`，156–165 行 |
| 固定源码链接 | [`appendTagHierarchy`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/markdown/markdown.go#L156-L165) |
| 边界或风险点 | 派生数组同时包含正文中的子标签和自动展开的父标签。后续看到 `se` 时需要结合父级来源判断。 |
| 触发条件与影响 | 保存 `#se/backend` 后，笔记会计入 `se/backend` 和 `se` 两项。即使把唯一显式写有 `#se` 的 A 改成 `#course`，父标签 `se` 仍由 B 支撑。 |
| 已有保护或约束 | 仅按合法标签值中的 `/` 展开层级，后续对派生标签去重。查询按标签数组成员等值判断，独立标签 `se-next` 不进入 `se` 结果。 |
| 验证状态 | 已复现的设计边界。浏览器筛选、Connect 回包和 SQLite 派生标签一致。 [请求与落库快照](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/uc02-requests.json) |

```go
func appendTagHierarchy(tags []string, value string) []string {
	// UC-02 标注：输入是一条已被 Markdown 解析器识别的完整标签值。
	for offset := 0; ; {
		separator := strings.IndexByte(value[offset:], '/')
		if separator < 0 {
			// UC-02 标注：遍历完斜杠后追加完整路径。例如最后追加 se/backend。
			return append(tags, value)
		}
		offset += separator + 1
		// UC-02 标注：每遇到一个斜杠先追加当前祖先。se/backend 会额外得到 se。
		tags = append(tags, value[:offset-1])
	}
}
```

## 六、质量观察与维护候选

| 项目 | 内容 |
| --- | --- |
| 候选名称 | 在侧栏标签筛选处说明父标签会包含子主题笔记 |
| 当前行为与证据 | 侧栏标签行主要显示标签名和计数。`se` 的计数和筛选包含只写了 `#se/backend` 的 B，详见第三节与 `ANN-UC02-02`。 [标签行实现](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/AppSidebar/TagsSection.tsx#L59-L77) |
| 观察类型 | 易用性。父级命中是现有层级语义。 |
| 影响用户与发生条件 | 使用斜杠子标签的用户。首次点击父标签或移除最后一个显式父标签后，可能对计数与结果产生疑问。 |
| 期望维护后的具体行为 | 为存在可见子标签的父标签行增加可悬停、可键盘聚焦读取的说明，例如「包含子标签笔记」。补充辅助技术可读文本。 |
| 输入、操作、输出和异常边界 | 有 `se/backend` 时，聚焦或悬停 `se` 可读取说明。单独存在的 `se-next` 行不出现层级说明。改名或删除最后一个可见子标签后，提示随统计刷新。 |
| 预计涉及模块 | `TagsSection.tsx`、树形模式组件 `TagTree`、国际化文案与侧栏组件测试。 |
| 完成后的检查条件 | 扁平和树形模式均验证说明可读。使用第三节数据检查 `{A,B}`、`{B}`、`{C}` 的筛选结果以及修改后的 `{B}`。 |
| 实现成本、兼容性或数据影响 | 初步评估为局部前端工作。可从已有标签集合按 `/` 推导哪些行有子标签。API、数据库和现有笔记无需迁移。 |
| 当前状态 | 待组内评审。入选后由组长分配 MNT 编号。 |

## 七、阅读收获与待核实问题

| 类型 | 具体内容 | 依据或已查到的位置 | 下一步 |
| --- | --- | --- | --- |
| 阅读收获 | 标签是由正文派生的查询字段。定位筛选行为时，应同时检查 Markdown 标签提取、层级展开和数据库成员查询。 | [`ExtractAll`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/markdown/markdown.go#L426-L513) · [`renderJSONListContains`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L514-L516) | 互审时结合 B 和 C 说明父级成员资格与近似标签的差异。 |
| 阅读收获 | 侧栏数量和列表内容分别来自统计与列表请求。修改正文后的统计失效刷新同样需要验证。 | [`useUpdateMemo`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoQueries.ts#L326-L388) · [`useFilteredMemoStats`](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useFilteredMemoStats.ts#L41-L95) | 互审时核对修改后 `se` 的计数和命中集合。 |
| 待核实问题 | 团队最终部署是否使用 MySQL 或 PostgreSQL，以及组内统一模块称呼和截止日期。 | 本次以 Windows 和 SQLite 实测，源码包含多个方言渲染分支。 [SQL 方言](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L629-L669) | 先与张凯硕对齐功能链路与名称。若团队采用其他数据库，在对应环境重复第三节用例。 |

## 八、互审与交付记录
| 互审人 | 日期 | 发现的问题 | 负责人修正结果 | 是否通过 |
| --- | --- | --- | --- | --- |
| 宋佳辉 | 2026-11-28 | 标签大小写边界未覆盖（`#SE` 不进 `se` 结果）；ANN-UC02-01 行号与固定链接不一致；缺运行环境说明 | 2026-11-28 已完成三项修订。第三节补测 `#se` 和 `#SE`，核对界面与请求回包。`RebuildMemoPayload` 链接统一为第 155–169 行。页首补充 Windows 与组内 Docker 的基线说明。 | 通过 |
### 宋佳辉互审意见
在 `E:\memos\memos-source`（`b40d8a7` = Memos 26.11.0）上逐行比对页面引用的源码与行号，未在作者的 Windows 实例上复跑 Playwright，结论以源码和本页已有记录为准。四段链路（界面入口 → 请求构造 → 服务端 → 存储返回）抽查 `tag.go:97`、`markdown.go:156/448/486`、`render.go:514-516/626-681/683-707`、`useMemoFilters.ts:57-58`，行号全部对得上；`#se-next` 是一个完整标签的判断也成立（`parser/tag.go:55-60` 把 `-` 当作段内字符）。以下三条按优先级排列。
1. **标签大小写边界未覆盖（建议补测）。** 页面四个场景的标签均为小写（`se`、`se/backend`、`se-next`），未覆盖大小写维度。标签等值比较是**二进制比较、区分大小写**：`filter/render.go:686-697` 的 `tagElementPredicateSQL` 在 SQLite 分支生成 `(tag_item.value COLLATE BINARY) = (? COLLATE BINARY)`，函数注释（`filter/render.go:626-628`）写明 `same exact, case-sensitive semantics`；前端 `useMemoFilters.ts:57-58` 直接拼 `tag in ["se"]`，不做归一化；标签解析侧也不做小写化（`markdown/markdown.go:448` 原样收 `tagNode.Tag`）。因此 `#SE` 不会进入 `se` 的筛选结果。这条与「内容检索大小写不敏感」方向相反，写进页面正好形成对照。若来不及实测，请写成「按源码推断、未实测」并注明依据，不要写成实测结论。 [标签等值比较](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L686-L697) · [大小写语义注释](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L626-L628) · [前端拼接](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoFilters.ts#L57-L58)
2. **ANN-UC02-01 行号自相矛盾。** 标注表写「155–169 行」，正文固定链接为 `#L154-L169`，同一段代码出现两个起始行。`core/memopayload/runner.go` 共 169 行，`:154` 是文档注释 `// RebuildMemoPayload sets the memo's tags and property from its content.`，`:155` 才是 `func RebuildMemoPayload(_ context.Context, memo *store.Memo, markdownService markdown.Service) error`，函数体到 `:169`。请统一口径：推荐表格保留 155–169、链接改 `#L155-L169`；若想连同注释一起标注，则表格改 154–169。 [RebuildMemoPayload](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/core/memopayload/runner.go#L154-L169)
3. **页首缺运行环境说明。** 本页证据采集于 Windows 发行版 `memos.exe`（独立 SQLite 目录，`127.0.0.1:15233`），组内其他页写的是 Docker 容器 `memos-course`（`127.0.0.1:5230`），合并时容易被误判为环境不一致。建议在页首表格下补一句：与组内 Docker 环境同为 26.11.0 / `b40d8a7`，仅启动方式不同，标签识别与筛选行为一致。
4. **互审栏状态更新。** 上表「是否通过」请在完成第 1–3 项修订后改为「通过」，并把本小节的结论同步为「复测通过」，同时保留修订日期，便于组长按时间线核对互审是否真实发生。
**修订结论（2026-11-28）** 复测通过。

- 已按定稿前校对意见将 `scanTagSegment` 引用修正为第 97–168 行。
- 2026-11-29 已完成工具辅助跨模块核对，原分配人工核对未留日期记录。
- 截图和请求记录已提交到团队仓库 `main` 分支的 `docs/phase-1/assets`。 [证据目录](https://github.com/LuYiRui/Memos-SE-teamwork/tree/main/docs/phase-1/assets)

## 最终复核记录

| 项目 | 记录 |
| --- | --- |
| 执行人 | Codex 工具辅助复核，按组长委托 |
| 日期 | 2026-11-29 |
| 依据与处理 | 核对父子标签派生、集合筛选、六张原图与请求记录；另复验父标签包含子标签。维护申请采用 MNT-02。 |
| 结论 | 本页第一阶段材料复核完成，作为本次定稿内容 |
| 验证边界 | 原始实测、源码推导与新增隔离实例结果分别保留，扩展测试范围见最终复核记录 |

[最终复核与补测明细](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/final-review.md)
