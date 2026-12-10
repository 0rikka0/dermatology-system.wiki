# 05. 全版本技术演进明细 (`v1.0` – `v8.2`)

> 版本规范：自仓库开源首个版本 `v1.0` 起，**重大功能/架构迭代主版本号 `+1.0`，小规模增强、UI 优化与 Bug 修复次版本号 `+0.1`**。

---

## v8.2（2026-12-10）— 小型更新 (+0.1)
**系统设置新增患者数据导入/导出（跨工作目录合并、按送检日期打包与一致性强核验）**
- **数据库外部只读核验、送检日期筛选与便携库收口 (`app/database.py`)**：
  - 新增 `inspect_external_database(db_path)`：将源 `pathology.db` 及可选 `-wal`/`-shm` 拷贝至私密临时目录后执行只读 `PRAGMA quick_check`、核心主/副表必填列校验（`REQUIRED_PATIENT_COLUMNS` / `REQUIRED_IHC_COLUMNS`）、空主键/大小写重复病理号及 `ihc_reports` 孤立记录检查，并自动为旧版库回填 `ihc_saved` 与 `ihc_created_date_raw`；
  - 新增 `extract_pathology_submission_date_raw()` 与 `get_patients_by_pathology_submission_date()` 按病理号内送检日期闭区间筛选导出患者及关联 `ihc_reports`；
  - 新增 `upsert_imported_patient_record()` 原子合并写入主/副表（覆盖且无组化时同步清理旧 `ihc_reports` 行），以及 `finalize_portable_database()` 执行 `PRAGMA wal_checkpoint(TRUNCATE)` + `journal_mode=DELETE` 消除导出库 `-wal`/`-shm` 残留。
- **工作目录一致性强核验与跨目录搬迁引擎 (`app/path_manager.py`)**：
  - 新增 `is_same_or_nested_dir()`、严格只读 $O(N)$ 索引 `_build_readonly_transfer_index()` 与 `validate_work_directory_consistency()`：校验 11 项标准 `SUBDIRECTORIES`、数据库完整性及每名患者各托管目录文件存在性、非 0 字节、唯一性与 `{病理号}_{姓名}` 命名一致性（兼容姓名含下划线 `_`，严格排除 `临床照片/` 与未登记杂项文件），失败输出分项原因与具体修复建议；
  - 新增 `clean_patient_managed_files_for_overwrite()`（覆盖前预检 `.docx` 写锁并将旧管理文件/目录安全移入回收站，绝不触碰 `临床照片/`）、`copy_patient_artifacts_between_workdirs()` 与 `remap_exported_db_paths_and_meta()`，完成路径列、`selected_images`（含审核目录照片兜底）与新鲜 SHA-256 `doc_sync_meta` 全量校准。
- **异步任务调度、原生文件夹选择器与并发互锁 (`app/server.py`)**：
  - 新增 `select_directory_dialog()`：基于纯 PowerShell + `.NET 2.0 System.Windows.Forms.FolderBrowserDialog` + 不可见 `TopMost` 宿主窗体与 UTF-8 临时文件通信（无 `tkinter` 依赖、兼容 Win7/10/11 且防弹窗被浏览器遮挡）；
  - 新增原子任务单活锁 `_try_create_transfer_task()`、超时遗弃 `ready_to_save` 自动清理 `_prune_old_transfer_tasks()`，及 8 个接口：`GET /api/transfer/task/<id>`、`POST /api/transfer/pick_folder`、`/import/inspect`、`/import/start`（自动先做 `pre_import` 数据库快照，逐例持 `patient_write_lock` 合并并返回 `overwritten_nos`）、`/export/preview`、`/export/start`（打包命名 `导出目录_<导出日期>_<送检日期范围>` 并强制完整性自检）、`/export/finalize`（防嵌套进工作目录、跨盘进度写入、校准路径指纹、`explorer /select` 定位及异常清理半成品）、`/export/cancel`；
  - 任务运行期间 `POST /api/init` 与 `POST /api/config` 切换工作目录自动返回 `HTTP 409` 拦截。
