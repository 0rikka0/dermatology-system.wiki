# 03. 核心工作流、文档引擎与多维查询架构

## 1. REST API 契约全表 (`app/server.py`)

| 路由分组与端点 | 核心契约与行为细节 |
| :--- | :--- |
| `GET /api/status` | 返回 `initialized`、`work_dir`、`today`、`config_history` 及单实例特征 `app_id="dermatology-system"`、`pid`；所有 `send_json()` 强制注入 `Cache-Control: no-cache, no-store, must-revalidate`、`Pragma: no-store`。 |
| `POST /api/init` / `GET,POST /api/config` | 校验并创建工作区 5 大一级目录与 SQLite 库（兼容旧库自动迁移），更新 `config.json` 并按 MRU 记入 `config_old.json`（只读查询不写盘）；当后台有正在运行的导入/导出任务时切换 `work_dir` 自动返回 `HTTP 409` 拦截。 |
| `POST /api/system/export_log` & `/exit` | 导出 3000 条内存环形日志与 SQLite 只读统计到 `log/derm_debug_*.log`；`exit` 清理 `.server_runtime.json` 并优雅终止进程。 |
| `GET/POST/PUT/DELETE /api/patients*` | 全写路径持 `patient_write_lock`（改号使用 `patient_write_locks(old, new)` 有序加锁防死锁，并发重复建档精确捕获 `IntegrityError` 返回 `409`）；`PUT` 级联更新录入/输出/`待审核`/`重切`/`完成审核`/`免疫组化` 全层抬头并保护 `临床照片/`；`POST /status` 严禁归档空白录入稿且对已归档病例非阻断标签调整保留第三层成品（A1）；`DELETE` 删前先库快照，回收站失效时抛 `409 confirm_permanent`。 |
| `GET /api/patients/search` | **v7.3 / v8.0 升级**：支持 `pathology_diag`（`LEFT JOIN ihc_reports` 双诊断模糊查询）与四维正交过滤 `progress` × `review_status` × `ihc_status` × `ext_mod`（兼容旧 `archived` 参数）；接入 `build_work_dir_index` 与 `get_all_ihc_reports_map` 批量提速，启用 `ext_mod` 时传 `limit=None` 全盘挂载物理外改标记过滤后再截取前 300 条。 |
| `GET /api/patients/<no>/paths` | 实时执行 `inspect_patient_doc_sync` 并经 `attach_sync_status_to_paths` 按 8 类角色映射标注外改目录与文件名，同时返回最新 `patient` 同步标记。 |
| `POST /api/patients/<no>/sync_from_docx` | 持 `patient_write_lock` 的外改同步枢纽：`action="forward"` 全量解析导入、`409 PATHOLOGY_NO_MISMATCH` 拦错、按三层级隔离同步（严禁回退 `word_path` 归档）；`action="reverse"` 先回收外改文件再按库覆盖。 |
| `GET /api/patients/report_making` | **v7.0 正交双筛选 + v8.0 批量索引**：`progress_filter`（`ALL`/`UNSAVED`/`SAVED_UNARCHIVED`/`REARCHIVE`/`ARCHIVED`/`EXTERNAL_MOD`）× `flag_filter`（`ALL`/`NORMAL`/`PENDING`/`RECUT`/`IHC`/`APPROVED`），复用 `build_work_dir_index` 毫秒级挂载全列表外改标记。 |
| `POST /api/reports/save` / `print` / `archive` / `batch_archive_*` | 全写路径持 `patient_write_lock`（`print` 落盘后即释放患者锁，改由独立 `_PRINT_COM_LOCK` 串行打印）；写前探测文件锁及外改 `409` 拦截；`archive` 彻底禁止回退 `word_path` 空白录入稿，外部手工改名失配返回明确中文指引；`batch_archive_today` / `batch_archive_all` 逐例持锁复查（并发已被全数归档时安全返回 `200`）。 |
| `GET /api/reviews/list` & `POST /api/reviews/*` | `status_filter` 支持 `pending` / `recut` / `pending_all`（默认） / `approved_unarchived` / `approved_archived` / `all`；写路径持 `patient_write_lock`（`print` 与 `_PRINT_COM_LOCK` 解耦）；保存双向同步草稿且不覆写 `已归档报告/`；`approve` 清除待审与重切并记录 `review_completed_date`。 |
| `GET /api/ihc/list` & `POST /api/ihc/*` | `status_filter` 支持 `not_created`（默认） / `created_unsaved` / `saved_unarchived` / `archived` / `all`；写路径持 `patient_write_lock`（`print` 与 `_PRINT_COM_LOCK` 解耦）；创建防静默覆盖（`409 IHC_DRAFT_EXISTS`）且记录独立 `ihc_created_date`；**v8.0 统一 `archive` 必须 `ihc_saved == 1` 且草稿文件在盘**（外部改名明示指引）；删除安全移入回收站不伤原报告。 |
| `GET/POST /api/output/*` & `/api/signing/*` | 输出三栏支持 `include_rearchive`、`review_start_date/end_date`、`ihc_created_start_date/end_date`；撤销归档/撤销审核均持 `patient_write_lock`；**`batch_print`（v8.1 升级）** 逐例短暂持锁核查实时外改与输出文件，严格读取 `未归档报告\病理报告输出\`（常规/审核）或 `特殊患者归档\免疫组化\`（组化且 `ihc_saved == 1`），彻底移除 `archive_dir`/`archive_file` 与 `word_path` 兜底，任意一例命中外改返回 `409 PRINT_EXTERNAL_MODIFIED_BLOCKED`、缺失返回 `400 PRINT_SOURCE_MISSING` 整批中止，全通过后再经 `_PRINT_COM_LOCK` 串行打印第 1 页；签名单同步生成 `.xlsx` + 无空行 `.docx`。 |
| `GET /api/transfer/task/<id>` & `POST /api/transfer/*` | **v8.2 患者数据导入导出接口群**：`/pick_folder`（互斥锁保护的 `.NET 2.0 FolderBrowserDialog` 原生置顶文件夹选择）；`/import/inspect`（只读校验工作目录结构、SQLite 完整性及文件命名一致性，不通过返 `400 IMPORT_VALIDATION_FAILED` 附分项原因与修复建议，通过返重合主键清单）；`/import/start`（原子单活锁启动后台合并，自动先创建 `pre_import` 数据库快照，支持 `overwrite`/`skip` 策略，返回 `overwritten_nos`）；`/export/preview`（按病理号送检日期统计匹配人数及预计包名）；`/export/start`（后台按送检日期打包便携库、去 `-wal/-shm` 并执行强制完整性自检，置为 `ready_to_save`）；`/export/finalize`（防嵌套进工作目录校验 + 跨盘按文件进度写入 + 校准绝对路径与 SHA-256 指纹 + `explorer /select` 高亮定位，异常自动清理半成品）；`/export/cancel`（中止并清理临时导出目录）；`/task/<id>`（实时查询百分比、阶段、滚动日志及结果）。 |

---

## 2. 病理号五类前缀规范与自动取号

| 前缀标识 | 报告分类 | 每日取号示例（独立顺序递增） | 特殊表单联动 |
| :--- | :--- | :--- | :--- |
| **无前缀** | 普通门诊报告 | `2026113001`, `2026113002`, ... | 默认常规院区送检 |
| **`B`** | 病房报告 | `B2026113001`, ... | 病房渠道 |
| **`L`** | 分院区门诊报告 | `L2026113001`, ... | 分院区渠道 |
| **`H`** | 会诊报告 | `H2026113001`, ... | 开放自定义“送检单位”与“送检科室”编辑 |
| **`T`** | 其他特殊报告 | `T2026113001`, ... | 开放自定义“送检单位”与“送检科室”编辑 |

---

## 3. Word 排版引擎、逆向解析与保样式机制

1. **1–9 图自适应网格 (`app/doc_generator.py`)**：
   - 自动选择 `图片数等于1.docx` / `图片数等于2.docx` / `图片数大于等于3.docx`，按送检部位名严格下沉对齐占位图与图注，清除多余 VML 线条；
   - 行距严格锁定 **15 磅** 并依据图数给出建议行数上限（1 图 `15/10`、2 图 `14/10`、3 图 `15/10`、4–6 图 `10/6`、7–9 图 `5/3`），第 2 页单独留存完整临床病史。
2. **制表位签名行防溢出 (`_format_signature_paragraph`)**：使用 Word 左对齐 + 右对齐制表位，并根据 `report_doctor` / `review_doctor` 与日期总字符宽度动态微调字号（`12pt → 9pt`），彻底杜绝长姓名或合并字下签名折行溢至第 2 页。
3. **原地局部更新保样式与原子临时文件落盘 (`update_docx_preserving_styles`)**：当图片未增删换位时，直接操作 OpenXML `<w:p>` / `<w:r>` 节点替换文本并保留医护人员手动添加的字体颜色、高亮标记、粗体以及 `w:commentRangeStart`/`End` 审阅批注锚点；所有 Word 写入均先落盘至同目录隐藏临时文件 `.__derm_tmp_*`，写完确认后再经 `backup_before_overwrite()` 与 `atomic_replace_with_retry()` 原子替换，异常自动清理临时文件保护旧版不损毁。
4. **全量逆向解析 (`app/doc_preview.py` · `extract_docx_details`)**：使用强引用 `cell._tc` 对合并单元格去重（避免 lxml `Cell` 包装对象在迭代中被 GC 回收引发的 `id()` 地址复用误判），精准提取 `tables[0]` 12 项字段、`tables[1]` 多位点、多行正文与签名日期。
5. **领单参考手术日算法 (`app/signing_sheet_generator.py` · `get_surgery_date_bounds`)**：常规工作日提交默认标注前一日；若为 **周一提交**，自动向前回溯跨越周末展开覆盖 **上周五至周日** 手术窗口。

---

## 4. v7.3 病历综合查询多列布局与四维正交过滤架构

针对旧版综合查询“纵向条件框占用过大、缺独立诊断检索、归档/审核二维筛选无法表达多模块交叉组合”的痛点，`v7.3` 进行了专项架构升级：

1. **紧凑三行多列网格（`web/index.html` + `web/css/style.css`）**：
   - 第 1 行（`.search-dates-compact-row`）：送检日期区间（`今日/本周/本月/全部`）与报告日期区间（`今日/本周/本月/全部`）并排布局；
   - 第 2 行（`.search-inputs-grid`）：7 列自适应输入框网格（姓名、病理号、**独立病理诊断** `#search-pathology-diag`、住院号、门诊号、综合关键词、前缀），单行或窄屏自动折叠无挤压；
   - 第 3 行（`.search-status-actions-row`）：四维正交状态筛选 +【检索】【清空】动作区。
2. **独立“病理诊断”检索（`app/database.py`）**：
   - `search_patients()` 主查询通过 `LEFT JOIN ihc_reports ihc ON p.pathology_no = ihc.pathology_no` 并列接入 `ihc` 表各核心列；
   - `pathology_diag` 参数构建 `(p.pathology_diag LIKE ? OR ihc.pathology_diag LIKE ?)`，确保无论是初诊原诊断还是后续免疫组化最终诊断都能一框直查。
3. **四维正交全状态矩阵（进入与清空均默认全部 `ALL`）**：
   - **主报告进度 (`progress`)**：全部 / `UNSAVED` 未录入 / `SAVED_UNARCHIVED` 已保存未归档 / `REARCHIVE` 需重新归档 / `UNARCHIVED_ALL` 全部未归档 / `ARCHIVED` 已归档（兼容旧 `archived` API 入参）；
   - **审核/重切流转 (`review_status`)**：全部 / `NORMAL` 普通病例 / `PENDING_OR_RECUT` 待审核或重切 / `PENDING` 含待审核 / `RECUT` 含重切 / `PENDING_ONLY` 仅待审核 / `RECUT_ONLY` 仅重切 / `PENDING_AND_RECUT` 同时待审核且重切 / `APPROVED` 完成审核 / `APPROVED_FROM_PENDING` 完成审核(源自待审) / `APPROVED_FROM_RECUT` 完成审核(源自重切)；
   - **免疫组化 (`ihc_status`)**：全部 / `NONE` 无组化 / `ANY` 全部组化相关 / `NOT_CREATED` 组化未创建 / `CREATED_UNSAVED` 组化已创建未保存 / `SAVED_UNARCHIVED` 组化已保存未归档 / `REARCHIVE` 组化需重归 / `CREATED_UNARCHIVED` 组化已创建未归档 / `ARCHIVED` 组化已归档；
   - **外部 Word 状态 (`ext_mod`)**：全部 / `ANY` 任一外改 / `NORMAL` 仅常规Word外改 / `IHC` 仅组化Word外改 / `BOTH` 双报告均外改 / `NONE` 无外部修改。启用该维度筛选时，`GET /api/patients/search` 自动设置 `limit=None` 拉取全库挂载物理磁盘指纹过滤后再截断前 300 条展示，彻底防止库大时漏检外改。
4. **细粒度状态列渲染 (`renderSearchRowStatusBadges`)**：将原本混沌的单排标签拆分为清晰的 **主报告进度 + 审核/重切队列 + 组化独立五态 + 外改预警** 四维同格微章组，悬浮即显示完审来源队列与外改具体文件角色。
