# 开发文档（DEVELOPMENT.md）

> 中断恢复（对话中断/额度耗尽/沙箱重置/发布传入一半）见 **[RESUME.md](RESUME.md)**；
> 接续第一步永远是 `python3 scripts/status.py`（本地+发布页真实状态一条命令看清）。

> Legado 阅读书源仓库自动采集系统的架构、数据流、CLI、发布与故障排查说明。
> 维护者视角的完整手册。用户文档见 [README.md](README.md)。

---

## 1. 系统架构：三层隔离

```
┌─ 采集层（GitHub Actions 每周日自动，无人值守）─────────────────────────┐
│ .github/workflows/auto-update.yml                                     │
│   → collect_staged 逻辑（collectors.py）                               │
│   → yckceo列表(前10页) + 合集(前30个) + 大佬仓库(2个存活)              │
│   → clean_and_dedup（流式清洗/域名去重/规则完整性）                    │
│   → 产物 weekly/cleaned_YYYYMMDD_HHMMSS.json 自动 commit+push          │
└──────────────────────────────────────────────────────────────────────┘
                              ▼ git pull（国内网络）
┌─ 中间层（本地执行，正式版不受影响）───────────────────────────────────┐
│ python3 autocollect.py --from-cleaned weekly/cleaned_X.json --stage    │
│   → validate_sources（两级校验）                                       │
│   → filter_junk_sources（垃圾过滤，成人归组）                          │
│   → organize_sources（整理/改名/排序，大厂保护）                       │
│   → 合并进 books_pending.json（多次采集累积）                          │
└──────────────────────────────────────────────────────────────────────┘
                              ▼ 用户确认「发布」
┌─ 正式版（发布动作，校验一步不少）─────────────────────────────────────┐
│ python3 autocollect.py --publish-pending --publish                     │
│   → 大厂12原样保护                                                     │
│   → 其余全部重新走两级校验 + 垃圾过滤（发布前完整校验）                 │
│   → 提升为 books.json + clean_rules.json + collect_report.md           │
│   → auto_publish：git commit+push + 发布页开新版本（见"发布版本策略"）  │
└──────────────────────────────────────────────────────────────────────┘
```

**发布版本策略（2026-11-05 用户要求）**：每次发布都到发布页发布**新版本**，不再只覆盖旧 tag。
`publisher.get_next_release_tag()` 读现有 Releases 最新 `vX.Y.Z` tag，patch+1（v3.2.7→v3.2.8）；
目标 tag 不存在则创建新 Release，已存在则更新其 assets（历史 tag 内容保持最新）。
合并路径已防污染：`organizer.organize_sources` 入口对全部源统一 `clean_url`（兼容校验输出包装结构与正式版裸结构）。

**为什么采集与校验分离**：GitHub Actions 免费 runner 在美国，跨洋访问国内站点
采集可行（实测列表页 3.3s / JSON 2.2s / CDN 1.9s），但存活/搜索校验针对国内书源站
跨洋大量误判（合格率 72% → 27%）。因此：**采集在 Actions，校验必须国内网络**。

**断点续传矩阵（2026-11-05 补全，豆包对话/沙箱中断均可持续）**：

| 环节 | 断点机制 | 中断后 |
|------|----------|--------|
| 采集分片（collect_staged） | 每段独立落盘 raw_list/raw_heji_*/raw_gurus.json | 重跑当前段即可，已完成段不动 |
| 合集ID提取（collect_heji_ids） | 每页落盘 heji_ids.json + 已有ID续爬 | 只补缺失页 |
| 合集批量下载（collect_heji_batch） | heji/{cid}.json 已存在跳过 | 只补缺失合集 |
| 流式清洗（run_from_fragments clean） | clean_tmp.json checkpoint（每10/50分片） | 从checkpoint继续 |
| 分批校验（run_from_fragments validate） | validated.json/dead.json 每批追加+URL去重 | 从 --start 继续 |
| **两级校验（--stage/--publish/--publish-pending）** | **ckpt_{tag}_{validated,dead}.json 每批落盘（batch=300/200）** | **重启跳过已验源（含已淘汰），只补未验** |
| 整理/过滤/报告 | 秒级操作 | 无需断点 |

---

## 2. 模块职责

### autocollect_core/（10 模块，核心逻辑单一数据源）

| 模块 | 职责 | 关键函数 |
|------|------|----------|
| `config.py` | 常量：大厂12清单、垃圾/成人关键词表、数据源URL、路径、请求参数 | `BIG_SITE_*`、`JUNK_*`、`ADULT_GROUP`、`GENERIC_TEST_KEYWORDS`（我的/天下/重生…）、`REQUEST_TIMEOUT/RETRY/CONCURRENCY`（支持 `YCKCEO_*` 环境变量覆盖） |
| `url_key` 比对归一化 | `utils.url_key` = `clean_url` + 抹平尾斜杠 + 协议/host 小写（路径保持敏感）。**所有"这两个 URL 是不是同一个源"的判断都要用它，不能用 `clean_url`**——`clean_url` 不动尾斜杠，`https://a.com` 与 `https://a.com/` 会被当成两个源，去重失效（实测导致中间层 120 条重复） |
| 上游校验标记 | `utils.extract_upstream_marks` / `tag_upstream_marks`：合集作者写在分组名里的 `校验可用/已检/失效` 是唯一的免费质量信号，整理重写 `bookSourceGroup` 前必须抄进 `comment`（`cleaner.py` 成人归组处 + `organizer.py` 规范分组处，两处都要）。写入幂等，不覆盖门槛写的 `// 健康度:` |
| `host_of` 唯一实现 | 域名归一化只有一处：`utils.host_of` 去协议/路径/端口，并把 `www/m/wap/mobile` 前缀统一去掉。`health_gate` / `deep_gate` / `stage_daily` 三处 `_host` 都委托它——历史上两个 gate 只去 `www.`，导致 `m.hongxiu.com` 在大厂豁免集合里匹配不上 `hongxiu.com`，红袖移动版被误删 |
| `tests/test_core.py` | 14 项纯函数单测（不联网）：`_split_index` 索引语法、`host_of` 归一化、`is_static` 静态站豁免。审计 E4 实跑，改坏断言会让审计 FAIL |
| `utils.py` | 日志 / `clean_url` / `get_domain` / `fetch_url` / **`host_of(url)`**，以及统一 JSON 落盘：`load_json(path, default)` 损坏兜底、`dump_json(data, path, atomic=True, indent=2)` 中文不转义 + **原子写**（写 `.tmp` → `flush` → `fsync` → `os.replace`；rename 只保证目录项原子，不保证数据刷盘）。所有产物与断点的写入必须走它，禁止直接 `open(...,'w')`（审计 D8 强制） |
 日志、反爬请求、域名工具 | `fetch_url(url, timeout, retry)`（UA+Referer+verify=False）、`clean_url`、`get_domain` |