- **前端进度看板、原生弹窗交互与文档/SOP 手册升级 (`web/` & `scripts/generate_manual_pdf.py`)**：
  - `#tab-settings` 新增【患者数据导入与导出】卡片（含路径选择、一致性警示框、送检日期范围/快捷按钮、实时匹配人数与预计包名预览、百分比进度条与上限 200 行滚动任务日志框）；
  - `web/js/app.js` 实现 `checkUnsavedBeforeTransfer()`、`pollTransferTaskUntil()`（350ms 轮询 + 5 次网络瞬断容错重试）、所有校验错误与主键重合一次询问统一原生 `alert()`/`confirm()`、任务期间锁禁切库保存与退出程序按钮，并在导入完成后依据 `overwritten_nos` 自动刷新各工作区当前编辑态与录入排号；资源版本递增至 `style.css?v=2.10` / `app.js?v=2.18`；
  - 升级全套本地与开源文档至 `v8.2`（新增第 30 项冲突梳理），并在 `scripts/generate_manual_pdf.py` 编译的 8 页快速入门 SOP PDF 中专门单开第 7 页（**SOP-07 患者数据导入与导出专题页**），配全流程示意图并醒目强调导入目录与工作目录的一致性硬性要求。

---

## v8.1（2026-12-01）— 小型更新 (+0.1)
**报告输出三栏统一输出草稿源打印、外改/网页未保存整批截断与去空白兜底**
- **后端三栏打印口径统一与彻底去除兜底回退 (`app/server.py`)**：
  - 重构 `POST /api/output/batch_print`：引入目录边界校验 `_is_docx_in_dir()`，左/中两栏（`regular` / `special`）严格仅读取 `未归档报告\病理报告输出\`（`final_report_path` 或 `get_final_report_path()`），右栏（`ihc`）统一由原读取 `已归档报告\*_免疫组化报告.docx` 调整为严格读取 `特殊患者归档\免疫组化\` 下的已保存草稿（`ihc_doc_path` 且要求 `ihc_created == 1` 与 `ihc_saved == 1`）；
  - 彻底移除 `archive_dir`、`archive_file`、`find_patient_ihc_archive_path` 及 `patients.word_path`（`病理报告录入\` 空白初稿）兜底逻辑；任意一例输出文件缺失即在调用 `print_word_documents` 前整批截断（0 份送打），返回 `HTTP 400`（`code: "PRINT_SOURCE_MISSING"`）并列出患者明细与重保存/同步指引；
  - 逐例在短暂持有 `patient_write_lock(p_no)` 期间调用 `inspect_patient_doc_sync()` 执行实时磁盘 SHA-256 核查（多例批量时复用 `build_work_dir_index`），常规/审核检出 `external_modified` 或组化检出 `ihc_external_modified` 时即整批截断返回 `HTTP 409`（`code: "PRINT_EXTERNAL_MODIFIED_BLOCKED"`），且保持 `print_word_documents` 在患者锁外经 `_PRINT_COM_LOCK` 串行执行。
- **前端打印前网页未保存/外改双拦截与原生弹窗统一 (`web/js/app.js` & `web/index.html`)**：
  - 为【患者信息录入】编辑态补齐脏状态追踪 `state.entryHasUnsavedChanges`（`patientForm` `input`/`change` 及图数切换标脏，进入/退出编辑与重置清零）；
  - 新增 `collectUnsavedItemsForPrint()` 与 `guardOutputPrintBeforeSend()`，在【报告输出】三栏【一键打印列表中的所有报告】与单张卡片【打印第1页】触发前统一检查待打印列表是否命中制作/审核/免疫组化/录入编辑态未保存改动、`inFlightSaves` 在途保存或外改标志，任意一例命中即截断打印并调用原生 `alertError()`（`window.alert()`）逐例弹窗提示；
  - 若后端实时返回 `PRINT_EXTERNAL_MODIFIED_BLOCKED`，前端原生弹窗报错后自动刷新对应输出列表展示最新外改徽标；更新 `#tab-output` 顶部说明与脚本版本后缀至 `?v=2.17`，同步升级全套文档与 7 页 SOP PDF 手册至 `v8.1`。

---

## v8.0（2026-11-30）— 大型更新 (+1.0)
**高并发归档防竞态架构、严格成品强守卫、原子覆写重试与多报告低配环境稳定性全面升级**
- **后端按患者可重入写锁与 COM 打印解耦锁 (`app/server.py`)**：
  - 建立 `_PATIENT_LOCKS` 与 `patient_write_lock(pathology_no)` / `patient_write_locks(old_no, new_no)`（规范化大写病理号、改号按字典序加锁防死锁），全面保护录入建档、信息修改、删除、保存、审核、归档、外改同步、状态修改及撤销全链路；并发重复建档精准捕获 `sqlite3.IntegrityError` 返回 `409`；
  - 建立独立进程级 `_PRINT_COM_LOCK`，`/api/reports/print`、`/api/reviews/print`、`/api/ihc/print` 写盘后立即释放患者锁再进入 COM 串行打印，避免打印耗时拖死同患者归档与编辑；
  - 批量归档（`_run_batch_archive`）逐例持锁复查，所有候选若在并发中均已归档完毕安全返回 `200`（修复空列表 `IndexError`）。
