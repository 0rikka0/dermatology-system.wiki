# 04. 数据安全、高并发锁、单实例守护与外部 Word 同步

## 1. Windows 无感防多开四重防线 (`main.py` & `app/instance_lock.py`)

为彻底避免日常点击快捷方式重复拉起多份后台 `pythonw.exe` 进程抢占端口，系统在未加载重型业务模块前依次执行 4 层守护：

1. **OS 级命名互斥体**：调用 Win32 `CreateMutexW(None, False, "Local\\DermatologySystem_Instance_Lock")` 原子抢占（进程崩溃或强杀后内核自动释放句柄，绝不留下文件锁死锁）；
2. **独占监听端口**：`ThreadingHTTPServer` 明确设置 `allow_reuse_address = False` 并调用底层 socket `SO_EXCLUSIVEADDRUSE` 选项；
3. **运行时元数据追踪**：服务启动成功后写入 `.server_runtime.json`（含 `app_id`、`pid`、`port`、`url`），正常退出、调用 `/api/system/exit` 或 `--stop` 时清理；
4. **绕过系统代理特征探活**：二次启动若检测到互斥体已占用或读到有效运行时信息，强制采用无代理的 `urllib.request.ProxyHandler({})` 请求 `/api/status` 核对 `app_id == "dermatology-system"`，确认存活后直接调系统默认浏览器打开现存端口并静默退出。

---

## 2. 按需/崩溃内存日志与配置记忆治理 (`app/app_logger.py` & `app/config.py`)

- **正常启停零磁盘污染**：运行时日志完全保存在内存环形缓冲（`deque(maxlen=3000)` 运行日志 + `deque(maxlen=200)` 异常详情），同时使用 `_TeedStream` 兼容 `pythonw.exe` 无控制台空流；
- **仅两种触发写盘**：
  1. 在【⚙️ 系统设置】点击 **【📋 打印日志】**（`POST /api/system/export_log`），写入 `log/derm_debug_<时间戳>.log`，内含当前配置、历史配置、`工作目录` 与 SQLite 各状态只读行数统计及全量运行日志；
  2. 后台主流程或线程发生未捕获崩溃时自动通过 `sys.excepthook` / `threading.excepthook` 转储 `log/derm_crash_<时间戳>.log`。
- **既往配置记忆（`config_old.json`）**：仅在调用 `/api/init` 或 `/api/config` 提交保存时调用 `record_config_history()` 按 MRU 去重留存最多 50 条历史工作目录、报告医生与审核医生（Windows 路径大小写统一归一去重）；只读加载绝不创建文件。

---

## 3. 全链路防静默删除、覆写保护与 SQLite 快照 (`app/path_manager.py` & `app/database.py`)

| 防护面 | 核心实现机制 |
| :--- | :--- |
| **防静默永久删除** | `safe_delete_path()` 优先调用内置打包的 `send2trash`，回退至无 `shell=True` 的参数列表化 PowerShell 软删（20s 超时）；当遇到网络共享盘等导致两者均无法移入回收站的环境时，**严格禁止静默永久删除**，抛出 `RecycleBinFailedError` 返回 `HTTP 409 (confirm_permanent: true)` 交由界面二次弹窗确认。 |
| **覆写前先回收** | 所有报告生成、模板重建、普通与组化归档、签名单 Excel/Word 导出及移动覆盖前均统一调用 `backup_before_overwrite()`，先把旧版本文件送入系统回收站再生成新档。 |
| **排他占锁探测** | `_ensure_writable()` 预先测试文件是否被 Word/WPS 打开占锁，占用时主动阻止并提示中文关闭指引（`HTTP 409`）。 |
| **主键唯一归档清理** | 全系统弃用容易受改名/改诊断影响的文件名前缀匹配，统一升级为基于 `_matches_patient_no()` 主键解析，彻底消除 `已归档报告/` 中同病例旧名重复遗留，并全程绝不触碰 `未归档报告/临床照片/`。 |
| **WAL 热快照轮转** | 每日首次启动与每次执行 `delete_patient()` 前调用 `sqlite3.Connection.backup()` 在 `数据库/backups/` 生成时间戳一致备份，保留最新 **20 份** 并把过期旧快照移入回收站。 |

