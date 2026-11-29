# 部署与架构

**负责人：张凯硕**
**文档更新：2026-11-29**
**范围：部署方案、整体架构、模块依赖、主要数据对象及跨模块核对；系统模型及互审记录见文末。**

## 1. 统一运行环境

| 项目 | 约定 |
| --- | --- |
| 上游 | usememos/memos |
| 阅读与部署版本 | 26.11.0 |
| 完整源码提交 | `b40d8a7b573774c52b022c8d6537d6baf2129dc0` |
| 部署方案 | Windows 11、Docker Desktop Linux 容器、PowerShell |
| 实例与数据库 | 本地单实例，默认 SQLite |
| 本机入口 | `http://127.0.0.1:5230` |
| 持久化 | `memos-course-data:/var/opt/memos` |

以上是课程统一部署方案。成员已归档的实际环境分别保留在各 UC 报告中，不能把 macOS 原生运行的 8081/15230 端口改写为 Docker 的 5230。源码核对日期为2026-11-28。

## 2. Windows 部署步骤

启动 Docker Desktop，在 PowerShell 获取指定源码及同版本镜像。

```powershell
git clone --branch 26.11.0 --depth 1 https://github.com/usememos/memos.git memos-source
git -C memos-source rev-parse HEAD
docker pull ghcr.io/usememos/memos:26.11.0
docker run -d --name memos-course -p 127.0.0.1:5230:5230 -v memos-course-data:/var/opt/memos ghcr.io/usememos/memos:26.11.0
```

打开 `http://127.0.0.1:5230` 并创建课程测试账号。保存一条含 `#se` 的笔记，刷新、重新打开，再重启容器检查内容持久化。详细功能结果归入 UC-01、UC-02。

```powershell
docker start memos-course
docker restart memos-course
docker logs --tail 100 memos-course
Invoke-WebRequest -Uri http://127.0.0.1:5230/healthz -UseBasicParsing
```

已有容器使用 `start`，重复 `run` 会产生同名冲突。启动异常时检查 Docker、端口占用、容器名称和卷挂载，再看日志。容器由 `MEMOS_PORT=5230` 设置端口，原生命令行默认8081。[E04] [E05] SQLite默认文件为数据目录下的 `memos_prod.db`。[E06] `/healthz` 只在数据库 Ping 成功时返回200与 `Service ready.`，失败返回503。[E07]

| 部署检查 | 预期 |
| --- | --- |
| 源码与镜像 | 固定提交及26.11.0标签一致 |
| 首页与就绪检查 | 资源可加载，健康接口200 |
| 端口 | 仅发布本机回环地址5230 |
| 持久化 | 刷新和重启后已保存笔记仍可读取 |

## 3. 整体运行架构