- **全入口严格成品归档强守卫与免疫组化统一 (`app/server.py` & `app/path_manager.py`)**：
  - 单份归档（`/api/reports/archive`）、综合查询状态修改（`/api/patients/<no>/status`）与外改同步彻底移除回退复制 `word_path`（`未归档报告/病理报告录入/` 空白初稿）的逻辑，强制严格以 `final_report_path` 成品为准；
  - 免疫组化归档（`/api/ihc/archive`）与主报告归档统一强制校验 `ihc_saved == 1` 与草稿文件在盘，禁止归档未保存草稿；
  - 外部手工重命名输出/组化草稿文件导致路径失配时，拒绝静默猜测并返回明确指引：`“若曾手工重命名输出文件，请先重新保存或在综合查询中同步”`；
  - `sync_status_file_operations()` 增加已归档成品保护（A1）：当已归档病例（`old_arch == 1` & `new_arch == 1`）仅调整非阻断标签（如 `免疫组化`）时完整保留第三层成品归档不被上游旧草稿覆写。
- **原子临时文件覆写与瞬时锁退避重试 (`app/doc_generator.py` & `app/path_manager.py`)**：
  - Word 生成保存与文件归档/草稿分发（`atomic_copy2_with_backup`）均改为先写入同目录隐藏临时文件 `.__derm_tmp_*`，写完后再触发 `backup_before_overwrite()` 并通过 `atomic_replace_with_retry()`（短退避重试 5 次应对低性能主机杀毒软件/资源管理器瞬时占用）完成原子替换，异常自动清理临时文件保全旧档。
- **多报告目录批量索引与批量组化查询 (`app/path_manager.py` & `app/database.py`)**：
  - 新增 `build_work_dir_index(work_dir)` 一次性按病理号建立工作区 8 目录哈希索引供 `inspect_patient_doc_sync` / `_attach_sync_flags` 复用，并新增 `get_all_ihc_reports_map(db_path)` 替代 N+1 组化查询，将多报告列表扫描复杂度从 $O(N \times M)$ 降至 $O(N + M)$。
- **前端无感衔接队列、未保存强拦截与原生弹窗统一 (`web/js/app.js` & `web/index.html`)**：
  - 制作、审核、免疫组化三大工作区共享按患者隔离的 `inFlightSaves` 队列（记录 `snapVersion`、`source` 跨工作区隔离及重叠保存 Promise 串联），支持点击【保存】后顺滑点击【一键归档】/【完成审核】自动衔接等待落盘（若切走患者则按服务端状态判定，若在途保存执行了外改正向导入 `synced_forward` 则暂停归档弹窗核对）；
  - 三区统一实施未保存改动硬拦截（含手动【重新读取照片】导致槽位或诊断变动时自动标脏）；
  - 全站报错提示（`alertError`）与确认统一调用原生 JS `alert()`/`confirm()` 兼顾兼容性与低配性能；补全 `photoReqSeq` / `listReqSeq` 递增序号防快切串图、保存后 `syncEditor` 非破坏刷新以及 `runWithButtonLock` 防连点保护；同步更新静态脚本版本号至 `?v=2.16` 及全套文档与 7 页 SOP PDF 手册至 `v8.0`。

---

## v7.3（2026-11-30）— 小型更新 (+0.1)
**病历综合查询多列紧凑布局、独立病理诊断检索与四维正交全状态矩阵**
- **独立【病理诊断】查询**：前端新增 `#search-pathology-diag`；后端 `search_patients()` 左连 `ihc_reports ihc ON p.pathology_no = ihc.pathology_no`，以 `(p.pathology_diag LIKE ? OR ihc.pathology_diag LIKE ?)` 同步检索普通初诊与免疫组化终诊。
- **紧凑三行多列条件面板**：`#search-form` 重构为双日期区间同行（`.search-dates-compact-row`）、7 列自适应字段网格（`.search-inputs-grid`）及四维状态与操作同行（`.search-status-actions-row`），大幅释放表格垂直可视区域。
- **四维正交全状态组合筛选（进入与清空均默认全选 `ALL`）**：
  - `progress`（`ALL`/`UNSAVED`/`SAVED_UNARCHIVED`/`REARCHIVE`/`UNARCHIVED_ALL`/`ARCHIVED`，向下兼容旧 `archived` 参数）；
  - `review_status`（覆盖 `NORMAL`、单/双队列 `PENDING_ONLY`/`RECUT_ONLY`/`PENDING_AND_RECUT` 及完审来源 `APPROVED_FROM_PENDING`/`APPROVED_FROM_RECUT`）；
  - `ihc_status`（覆盖 `NONE`/`ANY` 与组化五态及 `CREATED_UNARCHIVED`）；
  - `ext_mod`（`ANY`/`NORMAL`/`IHC`/`BOTH`/`NONE`，启用后服务端传递 `limit=None` 全盘挂载物理外改标记过滤再取前 300 条）。