---

## 4. 外部 Word 检测、三层隔离同步与目录黄色高亮定位

### 4.1 三层物理隔离契约 (`POST /api/patients/<no>/sync_from_docx`)

| 文档层级 | 包含文件角色 | 正向导入行为边界（External Word ➔ DB & App） |
| :--- | :--- | :--- |
| **录入层** | `未归档报告/病理报告录入/*.docx` | 仅同步患者基础资料（姓名、病案号、送检部位等）与临床照片校验；**严格保护下游已填写的镜下描述与病理诊断不被空白录入单覆盖**。 |
| **草稿层** | `病理报告输出/`、`待审核/`、`重切/`、`完成审核/` | 解析 `tables[0]`/`[1]`/正文/签名并更新数据库与目录改名，使用 `shutil.copy2` 将带颜色与批注的富文本实体同级覆盖同步至其他草稿；若患者此前处于已归档则将 `archived` 置为 `2`，**绝不回写录入层也不直接覆写成品层**。 |
| **成品层** | `已归档报告/*.docx` ＆ `*_免疫组化报告.docx` | 直接解析更新库内对应报告字段、公共基本资料及规范归档命名，维持 `archived = 1`，**不逆向污染上游草稿旧文件也不复催重新归档**。 |

> **安全护栏**：检测阶段自动忽略 Word 生成的 `~$` 锁文件，且对历史无指纹空记录默认零误报；若在外部把 A 患者 Word 改成了 B 患者病理号，接口直接返回 `409 PATHOLOGY_NO_MISMATCH` 强制拦截；普通与免疫组化之间严格限制仅跨文档同步基础共有字段，绝不互相篡改各自专有诊断、医生与照片。

### 4.2 综合查询刷新重检与黄色高亮目录定位 (`ROLE_TO_PATH_KEY`)

- 当某患者同时拥有多达 8 种磁盘文档角色（`entry_report`、`output_report`、`pending_review_folder`、`recut_folder`、`approved_folder`、`ihc_draft_report`、`archived_report`、`ihc_archived_report`）时，仅凭列表一个 `Word已外改` 标签难以快速排查具体哪份文件被改；
- 在 `app/path_manager.py` 建立 `ROLE_TO_PATH_KEY` 字典与 `attach_sync_status_to_paths()`：
  1. 在【病历综合查询】点击右上【🔄 刷新列表】，以 `cache: "no-store"` 重拉库与全盘外改检验并弹出结果统计；
  2. 存在外改的患者行自动点亮琥珀色【📂 目录】按钮（`.btn-tbl-paths-ext`）；
  3. 点开弹窗调用 `GET /api/patients/<no>/paths`，实时扫描并把发生外部修改的目录卡片高亮为黄色（`.path-item-external-mod` + `⚠️ 已外部修改` 标签及文件名），同时通过 `syncSearchRowExternalState()` 反向刷新表格行显示。

---

## 5. v8.0 高并发防竞态、严格成品归档与多报告稳定性架构

针对低性能主机/卡顿磁盘环境下的并发“保存 + 立即归档”竞态与多报告扫盘卡顿痛点，`v8.0` 建立五层协同稳定架构：

### 5.1 后端双层解耦锁模型 (`app/server.py`)
1. **按患者可重入写锁 (`patient_write_lock` / `patient_write_locks`)**：
   - 以大写规范化病理号为粒度维护线程安全 `RLock` 注册表；同一患者的所有新建、修改（改号按字典序同时锁住旧号与新号防止 AB/BA 死锁）、删除、保存、审核、归档、外改同步、状态修改与撤销操作严格串行，跨患者 100% 并行零互阻；
   - 批量归档（`batch_archive_today` / `batch_archive_all`）逐例在持锁后重新查库复核状态，若全部候选已在并发中归档完毕则安全返回 `HTTP 200` 而非错误；并发重复录入同一病理号精确捕获 `sqlite3.IntegrityError` 返回 `409`。
