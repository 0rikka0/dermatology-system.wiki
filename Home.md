# 🔬 皮肤病理报告系统（Dermatology Pathology Reporting System）技术 Wiki

> **当前版本**：`v7.3`（更新日期：`2026-11-30`）  
> **适用仓库**：[`0rikka0/dermatology-system`](https://github.com/0rikka0/dermatology-system)  
> **免责声明**：本系统为完全开源的研究、学习与工程架构示例项目，**非注册医疗器械**，严禁直接用于真实临床诊疗决策；文档中所有医院、分院区、医师与患者示例均已执行全要素脱敏处理。

---

## 🎯 系统技术定位

**皮肤病理报告系统**面向皮肤组织病理日常业务全链路构建，采用 **“零外部 CDN 依赖纯原生 WebUI + Python 内置 HTTP 微服务端 + SQLite 双表 WAL 持久化 + 三轨物理目录隔离”** 架构。

核心工程目标包括：

1. **闭环业务覆盖**：完整打通 `信息录入 → 报告制作 → 审核/重切质控 → 独立免疫组化(IHC) → 三栏输出打印 → 领取签名单 → 四维病历综合查询 → 系统设置与诊断导出` 八大工作区。
2. **文档保真与三层外改协同**：在 Word 报告生成（1–9 图表阵、15pt 固定行距、制表位签名防溢出）基础上，建立基于 `SHA-256` 指纹的外部 Word 修改检测、富文本/批注原地保留及录入层/草稿层/成品层严格隔离双向同步。
3. **高可靠性数据防护**：内置防静默永久删除（`RecycleBinFailedError` + `Send2Trash` + 参数化 PowerShell 软删）、覆写前旧档进回收站（`backup_before_overwrite`）、20 份 SQLite WAL 热快照轮转、Windows 命名互斥体单实例防多开，以及正常启停零落盘的内存环形日志机制。

---

## 📚 Wiki 专题导航

| 专题页面 | 内容概要 |
| :--- | :--- |
| **[01. 系统架构与代码目录结构](01-Architecture-and-Modules)** | 分层拓扑、`app/` 十大后端模块职责、前端三件套、`模板/` 与 `工作目录/` 标准拓扑 |
| **[02. 数据库模型与状态机流转](02-Database-Schema-and-State-Machine)** | `patients` 与 `ihc_reports` 双表全字段字典、旧库无损迁移顺序、重切完审、IHC 五态与 `doc_sync_meta` |
| **[03. 核心工作流、文档引擎与 v7.3 查询架构](03-Core-Workflows-and-Doc-Engine)** | REST API 契约、前缀分区排号、1–9 图排版、A4 预览与逆向解析、v7.3 四维正交查询与复合徽标 |
| **[04. 数据安全、单实例守护与外部 Word 同步](04-Safety-Single-Instance-and-Word-Sync)** | 四重防多开、防静默永删、三层外改同步与目录黄色高亮定位、内存日志与 `config_old.json`、24 大冲突消解 |
| **[05. 全版本技术演进明细 (v1.0 – v7.3)](05-Version-History-Technical-Changelog)** | 自初始开源版本 `v1.0` 至 `v7.3` 的完整技术实现细节、接口变更与架构升级存档 |
