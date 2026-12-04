### 你好，我是 h1neolzr7f（litangking） 👋

**系统工程、AI Agent 工具链与形式化验证 Harness 开发者**：主要做无头 Linux 运维与网络自愈工具、跨设备 AI Agent 编排、本地优先创作工作台，同时用自研的自动化 Lean 4 验证 Harness 对大语言模型进行防幻觉与双内核机械验收压测。
<br><sub>Systems, local-first AI tooling &amp; formal-verification harness engineer — building lightweight Linux infrastructure, multi-device agent tooling, and reproducible Lean 4 audit pipelines.</sub>

- **核心方向**：Linux 无头服务运维与网络加固 · AI Agent Harness / 防幻觉验证流水线 · 本地优先桌面/Web 创作工具
- **常用技术**：Python · Go · TypeScript / JavaScript · C99 · Shell · Lean 4 · FastAPI · React · Vue · SQLite · systemd · Docker · WebGL2
- **工程习惯**：每个主力仓库坚持补齐自动化测试（pytest / Bats / unittest / ShellCheck）、独立公网 CI 与明确的验证边界，不把未验证的原型写成结论
- **相关入口**：[Harness 架构与遥测看板](https://h1neolzr7f.github.io/lean-harness-audit/) · [CPVF-v6 在线矢量工坊](https://h1neolzr7f.github.io/geovec-math-flow/) · [43 仓验证总索引](https://h1neolzr7f.github.io/litang-academic-club/) · ORCID [0009-0004-8721-354X](https://orcid.org/0009-0004-8721-354X)

---

### 一、系统工程、AI 基础设施与原创工具代表作

| 项目 | 解决的实际问题 | 技术栈 | 工程细节与公网 CI 验证 |
| --- | --- | --- | --- |
| **[linux-headless-guardian](https://github.com/h1neolzr7f/linux-headless-guardian)** | 无头 Linux 主机 24/7 常驻面临反向隧道 SSRF、代理僵死、缓冲膨胀与 OOM 失联 | Python 3 (零第三方依赖) · Bash · tc/CAKE · systemd · zram | 从生产主机提炼脱敏的零依赖自愈套件：双端口反向隧道白名单与 SSRF 防护（拦截回环/内网/IMDS/十六进制与八进制混淆 IP + `Connection: close` 防走私）、纯 stdlib `asyncio` 死节点外科摘除反应器、IFB 对称 CAKE SQM + DSCP EF、zstd zram 与 OOM 保护 [![CI](https://github.com/h1neolzr7f/linux-headless-guardian/actions/workflows/ci.yml/badge.svg)](https://github.com/h1neolzr7f/linux-headless-guardian/actions/workflows/ci.yml) |
| **[lean-harness-audit](https://github.com/h1neolzr7f/lean-harness-audit)** | LLM 自动生成 Lean 4 证明易出现 `sorry`/`native_decide` 偷鸡、TCB 漂移与编译过慢 | Python 3 (零第三方依赖) · Lean 4 · Rust `nanoda_bin` | 闭源多 Agent 求解 Harness 的**开源审计与防作弊门禁**：0ms 嵌套注释词法预检、`/proc/meminfo` OOM 守护与进程组超时清理、`#print axioms` 校验、**12 项工程翻车复盘**与实测 **2.0×–4.0×** 校验提速，附[在线架构与遥测看板](https://h1neolzr7f.github.io/lean-harness-audit/) [![CI](https://github.com/h1neolzr7f/lean-harness-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/h1neolzr7f/lean-harness-audit/actions/workflows/ci.yml) |
| **[geovec-math-flow](https://github.com/h1neolzr7f/geovec-math-flow)** | 二次元立绘放大印刷易现锯齿，且传统矢量化缺乏平滑渐变与独立线稿分层 | Python · PyTorch · WebGL2 · SVG · Lean 4.34.1 | **CPVF-v6** 水密平滑单元 + 5-Stop 渐变 + 余维-1 独立墨线矢量化与解析 Cauchy–Poisson 引擎，附 16 条 Lean 4 辅助核验与 **[三语在线生产级矢量工坊](https://h1neolzr7f.github.io/geovec-math-flow/)**（4 位 AI 娘 4K 卷帘放大、一键提线稿、局部换色、传图本地矢量化与 SVG 导出） [![CI](https://github.com/h1neolzr7f/geovec-math-flow/actions/workflows/ci.yml/badge.svg)](https://github.com/h1neolzr7f/geovec-math-flow/actions/workflows/ci.yml) |
| **[verified-c99-kernels](https://github.com/h1neolzr7f/verified-c99-kernels)** | 底层 C99 位运算与几何热循环优化易引入边界溢出或漏检 Bug | C99 · Lean 4.36.0 (纯核心零 Mathlib) · ASan/UBSan · Python | 9 组高频 C99 微算子（SWAR popcount / bitrev / 魔数除法 / CRC32 / 快速斐波那契 / Varint / 绕数 / 折线自交扫描线 / 4-band SimHash）：34 条纯核心 Lean 4 等价性核验 + AST→C99 字节级生成一致性校验 + **614,536** 差分测试与 ASan/UBSan [![CI](https://github.com/h1neolzr7f/verified-c99-kernels/actions/workflows/verify.yml/badge.svg)](https://github.com/h1neolzr7f/verified-c99-kernels/actions/workflows/verify.yml) |
| **[dsh-edge-orchestrator](https://github.com/h1neolzr7f/dsh-edge-orchestrator)** | 跨手机、PC 与服务器的 AI Agent 难以稳定协同与续传产物 | Go · Dart / Flutter · Node.js · Docker | V1 运行时 + 3 节点 TLS Docker 编排：动态配对、可续传产物、协议 Schema 校验（38 defs），实测 10-node DAG **34.3k ops/s** & TLS p50 **0.65ms** [![CI](https://github.com/h1neolzr7f/dsh-edge-orchestrator/actions/workflows/go.yml/badge.svg)](https://github.com/h1neolzr7f/dsh-edge-orchestrator/actions/workflows/go.yml) |
| **[grokbot-lite](https://github.com/h1neolzr7f/grokbot-lite)** | 官方 Grok Bot 无法在无图形界面 Linux VPS 上轻量常驻 | Bash · Node · systemd · Electron fuses | **v0.4.0** 零 Electron 纯 Node 抽取（6.1–7.4 MB，磁盘 -98.6%）+ V8 双上限抗长跑调优（~104 MB cgroup / 139 MB PSS）；配运维三件套与 **78 项** Bats 测试、ShellCheck 及 `@electron/fuses` 交叉验证 [![CI](https://github.com/h1neolzr7f/grokbot-lite/actions/workflows/ci.yml/badge.svg)](https://github.com/h1neolzr7f/grokbot-lite/actions/workflows/ci.yml) |
| **[GalleryEdge 边缘图阁](https://github.com/h1neolzr7f/GalleryEdge)** | 个人维护图库时，部署、入库、备份与回滚门槛高 | Python · TypeScript · SQLite / Turso · CF Workers · Docker | **v1.0.0** 图形化运维面板 + 合规边界；**211 项** pytest 全绿；实测 FTS5+BM25 检索 **1,608 QPS**（p50 0.573ms）、入库 **9,703/s**，附[在线预览](https://galleryedge-staging.nai-index.workers.dev) [![CI](https://github.com/h1neolzr7f/GalleryEdge/actions/workflows/ci.yml/badge.svg)](https://github.com/h1neolzr7f/GalleryEdge/actions/workflows/ci.yml) |
| **[Manga-NAI-GPT](https://github.com/h1neolzr7f/Manga-NAI-GPT)** | 基于 `Manga Editor Desu` 下游拓展，打通故事拆镜、出图与嵌字流程 | JavaScript · OCR · SAM2 · LaMa · Docker | **v1.6.12** 故事自动分镜、出图、嵌字成整章 + 换角色/分层；实测 CJK 禁则换行 **271k ops/s**、3 气泡避脸排布 **0.42ms/页**，配 Docker 与 6 条验收 CI [![CI](https://github.com/h1neolzr7f/Manga-NAI-GPT/actions/workflows/manga-full-acceptance.yml/badge.svg)](https://github.com/h1neolzr7f/Manga-NAI-GPT/actions/workflows/manga-full-acceptance.yml) |
| **[Nai 学长工作室](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Upgrade)** | AI 绘图素材、提示词和批量任务分散，难以本地统一管理 | FastAPI · React · TypeScript · Docker | **v1.5.2** 本地图库检索、参数快照、批量任务与后处理一体工作台；一键包 + 跨平台 Docker；实测标签规范化 **4.02M/s**、草稿读取 **19k/s** [![CI](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Upgrade/actions/workflows/tests.yml/badge.svg)](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Upgrade/actions/workflows/tests.yml) |
| **[dsh-optimized-config](https://github.com/h1neolzr7f/dsh-optimized-config)** | DeepSeek Harness 新机部署依赖繁琐、缺安全护栏与便携迁移 | Shell · Node 24 · MCP · Bats | **v2.0.0** 零依赖全栈便携整包（221 MiB）：内置 Node v24 + DSH + 6 插件 + 离线知识图谱 MCP + 权限/预算熔断 + Bats 回滚测试 [![CI](https://github.com/h1neolzr7f/dsh-optimized-config/actions/workflows/ci.yml/badge.svg)](https://github.com/h1neolzr7f/dsh-optimized-config/actions/workflows/ci.yml) |
| **[dingzhen-notebook 错题本](https://github.com/h1neolzr7f/dingzhen-notebook)** | 刷题截图堆积，整理、校对与组卷耗时 | Python · PySide6 · PaddleOCR · SQLite · Android | **v1.3.4** 采集/OCR/校对/复习/组卷全流程（官方字段不可覆盖不变式）；实测 2,000 题校验 **37.4k/s**、答案解析 **772k/s** [![CI](https://github.com/h1neolzr7f/dingzhen-notebook/actions/workflows/tests.yml/badge.svg)](https://github.com/h1neolzr7f/dingzhen-notebook/actions/workflows/tests.yml) |
| **[litang-baibaoxiang 理塘百宝箱](https://github.com/h1neolzr7f/litang-baibaoxiang)** | 批量超分、自动打码与 PNG 元数据清理缺统一离线工具 | Python · OpenCV · Pytest | **v2.4.4** 桌面与跨平台无头 PNG 清理 CLI；实测无损清理 **513.5 MiB/s**（209 img/s）、**43 项**自动化测试 [![CI](https://github.com/h1neolzr7f/litang-baibaoxiang/actions/workflows/test.yml/badge.svg)](https://github.com/h1neolzr7f/litang-baibaoxiang/actions/workflows/test.yml) |

---

### 二、AI 形式化验证 Harness 实测产出（Lean 4 + Mathlib · 43 仓 · 69,871 行）

> **立场与边界说明**：本人是软件/系统工程师，**并非传统数学研究者**。以下 43 个零 `sorry`、零 `native_decide`、仅用标准公理 `{propext, Classical.choice, Quot.sound}` 的 Lean 4 仓库，均由本人自研的**自动化多 Agent 求解与验证 Harness**（求解策略与编排闭源，防作弊审计层与工程复盘开源于 [`lean-harness-audit`](https://github.com/h1neolzr7f/lean-harness-audit)）驱动大模型协作产出，用于验证自动化形式化流水线的吞吐、稳定性与反作弊能力。所有成果**仅主张通过 Lean 4 及独立 Rust `nanoda_bin` 双内核的机械校验**，未经传统数学期刊同行评审。

- **开源审计与架构说明**：[lean-harness-audit 源码](https://github.com/h1neolzr7f/lean-harness-audit) · [架构与压测遥测看板](https://h1neolzr7f.github.io/lean-harness-audit/) · [12 项工程翻车与修复复盘](https://github.com/h1neolzr7f/lean-harness-audit/blob/main/docs/FAILURE_MODES.md)
- **43 仓完整索引与公网 CI**：[在线总索引](https://h1neolzr7f.github.io/litang-academic-club/) · [llms.txt](https://h1neolzr7f.github.io/litang-academic-club/llms.txt) · [Zenodo 合集 (43)](https://zenodo.org/communities/litang-academic-club/) · [![Verify 43 Repos & DOIs](https://github.com/h1neolzr7f/litang-academic-club/actions/workflows/verify-catalog.yml/badge.svg)](https://github.com/h1neolzr7f/litang-academic-club/actions/workflows/verify-catalog.yml)

#### 1. 双内核验证集（Lean 4.34.1 + Rust `nanoda_bin` · 6 仓 · 32,266 行 · 31 条纯 Mathlib 陈述）

每仓均在 `Challenge.lean` 仅用原生 Mathlib 类型声明目标（零自定义 TCB），锁定 `lake-manifest.json`，单趟通过默认内核 + 独立 Rust `nanoda_bin` 复核 + GitHub Actions 重编译：

| 仓库 | 形式化主题（AI Harness 产出） | 规模 / 双内核耗时 | 独立公网 CI | 审计与归档 |
| :--- | :--- | :--- | :-: | :--- |
| **[sharp-ball-l1-cotype-lean](https://github.com/h1neolzr7f/sharp-ball-l1-cotype-lean)** (`v1.1.0`) | 变分平势最优性（$\varphi_2, K=8$）与 Ball Hilbert→$L_1$ 扩张 / 连续 $L_1$ Markov cotype 2 显式上界 | 6,601L · 9 定理 (`109.2s`) | [![Lean CI](https://github.com/h1neolzr7f/sharp-ball-l1-cotype-lean/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/h1neolzr7f/sharp-ball-l1-cotype-lean/actions/workflows/lean_ci.yml) | [Challenge](https://github.com/h1neolzr7f/sharp-ball-l1-cotype-lean/blob/main/Challenge.lean) · [AUDIT](https://github.com/h1neolzr7f/sharp-ball-l1-cotype-lean/blob/main/reports/AUDIT.md) · [Zenodo API](https://zenodo.org/api/records/24833486) |
| **[quantum-mass-gap-locality-lean](https://github.com/h1neolzr7f/quantum-mass-gap-locality-lean)** | 任意图 Lieb–Robinson 界、实高斯 Hastings 指数聚类、LSM / Affleck–Lieb 与周期 AKLT 唯一性 | 7,370L · 5 定理 (`293.7s`) | [![Lean CI](https://github.com/h1neolzr7f/quantum-mass-gap-locality-lean/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/h1neolzr7f/quantum-mass-gap-locality-lean/actions/workflows/lean_ci.yml) | [Challenge](https://github.com/h1neolzr7f/quantum-mass-gap-locality-lean/blob/main/Challenge.lean) · [Audit JSON](https://github.com/h1neolzr7f/quantum-mass-gap-locality-lean/blob/main/reports/palomar_audit.json) · [Zenodo API](https://zenodo.org/api/records/24827264) |
| **[haldane-aklt-spectral-gap-lean](https://github.com/h1neolzr7f/haldane-aklt-spectral-gap-lean)** | 周期自旋-1 AKLT 一致谱间隙（$\gamma_L \ge 1/6$）、Knabe $m=3$、有限维 Trotter 正定性与 Haldane 自举 | 5,624L · 5 定理 (`155.2s`) | [![Lean CI](https://github.com/h1neolzr7f/haldane-aklt-spectral-gap-lean/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/h1neolzr7f/haldane-aklt-spectral-gap-lean/actions/workflows/lean_ci.yml) | [Challenge](https://github.com/h1neolzr7f/haldane-aklt-spectral-gap-lean/blob/main/Challenge.lean) · [Audit JSON](https://github.com/h1neolzr7f/haldane-aklt-spectral-gap-lean/blob/main/reports/palomar_audit.json) · [Zenodo API](https://zenodo.org/api/records/24818007) |
| **[hilbert-l1-lipschitz-extension-lean](https://github.com/h1neolzr7f/hilbert-l1-lipschitz-extension-lean)** | Ball (1992) Hilbert→$\ell_1/L_1$ 扩张显式上界与任意测度空间连续 $L_1(\Omega,\mu)$ 非可逆 Markov cotype 2 | 4,050L · 5 定理 (`96.0s`) | [![Lean CI](https://github.com/h1neolzr7f/hilbert-l1-lipschitz-extension-lean/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/h1neolzr7f/hilbert-l1-lipschitz-extension-lean/actions/workflows/lean_ci.yml) | [Challenge](https://github.com/h1neolzr7f/hilbert-l1-lipschitz-extension-lean/blob/main/Challenge.lean) · [Audit JSON](https://github.com/h1neolzr7f/hilbert-l1-lipschitz-extension-lean/blob/main/reports/palomar_audit.json) · [Zenodo API](https://zenodo.org/api/records/24815209) |
| **[lang-plaut-doubling-hilbert-lean](https://github.com/h1neolzr7f/lang-plaut-doubling-hilbert-lean)** | 有限网格望远镜构造的 Lang–Plaut (2001) 反例（倍增常数 2,484）与无穷维实 Hilbert 空间紧致反例 | 3,853L · 3 定理 (`113.2s`) | [![Lean CI](https://github.com/h1neolzr7f/lang-plaut-doubling-hilbert-lean/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/h1neolzr7f/lang-plaut-doubling-hilbert-lean/actions/workflows/lean_ci.yml) | [Challenge](https://github.com/h1neolzr7f/lang-plaut-doubling-hilbert-lean/blob/main/Challenge.lean) · [Audit JSON](https://github.com/h1neolzr7f/lang-plaut-doubling-hilbert-lean/blob/main/reports/palomar_audit.json) · [Zenodo API](https://zenodo.org/api/records/24813579) |
| **[l1-markov-cotype-two-lean](https://github.com/h1neolzr7f/l1-markov-cotype-two-lean)** | $\ell_1$ 度量 Markov cotype 2（任意指标集与非可逆平稳链） | 4,768L · 4 定理 (`62.6s`) | [![Lean CI](https://github.com/h1neolzr7f/l1-markov-cotype-two-lean/actions/workflows/lean_ci.yml/badge.svg)](https://github.com/h1neolzr7f/l1-markov-cotype-two-lean/actions/workflows/lean_ci.yml) | [Challenge](https://github.com/h1neolzr7f/l1-markov-cotype-two-lean/blob/main/Challenge.lean) · [Report JSON](https://github.com/h1neolzr7f/l1-markov-cotype-two-lean/blob/main/reports/verification_report.json) · [Zenodo API](https://zenodo.org/api/records/24811658) |

#### 2. 第三方基准批量验证集（`lefttosolve2/open-math-agents` · 37 / 37 仓 · 37,605 行 Lean 4.33.1）

针对第三方预先冻结的 MathOverflow / OEIS 形式化基准，Harness 批量产出 37 个独立可编译仓（24 证明 + 13 字面反例，均附 `DEVIATIONS.md` 声明差异记录与公网 Lean 4.33.1 内核 CI），完整清单见 [理塘学术俱乐部索引页](https://h1neolzr7f.github.io/litang-academic-club/)。

---

### 三、其他活跃工具、仿真实验与课程工程

- **AI 工具链**：[yizi](https://github.com/h1neolzr7f/yizi)（v1.0.0 漫画对白识别与中文回填，**68 项** pytest、832×1216 整页管线 314 ms/页）· [dsh-go-custom](https://github.com/h1neolzr7f/dsh-go-custom)（v1.6.1-jiaren.3 DSH Go 定制打包与无损迁移，6 项单测）· [astrbot-plugin-nai5-mutsumi](https://github.com/h1neolzr7f/astrbot-plugin-nai5-mutsumi)（QQ 机器人 AstrBot 插件，**33 项**含并发配额单测）· [NaiXueZhang-Phone](https://github.com/h1neolzr7f/NaiXueZhang-Phone)（Android 独立端）· [manga-nai-editor](https://github.com/h1neolzr7f/manga-nai-editor)（NAI V5 实验线）
- **仿真、游戏与多媒体**：[fuli-yingmeng-wip](https://github.com/h1neolzr7f/fuli-yingmeng-wip)（MaleCNS-600b 果蝇连接组弹幕仿真，600 神经元闭环 2,343 FPS）· [sakurayo-zombietide](https://github.com/h1neolzr7f/sakurayo-zombietide)（v4.4.6 离线 Roguelite 射击，5 道离线 QA 门禁 + Node VM 单测）· [hakoniwa-requiem-mv](https://github.com/h1neolzr7f/hakoniwa-requiem-mv)（AI MV 制作与 49 镜头一致性校验 CLI）
- **公开资料与刷题应用**：[guokao-real-exams-2022-2026](https://github.com/h1neolzr7f/guokao-real-exams-2022-2026)（2022–2026 国考 15 卷真题与检索 CLI）· [guokao-exam-bank](https://github.com/h1neolzr7f/guokao-exam-bank)（1,197 题离线单页 Web 刷题器 + CLI）
- **课程工程与索引**：[smart-site-safety](https://github.com/h1neolzr7f/smart-site-safety)（解耦规则引擎 13.2k poses/s + SQLite WAL + Docker）· [campus-sport](https://github.com/h1neolzr7f/campus-sport)（Spring Boot + Vue 3 + MySQL 8 Compose + 上传安全加固 10 单测）· [student-manager](https://github.com/h1neolzr7f/student-manager)（Java Swing + `--local` 零库 CSV + MySQL 8 Docker + 18 单测）· [dev-portfolio](https://github.com/h1neolzr7f/dev-portfolio)（作品集索引，含 STM32 智能鱼缸数字孪生）

完整活跃主线、43 仓验证索引与已归档历史仓库关系见 [仓库地图](docs/repositories.md)。

### 技术栈

[![Tech stack](https://skillicons.dev/icons?i=py,go,js,ts,java,c,bash,fastapi,react,vue,spring,androidstudio,sqlite,mysql,cloudflare,docker,linux,git&perline=18)](https://skillicons.dev)

---

<sub>欢迎在对应活跃仓库提 Issue 交流。涉及第三方平台的工具均为非官方项目；AI 辅助生成的 Lean 4 证明均已明示自动化来源与机械校验边界。</sub>