2. **进程级独立 COM 打印锁 (`_PRINT_COM_LOCK`)**：
   - `/api/reports/print`、`/api/reviews/print`、`/api/ihc/print` 仅在写盘与更新数据库阶段持有 `patient_write_lock`，落盘完毕**立即释放患者锁**，再由独立的 `_PRINT_COM_LOCK` 串行驱动 Word/WPS COM 打印，既防多进程 COM 死锁，又绝不因打印机卡顿阻塞同患者归档或编辑。

### 5.2 全入口严格成品归档强守卫与免疫组化统一
- 单份归档（`/api/reports/archive`）、综合查询改状态归档（`/api/patients/<no>/status`）与外改同步彻底删除回退复制 `word_path`（`未归档报告/病理报告录入/` 空白草稿）的危险路径；
- 免疫组化归档（`/api/ihc/archive`）与普通报告制作统一强制校验 `ihc_saved == 1` 且草稿文件在盘，彻底杜绝未保存草稿被直接归档；
- 当数据库记录的成品草稿文件在磁盘缺失（如外部手工改名）时，所有归档入口统一拒绝静默猜文件，并返回明确指引：`“若曾手工重命名输出文件，请先重新保存或在综合查询中同步”`；
- 综合查询【修改状态】对已处于 `archived == 1` 的患者仅修改非阻断标签（如勾选/取消 `免疫组化`）时，完整保留 `已归档报告/` 中既有的第三层归档成品不被上游旧草稿覆写（A1 保护）。

### 5.3 隐藏临时文件原子覆写与瞬时锁退避重试 (`app/doc_generator.py` & `app/path_manager.py`)
- Word 报告保存与归档/同级草稿复制（`atomic_copy2_with_backup`）统一采用 **“同目录隐藏临时文件 `.__derm_tmp_*` 完整写入 → 回收站备份旧档 → `atomic_replace_with_retry()` 原子替换”** 流程；
- `atomic_replace_with_retry` 针对低配主机上杀毒软件实时扫描或资源管理器缩略图造成的瞬时 `PermissionError` 提供最多 5 次短退避重试；若写入或备份阶段任何一步失败，立即清理临时文件保全原有文件完整无损。

### 5.4 多报告目录批量索引提速 ($O(N+M)$)
- `app/path_manager.py` 新增 `build_work_dir_index(work_dir)` 一次性遍历工作区 8 类目录并按病理号建立哈希映射表，列表接口复用同一索引执行 `inspect_patient_doc_sync`；配合 `app/database.py` 新增 `get_all_ihc_reports_map(db_path)`，彻底消除 $O(N \times M)$ 重复扫盘与 N+1 组化查询（500 份归档 + 50 患者实测总耗时 <50ms）。

### 5.5 前端单患者无感衔接队列、未保存强拦截与原生弹窗统一 (`web/js/app.js`)
- **无感保存→归档衔接队列（方案 C1）**：制作、审核、免疫组化统一共享按单患者隔离的 `inFlightSaves` 注册表（含 `snapVersion`、`source` 跨工作区隔离及重叠保存 Promise 串联）。用户点击【保存】后即可直接点击【一键归档】/【完成审核】，前端静默等待该患者在途保存完成后自动衔接归档（切走患者时读取服务端最新状态而非错读新患者 DOM；若在途保存实际执行了外部修改正向导入 `synced_forward`，则暂停归档并弹窗提醒核对后再归档）；
- **三区统一未保存强拦截（方案 B2）**：编辑正文/照片/标注（含手动【重新读取照片】导致槽位或诊断变动）后未点击保存，直接点击归档或完成审核由原生 `alert()` 严格拦截；
- **原生 JS 弹窗统一与防竞态护栏**：全站错误提示（`alertError`）与确认统一调用原生 `alert()`/`confirm()` 保障低性能及老浏览器零卡顿；引入 `photoReqSeq` / `listReqSeq` 递增序号丢弃过期异步回调防快切串图、保存后列表刷新新增 `syncEditor` 防止覆写未保存编辑态，并为高频写操作统一挂载 `runWithButtonLock` 防连点重放。

