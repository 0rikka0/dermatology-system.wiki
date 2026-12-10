# 01. 系统架构与代码目录结构

## 1. 总体分层架构

系统采用无前端打包构建工具、无外部网络依赖的纯本地全栈设计：

```text
+-------------------------------------------------------------------------------+
|                             用户操作界面 (本地 WebUI)                          |
|  - HTML5 / CSS3：响应式 8 大工作区、护眼高对比配色、三栏输出、四维查询矩阵        |
|  - Vanilla JavaScript：零外部 CDN、单患者保存衔接队列、未保存拦截、原生弹窗统一 |
+-------------------------------------------------------------------------------+
                                        │ HTTP REST API (127.0.0.1:8765~8774)
                                        ▼
+-------------------------------------------------------------------------------+
|                       启动治理与后端应用服务层 (Python 3.8+)                    |
|  - main.py + app/instance_lock.py：Win32 Mutex + .server_runtime.json + 探活   |
|  - app/app_logger.py：3000 行内存环形日志 + 200 异常堆栈（按需/崩溃写 log/）    |
|  - app/server.py：ThreadingHTTPServer (按患者写锁 + 独立 COM 打印锁 + no-store) |
+-------------------------------------------------------------------------------+
        │                               │                               │
        ▼                               ▼                               ▼
+--------------------+   +----------------------------+   +---------------------+
| 数据持久与目录管理  |   |     文档排版与预览引擎       |   |    系统级 OS 接口    |
| database.py        |   | doc_generator.py           |   | Send2Trash / PS     |
| path_manager.py    |   | doc_preview.py             |   | Word/WPS COM 打印   |
| config.py          |   | signing_sheet_generator.py |   | Win32 CreateMutexW  |
|                    |   | template_manager.py        |   |                     |
+--------------------+   +----------------------------+   +---------------------+
```

---

## 2. 后端模块矩阵 (`app/` 与 `main.py`)