| `collectors.py` | 采集三路数据源 | `collect_yckceo_list(months, page_start, page_end)`、`collect_yckceo_heji(months, page_start, page_end, limit)`、`collect_gurus()`、`collect_all(months)`；`parse_update_time`/`extract_update_times`/`filter_by_months`（时间过滤） |
| `naming.py` | 命名相关（2026-11-12 从 organizer 抽出）：`natural_name_key` 自然排序键、`generate_chinese_name` 重名加序号、`renumber_name_families` 同族尾号从 1 重编 |
| `publish_flow.py` | 发布流程（2026-11-12 从 autocollect.py 抽出）：`publish_pending_flow` 中间层→正式版 full 校验+合并+写 books.json+发 Release |
| `cleaner.py` | 清洗去重 + 分类判定 | `clean_and_dedup(raw)`（流式+checkpoint）、`is_big_site`、`classify_junk`/`is_adult_source`/`filter_junk_sources`（失效/测试先剔→成人无条件保留→其余非小说剔） |
| `legado_rules.py` | **Legado 规则解析引擎**（真实性校验用） | `parse_book_list(html, bookList, name, url)`（CSS+XPath 双引擎、`||` 多候选）、`parse_explore_entries(exploreUrl)`（JSON数组/`标题::URL` 两种格式） |
| `validators.py` | 校验层：规则完整性 / quick / full / 检查点续跑 / 搜索解析 / 发现解析 / 成人宽松。2026-11-14 按社区口径补三项：①搜索关键词优先用源自带 `checkKeyWord`（官方 `getCheckKeyword` 语义，481 源带此字段）②解析结果用 `bookUrlPattern` 校核是否真为书籍详情页（559 源带此字段）③`check_chain_usable` 真跑 **详情→目录→正文** 三页，`check_source_usable(deep=True)` 触发 |
 两级校验 + 真实性校验 | `check_rule_integrity`、`quick_validate`（首页连通性，WAF 不淘汰）、`check_search_parsed`（通用关键词轮试+规则解析，三态 ok/bad/blocked）、`check_explore_parsed`（发现页前3入口轮试至少1个解析出书）、`check_source_usable`（搜索/发现至少一项可用）、`validate_sources(cleaned)` → `(validated, dead)`（大厂保护） |
| `organizer.py` | 整理输出 | `organize_sources(validated, existing)`（大厂保护最顶 + 四字改名 + **成人豁免改名/符号清理** + 名字族自然排序 + customOrder） |
| `cleanrules.py` | 净化规则 | `collect_clean_rules()`（nyasama 包）、`generate_clean_rules(final, rules)`（去重优化输出） |
| `report.py` | 采集报告 | `generate_report(raw, cleaned, dead, final, big_count)`（真实统计） |
| `publisher.py` | 发布 | `publish_release()`（**每次发新版 vX.Y.Z**，patch+1）、`auto_publish(final_count, big_count)`（git→push→Release→assets 上传 uploads.github.com） |

### scripts/（分步执行，断点恢复友好）