![整体运行架构](https://raw.githubusercontent.com/LuYiRui/Memos-SE-teamwork/refs/heads/main/docs/phase-1/assets/architecture-runtime.png)

浏览器通过同源 Connect 调用服务。[E02] Go 单进程同时提供API、前端静态资源与附件文件路由。[E03] [E07] [E08] [E36] Store 选择 SQLite 驱动，在进程内执行 SQL，浏览器不直接连接数据库。[E09] [E13]

默认附件存储为 LOCAL，路径模板是 `assets/{timestamp}_{uuid}_{filename}`；相对路径相对于 `Profile.Data`。在本方案中，数据库及默认附件都位于命名卷中。[E30] [E38] 选择 DATABASE 时字节进入 attachment.blob；选择 S3 时字节在对象存储，命名卷不会替代 S3 备份。SQLite数据库类型不能证明某个成员实例实际采用何种附件存储。

## 4. 模块职责与依赖

![模块关系](https://raw.githubusercontent.com/LuYiRui/Memos-SE-teamwork/refs/heads/main/docs/phase-1/assets/architecture-modules.png)

| 模块 | 职责 | 关系与依据 |
| --- | --- | --- |
| `cmd/memos/`、`internal/profile/` | 读取配置、验证数据目录、迁移及启动 | 组装驱动、Store、Server；[E05] [E06] |
| `web/` | 页面、编辑器、筛选及分享交互、请求与缓存 | Connect客户端调用API；[E02] [E14] [E15] |
| `server/`、`server/frontend/` | HTTP入口、健康检查和静态资源 | 同一服务发布网页与API；[E07] [E08] |
| `server/api/` | 请求转换、身份上下文、业务编排 | 调用core、filter与Store；[E03] [E10] [E28] |
| `core/access/`、`core/memopayload/` | 访问策略与正文派生信息 | 判断读取权限、提取标签及属性；[E16] [E17] |
| `filter/` | 筛选表达式与方言SQL编译 | 编译关键词、日期与标签条件；[E37] |
| `store/`、`store/db/sqlite/` | 实体、缓存、接口、SQL与事务 | 驱动实现数据读写及附件绑定事务；[E09] [E19] [E34] |
| `server/fileserver/` | 文件内容访问 | 获取元数据、校验访问、按存储类型读文件；[E36] |
| `proto/api/`、`proto/store/` | API和内部数据契约 | 生成前后端消息类型；[E24] |

### 五条功能流程的架构对应

| 功能 | 核心数据流 | 源码证据 |
| --- | --- | --- |
| UC-01 新建与编辑 | 编辑器/查询hooks → CreateMemo或UpdateMemo → 正文与附件准备 → Store事务 → memo | [E10] [E14] [E28] [E34] |
| UC-02 标签分类 | 正文 → memopayload → memo.payload.tags；筛选条件 → ListMemos → SQL | [E17] [E24] [E35] [E37] |
| UC-03 搜索与日期 | 前端筛选 → ListMemos → filter编译 → Store/SQLite查询 | [E35] [E10] [E13] [E37] |
| UC-04 附件 | uploadService → UploadAttachment → 内容存储及attachment记录；笔记保存另行绑定；查看走文件服务 | [E29] [E33] [E30] [E21] [E28] [E36] |
| UC-05 分享 | useCreateMemoShare → 分享服务/访问策略 → memo_share；GetSharedMemo验证令牌再读取目标笔记 | [E15] [E31] [E16] [E20] |

本表仅用于合图和依赖核对；各UC的详细操作、测试结果、标注与风险分析由其负责人维护。

## 5. 主要数据对象与关系

![主要数据对象](https://raw.githubusercontent.com/LuYiRui/Memos-SE-teamwork/refs/heads/main/docs/phase-1/assets/architecture-data.png)

实线标出数据库外键；虚线是业务关联，并不表示SQLite中声明了外键。

| 业务概念 | 实际表/字段 | 关系 |
| --- | --- | --- |
| 用户 | `user` | id主键、username唯一，保存password_hash |
| 笔记 | `memo` | id为内部主键，uid为资源标识；creator_id关联作者，space_id可空 |
| 标签 | `memo.content`、`memo.payload.tags` | 正文派生概念；没有独立tag/memo_tag表 |
| 附件 | `attachment` | creator_id标识上传者，memo_id可空；storage_type、reference、blob区分保存位置 |
| 分享 | `memo_share` | uid为分享标识，memo_id关联目标笔记；expires_ts可空；该外键声明ON DELETE CASCADE |
| 空间及成员 | `space`、`space_member` | 成员以(space_id,user_id)为联合主键 |
| 笔记关系 | `memo_relation` | (memo_id,related_memo_id,type)唯一；关联不授予读取权限 |
| 设置 | `system_setting`、`user_setting` | 实例配置与用户设置 |

表结构证据为[E32]。附件移除不是简单置空memo_id：绑定与移除经存储事务处理，删除附件行后再清理外部文件。数据库事务和本地/S3文件删除并非同一原子事务。[E28] [E34] 分享是独立授权记录，不把原笔记自动改为PUBLIC，也不沿笔记关系扩大授权。[E16] [E31]

## 6. 跨模块核对与合图检查

- 版本、端口、数据目录分别区分源码默认值与部署配置。
- 浏览器、Memos进程、SQLite和默认本地附件均在运行图中定位。
- 五条功能流程均有对应模块、数据读写与固定提交证据。
- 区分元数据和文件字节，区分业务关系和数据库外键。
- 本次源码及材料复核见[张凯硕模块与证据核对记录](#9-互审与证据核对)。

UC-04源码默认存储及UC-05模块名称已经在该记录中核对；实例实际配置和同学互审签字仍分别以原负责人证据及互审记录为准。

## 7. 固定版本源码索引

| 编号 | 文件及定位 |
| --- | --- |
| E02 | [web/src/connect.ts:1](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/connect.ts#L1) |
| E03 | [server/api/api.go:1](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/api.go#L1) |
| E04 | [scripts/Dockerfile:52](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/scripts/Dockerfile#L52) |
| E05 | [cmd/memos/main.go:61](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/cmd/memos/main.go#L61) |
| E06 | [internal/profile/profile.go:119](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/internal/profile/profile.go#L119) |
| E07 | [server/server.go:86](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/server.go#L86) |
| E08 | [server/frontend/frontend.go:1](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/frontend/frontend.go#L1) |
| E09 | [store/db/db.go:14](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/db.go#L14) |
| E10 | [server/api/memo_service.go:25](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go#L25) |
| E13 | [store/db/sqlite/memo.go:118](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo.go#L118) |
| E14 | [web/src/hooks/useMemoQueries.ts:1](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoQueries.ts#L1) |
| E15 | [web/src/hooks/useMemoShareQueries.ts:36](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoShareQueries.ts#L36) |
| E16 | [core/access/memo.go:92](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/core/access/memo.go#L92) |
| E17 | [core/memopayload/runner.go:1](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/core/memopayload/runner.go#L1) |
| E19 | [store/memo_attachment.go:1](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/memo_attachment.go#L1) |
| E20 | [store/db/sqlite/memo_share.go:1](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo_share.go#L1) |
| E21 | [store/db/sqlite/attachment.go:1](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/attachment.go#L1) |
| E24 | [proto/store/memo.proto:1](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/proto/store/memo.proto#L1) |
| E28 | [server/api/memo_attachment_service.go:156](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_attachment_service.go#L156) |
| E29 | [web/src/components/MemoEditor/edit/services/uploadService.ts:1](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/services/uploadService.ts#L1) |
| E30 | [server/api/attachment_service_storage.go:69](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/attachment_service_storage.go#L69) |
| E31 | [server/api/memo_share_service.go:172](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_share_service.go#L172) |
| E32 | [store/migration/sqlite/LATEST.sql:1](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/migration/sqlite/LATEST.sql#L1) |
| E33 | [server/api/attachment_upload.go:40](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/attachment_upload.go#L40) |
| E34 | [store/db/sqlite/memo_attachment.go:15](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo_attachment.go#L15) |
| E35 | [web/src/hooks/useMemoFilters.ts:1](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoFilters.ts#L1) |
| E36 | [server/fileserver/fileserver.go:1](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/fileserver/fileserver.go#L1) |
| E37 | [filter/render.go:1](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go#L1) |
| E38 | [store/instance_setting.go:322](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/instance_setting.go#L322) |

[E02]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/connect.ts
[E03]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/api.go
[E04]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/scripts/Dockerfile
[E05]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/cmd/memos/main.go
[E06]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/internal/profile/profile.go
[E07]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/server.go
[E08]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/frontend/frontend.go
[E09]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/db.go
[E10]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_service.go
[E13]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo.go
[E14]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoQueries.ts
[E15]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoShareQueries.ts
[E16]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/core/access/memo.go
[E17]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/core/memopayload/runner.go
[E19]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/memo_attachment.go
[E20]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo_share.go
[E21]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/attachment.go
[E24]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/proto/store/memo.proto
[E28]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_attachment_service.go
[E29]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/services/uploadService.ts
[E30]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/attachment_service_storage.go
[E31]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_share_service.go
[E32]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/migration/sqlite/LATEST.sql
[E33]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/attachment_upload.go
[E34]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/db/sqlite/memo_attachment.go
[E35]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/hooks/useMemoFilters.ts
[E36]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/fileserver/fileserver.go
[E37]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/filter/render.go
[E38]: https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/instance_setting.go



## 8. 系统用例与概念模型

**模型整合：张凯硕**
**版本：26.11.0；上游提交：b40d8a7b573774c52b022c8d6537d6baf2129dc0**
**更新日期：2026-11-28**

本节为第一阶段泛读补充系统用例与概念模型。职责是统一术语、系统边界及概念关系；各UC的用例规约、顺序图和实测由各负责人分别维护。

### 1. 系统用例图

![系统用例图](https://raw.githubusercontent.com/LuYiRui/Memos-SE-teamwork/refs/heads/main/docs/phase-1/assets/system-usecases.png)

图中连线表示参与者与用例关联，不表示不附条件的权限。作者的操作仍需登录、写策略及空间权限；其他用户检索和查看只限可访问对象；访客不能编辑笔记或管理分享。PUBLIC普通读取同时受实例访问模式约束，有效专门分享是独立只读授权路径。

UC-04在上传时创建附件资源，保存笔记时绑定；UC-05包含设置受众、管理分享和读取授权内容。本图保留团队既定五个UC边界，不把内部API函数另编成用户用例，也不把“按标签筛选”错误地作为所有正文搜索的必经步骤。

### 2. 系统概念类图

![系统概念类图](https://raw.githubusercontent.com/LuYiRui/Memos-SE-teamwork/refs/heads/main/docs/phase-1/assets/system-concepts.png)

本图是业务概念模型，上文的[数据对象图](#5-主要数据对象与关系)描述具体表与字段。标签是正文派生概念，允许出现在概念类图中，但不对应独立tag表。附件在绑定之前可没有笔记；每条分享授权指向一个目标笔记；关联笔记不自动继承访问授权。空间成员资格是一种关联概念，承担用户、空间、角色和状态信息。

### 3. 术语统一

| 统一名称 | 含义与代码对应 | 容易混淆的说法 |
| --- | --- | --- |
| 笔记作者 | memo.creator_id对应用户；有管理权限者还可能包括管理员 | “当前用户”不总是作者 |
| 受众/可见范围 | PRIVATE、PROTECTED、PUBLIC、SPACE | PUBLIC并非在任何实例模式下都允许匿名 |
| 普通地址 | 按笔记UID读取，走GetMemo与普通访问策略 | Copy Link不创建分享授权 |
| 专门分享链接 | memo_share令牌，走GetSharedMemo | 设置PRIVATE不等于撤销既有分享 |
| 附件资源 | 数据库元数据及存储位置的统一资源 | SQLite不意味着文件字节存进数据库 |
| 附件内容 | LOCAL文件、DATABASE Blob或S3对象的字节 | GetAttachment元数据不等于内容路由 |
| 标签 | 正文派生的payload.tags | 无独立tag表不等于无标签业务概念 |
| 日期筛选 | 按选择的时间字段和浏览器日历日转换区间 | 不可将UTC字段提取与本地日区间混为一谈 |
| 概念关系 | 业务对象关联及基数 | 不等同于数据库声明的外键 |

### 4. 模型与五条流程的对应

| 用例 | 主要概念 | 边界检查 |
| --- | --- | --- |
| UC-01 | 用户、笔记、附件、笔记关联 | 保存包含数据更新及关系调整 |
| UC-02 | 笔记、标签 | 标签由正文派生，筛选结果受访问范围限制 |
| UC-03 | 用户、笔记、标签 | 查询条件与访问条件共同作用 |
| UC-04 | 用户、笔记、附件 | 上传、绑定和文件读取分阶段 |
| UC-05 | 用户、笔记、分享授权、空间与成员资格 | 普通访问、空间范围、显式令牌授权分开 |

### 5. 证据与整合状态

模型依据固定提交中的`core/access/memo.go`、`server/api/memo_share_service.go`、`server/api/memo_attachment_service.go`、`core/memopayload/runner.go`及`store/migration/sqlite/LATEST.sql`，固定链接均见[架构证据索引](#5-主要数据对象与关系)。

系统用例图、概念类图及统一术语已形成。各成员功能说明与补充顺序图见对应 UC 页，维护项见本阶段维护申请，最终复核见 final-review.md。图示PNG和可编辑DOT源码与第一阶段图示共同保存在`docs/phase-1/assets/`。


## 9. 互审与证据核对

**责任范围：部署与架构、跨功能模块名称及数据关系。**
**日期：2026-11-28**
**方式：工具辅助核对固定版本源码、仓库Markdown、归档JSON与部分原始截图。**

本记录核对固定版本源码、功能报告、截图及归档请求，关注模块名称、存储边界、证据完整性和可复查性。
### 1. 基线与材料

- 上游版本26.11.0，完整提交 `b40d8a7b573774c52b022c8d6537d6baf2129dc0`。
- 团队仓库复核起点 `aa7a085`，对象为 `docs/phase-1/uc-03-search.md`、`uc-04-attachments.md`、`uc-05-sharing.md` 及对应归档资源。
- 新增[部署与架构](#部署与架构)和三张可编辑源码配套的PNG架构图。
- UC-05归档摘要11项一致；请求记录38条中37项带预期状态，边界记录13项带预期状态，合计50项归档断言的状态一致。此处仅验证归档内部一致性。
- 目视核对UC-04 PNG上传图：仍有Save按钮、两条UploadAttachment 200；UC-05管理面板：Active share links中显示到期日期及复制按钮。图像能支持的结论与原文边界基本一致。

### 2. 发现、处理与结论

| 编号 | 对象与检查项 | 依据/发现 | 本次处理 | 结论 |
| --- | --- | --- | --- | --- |
| REV-ZKS-01 | UC-05 受众组件固定链接 | 原文 `edit/Toolbar/AudienceMenu.tsx` 不存在；真实目录为 `edit/Toolbar/` | 仅修正文件路径及相应链接的大小写，不改功能结果 | 已修正，链接路径检查通过 |
| REV-ZKS-02 | UC-05 模块名称 | `useMemoShareQueries` → `memo_share_service` → `core/access` / Store → `store/db/sqlite/memo_share`；可见性更新通过笔记API和事务 | 已纳入部署与架构的五流程对应表 | 模块名称和依赖核对通过；不代替整页运行验收 |
| REV-ZKS-03 | UC-04 默认附件存储 | `store/instance_setting.go` 默认LOCAL；`attachment_service_storage.go`相对路径以Profile.Data为基准 | 文档明确数据库类型与附件存储类型独立，Docker默认路径位于命名卷 | 源码默认值已确认；成员实例的实际设置仍需原始配置证据 |
| REV-ZKS-04 | UC-04 事务与清理 | `ApplyMemoMutation`先提交数据库，再执行`cleanupDeletedAttachmentStorage`；清理失败返回Internal | 架构文档区分数据库事务和外部存储操作 | 原文风险描述有源码依据 |
| REV-ZKS-05 | UC-04 功能证据完整性 | 图3仍为编辑状态；图4不能单独证明PNG刷新成功或PDF字节成功读取 | 保留原作者证据边界，另归档11月29日独立实例补测 | 新增保存刷新、PDF字节读取和LOCAL存储证据已完成 |
| REV-ZKS-06 | UC-03 架构对应 | 前端条件→ListMemos→filter编译→SQLite；`filter/`不能在合图时遗漏 | 已将filter/单列，保留日期本地日与UTC访问器的区别 | 模块映射核对通过；不替代吴政泓的互审 |

### 3. 主要源码定位

| 核对点 | 固定提交源码 |
| --- | --- |
| 受众菜单真实路径 | [AudienceMenu.tsx](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/web/src/components/MemoEditor/edit/Toolbar/AudienceMenu.tsx#L29) |
| 分享处理与限定目标 | [memo_share_service.go](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_share_service.go#L172) |
| 普通读取与分享策略 | [core/access/memo.go](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/core/access/memo.go#L92) |
| 默认LOCAL存储 | [instance_setting.go](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/store/instance_setting.go#L322) |
| 数据目录与附件路径 | [attachment_service_storage.go](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/attachment_service_storage.go#L69) |
| 事务之后清理 | [memo_attachment_service.go](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/server/api/memo_attachment_service.go#L235) |

### 4. 可复核检查

在团队仓库根目录执行，源码目录需位于指定提交：

```sh
python scripts/check_phase1_docs.py --source /path/to/memos-source --output docs/phase-1/assets/architecture-review-checks.json
```

[检查输出](https://raw.githubusercontent.com/LuYiRui/Memos-SE-teamwork/refs/heads/main/docs/phase-1/assets/architecture-review-checks.json)记录固定源码路径、行号范围、相对文件存在性、UC-05证据摘要及归档断言一致性。通过该检查只能证明上述材料检查通过，不能证明函数语义、界面行为、全组互审或运行测试全部通过。

### 5. 模型整合核对

| 检查对象 | 结论 |
| --- | --- |
| 运行架构 | 浏览器、Go服务、SQLite及默认本地附件的边界明确 |
| 模块职责 | 补充filter/、文件服务和默认LOCAL存储，五条核心流程均可定位 |
| 数据对象 | 用户、笔记、标签、附件、分享及空间关系与固定版本表结构相符 |
| 系统用例图 | 保留五个核心UC边界，区分作者、其他已登录用户和访客 |
| 概念类图 | 标签为派生概念；附件可未绑定；分享指向一条笔记；关联不传递授权 |
| 术语统一 | 普通地址与专门分享、附件资源与内容、概念关系与外键分开表述 |

[系统模型整合](#8-系统用例与概念模型)包含系统用例图、概念类图及统一术语，PNG和可编辑DOT源码随文档归档。各UC的局部模型、实测补证及组长合稿按各自分工维护。


### 本页正式互审

| 互审人 | 状态 | 记录 |
| --- | --- | --- |
| 陆奕睿 | 待审 | 本页按现有分工提交审查，审查日期和结论由互审人填写。 |

## 10. 架构与启动代码标注

### ANN-ARCH-01 要塞：SQLite默认路径受配置条件约束

- 固定提交：`b40d8a7b573774c52b022c8d6537d6baf2129dc0`。
- 文件及函数：`internal/profile/profile.go`，`(*Profile).Validate`，原始113–121行。
- [固定源码](https://github.com/usememos/memos/blob/b40d8a7b573774c52b022c8d6537d6baf2129dc0/internal/profile/profile.go#L113-L121)。
- 作用：只有SQLite且DSN为空时才生成默认数据库路径；prod/demo使用不同文件名，显式DSN保持优先。

```go
	// 张凯硕 ANN-ARCH-01：使用校验后得到的数据目录，统一后续持久化基准。
	p.Data = dataDir
	// 仅在选择 SQLite 且没有显式 DSN 时补默认值；不覆盖调用者配置。
	if p.Driver == "sqlite" && p.DSN == "" {
		mode := "prod"
		if p.Demo {
			mode = "demo"
		}
		dbFile := fmt.Sprintf("memos_%s.db", mode)
		// 区分 prod/demo 文件，并将默认数据库放到同一数据目录。
		p.DSN = filepath.Join(dataDir, dbFile)
	}
```

新增中文注释用于解释原始逻辑。改动风险：无条件重写DSN会覆盖外部配置，或让已有实例指向另一个数据库文件；现有的驱动与空DSN判断限制了该影响。该处为固定版本源码核对。

## 最终复核记录

| 项目 | 记录 |
| --- | --- |
| 执行人 | Codex 工具辅助复核，按组长委托 |
| 日期 | 2026-11-29 |
| 依据与处理 | 核对入口、模块依赖、SQLite 默认路径、附件存储与五幅系统图。补测实例 STORAGE 为 LOCAL，附件行与实际文件路径一致。 |
| 结论 | 本页第一阶段材料复核完成，作为本次定稿内容 |
| 验证边界 | 原始实测、源码推导与新增隔离实例结果分别保留，扩展测试范围见最终复核记录 |

[最终复核与补测明细](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/final-review.md)