| 文件路径 | 核心职责与关键实现符号 |
| :--- | :--- |
| `main.py` | 启动入口：调用 `install_runtime_logging()` 初始化内存日志；导入重型模块前通过 `acquire_instance_mutex()` 抢占命名互斥体，若检测到已有实例则绕过代理探测 `/api/status` 并直接唤起浏览器后退出；异常崩溃写入 `log/derm_crash_*.log`。 |
| `app/app_logger.py` | 内存日志中心：`deque(maxlen=3000)` 运行输出 + `deque(maxlen=200)` 异常记录；`_TeedStream` 兼容 `pythonw.exe` `sys.stdout/stderr is None` 场景；挂载 `sys.excepthook` 与 `threading.excepthook`；提供 `export_debug_log()` 将配置、`config_old.json`、工作目录与只读 SQLite 统计导出至 `log/`。 |
| `app/instance_lock.py` | 纯标准库单实例控制器：`acquire_instance_mutex`、`write_runtime_info`、`probe_instance`（强制 `urllib.request.ProxyHandler({})` 绕过 VPN/HTTP 代理）、`discover_running_instance`、`stop_running_instance`（支持 `python -m app.instance_lock --stop` 优雅停机与 `TerminateProcess` 兜底）。 |
| `app/config.py` | 管理 `config.json`（工作目录、模板目录、默认医生、服务端口）与 `config_old.json` 既往配置记忆（`load_config_history` / `record_config_history`，按 MRU 去重保留最近 50 项，Windows 路径大小写归一化）。 |
| `app/database.py` | SQLite 3（`WAL` + `synchronous=NORMAL` + `busy_timeout=15000`）双表访问层：旧库列迁移先于索引创建、20 份 `Connection.backup()` 快照轮转、`get_next_sequence_number` 分区取号、`mark_patient_approved` / `unapprove_patient`、独立 `ihc_reports` CRUD、`get_all_ihc_reports_map()` 批量单次查询、`LEFT JOIN ihc_reports` 多维 `search_patients()` 检索；v8.2 新增外部库只读核验 `inspect_external_database()`、按病理号提取送检日期筛选 `get_patients_by_pathology_submission_date()`、原子合并写入 `upsert_imported_patient_record()` 及导出便携库 WAL 落盘收口 `finalize_portable_database()`。 |
| `app/path_manager.py` | 工作区五目录管理、`_ensure_writable` 写锁探测、`backup_before_overwrite`、隐藏临时文件复制与退避重试替换（`atomic_copy2_with_backup` / `atomic_replace_with_retry`）、多报告批量扫盘索引（`build_work_dir_index`）、三层 Word SHA-256 指纹比对（`inspect_patient_doc_sync`、`ROLE_TO_PATH_KEY`、`attach_sync_status_to_paths`）、状态弹窗已归档成品保护（A1）、`distribute_docx_copy`、`_matches_patient_no` 主键唯一清理、`safe_delete_path` + `RecycleBinFailedError`；v8.2 新增只读工作目录一致性校验引擎 `validate_work_directory_consistency()`、覆盖前旧文件回收清理 `clean_patient_managed_files_for_overwrite()`、跨目录关联文件复制与路径/SHA-256 重映射引擎 `copy_patient_artifacts_between_workdirs()` / `remap_exported_db_paths_and_meta()`（严格排除 `临床照片/`）。 |
| `app/doc_generator.py` | `generate_patient_report` 与 `update_docx_preserving_styles`（基于 lxml 节点原地改写文本同时保留样式、高亮与 `w:commentRangeStart` 批注）、隐藏临时文件写完后经 `backup_before_overwrite` + `atomic_replace_with_retry` 原子落盘、1–9 图模板占位填充与多余 VML 线条清除、`_format_signature_paragraph` 左右制表位 + `12pt → 9pt` 微缩签名对齐。 |
| `app/doc_preview.py` | A4 仿真双页 HTML 预览 `render_preview_html()`；`extract_docx_details()` 基于 `cell._tc` 强引用去重精准逆向解析 `tables[0]` 12 项字段、`tables[1]` 多部位、多行正文与签名日期。 |
| `app/signing_sheet_generator.py` | 报告领取签名单生成器：同步输出 Excel（`.xlsx`）与无空行 Word（`.docx`），写入前执行 `backup_before_overwrite`；内置 `get_surgery_date_bounds`（周一提交自动跨越周末覆盖上周五至周日）。 |
| `app/template_manager.py` | 加载解析 `文字模板/` 下 **249 篇**模板（普通 191 篇 + 免疫组化 58 篇），实现显微照片命名解析与“单图自动去序号 / 多图保留序号”诊断文本自动合成。 |
| `app/server.py` | 原生 `ThreadingHTTPServer`（`allow_reuse_address = False` + `SO_EXCLUSIVEADDRUSE` + `handle_error` + `send_json` 注入 `Cache-Control: no-cache, no-store, must-revalidate`）；按患者可重入写锁（`patient_write_lock` / `patient_write_locks`）与独立进程级 COM 打印锁（`_PRINT_COM_LOCK`）；严格成品归档强守卫与报告输出三栏严格输出草稿打印守卫（`PRINT_EXTERNAL_MODIFIED_BLOCKED` / `PRINT_SOURCE_MISSING`，全面移除 `word_path` 与归档副本兜底）；v8.2 新增 `/api/transfer/*` 异步导入导出任务引擎（原子单活锁 `_try_create_transfer_task`、任务期间 `409` 拦截切换工作目录、基于 `.NET 2.0 FolderBrowserDialog` 的系统原生置顶文件夹选择器 `select_directory_dialog` 与 `explorer /select` 定位）；外改 `409 EXTERNAL_MODIFIED_CONFLICT`、病理号错配 `409 PATHOLOGY_NO_MISMATCH`、回收站失败 `409 confirm_permanent` 拦截及 Word/WPS COM 静默打印仅第 1 页。 |