| 脚本 | 用途 |
|------|------|
| `run_daily_collect.sh` | 一键分步全流程（MONTHS 参数，默认 1；A 采集→B 清洗→C 分批校验→D 垃圾过滤→E 整理发布），本地 crontab 每日触发 |
| `stage_daily.py` | 每日增量入库：只取当天 cleaned 里正式版与中间层都没有的 URL → 确定性探活 → 垃圾过滤 → 追加进 pending；含 `fcntl` 排他锁（双进程并发写不丢数据）与损坏 JSON 兜底。**`--report` 写 `weekly/stage_report.json`**（new_candidates / blocked_by_blacklist / added / dead / junk），供摘要的 `stage` 字段读取 |
| `monthly_release.py` | 每月自动合并发布（Actions auto 通道）：重新采集 → 明确死站剔除 → 垃圾过滤 → 合并 → `auto_publish(mode="auto")` |
| `liveness.py`（core） | 全管道唯一判死口径：404/410 与域名不存在才判死，403/405/429/5xx/超时保留 |
| `site_health.py` | 站点健康度体检（本地专项）：只读首页 + `sitemap.xml` 的 `<lastmod>`/`<loc>`，不碰站内搜索接口。判活跃/正常/迟缓/僵尸/无信号/不可达。2026-11-14 建立，替代"爬搜索接口抽样"方案（后者反爬命中率仅 22-28%，判出的"差"其实是爬不进去） |
| `deep_gate.py` | 进站深查门槛（接入每日 workflow）：只对门口标了"疑似/僵尸"的新候选进站（`--max 40 --only-suspect`），读目录页最新章节日期确认在更新才放行；≤180 天活、>180 天且首页同向才剔除、**`home_days is None` 一律放行**（拿不到证据≠没有矛盾证据，原写法 `hd is not None and hd <= 180` 会在 None 时落进删除分支）、大厂豁免、静态站豁免 |
| `site_deep_check.py` | 进站深查：抓首页一本书 → 目录页"最新章节"日期，判活/僵尸。**唯一可信的判死依据**——首页日期和 sitemap 都可能是模板/荒废数据（实测 2024-04-20 被七八个站共享） |
| `health_gate.py`（`--report` 输出门槛实况） | 新源健康度门槛（接入每日 workflow）：只对本次新增候选体检，**只认 sitemap `<lastmod>` 硬证据且 >180 天**才剔除；跨洋取不到 sitemap 一律放行；**内置 BIG_SITES 大厂豁免**（实测晋江 sitemap 停 2020、黑岩首页挂 2019 版权年，均被误判，故豁免）。**`detect_template_dates()`：同一 lastmod 在本批 ≥3 次视为模板假数据整组放行**（爱丽丝书屋 4 镜像共用 2024-08-19 但都在正常服务）|
| `audit_pipeline.py` | 巡检管道审计（只读）：44 个检查点覆盖调度/采集/中间层/校验/排序/发布/恢复/文档/健壮性/并发，输出 PASS/WARN/FAIL + 证据 |
| `reorder.py` | 整库顺序规整（`--dry-run` 可先看）：大厂固定序 → 分组序 → 族名自然序 → 成人最末 |
| `collect_staged.py` | 分段采集：`list`（前10页）/ `heji start end`（--limit 默认30）/ `gurus` |
| `collect_heji_ids.py` | 提取合集列表全部 id → `heji_ids.json` |
| `collect_heji_batch.py` | 逐合集独立落盘下载（断点续传，中断零损失） |
| `run_from_fragments.py` | 分片恢复：`clean`（合并分片+清洗+成人豁免，兼容 raw_heji_*.json 与 heji/*.json 两种路径）/ `validate --start --count`（分批）/ `final --input --publish` |
| `filter_junk_sources.py` | 垃圾过滤+成人归组（复用 cleaner 核心函数） |
| `check_usable.py` | 真实性专项检测：全量/抽样跑 `check_source_usable`，输出 usable_report + 断点 ckpt_usable.json；`--deep` 启用**详情→目录→正文三级链路校验**（社区四项校验口径，断点独立 `ckpt_usable_deep.json`） |
| `daily_summary.py` | 每日采集统计与摘要（2026-11-14 从 workflow 内联 heredoc 抽出）：`stats` 打印分片/清洗统计，`append` 生成 `weekly/daily_summary.json` + 追加 `daily_history.jsonl`（北京时间、保留 120 天）。摘要含 `gates`（两门槛实况）/`stage`（中间层阶段实况）/`gates_error`（report 缺失或读失败时可见，不静默吞） |
| `status.py` | **状态自检**：正式版/中间层源数与分组、最新 cleaned、校验断点、采集分片、git 状态、发布页最新版本与 assets 完整性、crontab 是否在（中断接续第一步） |
| `install_cron.sh` | 一键重建本地 crontab（每日采集时段，VM 重置后恢复用） |

---

## 3. 数据流与产物

```
原始采集（流式，防内存爆）        清洗（checkpoint）        校验（分批）
raw/autocollect/                  cleaned_*.json           validated.json
├─ raw_list.json (列表前10页)       （域名去重 13,713→        （两级校验 1,422 合格，
├─ raw_heji_1_1.json (合集前30)     6,867→规则完整通过）      淘汰落盘 dead.json）
├─ raw_gurus.json (大佬1640)                               ↓
└─ heji/*.json (批量下载分片)      垃圾过滤                整理发布
                                  validated_clean.json →  books.json(929)
                                                        →  clean_rules.json(1176)
                                                        →  collect_report.md
三层模式下：
  weekly/cleaned_*.json（Actions 产物，已 push 仓库）
  books_pending.json（中间层，待确认）
```

---

## 4. CLI 参数全集

### autocollect.py

| 参数 | 说明 |
|------|------|
| `--collect` | 只执行采集 |
| `--validate` | 只执行校验 |
| `--merge` | 只执行合并整理 |
| `--publish` | 跑完自动发布（git push + Release assets 更新） |
| `--months N` | 采集最近 N 个月（默认 1；按更新时间过滤，整页超范围自动停止翻页） |
| `--collect-only` | **Actions 用**：采集+清洗+规则校验 → `weekly/cleaned_*.json`，不做存活探测 |
| `--from-cleaned FILE` | **本地用**：从清洗结果继续（校验+过滤+整理），跳过采集/清洗 |
| `--stage` | 整理结果合并进 `books_pending.json`（中间层），不发布 |
| `--publish-pending` | 中间层提升正式版：**发布前完整校验**（大厂保护+两级校验+垃圾过滤），加 `--publish` 才更新 Release |

### scripts/collect_staged.py

| 命令 | 参数 | 说明 |
|------|------|------|
| `list` | `--months N` | 采集列表前 10 页 → `raw_list.json` |
| `heji start end` | `--months N`、`--limit K` | 采集合集页范围 → `raw_heji_s_e.json`，取列表前 K 个（默认 30） |
| `gurus` | - | 4 个大佬仓库直链 → `raw_gurus.json` |

### scripts/run_from_fragments.py

| 命令 | 参数 | 说明 |
|------|------|------|
| `clean` | - | 合并分片（list + raw_heji_*.json + heji/*.json + gurus）→ 流式清洗（checkpoint） |
| `validate` | `--start` `--count` | 分批两级校验（每批 1000，追加 validated.json，dead.json 落淘汰原因） |
| `final` | `--input FILE` `--publish` | 整理+报告+可选发布 |

### 环境变量（跨洋优化）

| 变量 | 默认 | 说明 |
|------|------|------|
| `YCKCEO_TIMEOUT` | 10 | 单请求超时秒数（Actions 设 30） |
| `YCKCEO_RETRY` | 2 | 失败重试次数（Actions 设 3） |
| `YCKCEO_CONCURRENCY` | 20 | 批量下载/校验并发 |

---

## 5. 校验体系（发布前一步不少）

> **分档原则（2026-11 用户明确要求）**：采集池第一遍量太大，只做存活校验（quick）；
> 所有需求（真实性/关键词/成人规则/排序）在**发布前**完整执行（full），一步不少。
> - `validate_sources(sources, mode="quick"|"full")`，默认 quick
> - `validate_sources_with_checkpoint(..., mode=)`，两种档位 ckpt 文件自动分名，互不覆盖
> - quick 档：首页可达性 + WAF 识别（死站直接淘汰，pass_rate=1.0）
> - full 档：quick + 真实性校验（下文第 4 条）
> - 接入点：`autocollect.py` 采集校验=quick，`--publish-pending`=full；`run_from_fragments.py` `validate`=quick（`--full` 可切），`final --publish` 自动跑发布前 full 复检；`scripts/check_usable.py` 专项全量检测

1. **格式校验**：必填字段（bookSourceUrl/searchUrl）、JSON 结构
2. **规则完整性**：ruleBookInfo/ruleSearch/ruleDetail/ruleContent 等非空、类型正确（dict 防御）
3. **快速存活过滤**：首页连通性；**WAF（403/405/503）不淘汰**（能搜出书就保留）
4. **真实性校验（核心，2026-11 新增）**：`validators.check_source_usable()`
   - **搜索**：`check_search_parsed()` —— 构造 searchUrl 请求（支持 GET/POST/charset/JSON 配置），编码探测（charset header/meta/apparent_encoding，修复 GBK 小站乱码），用 `ruleSearch.bookList` + `name`/`bookUrl` 规则真实解析 HTML
     - 通用关键词轮试（`config.GENERIC_TEST_KEYWORDS`：我的/天下/重生/总裁/王爷/系统/都市/修仙/神/爱），每源最多试 3 个，任一解析出书即 ok
     - 用关键字而非具体书名——降低"该书本站没有"造成的误判（对齐 Legado 官方校验默认词"我的"）
   - **发现**：`check_explore_parsed()` —— `exploreUrl`（支持 JSON 数组 / `标题::URL` 多行两种格式）前 3 个入口轮试（`{{page}}` 替换为 1），用 `ruleExplore.bookList` 解析，**至少 1 个入口解析出书才算可用**
   - **判定（用户标准）**：搜索、发现**最起码有一个能用**才算可用源
     | 搜索 | 发现 | 结论 |
     |---|---|---|
     | ok | 任意 | ✓ 可用 pass_rate=1.0 |
     | bad/无配置 | ok | ✓ 可用 pass_rate=1.0 |
     | bad | bad | ✗ 淘汰（内容已换/域名挂售/规则失效） |
     | blocked（网络/反爬） | 任意 | ? 保留待验 pass_rate=0.6 |
     | 任意 | blocked | ? 保留待验 pass_rate=0.6 |
   - **成人源宽松豁免**：`check_adult_content_ready()` —— 成人组含漫画/短剧/影视/图片/听书站，用 `ruleSearch.bookList` 要求"解析出书名"必然失败。改为判"至少一条能取内容的规则链"（`ruleContent.content` / `ruleToc.bookList|chapterList` / `ruleSearch.bookList` / `ruleExplore.bookList|exploreUrl`）任一非空即可用，四条全空才算空壳淘汰；**死站仍由第一遍存活校验淘汰（成人也不豁免失效）**
   - **大厂保护**：11 个 BIG_SITES 永不淘汰（即使 usable=False 也保留，标记 big_protected）
   - 三态返回：`ok` / `bad`（200 但解析不出，淘汰依据）/ `blocked`（非 200/异常，不淘汰）
5. **垃圾过滤**：非小说/测试占位/失效标记剔除；**成人内容一律保留**（含成人漫画/影视等非小说类）→ `bookSourceGroup="成人书源"`，排序最末、豁免改名与符号清理
6. **大厂保护**：11 个大厂任何环节不覆盖（合并时以既有版本为准）
7. 校验淘汰原因落盘 `dead.json`，报告真实统计

### 规则解析器（legado_rules.py，真实性校验的引擎）

支持 Legado 规则常用子集（够判断"至少能解析出一本书"）：
- **选择器**：`class.x` / `tag.x` / `id.x` / `.x` / `#x` / 标签名 / `tag.N` 索引 / `h4 a.0`（父选择器+索引）
- **XPath**：以 `/` 开头或含 `//` 的规则走 lxml 引擎（`//div[@class="round"]`、`//h3/a/text()`、`//h3/a/@href`）
- **动作**：`@text` `@ownText` `@textNodes` `@html` `@href` `@src` `@attr.x` `@data-x`
- **容错**：`||` 多候选逐个尝试、`##` 正则替换剥离、CSS 语法非法按解析失败处理

**2026-11-06 补齐的 9 类缺口**（全部由"误判为失效"的真实源驱动，逐条实测转正）：

| 语法 / 情况 | 说明 | 实测效果 |
|---|---|---|
| `!N` 排除索引 | `tag.tr!0` 去掉表头行，笔趣阁类最常用 | 笔趣阁 48 本 |
| `[a:b]` 切片（含负数） | `tbody tr[1:-1]` 去首尾 | 笔趣阁19 等 |
| 负数索引 `.-1` | 取最后一节 | — |
| `class.a b` 裸多 class | 作者漏写第二个 `class.` 前缀 | 老站小说 10 本 |
| `@css:` 显式前缀 | 整条按 CSS 处理，且后面仍可接 `@text` 等动作 | 书斋阁书 30 本 |
| `tbody` 透明层 | lxml 不像浏览器自动补 `tbody`，`table tbody tr` 会 0 匹配 → 退化 `table tr` | 七六文学 50 本 |
| `<js>` / `$.[]` / `$..` 脚本与 JSONPath 规则 | 静态解析无法复现 → 判 `blocked`（**不判失效**） | 顶点小说10 / 笔趣阁67 / 阅友小说3 保留 |
| 纯 JS 渲染页（SPA） | `You need to enable JavaScript` 类页面，WebView 可渲染 | 书网小说 保留 |
| 单引号 JSON 配置 | `{'method':'POST'}` 标准 `json.loads` 失败 → POST/charset 全丢 | 御宅屋书 5300 本、新御书屋2 20 本 |

配套的请求层修正：
- **POST 空结果自动回退 GET**（老源 method 配置过时，站点实际只认 GET）：香书小说 50 本
- **`{{searchKey}}` 先于裸 `searchKey` 替换**（原顺序会把 `{{searchKey}}` 变成 `{{词}}`）
- **智能编码打分**：多候选编码（声明 charset / meta / apparent / utf-8 / gb18030）按常用汉字命中数打分择优，修 "UTF-8 页面被 GBK 解码" 致解析全灭（谷歌网书 类）

**重测结论（1336 源，4 轮）**：初始判可用 537 → 修完 9 类缺口后 **707**，确认失效 393（站点暂停/域名挂售/换主改版/JS 跳转页），待验 224（反爬/脚本规则/跨洋网络）。误判率从 40% 降到接近 0。

### 专项检测脚本（scripts/check_usable.py）

```bash
python3 scripts/check_usable.py                # 全量检测 books.json（带断点续传）
python3 scripts/check_usable.py --limit 50     # 抽样
```
- 输出 `raw/autocollect/usable_report_<ts>.json`（每源 usable/search/explore/detail）
- 断点 `raw/autocollect/ckpt_usable.json`（已处理 URL 集合，中断重跑自动跳过）

### 已验证的实战案例（2026-11-06）

- `笔趣阁119`（biqugewu.com）：搜索接口返回 200 且页面 44KB，但内容是 **"BiqugeWu.com is for sale | HugeDomains"（域名挂售页）** → 旧校验（200+长度）必判合格，新校验正确判失效
- `书旗小说`：搜索规则解析不出（站点改版），但发现页"全部"入口解析出《剑来》《北派盗墓笔记》 → 判可用（符合"搜索/发现至少一个能用"）
- `潇湘书院`：XPath+索引语法支持后，搜索解析出 20 本 → 从误判 bad 转为 ok

---

### 每日自动采集（2026-11-06 改造）

- workflow `.github/workflows/auto-update.yml`：cron `7 17 * * *`（UTC，= 北京 01:07），定时触发默认 `full`
- 分层：Actions 只做「采集 + 清洗」（跨洋不做校验，避免误杀）→ artifact；本地做「存活校验 + 中间层 + 发布前 full 校验」
- 大文件（cleaned_*.json）已加入 .gitignore，改走 artifact（14 天），仓库只留每日摘要与 120 天趋势
- 本地等效：`scripts/run_daily_collect.sh`（每日采集主链路）

## 6. 发布流程（publisher.py）

**发布中断恢复（2026-11-06 新增）**：`is_partial_release()` 检测最新 Release 的 assets 是否缺失或 0 字节
（= 上次上传传到一半），命中则 `publish_release` 复用该 tag 补齐上传，**不再新开版本**；
两个 asset 都传齐才算发布成功，未齐会明确提示"重跑同一命令自动补齐"。

1. `git config user.name/email`（本地）→ `git add books.json clean_rules.json collect_report.md`
2. `git commit` + `git push origin main`
3. GitHub API 删除 Release v3.2 旧 assets（`DELETE /repos/{owner}/{repo}/releases/assets/{id}`）
4. `python requests` 上传新 assets（books.json + clean_rules.json）——**必须 requests，curl --data-binary 报 size must be >= 1**
5. Release 文案动态 `final_count`（`b0f1620` 修复）

**发布注意事项**：
- 发布由用户确认（用户明确要求"发布由我确认"）
- 操作前先 `GET /repos/luanmuc/legado-book-sources/releases` 重取现状（Release ID 可能变化）
- Actions 的 GITHUB_TOKEN 只读/写仓库，Release 上传用仓库级 token（workflow 不写明文 PAT）
- push 被拒（non-fast-forward）时：`git fetch && git pull --rebase` 后再推；注意 rebase 可能引入他人 commit 的文件版本（如 Actions 提交的 books.json），**push 前核对 books.json 数量**

---

## 7. 每日 / 每月任务运行方式

| 通道 | 调度 | 执行内容 | 状态 |
|------|------|----------|------|
| GitHub Actions 日采集 | cron `7 17 * * *` + `7 21 * * *`（UTC）= 北京 01:07 / 05:07 | 采集+清洗 → artifact + **当天新增增量并入中间层**（只新增不复活） | ✅ 已实测跑通（每次 0.6-0.7 分） |
| GitHub Actions 月合并 | cron `0 20 1 * *`（UTC）= 北京 2 号 04:00 | 重新采集 → 确定性探活 → 合并 → 自动发【自动】版 | ✅ dry-run 跑通 |
| 本地对话 | 用户开启对话 | `--publish-pending --publish` 提升正式版；`stage_daily.py` 手动补增量 | 主路径 |
| 本地 crontab | `7 17 * * *`（install_cron.sh 重建） | 全流程直接发布（备用，VM 重置会丢） | 已建/可重建 |

---

## 8. 故障排查速查

| 现象 | 原因 | 处理 |
|------|------|------|
| GitHub Actions 120 分钟超时被砍 | 跨洋 + 旧串行/短超时 | 已修复：30s 超时+20 并发+重试 3；上限 300 分钟 |
| Actions 校验合格率暴跌（72%→27%） | 跨洋误判国内书源 | 分离：采集在 Actions，校验国内网络（三层架构） |
| 沙箱重置丢 crontab/后台任务 | VM 环境重置 | `bash scripts/install_cron.sh` 重建；豆包定时可作双保险 |
| 后台任务 & /tmp 被清 | 沙箱限制 | 日志/数据落 `book-sources/logs/`、`raw/`；不依赖 /tmp |
| 内存峰值爆 | 全量载入 75 万条 | 流式 + checkpoint（clean_tmp.json 断点恢复） |
| 清洗遇损坏 JSON 崩溃 | 分片损坏 | 已容错：损坏直接跳过抛弃（用户要求） |
| 列表/合集 JSON 反爬拦截 | 无 UA/Referer | fetch_url 已带反爬头 |
| Release 上传 curl 失败 | curl --data-binary 限制 | 必须 python requests 上传 |
| push 被拒 non-fast-forward | 远端有 Actions commit | fetch + pull --rebase，核对 books.json 后再推 |
| 番茄第三方听书 API 全挂 | 非主线 | 已放弃，用户接受手机系统 TTS |
| URL 尾部混入中文/emoji（"已整理""🔞"） | 上游源作者手打注释，raw 数据脏 | clean_url 增强：剔除 URL 内中文/全角/emoji；正式版已清 24 个污染 URL |
| 失效标记大写（BAD/INVALID）漏判 | 关键词表小写、比对未统一小写 | 比对改 `k.lower() in blob` |
| 成人源被"非小说"词误剔（成人漫画等） | 垃圾分类先于成人判断 | 成人优先：先 `is_adult_source` 保留归组，再分类剔除 |
| 月份过滤解析失败整页丢弃 | all_old 误置 True | 解析失败视为不确定：保留且不置 all_old |
| 分批校验重复累计/淘汰记录丢失 | 包装结构取键用顶层 bookSourceUrl | 去重键兼容 `{source,...}` 包装结构与裸源 |
| Release 新建分支 NameError | 文案用未定义 final_count | 签名加 `final_count, rules_count`，规则数动态读取 |

---

## 9. 审计与回归

巡检管道的审计计划、检查点、证据分级与未验证项见仓库根目录 [AUDIT_PLAN.md](AUDIT_PLAN.md)。
发版前跑 `python3 scripts/audit_pipeline.py`，`FAIL` 必须为 0。

## 10. 开发约定（用户明确要求，不可违反）

- **发布必须发到 GitHub 发布页（Releases）**，不止 push main
- **发布由用户确认**；中间层合并到正式版前也必须用户确认
- 起点问题"要修复不要删除"（起点源使用 yckceo 7036 可用版，commit `fcac75a`）
- 四字纯汉字命名、去表情；笔趣阁类统一「笔趣阁+数字」排序不强制四字
- 只保留纯小说；大厂只留头部 11 个、起点第一；WAF 源（403 类）不淘汰
- 成人内容保留、单独成组（不视为垃圾）
- 损坏 JSON 分片直接跳过，不重下
- 采集月份动态（--months），默认只采最近 1 个月
- 采集范围：列表前 10 页、合集前 30 个
- 长任务维护 PROGRESS.md（最高规则）；完成后同步仓库全部相关文档

---

## 11. 数据源逆向笔记（已写进脚本，改脚本必读）

### yckceo 站点结构
```
书源列表页   https://www.yckceo.com/yuedu/shuyuan/index.html?page=N     （每页100个id）
详情id       /yuedu/shuyuan/content/id/(\d+).html                        （正则提取）
JSON直链     https://www.yckceo.com/yuedu/shuyuan/json/id/{id}.json      （list格式长度1=单源，主站直连不走CDN）
合集列表页   https://www.yckceo.com/yuedu/shuyuans/index.html?page=N    （每页100个合集id）
合集JSON     https://www.yckceo.com/yuedu/shuyuans/json/id/{cid}.json    （302跳jsdelivr CDN，海外快）
              → https://gcore.jsdelivr.net/gh/mumuceo/file01/YYYYMM/{hash}.json
合集结构     顶层为list，元素是【完整书源对象】，无需二次逐条请求（一个合集含数百个源）
时间字段     列表页/合集页均含 <p class="m-right">更新时间</p>（"3天前"/"10/26 09:26"/"2个月前"混合格式，
             由 parse_update_time 解析）
反爬         必须带 UA + Referer（fetch_url 已内置），裸请求返回拦截页
```
### 大佬仓库直链（collect_gurus）
> 2026-11-05 实测：原 4 个源中 2 个已失效并移除——
> **XIU2精品** `71e564f.json` 返回 HTTP 404（aoaostar 聚合站已删除该 id）；
> **shidahuilang** `legado3.json` 在 shuyuan/gh-pages 两个分支均 404，且仓库被 GitHub 以 tos 理由封禁
> （API 返回 "Repository access blocked"，reason=tos，网页 200 为封禁提示页）。
> 仅保留以下 2 个存活源。

| 来源 | 直链 | 规模 |
|------|------|------|
| 酷安三舞313 | `2a1f129b.json` | 1554 条 |
| 关耳女频 | `e3e5d620.json` | 86 条 |

### 净化规则源
- nyasama 书源包 `https://shuyuan.nyasama.net/shuyuan/e4a6f3324f10443a0018deba816852b3.json`（1200+条，去重后 1176 条）
- 用户自己的 nyasama 包 `6e67d2531a9076f40e3bb59f50c13e2e.json` 已移除（用户："这是我自己的书源，删掉"）

---

## 12. 采集实测数据（2026-11-05 实测，非推测）

| 数据 | 值 |
|------|-----|
| 列表每页书源数 | 100（1-20 页每页均 100，唯一 id 零重复） |
| 列表前 20 页总量 | 2000（前 10 页 = 1000） |
| 列表页时间字段 | 100/100（月份过滤可用） |
| 合集第 1 页合集数 | 100（唯一 100） |
| 合集第 1 页实际下载 | 99/100 成功 → **89,162 个书源**（平均 901 源/合集；样例 1330=794、1329=320、1328=10） |
| 合集时间字段 | 3天前/5天前/6天前/10/26… |
| months=1 合集第 1 页留存 | 13 个合集（months=2→30，months=6→100） |
| 跨洋延迟（Actions 美国 runner） | 列表页 3.3s / 列表JSON 2.2s / 合集CDN 1.9s |

---

## 13. 大厂正版源清单（11 个，config.py 保护名单）

| 序 | 名称 | URL | 序 | 名称 | URL |
|----|------|-----|----|------|-----|
| 1 | 起点中文 | https://www.qidian.com | 7 | 纵横中文 | https://m.zongheng.com |
| 2 | 番茄小说 | https://fanqienovel.com | 8 | 潇湘书院 | https://www.xxsy.net |
| 3 | 创世中文 | http://chuangshi.qq.com | 9 | 晋江文学 | https://www.jjwxc.net |
| 4 | 红袖添香 | https://hongxiua.com | 10 | 磨铁中文 | http://api.motie.com |
| 5 | 书旗小说 | https://www.shuqi.com/ | 11 | 黑岩阅读 | https://www.heiyan.com |
| 6 | QQ阅读 | https://ubook.reader.qq.com/?g_f=4000001 | | | |

- 保护逻辑：任何合并/整理环节以既有版本为准，新采集的同名大厂一律跳过不覆盖
- customOrder 1-11 置顶，顺序原样（起点→番茄→创世→红袖→书旗→QQ阅读→纵横→潇湘→晋江→磨铁→黑岩）
- 2026-11-14 移除刺猬猫：抓首页标题为「漫画_在线漫画_SF漫画」，实为漫画站（mm.sfacg.com 是 SF 轻小说/漫画的漫画端），违反「只保留纯小说」，已从 BIG_SITES 与正式版同步移除
- 验证基线：与 git HEAD 610 源版对比 URL 集合一致、逐字段完全一致 12/12

---

*文档版本：v3.2.6（2026-11-05）*

---

## 2026-11-18 全仓审计：网络层三个缺陷与提速

### 1. 环境代理吞掉全部请求（正确性问题，最严重）

云主机 / Actions 普遍设了 `HTTP_PROXY` / `HTTPS_PROXY`。`requests` 默认读这两个变量，
**全仓除 `quality_check.py` 外所有请求代码都没设 `trust_env=False`**：

| 位置 | 影响 |
|------|------|
| `utils.fetch_url` | 采集/校验所有请求经代理 |
| `liveness.probe_alive` | 判死口径被污染 |
| `validators._fetch_raw` | 首页/搜索/详情/目录/正文全部经代理 |
| `scripts/site_health._fetch` | 健康度判定被污染 |

**实测证据**（同一站，同一时刻）：

```
走代理   : GET www.bookfedex.com → 404 / 138B
直连     : GET www.bookfedex.com → 200 / 8393B   (curl --noproxy '*')
```

这就是 11-18 那轮"189 条连不上里 105 条其实是活的"（**误判率 56%**）的根因。
代理对大量国内小站直接拦成 404/超时，脚本把"代理抽风"记成"站已死"。

修复：`utils._get_session()` 统一产出 `trust_env=False` 的线程局部 Session，
`fetch_url` / `probe_alive` / `_fetch_raw` / `site_health._fetch` 全部改走它。

> 注意：`publisher.py` 访问 GitHub API **不动**——`api.github.com` 在环境 no_proxy 里，
> 走不走代理都是直连，改了反而可能影响发版。

### 2. 无连接复用

旧代码每次请求都是 `requests.get(...)`，即每次重新 DNS + TCP + TLS 握手。
一条源要打 首页/搜索/详情/目录/正文 5 个请求，2000 条源就是 1 万次握手。

修复：线程局部 `Session` + `HTTPAdapter(pool_connections=32, pool_maxsize=64)`，
同 host 的连接直接复用。

### 3. 同一页面被重复请求（性能）

`check_chain_usable` 里详情页最多被抓 **3 次**：

```
1. check_detail_parsed() 内部抓一次
2. 判定 ok 后又 _fetch_raw 抓一次（为了拿 tocUrl）
3. check_toc_parsed 传入 detail_html=None 时再抓一次
```

修复：详情页只抓一次，`check_detail_parsed(..., html=...)` 支持传入已有 HTML，
详情/目录两步共用同一份。

### 4. full 档搜索请求重复两次

`validate_sources(mode="full")` 第一遍 `quick_validate` 会做一次简化搜索测试，
第二遍 `check_source_usable` 又走正式的 `check_search_parsed`——**每条源白多一个请求**。

修复：`quick_validate(source, check_search=False)`，full 档第一遍只做首页存活。

### 5. 关键词串行

`check_search_parsed` 试 3 个关键词是串行的，最坏 3 × 9s ≈ 27s/源。
修复：3 个关键词并发，任一成功立即收工（约等于单次超时）。

### 6. 超时只设一个值

`timeout=6` 对"连接"和"读取"一视同仁，域名不通的站要空等 6 秒。
修复：拆成 `(CONNECT_TIMEOUT, read_timeout)` = `(3, 6)`，连不上的站 3 秒失败。

新增配置项 `CONNECT_TIMEOUT`（环境变量 `YCKCEO_CONNECT_TIMEOUT`，默认 3）。

### 实测数据

| 场景 | 旧 | 新 | 说明 |
|------|----|----|------|
| 10 个活站探活 | 8.5s | **3.9s** | 活站收益明显（2.2x） |
| 120 条混合样本探活 | 15.6s | 13.7s（并发 64） | 死站居多时有超时开销 |
| 80 条 full 校验 | 0.70s/条 | **0.63s/条** | 1947 条预计 1227s（旧 1363s） |
| **判定准确性** | 全 unknown | **判出 4 条 404 死站** | 代理下永远判不出 dead |

结论：**正确性收益远大于速度收益**。老的"快"是假快——代理快速拒绝，
换来的是全 unknown、判不出死站，最后靠人工复核。

### 复核口径（写进以后所有网络排查）

- 脚本层失败**不能当死站证据**，必须 `curl --noproxy '*'` 直连复核；
- 对比时先确认两边是否都绕开了环境代理，否则结论会完全相反；
- `fetch_url` / `probe_alive` / `_fetch_raw` 一律走 `utils._get_session()`，别再写 `requests.get`。


## 2026-11-19：360 条逐条真浏览器进站 + 截图判定

### 为什么加这一层

四层体检用的是 HTTP 客户端。当站点做 TLS 指纹识别时，这一层会**系统性失效**：
360 条被判"判不出"的源，TCP 全部连通（443:308 / 80:52），只是内容层拿不到。

上 Chromium 逐条打开后立刻推翻：

| 站点 | 脚本结论 | 截图实际 |
|---|---|---|
| `www.sobiquge.net` | HTTP 403 → 判不出 | 完整笔趣阁：分类导航 + 人气榜 + **172 个书链** |
| `www.shumilou.co` | 无书链 → 空壳候选 | 完整书迷楼：封面墙 + 三栏分类书单 |

**规则：403 / 超时 / 渲染超时都不能判死，判定以真浏览器渲染结果为准。**

### 脚本

`raw/autocollect/tmp/shot_render.py`
- Playwright/Chromium，`executable_path=/usr/local/bin/chromium`
- 90s 超时、8 并发、整页截图
- 逐条落盘 `shots_meta.jsonl`（status / final_url / title / books / links / err）
- 截图存 `shots/<idx>_<host>.png`
- 360 条实测 **584s**

### 结果分层

| 判定 | 条数 | 依据 |
|---|---|---|
| A 可用 | 72 | 实测有书链，或 title/HTML 即小说网 |
| B 死站 | 27 | 有"已变性质"硬证据 |
| C 保留 | 103 | API 接口域名（首页空属正常）+ 反爬/网关 |
| D 打不开 | 158 | 无死站证据，不下手删 |

### 死站指纹（可直接判死）

- `[域名] is for sale` / 域名出售页
- `is registered at Namesilo/Namecheap` 停放页
- 跳 `vinniebags.com/go/<id>`
- 跳 `.xyz` 黑产域名（`ERR_INVALID_REDIRECT`）
- 跳英文广告站（`thearticlebuzz.com`）
- `HTTP Server Test Page` / `Welcome to OpenResty` / `Hello, world !`
- title 直接写明是赌博/色情/电商/网盘/企业站
- 停运公告（`book.tiexue.net`）

### 不能判死（必须保留）

1. 403 / 401 / 429 / 宝塔防火墙 / Cloudflare 挑战
2. API 接口域名（`api.*` / `quickapi.*` / `/api/v1/`）
3. 502 / 504 / 连接超时

### `Loading https://xxx/?tr_uuid=`

约 27KB 纯 JS 跳转壳，浏览器渲染完仍停在 Loading，curl 也只拿到这段壳。
跳转目标多是广告落地页 → 按死站处理。

### 直连复检

代理污染判定。复检一律 `curl -sS --noproxy '*' -m 12 -k -L`。
本轮 158 条"打不开"里直连救回 7 条：`quanben-xiaoshuo.com`、`quanwenyuedu.io`、
`m.suixkan.com`、`m.yueyouxs.com`、`sma.yueyouxs.com`、`n.cmread.com`、`m.bqg222.com`。

### 清理

按 26 个域名删 26 条（`top.17k.com` 属 17K 大厂子域，按"大厂豁免"保留）；
随后发现 4 条带 🎨/🔞/🚬 标记的成人特殊类被误删，**按"成人内容全保留"规则立即回补**。
`1909 → 1883 → 1887`，customOrder 重排 1..1887。

备份：`raw/autocollect/tmp/books_before_cut26.json`（1909 条）。

### 2026-11-19 脚本固化

- 新增 **`scripts/shot_check.py`**（由 `raw/autocollect/tmp/shot_render.py` 提升入库）：
  真浏览器逐条进站 + 整页截图 + 自动初判 + `pending.json` 人工复核清单。
  自动判定只认硬证据（有书链 / 死站指纹），其余一律进人工，不做猜测性删除。
- `scripts/quality_check.py` 尾部新增：判不出的源自动落 `pending_for_browser.json`，
  并打印下一棒命令 `shot_check.py --pending`，两级流水线打通。
- **`excluded_sources.json` 补 22 条 / 21 个域名**：本轮删掉的死站若不在黑名单，
  下次采集会从合集原样抓回来（`stage_daily` 靠它拦截）。这一步比删源本身更关键。

### 2026-11-19 用户人工点验 → 规则变更（v3.2.34）

158 条盲区源由用户**亲手逐条点开**判定，156 条给出结论：
能看 **6** / 打不开 **143** / 不是小说站 **7** / 未标 **2**。
（能看率 3.8% —— "判不出"这一档基本等于死站，但仍有约 4% 真活站藏在里面，
所以不能整批无脑删。）

**清理结果**：`1887 → 1735`，共删 152 条。

| 批次 | 删除 | 依据 |
|---|---|---|
| 精彩东方、闲看小说 | 2 | 用户判定"不是小说站"（跳企业站） |
| 笔趣阁185 | 1 | 域名出售页 |
| 打不开（非成人段） | 116 | 用户手动点验 |
| 打不开（成人段） | 28 | **取消成人豁免**后一并删 |
| 不是小说站（成人段） | 5 | 592书库/H禁漫画/PO18文/御宅文/耽美小说 |

**规则变更（用户明确指令："豁免规则也不要豁免，他就是死站了，你还豁免他干啥？"）**

原规则「成人书源整组豁免删站判定」作废。现在：

- 死站判定**不看 `bookSourceGroup`**，一律按物理可用性处理
- `成人书源` 分组只保留"内容分级"语义，不再作为免删依据
- 代码改动：`scripts/run_from_fragments.py` 非小说过滤去掉 `or is_adult_source(s)`
- E3 审计标准同步变更：从「同族尾号 1..N 连续」改为「**同族尾号无重号**」——
  每轮删站都会留空号（本次删 152 条后 215 族跳号），要求连续等于把删源的
  正常副作用判成缺陷，且重命名 215 族会改动用户已导入的书源名

**新增两个脚本（人工核验闭环）**

- `scripts/export_review_list.py` —— 导出**可直接点击的 Markdown 清单**。
  用户反馈"你别做成文档，文档我咋点？你发到对话里边，我直接点链接"：
  大清单不要做成 HTML/文件，直接在对话里贴 Markdown 链接最省事。
  同时落 `groups<N>.json` 保存"编号 → URL"映射供回填。
- `scripts/apply_review_result.py` —— 解析人工结果并**直接执行**清理：
  能看→保留并洗白、不是小说站→删+黑名单 `scope=host`、
  打不开→删+黑名单 `scope=url`（只拦这条规则，不误伤同域其他源）、未标→不动。
  自带 `--dry-run`，删除前自动备份到 `raw/autocollect/tmp/`。

**踩坑记录**

1. 域名归一化带 `www.` 导致漏删：`host()` 会去掉 `www.`，黑名单里写
   `www.jcdf99.com` 就匹配不上，第一次跑完只删 1 条实际该删 2 条。
   现在所有域名比较统一走 `norm_host()`。
2. 158 条链接一次性贴出，回复被截断在 45 / 46 / 只剩"46"。
   单条回复最多贴 2-3 组（20-30 条）。
3. 黑名单 `scope` 用错会误伤：僵尸站必须用 `url`，只有整站变性才用 `host`。

方法论沉淀在 `docs/人工核验校准.md`。

黑名单：`235 items / 41 hosts`。

---

## 2026-12-20：起点中文（大厂 #1）发现页为空修复笔记

**用户报障**：「起点这个书源有问题啊，所有的按钮点进去返回都是空啊。」

**根因**：`books.json[0]`（`bookSourceName=起点中文`，`bookSourceUrl=https://www.qidian.com`）
的 `ruleExplore` 是空数组 `[]`，而 `exploreUrl` 有 200+ 个按钮 → 点任何一个按钮都没有规则解析，列表恒为空。
源注释里那句「发现为空，目录加载失败，点击登录验证一下」就是这个状态的遗留提示。

**网络实测（云主机，走 `curl --noproxy '*'`）**：

- `www.qidian.com/rank/*`、`/all/*`、`/book/*`、`/ajax/*` → 一律 **HTTP 202 / 209B**，正文是
  `<script src="/C2WF.../probe.js">`；Playwright Chromium 渲染 6s 后变成腾讯滑块验证码
  （`ssl.captcha.qq.com/TCaptcha.js`），DOM 里书条目为 0。→ 桌面站本机无法验证。
- `m.qidian.com`（手机版）→ **HTTP 200 服务端渲染**；`m.qidian.com/rank/<9个榜单>/`、
  `/category/catid<N>/`（15 个一级分类）、`/newbook/`、`/bestsell/` 均可直取 HTML，每页 20 本。
- `m.qdmm.com`（女生频道）与 `www.qdmm.com` → 同样 **HTTP 202** 被拦，换 4 种 UA 无效、Playwright 也过不去。
- 手机版**分类页** `?page=2` / `/page2/` 返回与第 1 页同样的 20 本（翻页走前端 XHR：
  `/webcommon/category/list?catId=21&gender=male&pageNum=2&_csrfToken=...`，无 token 返回
  `{"code":1403,"msg":"CSRF 不合法"}`），所以每入口按单页 20 本设计，**不放 `{{page}}`**。
- `m.qidian.com/category/catidX/subcatidY-male/` 的 SSR 输出与父分类相同（子分类筛选也是前端行为），
  不要当独立按钮用。
- 手机版的样式类名带构建哈希且**榜单页与分类页两套不同**：
  - 榜单页（`/rank/*/`）：`_title_1i1u2_355`（书名 h2）、`_bookDesc_1i1u2_103`（简介 p）、
    `_subTitle_1i1u2_406`（`作者 · 分类 · 字数` p），`h2` 带 `title="月票榜第1位"`。
  - 分类页（`/category/catid*/`）：`_bookTitle_e9qzy_60`（书名 h2）、`_bookSubTitle_e9qzy_108`（简介 p）、
    `_bookTip_e9qzy_161`（作者 p）、`_tags_11n1g_217`（`分类/连载/字数` 三个 p）。
  - `/newbook/`、`/bestsell/`：书名/简介/作者同分类页；状态与字数在 `_footerTip_1xmp0_52`（如「已经完本 15.22万字」）。
  - 三套页面**唯一稳定的共同结构**是每项外层 `div.y-list__item`（`<a>` 包裹、`img[data-src]` 封面、`h2` 书名）。

**修复后的规则（写在 `books.json[0].ruleExplore`）**：

```json
{
  "bookList": "class.y-list__item",
  "name": "tag.h2.0@text",
  "bookUrl": "tag.a.0@href##^//m\\.qidian\\.com##https://www.qidian.com",
  "coverUrl": "tag.img.0@data-src##^//(.*)/180$##https://$1/600",
  "intro": '@css:p[class*="_bookSubTitle_"]@text||@css:p[class*="_bookDesc_"]@text',
  "author": '@css:p[class*="_bookTip_"]@text||@css:p[class*="_subTitle_"]@text##\\s+·\\s+.*',
  "kind": '@css:div[class*="_tags_"]@text||@css:div[class*="_footerTip_"]@text||@css:p[class*="_subTitle_"]@text##^\\S+\\s+·\\s+',
  "lastChapter": ""
}
```

要点：

1. **列表在手机版、详情仍在主站**：发现页的 `bookUrl` 用正则把
   `//m.qidian.com/book/<bid>/` 改写成 `https://www.qidian.com/book/<bid>/`，这样点开书后
   `ruleBookInfo` / `ruleToc` / `ruleContent` 三块桌面版规则原样可用（手机版目录在
   `/book/<bid>/catalog/` 另一个页面，旧目录规则 `#allCatalog` 不适用，所以不要把 bookUrl 留在 m 站）。
