# 第一阶段最终复核与附件补测

2026 年 11 月 29 日，Codex 按组长委托完成材料整合、工具辅助复核及隔离环境补测。

## 逐项复核

| 范围 | 实际检查与处理 | 结果 |
| --- | --- | --- |
| UC-01 | 五张原图、保存链路、空白实体边界、两处标注；新增创建编辑 API 复验 | 通过本次材料复核 |
| UC-02 | 六张原图、标签请求、解析与父子筛选；新增父标签筛选复验 | 通过本次材料复核 |
| UC-03 | 原图和顺序图、筛选编译与日期口径；修正图引用及小样本性能外推；新增关键词复验 | 修正后通过 |
| UC-04 | 分块上传、关联和文件路由；新增界面保存刷新、字节下载、存储配置、重启读取 | 补证后通过 |
| UC-05 | 原 50 项状态码断言及 11 份摘要；新增有效分享与撤销复验 | 通过本次材料复核 |
| 架构 | 模块、配置、数据图、五个系统模型图及固定提交链接 | 通过本次材料复核 |
| 总报告 | 11 处标注，覆盖 10 个原文件；三项维护申请及用例图；相对资源与固定源码行号 | 完成整合与核对 |

## 新增运行实证

环境为 Windows 11、Docker Desktop、Memos 26.11.0，测试容器 memos-final-review，映射 127.0.0.1:15236，独立命名卷 memos-final-review-data。
镜像摘要为 `sha256:087e7dc6b76b31fcd1107a5767398b2a310ced209adb791efd8760c745dc8034`。

1. 使用新管理员测试账号，从正常编辑器上传 PNG，保存笔记并刷新，界面仍显示已保存图片。
2. 从正常编辑器上传 PDF，保存并刷新，附件仍显示。
3. 调用实际文件路由下载两份附件，HTTP 200，SHA-256 与上传字节一致。下载 PDF 可解析为一页，含标记 UC04-FINAL-PDF-20261129。
4. 管理员读取 STORAGE 设置，默认存储 local，类型 LOCAL，模板 assets/{timestamp}_{uuid}_{filename}。停止容器后读取 SQLite 附件行，reference 指向 /var/opt/memos/assets 中实际存在的文件。
5. 停止并重新启动容器后，PNG 和 PDF 再次下载成功，摘要仍一致。
6. 新建后更新同一笔记、大小写关键词检索、父标签 se 包含 se/backend、匿名有效分享、撤销后 404 均通过。

记录共 18 项带预期结果的检查，全部通过。数量包含设置读取与登录等准备接口，不能解释为 18 个独立业务场景。

![PNG 保存刷新](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/final-uc04-png-refresh.png?raw=true)

![PDF 保存刷新](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/final-uc04-pdf-refresh.png?raw=true)

- [完整运行记录](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/final-runtime-review-20261129.json)
- [PDF 上传样本](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/final-uc04-test.pdf)
- [静态检查明细](https://github.com/LuYiRui/Memos-SE-teamwork/blob/main/docs/phase-1/assets/final-document-checks-20261129.json)

## 维护项定稿

按组长委托确定 MNT-01 视觉空白笔记校验、MNT-02 父标签范围提示、MNT-03 分享过期状态分类。
这三项有具体已有依据，预期改动范围较小。大数据量检索需先确认瓶颈，附件清理恢复涉及更高的一致性成本，均保留为候选。需求和检查条件见 maintenance.md。

## 范围说明

本次最终复核为工具辅助检查。历史互审记录保留原来源。
补测证明新隔离实例的 LOCAL 存储及附件行为，原作者 macOS 实例的附件配置继续保留为未知。
凌晨跨日、其他数据库方言、大规模性能、存储删除故障注入和并发撤销属于后续扩展测试。