---

## 3. 前端静态资源与工作区构成 (`web/`)

- `web/index.html`：纯静态 8 工作区布局：
  1. `📝 患者信息录入`（`#tab-entry`）
  2. `🔬 报告制作`（`#tab-making`）
  3. `⚖️ 报告审核`（`#tab-review`）
  4. `🧪 免疫组化`（`#tab-ihc`）
  5. `🖨️ 报告输出`（`#tab-output`）
  6. `📋 报告领取签名单`（`#tab-signing`）
  7. `🔍 病历综合查询`（`#tab-search`）
  8. `⚙️ 系统设置`（`#tab-settings`）
- `web/css/style.css`：高对比度医疗视觉风格、三栏输出网格、状态色卡、`Word已外改` / 黄色外改目录卡片样式（`.path-item-external-mod` / `.btn-tbl-paths-ext`）、紧凑多列综合查询网格（`.search-dates-compact-row` / `.search-inputs-grid` / `.search-status-actions-row`），以及 v8.2 系统设置导入导出卡片、进度条与暗色滚动任务日志框样式（`.transfer-progress-panel` / `.transfer-log-box`）。
- `web/js/app.js`：原生 DOM 事件驱动、三工作区统一的单患者在途保存队列（`inFlightSaves` + `editVersion`/`source` 跨区隔离与外改导入暂停）、未保存改动硬拦截、报告输出打印前双端未保存/外改守卫（`collectUnsavedItemsForPrint` / `guardOutputPrintBeforeSend` / `entryHasUnsavedChanges`）、v8.2 系统设置数据导入导出交互与带网络瞬断 5 次重试的进度日志轮询（`pollTransferTaskUntil` / `renderTransferProgress` / `checkUnsavedBeforeTransfer` / 导入覆盖后自动同步各区编辑态与排号）、全站原生 JS 弹窗统一（`alertError` / `confirm`）、异步请求序号防串图（`photoReqSeq`/`listReqSeq`）、保存后非破坏性刷新与防连点锁（`runWithButtonLock`），以及双报告独立工作流、多维查询复合徽标 `renderSearchRowStatusBadges()` 与防缓存刷新同步 `syncSearchRowExternalState()`。

---

## 4. 数据工作目录标准拓扑 (`工作目录/`)

业务数据与程序安装目录完全分离，全部位于用户指定的 `work_dir` 内：

```text
工作目录/
├── 未归档报告/                     # 日常录入、制图、初稿编辑区
│   ├── 病理报告录入/               # 录入保存初稿 (<病理号>_<姓名>.docx)
│   ├── 病理报告输出/               # 制作与审核共享工作草稿 (<病理号>_<姓名>_<诊断>.docx)
│   ├── 病理照片/                   # 显微镜拍照原始目录 (<病理号>_<姓名>/)
│   └── 临床照片/                   # 唯一临床照片源目录（永不被拷贝膨胀或改名误删）
├── 已归档报告/                     # 最终成品单文件平铺库（按病理号主键唯一匹配）
│   ├── 2026110301_张建国_皮内痣.docx
│   └── 2026110301_张建国_皮内痣_免疫组化报告.docx
├── 特殊患者归档/                   # 质控分流与独立组化副本目录（仅复制病理照片）
│   ├── 待审核/<病理号>_<姓名>_<诊断>/
│   ├── 重切/<病理号>_<姓名>_<诊断>/
│   ├── 完成审核/<病理号>_<姓名>_<诊断>/
│   └── 免疫组化/<病理号>_<姓名>_<诊断>/
├── 领取表/                         # 报告领取签名单 (.xlsx / .docx)
└── 数据库/
    ├── pathology.db                # 主 SQLite 数据库 (WAL)
    └── backups/                    # 每日首启及删前 WAL 热备份（轮转留存最新 20 份）
```