### 5.6 报告输出三栏严控输出草稿源打印与双端截断守卫（v8.1 新增）
1. **统一严格输出草稿源（彻底移除空白录入与归档副本兜底）**：
   - `POST /api/output/batch_print` 统一以工作区输出草稿为准：左/中两栏（`regular` / `special`）严格限定校验文件位于 `未归档报告\病理报告输出\`（`_is_docx_in_dir(cand, output_dir_norm)`）；右栏（`ihc`）由原优先读取 `已归档报告\*_免疫组化报告.docx` 改为严格校验位于 `特殊患者归档\免疫组化\` 的 `ihc_doc_path` 且满足 `ihc_created == 1` 与 `ihc_saved == 1`；
   - 彻底删除对 `archive_dir` / `archive_file` 以及 `patients.word_path`（`病理报告录入\` 空白初稿）的任何兜底回退；任意一例输出文件缺失即在调用 Word COM 前**整批中止（0 份送打）**，返回 `HTTP 400`（`code: "PRINT_SOURCE_MISSING"`）及缺失明细，前端弹出原生 `alert()` 指引重新保存或综合查询同步。
2. **打印前双端外改与网页未保存硬截断**：
   - **前端前置校验 (`collectUnsavedItemsForPrint` & `guardOutputPrintBeforeSend`)**：单条【打印第1页】与三栏【一键打印列表中的所有报告】执行前统一检查待打印列表是否命中【报告制作】、`reviewState`【报告审核】、`ihcState`【免疫组化】、`state.isEditMode && state.entryHasUnsavedChanges`【患者信息录入编辑态】的未保存修改或 `inFlightSaves` 在途保存，以及外改标志；命中即中止并以原生 `alert()` 逐例报错；
   - **后端实时权威校验**：`POST /api/output/batch_print` 逐例在短暂持有 `patient_write_lock(p_no)` 期间实时调用 `inspect_patient_doc_sync()` 核查磁盘 SHA-256 指纹（常规/审核检查 `external_modified`，组化检查 `ihc_external_modified`），任意一例命中即在调用 Word COM 前整批中止并返回 `HTTP 409`（`code: "PRINT_EXTERNAL_MODIFIED_BLOCKED"`），前端弹出原生 `alert()` 并自动刷新对应输出栏标出 `⚠️ Word已外改` 徽标。

### 5.7 系统设置患者数据导入与导出一致性引擎（v8.2 新增）
1. **三阶只读工作目录一致性强核验 (`validate_work_directory_consistency` & `inspect_external_database`)**：
   - 全程严格只读（绝不向源目录调用 `os.makedirs` 或改写源库），预先拒绝与当前 `work_dir` 相同或互为上下级嵌套的目录（`is_same_or_nested_dir`）；
   - **第一阶（目录结构）**：核验全部 11 项标准 `SUBDIRECTORIES` 与 `数据库\pathology.db` 齐全，防止误选子目录；
   - **第二阶（数据库完整性）**：复制 `pathology.db` 及可选 `-wal`/`-shm` 至私密临时目录后运行 `PRAGMA quick_check`、核心表/列结构、非空唯一主键（含大小写冲突检测）及 `ihc_reports` 外键关联核验；
   - **第三阶（库-文件命名一致性）**：建立 $O(N)$ 只读索引 `_build_readonly_transfer_index()`，核查每名患者在各托管目录的文件存在性、非 0 字节、单目录唯一性及 `{病理号}_{姓名}` 命名一致性（兼容姓名清洗后含下划线 `_`，严格忽略 `临床照片/` 与未登记杂项文件）；任一项不符均生成分项原因与具体修复建议，前端通过原生 JS `alert()` 明示阻断。
2. **主键重合一次询问、安全覆盖清旧与路径/指纹校准**：
   - 导入前若检测到目标库存在相同 `pathology_no`，仅通过原生 `confirm()` 统一询问一次：**确定** = 全部覆盖重合患者并导入不重合新患者，**取消** = 跳过重合患者、仅导入不重合新患者；
   - 合并前自动调用 `backup_database(db_path, reason="pre_import")` 生成容灾快照；逐例持 `patient_write_lock(p_no)` 执行：覆盖场景先通过 `clean_patient_managed_files_for_overwrite()` 预检目标 `.docx` 写锁并将目标旧文件/旧目录全部安全移入回收站（严禁触碰 `临床照片/`），再通过 `copy_patient_artifacts_between_workdirs()` 复制源关联文件、重映射所有路径列与 `selected_images`（含特殊审核照片目录兜底）并重算新鲜 SHA-256 `doc_sync_meta`（杜绝导入后大面积误报 `Word已外改`）。
3. **按送检日期便携导出、先自检后选址与并发防卡死护栏**：
   - 导出端按 `pathology_no` 内提取的送检日期范围在 `%TEMP%` 按工作目录结构打包（自动排除 `临床照片/`），执行 `finalize_portable_database()` 彻底清除 `-wal`/`-shm` 并对导出包运行全量 `validate_work_directory_consistency()` 自检；
   - 自检通过后经无 `tkinter` 依赖的纯 `.NET 2.0 FolderBrowserDialog`（不可见 `TopMost` 宿主窗体防止弹窗藏在浏览器后，兼容 Win7/10/11）让用户选址，拒绝保存进当前 `work_dir` 内部；跨盘逐文件写入并经 `remap_exported_db_paths_and_meta()` 校准目标绝对路径与 SHA-256 指纹，清理临时目录后调用 `explorer /select` 高亮定位导出目录（写入中断自动清理残留半成品）；
   - 后台采用原子单活锁 `_try_create_transfer_task()` 并自动回收超时遗弃的 `ready_to_save` 临时目录；任务运行期间服务端 `HTTP 409` 拦截 `/api/init` 与 `/api/config` 切库、前端锁禁切库保存与退出程序按钮；前端以带 5 次网络瞬断容错的 350ms 轮询刷新进度条与滚动日志框（DOM 上限 200 行保低配流畅），导入完成后依据 `overwritten_nos` 自动刷新各工作区当前编辑态与录入自动排号。

---

## 6. 30 大核心逻辑冲突消解摘要

详细逐条剖析详见仓库文档 [`文档/系统逻辑设计与冲突梳理说明.md`](https://github.com/0rikka0/dermatology-system/blob/main/文档/系统逻辑设计与冲突梳理说明.md)，涵盖：

- **冲突 1–9**：编号分区碰撞、双草稿与 `已归档报告/` 边界、改诊断后旧名残留、改名改号多路径与组化并存清理、审核医生/日期不一致、撤销归档保留审核完成态；
- **冲突 10–18**：Windows `py_compile`/COM 打印参数兼容、防静默永删与 20 份热备快照、多开竞态与代理干扰探活、Word `~$` 锁与历史零误报、三层隔离与富文本保批注同步；
- **冲突 19–24**：重切完审 `is_needs_recut` 残留与旧库先索引报错、全库跨日期一键归档越权与筛选膨胀、组化生成日与报告日混淆、综合查询缓存滞后与目录黄色定位、正常启停零日志落盘与 `config_old.json` 防污染，以及 **`v7.3` 综合查询纵向压缩、独立病理诊断检索与四维正交跨模块全态组合筛选**；
- **冲突 25–30（v8.0 / v8.1 / v8.2 新增）**：低性能卡顿环境并发“保存 + 立即归档”误归空白录入稿根治、COM 打印阻塞与多报告重复扫盘提速、未保存归档（含免疫组化统一）/外部手工改名失配明示/状态弹窗 A1 成品保护、原子覆写与前端防竞态治理、`v8.1` 报告输出三栏统一输出草稿源打印与外改/未保存整批截断去 `word_path` 兜底，以及 **`v8.2` 跨工作目录患者数据导入导出一致性核验、主键覆盖清旧与路径/SHA-256 校准、便携库 WAL 收口与低性能异步进度防假死治理**。