- **复合状态微章组 (`renderSearchRowStatusBadges`)**：查询列表“状态”列按主报告、审核队列、组化五态与外部 Word 修改四层分维度同格渲染。

---

## v7.2（2026-11-27）— 小型更新 (+0.1)
**病历综合查询外改目录黄色精准定位与刷新同步、系统设置既往输入记忆与零落盘内存日志导出**
- **综合查询刷新与目录黄标定位**：新增 `#btn-refresh-search`（配合 `send_json()` 注入 `Cache-Control: no-store`），点击重查数据库并实时扫描全盘外改；建立 8 类角色映射 `ROLE_TO_PATH_KEY` 与 `attach_sync_status_to_paths()`，`Word已外改` 行【📂 目录】按钮琥珀高亮（`.btn-tbl-paths-ext`），弹窗内黄色高亮卡片与 `⚠️ 已外部修改` 精准定位外改目录及文件名；“🏷️ 状态”更名“🏷️ 修改状态”。
- **既往配置记忆（`config_old.json`）**：`app/config.py` 在初始化/设置保存时以 MRU 去重保存最多 50 项历史工作目录、报告医生与审核医生（Windows 路径大小写归一），前端输入框下方绑定下拉速选并双向同步。
- **零落盘内存日志（`app/app_logger.py`）与彻底退出**：运行期维护 3000 行内存环形日志与 200 条异常栈，正常启停零写盘，仅手动【📋 打印日志】（`/api/system/export_log`）或崩溃转储 `log/`；底部提供二次确认安全停机的红色【🛑 彻底退出程序】。

---

## v7.1（2026-11-27）— 小型更新 (+0.1)
**免疫组化五状态筛选、报告审核默认“待审核与待重切”及排查提示完善**
- **免疫组化（🧪 IHC）状态筛选**：`ihc_reports` 新增 `ihc_saved` 状态列（旧库按 `archived IN (1, 2)` 或 `updated_at != created_at` 自动回填为 `1`）；创建/重建重置 `ihc_saved = 0`，独立保存/导入/归档/撤档保持 `1`；前端 `#ihc-filter-status` 默认选中“未创建免疫组化报告”，支持切换已创建未保存、已保存未归档（含需重归）、已归档与全部免疫组化相关患者。
- **报告审核默认视图调整**：`#review-filter-status` 默认选项由单一“待审核患者”调整为“待审核与待重切（`pending_all`）”。
- **手册醒目排查提示**：在 `README.md` 与 `快速入门操作手册.pdf` 新增排查提示：列表找不到目标病例时优先排查筛选选项，其次排查日期选择。

---

## v7.0（2026-11-23）— 大型更新 (+1.0)
**三大工作流协同升级、重切完审修复与旧库平滑迁移**
- **报告审核**：
  - 点击【完成审核】原生弹窗询问是否立即自动归档（选“是”直入 `已归档报告/` 及 `完成审核/`；选“否”置为需重新归档）；
  - 彻底修复重切患者完审后 `is_needs_recut = 1` 未清零阻塞归档缺陷，引入 `approved_from_status` 与 `review_completed_date(_raw)` 支持精确撤销审核；
  - 左侧列表升级为 `#review-filter-status` 六态下拉（默认报告/送检日期全全部）；重排 `init_db()` 确保旧库列迁移先于索引创建，修复 `no such column: review_completed_date_raw`。
- **报告制作**：
  - 新增【一键归档所有未归档的报告】（`/api/reports/batch_archive_all` + 共享 `_query_batch_archivable_patients`）跨日期归档全部可归档病例并排除未保存/未完审；
  - 新增一行正交双下拉 **「制作进度 × 状态标记」** 覆盖全库状态。
