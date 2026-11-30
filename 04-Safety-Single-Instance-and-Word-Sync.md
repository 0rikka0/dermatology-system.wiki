# 04. 数据安全、单实例守护与外部 Word 同步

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

## 5. 24 大核心逻辑冲突消解摘要

详细逐条剖析详见仓库文档 [`文档/系统逻辑设计与冲突梳理说明.md`](https://github.com/0rikka0/dermatology-system/blob/main/文档/系统逻辑设计与冲突梳理说明.md)，涵盖：

- **冲突 1–9**：编号分区碰撞、双草稿与 `已归档报告/` 边界、改诊断后旧名残留、改名改号多路径与组化并存清理、审核医生/日期不一致、撤销归档保留审核完成态；
- **冲突 10–18**：Windows `py_compile`/COM 打印参数兼容、防静默永删与 20 份热备快照、多开竞态与代理干扰探活、Word `~$` 锁与历史零误报、三层隔离与富文本保批注同步；
- **冲突 19–24**：重切完审 `is_needs_recut` 残留与旧库先索引报错、全库跨日期一键归档越权与筛选膨胀、组化生成日与报告日混淆、综合查询缓存滞后与目录黄色定位、正常启停零日志落盘与 `config_old.json` 防污染，以及 **`v7.3` 综合查询纵向压缩、独立病理诊断检索与四维正交跨模块全态组合筛选**。
