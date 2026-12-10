# 02. 数据库模型与状态机流转

## 1. 数据库配置与旧库自动迁移机制 (`app/database.py`)

- **并发模式与批量查询（v8.0 增强）**：每次通过 `get_connection(db_path)` 打开连接即设置 `PRAGMA journal_mode=WAL`、`PRAGMA synchronous=NORMAL` 与 `PRAGMA busy_timeout=15000`，支持列表刷新、编辑保存与后台检测高并发安全访问；新增 `get_all_ihc_reports_map(db_path)` 一次查询映射全部免疫组化记录，彻底消除制作/审核/综合查询列表的 N+1 数据库查询瓶颈。
- **旧版数据库无损升级序（v7.0 修复）**：
  - `init_db()` 严格先完成 `patients` 与 `ihc_reports` 增量列迁移（检查 `PRAGMA table_info` 动态 `ALTER TABLE ... ADD COLUMN` 并执行必要历史数据回填），**全部列就绪后再执行 `CREATE INDEX IF NOT EXISTS`**；
  - 对历史上可能卡在 `review_status = '完成审核'` 但 `is_needs_recut = 1` 的老记录执行自动修复清零；
  - 为 `ihc_reports` 新增 `ihc_saved` 时，自动按 `archived IN (1, 2)` 或 `updated_at != created_at` 为老库回填 `ihc_saved = 1`，避免旧库数据被误判为未保存草稿。
- **跨目录导入核验与导出便携库收口（v8.2 新增）**：
  - `inspect_external_database(db_path)`：将外部 `pathology.db` 连同可选 `-wal` / `-shm` 副文件拷贝至私密临时目录后只读打开，绝不改动源盘（兼容只读 U 盘与未完全关闭的 WAL 快照）；依次执行 `PRAGMA quick_check`、主/副表必填列结构校验（`REQUIRED_PATIENT_COLUMNS` / `REQUIRED_IHC_COLUMNS`）、空主键与大小写冲突重号检测、以及 `ihc_reports` 孤立外键记录拦截，并为旧版库记录自动补齐 `ihc_saved` 与 `ihc_created_date_raw`；
  - `extract_pathology_submission_date_raw(patient)` 与 `get_patients_by_pathology_submission_date(db_path, start_date, end_date)`：优先从 `pathology_no` 解析送检日期（仅在非标准病理号时回退 `submission_date_raw`），按闭区间精准匹配导出范围及关联 `ihc_reports`；
  - `upsert_imported_patient_record(db_path, patient_dict, ihc_dict, replace_existing)`：按 `PATIENT_TABLE_COLUMNS` / `IHC_TABLE_COLUMNS` 原子执行 `INSERT OR REPLACE` / `INSERT OR IGNORE`（当覆盖导入的新记录无组化数据时同步清理目标库旧 `ihc_reports` 残余行，并规范化 `完成审核` 标志）；
  - `finalize_portable_database(db_path)`：对导出库执行 `PRAGMA wal_checkpoint(TRUNCATE);` 与 `PRAGMA journal_mode = DELETE;`，确保所有记录彻底刷入单一 `pathology.db` 文件，交付后零 `-wal`/`-shm` 残留。

---

## 2. 双表结构数据字典

### 2.1 主表 `patients`

| 字段群 | 列名与类型 | 核心语义与约束 |
| :--- | :--- | :--- |
| **标识与分类** | `pathology_no` (TEXT UNIQUE) / `prefix` (TEXT) / `seq_date` (TEXT) / `seq_num` (INTEGER) | 病理号主键（`无前缀` / `B` / `L` / `H` / `T`）；`prefix + seq_date + seq_num` 决定每日独立流水顺序 |
| **患者基本信息** | `name`, `gender`, `age`, `ethnicity`, `occupation`, `phone`, `address`, `inpatient_no`, `outpatient_no`, `bed_no` | 12 项报告表头信息；年龄支持 `岁/月/日` 及自由字符串（如 `1岁3月`） |
| **送检信息** | `submission_date`, `submission_date_raw`, `referring_unit`, `referring_department`, `referring_doctor`, `clinical_diagnosis`, `clinical_history`, `biopsy_sites`, `specimen_count` | 日期保留中文标准串与 `_raw` 原值（`YYYY-MM-DD`）用于精确范围比较；`biopsy_sites` 为 JSON 数组 |
| **报告与诊断** | `report_date`, `report_date_raw`, `report_doctor`, `review_doctor`, `microscopic_desc`, `pathology_diag`, `image_count`, `template_category` | `image_count` 驱动 1/2/3–9 图模板自动选型与行数建议控制 |
| **文件指针** | `entry_report_path`, `final_report_path`, `archive_file`, `archive_folder`, `clinical_photo_dir`, `pathology_photo_dir` | 记录三轨各层最新有效 Word 与照片目录路径 |
| **审核/流转标志** | `review_status`, `is_pending_review`, `is_needs_recut`, `is_needs_ihc`, `approved_from_status`, `review_completed_date`, `review_completed_date_raw` | 支持待审核与重切共存及历史队列精准回溯；`build_review_status()` 动态合成状态串 |
| **归档进度与指纹** | `archived` (0/1/2), `doc_sync_meta` (TEXT JSON), `created_at`, `updated_at` | `0`=未归档、`1`=已归档、`2`=需重新归档；`doc_sync_meta` 记录各文档角色 SHA-256 指纹 |