- **报告输出**：
  - `特殊审核完成报告` 新增 **完成审核日期** 范围/快捷筛选；`免疫组化已归档报告` 在 `ihc_reports` 新增独立仅建档写入的 **组化生成日期 (`ihc_created_date*`)** 筛选；
  - 三栏默认 `报告日期 = 今日`、新增默认不勾选的“显示需重新归档报告”（仅出 `archived = 1`），以及各栏按当前筛选全部拉取打印首页的【一键打印列表中的所有报告 (第1页)】。

---

## v6.0（2026-11-21）— 大型更新 (+1.0)
**外部 Word 检测、三层级隔离双向同步、全链路防静默永删与主键唯一归档**
- 引入双表 `doc_sync_meta` SHA-256 指纹机制，跳过 Word `~$` 锁并保证历史空指纹零误报，保存/覆写前以 `409 EXTERNAL_MODIFIED_CONFLICT` 拦冲突。
- 升级 `extract_docx_details()`（`cell._tc` 强引用防代理地址复用误去重），配合 `update_docx_preserving_styles()` 就地改写并保留医生在 Word 添加的颜色/高亮与批注锚点。
- 建立录入层（保护下游诊断）、草稿层（同级保真分发）与成品层（直更库/命名维持 `archived = 1`）三层严格隔离及 `409 PATHOLOGY_NO_MISMATCH` 防混改守卫。
- 重构 `safe_delete_path()`（`send2trash` + 20s 参数化 PS + 失效则 `409 confirm_permanent` 拒绝静默永删）、所有写入前 `backup_before_overwrite()`、20 份 WAL 热快照轮转，以及 `_matches_patient_no()` 主键唯一归档与五类前缀规范。

---

## v5.0（2026-11-20）— 大型更新 (+1.0)
**Windows 无感防多开架构、签名防溢出算法与高效批量工作流**
- 新增 `app/instance_lock.py`（互斥体 + 独占端口 `SO_EXCLUSIVEADDRUSE` + `.server_runtime.json` + 绕过代理 `/api/status` 探活 + `--stop` 停机），修复 `pythonw.exe` `sys.stdout is None` 崩溃并配套单图标 `.vbs` 与智能 `停止系统.bat`。
- 制作区新增【一键归档今日已保存未归档报告】与【复制病理照片路径】；审核区新增【一键打印第一页】；组化区新增【删除免疫组化报告】（安全回收不伤原件）与【临床照片查询】；重构 `_format_signature_paragraph` 制表位与 `12pt → 9pt` 微缩签名对齐；新增周一跨周末参考手术日期算法；重写全部手册与 5 页 SOP 图文 PDF。

---

## v4.0（2026-11-18，历史标注 v1.4.0）— 大型更新 (+1.0)
**独立免疫组化双报告区、待审核/重切无临床照副本与输出三列表**
- 新增 `ihc_reports` 与 🧪【免疫组化】模块，支持基于原已归档报告创建第二份独立 `*_免疫组化报告.docx`；待审核/重切与组化分流只复制病理照片绝不复制临床照片；审核区保存双向覆盖草稿且禁止直改归档成品；报告输出升级三栏物理隔离与独立撤销归档/审核。

---

## v3.0（2026-11-16，历史标注 v1.3.0）— 大型更新 (+1.0)
**多类型前缀扩张、重切流程、COM 打印兼容与双格式签名单**
- 开放 `H/T` 前缀送检单位与科室编辑、弹性儿童年龄（`岁/月/日`/自由输入）、单图去序号/多图保序号诊断自动合成、重切特殊流程与审核改期同步、Office/WPS COM 单页打印参数修复，以及 Excel + 无空行 Word 签名单生成。

---

## v1.0 – v2.1（2026-11-03 ~ 2026-11-04）— 初始开源与基础规范化
- **`v2.1` (+0.1)**：规范 `工作目录/` 五大子目录命名，文档与脱敏示例抽离至仓库根目录。
- **`v2.0` (+1.0)**：新增 WebUI 启动强制执业免责弹窗（拒绝退出直调 `/api/system/exit`）、多图排版建议行数上限与 15pt 固定行距防溢出。
- **`v1.2` (+0.1)**：`README.md` 补充完整中英双语开源合规与临床免责声明。
- **`v1.1` (+0.1)**：修复首次配置向导弹窗弹出、静态资源版本防缓存参数与 Favicon。
- **`v1.0`**：首次开源发布全套脱敏源码、1–9 图 Word 底模、249 篇词库、示例文档与八工作区原型架构。