2. **哈希类名用属性包含选择器**：`@css:p[class*="_bookTip_"]@text`，榜单页不命中自动落 `||` 后一支
   （`_subTitle_` 文本是「作者 · 分类 · 字数」，正则 `##\s+·\s+.*` 去掉后缀取作者）。
3. `@css:...@text||@css:...@text##正则` 这种「`||` + `##`」组合在库内已有 180+ 条规则使用，是 Legado 标准写法。
4. **exploreUrl 全部改用 `https://m.qidian.com/...` 绝对地址**（源 `bookSourceUrl` 是 www，写相对路径会去打 www 被验证码拦）。
   26 个按钮：9 榜单 + 15 分类 + 新书抢鲜/畅销完本 2 个。女生频道因 `m.qdmm.com` 本机被 202 拦、无法核验 DOM 未纳入。
5. 用源自己的 `header`（桌面 Chrome 58 UA）请求 `m.qidian.com` 仍返回手机版 SSR 页面（已验证），无需改 header。

**实测结果**：26 个入口 × 每页 20 本 = **520 本**，`name/author/kind/intro/bookUrl/coverUrl` 六个字段全部解析成功
（`check_explore_parsed` = ok；`check_source_usable` = usable=True，发现 ok、搜索因本机 202 为 blocked）。
封面 `bookcover.yuewen.com/qdbimg/.../<size>` 的 `/180`、`/300`、`/600` 均 200，规则里已升级成 `/600`。