### 2.2 独立免疫组化副表 `ihc_reports`

| 列名与类型 | 核心语义与约束 |
| :--- | :--- |
| `pathology_no` (TEXT UNIQUE) | 与 `patients.pathology_no` 一一对应关联 |
| `ihc_created` / `ihc_saved` (INTEGER) | `1/0` 独立标记副本创建与保存状态；新建/重建重置 `ihc_saved = 0`，独立保存、外改导入、归档、撤档均维持 `ihc_saved = 1` |
| `ihc_created_date` / `ihc_created_date_raw` (TEXT) | 仅在 `/api/ihc/create` 创建/重建时记录当前系统日期；编辑页改“报告日期”绝对不覆盖此字段（旧数据回退 `created_at` 日期） |
| `report_date` / `report_date_raw`, `report_doctor`, `review_doctor` | 组化报告专属抬头与日期字段（与原报告分离） |
| `microscopic_desc`, `pathology_diag`, `image_count` | 组化独立镜下描述、诊断与照片数量 |
| `draft_docx_path`, `draft_folder_path`, `pathology_photo_dir` | 位于 `特殊患者归档/免疫组化/<患者目录>/` 的独立工作副本 |
| `archived` (0/1/2), `archive_file`, `doc_sync_meta` | `archive_file` 形如 `已归档报告/<原文件名>_免疫组化报告.docx`，与原报告同目录并存互不覆盖 |

---

## 3. 核心状态机演进规则

### 3.1 主报告归档进度 (`patients.archived`)
- **`0`（未归档）**：分为 `未录入`（`final_report_path` 为空）与 `已保存未归档`（已生成 `病理报告输出/` 成品草稿）。
- **`0 ➔ 1`（正式归档，v8.0 严格成品强守卫）**：在制作区【一键归档】/【批量归档】、综合查询【修改状态】，或审核区【完成审核】弹窗选“是”立即自动归档。全部入口严格校验 `final_report_path` 对应的成品草稿在盘，**绝对禁止回退复制 `未归档报告/病理报告录入/` 空白初稿**；若因外部手工重命名导致输出文件失配，明确返回 `400` 报错指引（“若曾手工重命名输出文件，请先重新保存或在综合查询中同步”）。
- **`1 ➔ 2`（需重新归档）**：
  - 在【患者信息录入】修改此前处于 `archived IN (1, 2)` 患者的基本信息（注：对 `archived == 0` 的未归档患者改信息保持 `0`，不误弹重归档询问）；
  - 已归档患者在制作区或审核区保存新内容、通过【修改状态】或导入草稿层外部 Word 修改。
  - *注：`已归档层`（Finished Archive）的外部 Word 直接修改经确认导入后，直接更新库内字段与归档命名并保持 `archived = 1`，不强行打回重归；此后若仅在综合查询【修改状态】弹窗为已归档患者勾选/取消非阻断标签（如 `免疫组化`）且未切换归档状态，系统完整保留其第三层归档成品不被上游旧草稿覆写（A1 保护）。*

### 3.2 待审核与重切等价闭环（v7.0 修复）
1. **队列独立标记**：`is_pending_review` 与 `is_needs_recut` 可独立存在，也可 **同时为 `1`**。
2. **完成审核 (`mark_patient_approved`)**：
   - 将 `review_status` 置为 `"完成审核"`，`approved_from_status` 记住来源（`"待审核"`、`"需重切"` 或两者组合）；
   - **同时清零** `is_pending_review = 0` 与 `is_needs_recut = 0`，记录 `review_completed_date` 及 `_raw`；
   - 原生 `confirm()` 若选“是”，直接调用归档写入 `已归档报告/` 并迁移草稿至 `特殊患者归档/完成审核/`；若选“否”，保持 `archived = 2` 等候制作区单条或全量补归档。
3. **撤销审核 (`unapprove_patient`)**：依据 `approved_from_status` 自动恢复原 `is_pending_review` / `is_needs_recut` 状态，清零 `review_completed_date*` 并移回原草稿目录。

### 3.3 独立免疫组化五态机 (`ihc_reports`)
1. **组化未创建**：`patients.is_needs_ihc == 1` 且未建档或 `ihc_created == 0`；
2. **组化已创建未保存**：`/api/ihc/create` 复制原已归档报告后，置 `ihc_created = 1, ihc_saved = 0, archived = 0`；
3. **组化已保存未归档**：`/api/ihc/save` 或组化外改导入后，置 `ihc_saved = 1, archived = 0`；
4. **组化需重归**：组化已归档后再次在信息录入/组化编辑/草稿层外改更新，置 `ihc_saved = 1, archived = 2`；
5. **组化已归档（v8.0 统一守卫）**：`/api/ihc/archive` 统一与主报告执行严格保存前提校验——必须满足 `ihc_saved == 1` 且草稿文件在盘（外部改名则明确报错指引），禁止归档刚创建尚未保存的组化草稿；通过后经原子临时文件覆写输出 `<原文件>_免疫组化报告.docx`，置 `ihc_saved = 1, archived = 1`。