---

## 2026-12-23：起点中文改用社区现成成品源（v3.2.38 待发布）

### 背景
v3.2.37 自制的 m.qidian.com 静态榜单/分类 26 按钮规则在本地解析通过，但用户导入 Legado 实测反馈「没有用」。本轮不再自制规则，改为从本地 raw 合集（`raw/autocollect/heji/*.json`）里找社区现成成品。

### 选型
- 本地合集里含 `qidian.com` 且非 qidiantu 的源 2781 条；按「标准 Legado 字段、不依赖改版 jsLib、非广告代理」筛出 **「起点中文网 m.qidian.com」**（`lastUpdateTime` 2026-01-28）。
- 淘汰：`wxapp + qd.yyhydb-123546.top` 代理（VIP 正文返回广告 JSON code 400）、`vipreader.qidian.com` 版（本机 202 被拦不可验证）、`@js:` + `createFilter` 按钮筛选版（依赖改版阅读 jsLib）。

### 成品源结构（替换后 `books.json[0]` / `single/qidian.json`）
- `bookSourceName=起点中文（手机版）`，`bookSourceUrl=https://m.qidian.com`，`bookSourceGroup=大厂正版`，`customOrder=1`，`enabledCookieJar=true`
- `exploreUrl`：49 个分组头 + **291 个按钮**，全部是 `/majax/rank/*`、`/majax/recommend/*`、`/majax/category/list` 接口，带 `pageNum={{page}}` 与 `_csrfToken={{cookie.getKey("https://qidian.com","_csrfToken")}}`
- `ruleExplore`：JSONPath `$.data.records`，字段 `bid/bName/bAuth/cat/cnt/desc`
- `ruleBookInfo`：m 站详情页 BEM 类 `.detail__header-detail__*` + `meta[property^=og:novel:]`
- `ruleToc`：`.y-list__item@a`（`chapterName=h2@text`，`chapterUrl=href`，`preUpdateJs=java.refreshTocUrl()`）
- `ruleContent`：`.content@p@textNodes`
- `ruleSearch`：`.y-list__item`，其中作者/简介/分类字数选择器已改为哈希无关的 `[class*=_searchBookAuthor]` / `[class*=_searchBookDesc]` / `[class*=_tags_]`（原成品里的 `_searchBookAuthor_otrkq_613` 已过期，页面现为 `..._lrbl7_429`），封面 `img@src`→`img@data-src`

### 实测（12-23 上午，云主机直连 m.qidian.com 200）
- 294 个 API 按钮逐条：**291 个 code=0 且 records=20 条**；3 个 code=0 但 0 条（爱情婚姻/成功励志/现代幻想，站内本身无书）→ 已从 `exploreUrl` 删掉这 3 个按钮
- 详情页（带 `-L` 跟随 301）：`请勿高考时渡劫` 书名/作者/分类/简介/最新章/封面/更新时间全部命中；目录页 200 得 **315 章**；免费章 `https://m.qidian.com/chapter/1049898328/918522252/` 的 `.content` 下 104 个 `<p>` 可读
- 搜索页 `https://m.qidian.com/soushu/我的模拟长生路.html?pageNum=1`：20 条，书名/作者/简介/标签/字数/真实封面均可解析
- 注意：`_csrfToken` 需先访问过 m.qidian.com 页面（Set-Cookie `.qidian.com`）；`enabledCookieJar` 已开启，首次点发现若为空，先在书源内搜索一次或退出重进即可
- 验证 294 条并发请求后云主机 IP 被腾讯云 WAF 403 拦截（非源问题，用户手机网络不受影响）
