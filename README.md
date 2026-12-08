### 你好，我是 h1neolzr7f（litangking） 👋

**AI Agent 工具链、本地大模型部署与系统工程开发者**：主要做跨设备 AI Agent 编排、MCP/插件工作流、本地优先创作工具与消费级显卡大模型量化部署，同时用自研的自动化 Lean 4 验证 Harness 对大模型进行防幻觉与双内核机械验收压测。
<br><sub>AI Agent tooling, local-first LLM deployment &amp; systems builder — crafting multi-device agent workflows, lightweight Linux infrastructure, and reproducible verification pipelines.</sub>

- **核心方向**：AI Agent 编排与工作流（MCP / 插件 / 护栏）· 本地大模型端侧量化与评测（[HuggingFace `@master-is-six`](https://huggingface.co/master-is-six) · 98k+ downloads）· Linux 无头运维与桌面/Web 创作工具
- **常用技术**：Python · Go · TypeScript / JavaScript · C99 · Shell · Lean 4 · FastAPI · React · Vue · SQLite · systemd · Docker · WebGL2 · llama.cpp / GGUF
- **工程习惯**：主力仓库坚持补齐自动化测试（pytest / Bats / unittest / ShellCheck）、独立公网 CI 与明确的验证边界，不把未验证的原型写成结论
- **相关入口**：[HuggingFace 模型站 (98k+)](https://huggingface.co/master-is-six) · [Harness 架构与遥测看板](https://h1neolzr7f.github.io/lean-harness-audit/) · [43 篇单仓归档索引](https://h1neolzr7f.github.io/litang-academic-club/) · [CPVF-v6 在线矢量工坊](https://h1neolzr7f.github.io/geovec-math-flow/) · ORCID [0009-0004-8721-354X](https://orcid.org/0009-0004-8721-354X)

---

### 一、AI Agent 工具链、本地大模型与系统工程代表作

| 项目 | 解决的实际问题 | 技术栈 | 工程细节与验证 |
| --- | --- | --- | --- |
| **[dsh-edge-orchestrator](https://github.com/h1neolzr7f/dsh-edge-orchestrator)** | 跨手机、PC 与服务器的 AI Agent 难以稳定协同与续传产物 | Go · Dart / Flutter · Node.js · Docker | V1 运行时 + 3 节点 TLS Docker 编排：动态配对、可续传产物、协议 Schema 校验（38 defs），实测 10-node DAG **34.3k ops/s** & TLS p50 **0.65ms** [![CI](https://github.com/h1neolzr7f/dsh-edge-orchestrator/actions/workflows/go.yml/badge.svg)](https://github.com/h1neolzr7f/dsh-edge-orchestrator/actions/workflows/go.yml) |
| **[dsh-optimized-config](https://github.com/h1neolzr7f/dsh-optimized-config)** | DeepSeek Harness 新机部署依赖繁琐、缺安全护栏与便携迁移 | Shell · Node 24 · MCP · Bats | **v2.0.0** 零依赖全栈便携整包（221 MiB）：内置 Node v24 + DSH + 6 插件 + 离线知识图谱 MCP + 权限/预算熔断 + Bats 回滚测试 [![CI](https://github.com/h1neolzr7f/dsh-optimized-config/actions/workflows/ci.yml/badge.svg)](https://github.com/h1neolzr7f/dsh-optimized-config/actions/workflows/ci.yml) |
| **[lean-harness-audit](https://github.com/h1neolzr7f/lean-harness-audit)** | LLM 自动生成 Lean 4 证明易出现 `sorry`/`native_decide` 偷鸡、TCB 漂移与编译过慢 | Python 3 (零第三方依赖) · Lean 4 · Rust `nanoda_bin` | 闭源多 Agent 求解 Harness 的**开源审计与防作弊门禁**：0ms 嵌套注释词法预检、`/proc/meminfo` OOM 守护与进程组超时清理、`#print axioms` 校验、**12 项工程翻车复盘**与实测 **2.0×–4.0×** 校验提速，附[在线架构与遥测看板](https://h1neolzr7f.github.io/lean-harness-audit/) [![CI](https://github.com/h1neolzr7f/lean-harness-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/h1neolzr7f/lean-harness-audit/actions/workflows/ci.yml) |
| **[Qwen4-35B-A3B-PostTrain-Suite](https://github.com/h1neolzr7f/Qwen4-35B-A3B-PostTrain-Suite)** | 消费级显卡部署 MoE 大模型显存受限且缺少全量可复现评测闭环 | Python · PyTorch · llama.cpp · GGUF | 配套 [HuggingFace `@master-is-six`](https://huggingface.co/master-is-six)（累计 **98,000+ 下载**）：8GB–64GB 消费级 GGUF 量化分级、Engram/PLE CPU Offload 参数调优与 94 任务 Visual/ComputerUse 评测套件 |
| **[Manga-NAI-GPT](https://github.com/h1neolzr7f/Manga-NAI-GPT)** | 基于 `Manga Editor Desu` 下游拓展，打通故事拆镜、出图与嵌字流程 | JavaScript · OCR · SAM2 · LaMa · Docker | **v1.6.12** 故事自动分镜、出图、嵌字成整章 + 换角色/分层；实测 CJK 禁则换行 **271k ops/s**、3 气泡避脸排布 **0.42ms/页**，配 Docker 与 6 条验收 CI [![CI](https://github.com/h1neolzr7f/Manga-NAI-GPT/actions/workflows/manga-full-acceptance.yml/badge.svg)](https://github.com/h1neolzr7f/Manga-NAI-GPT/actions/workflows/manga-full-acceptance.yml) |
| **[astrbot-plugin-nai5-mutsumi](https://github.com/h1neolzr7f/astrbot-plugin-nai5-mutsumi)** | 社群/IM 场景下多用户并发调用 AI 绘图与漫画反推缺少配额保护 | Python · AstrBot · SQLite · Pytest | AstrBot 聊天机器人 Agent 插件：文生图/提示词反推/漫画分格反推 + SQLite 并发配额控制，**33 项** pytest 全绿 |
| **[smart-site-safety](https://github.com/h1neolzr7f/smart-site-safety)** | 工业/工地现场安全规范识别、规则解耦与告警记录落库 | Python · YOLO · OpenCV · SQLite · Streamlit · Docker | 解耦零 Torch `safety_engine` 规则引擎（**13.2k poses/s**）+ SQLite WAL 告警库 + YOLO 标注审计 CLI + Docker |
| **[linux-headless-guardian](https://github.com/h1neolzr7f/linux-headless-guardian)** | 无头 Linux 主机 24/7 常驻面临反向隧道 SSRF、代理僵死、缓冲膨胀与 OOM 失联 | Python 3 (零第三方依赖) · Bash · tc/CAKE · systemd · zram | 从生产主机提炼脱敏的零依赖自愈套件：双端口反向隧道白名单与 SSRF 防护、纯 stdlib `asyncio` 死节点外科摘除反应器、IFB 对称 CAKE SQM + DSCP EF、zstd zram 与 OOM 保护 [![CI](https://github.com/h1neolzr7f/linux-headless-guardian/actions/workflows/ci.yml/badge.svg)](https://github.com/h1neolzr7f/linux-headless-guardian/actions/workflows/ci.yml) |
| **[GalleryEdge 边缘图阁](https://github.com/h1neolzr7f/GalleryEdge)** | 个人维护图库时，部署、入库、备份与回滚门槛高 | Python · TypeScript · SQLite / Turso · CF Workers · Docker | **v1.0.0** 图形化运维面板 + 合规边界；**211 项** pytest 全绿；实测 FTS5+BM25 检索 **1,608 QPS**（p50 0.573ms）、入库 **9,703/s**，附[在线预览](https://galleryedge-staging.nai-index.workers.dev) [![CI](https://github.com/h1neolzr7f/GalleryEdge/actions/workflows/ci.yml/badge.svg)](https://github.com/h1neolzr7f/GalleryEdge/actions/workflows/ci.yml) |
| **[Nai 学长工作室](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Upgrade)** | AI 绘图素材、提示词和批量任务分散，难以本地统一管理 | FastAPI · React · TypeScript · Docker | **v1.5.2** 本地图库检索、参数快照、批量任务与后处理一体工作台；一键包 + 跨平台 Docker；实测标签规范化 **4.02M/s**、草稿读取 **19k/s** [![CI](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Upgrade/actions/workflows/tests.yml/badge.svg)](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Upgrade/actions/workflows/tests.yml) |
| **[geovec-math-flow](https://github.com/h1neolzr7f/geovec-math-flow)** | 二次元立绘放大印刷易现锯齿，且传统矢量化缺乏平滑渐变与独立线稿分层 | Python · PyTorch · WebGL2 · SVG · Lean 4.34.1 | **CPVF-v6** 水密平滑单元 + 5-Stop 渐变 + 余维-1 独立墨线矢量化与解析 Cauchy–Poisson 引擎，附 16 条 Lean 4 辅助核验与 **[三语在线生产级矢量工坊](https://h1neolzr7f.github.io/geovec-math-flow/)** [![CI](https://github.com/h1neolzr7f/geovec-math-flow/actions/workflows/ci.yml/badge.svg)](https://github.com/h1neolzr7f/geovec-math-flow/actions/workflows/ci.yml) |
| **[verified-c99-kernels](https://github.com/h1neolzr7f/verified-c99-kernels)** | 底层 C99 位运算与几何热循环优化易引入边界溢出或漏检 Bug | C99 · Lean 4.36.0 (纯核心零 Mathlib) · ASan/UBSan · Python | 9 组高频 C99 微算子：34 条纯核心 Lean 4 等价性核验 + AST→C99 字节级生成一致性校验 + **614,536** 差分测试与 ASan/UBSan [![CI](https://github.com/h1neolzr7f/verified-c99-kernels/actions/workflows/verify.yml/badge.svg)](https://github.com/h1neolzr7f/verified-c99-kernels/actions/workflows/verify.yml) |
| **[grokbot-lite](https://github.com/h1neolzr7f/grokbot-lite)** | 官方 Grok Bot 无法在无图形界面 Linux VPS 上轻量常驻 | Bash · Node · systemd · Electron fuses | **v0.4.0** 零 Electron 纯 Node 抽取（6.1–7.4 MB，磁盘 -98.6%）+ V8 双上限抗长跑调优（~104 MB cgroup / 139 MB PSS）；配运维三件套与 **78 项** Bats 测试 [![CI](https://github.com/h1neolzr7f/grokbot-lite/actions/workflows/ci.yml/badge.svg)](https://github.com/h1neolzr7f/grokbot-lite/actions/workflows/ci.yml) |

---

### 二、AI 形式化验证 Harness 实测产出（Lean 4 + Mathlib · 43 篇 · 69,871 行）

> **立场与边界说明**：本人是软件/系统工程师，**并非传统数学研究者**。以下 43 篇零 `sorry`、零 `native_decide`、仅用标准公理 `{propext, Classical.choice, Quot.sound}` 的 Lean 4 形式化项目（已统一收归至单一公开总仓 [`litang-academic-club/papers/`](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers) 以便检索与维护），均由本人自研的**自动化多 Agent 求解与验证 Harness**（求解策略与编排闭源，防作弊审计层与工程复盘开源于 [`lean-harness-audit`](https://github.com/h1neolzr7f/lean-harness-audit)）驱动大模型协作产出，用于验证自动化形式化流水线的吞吐、稳定性与反作弊能力。所有成果**仅主张通过 Lean 4 及独立 Rust `nanoda_bin` 双内核的机械校验**，未经传统数学期刊同行评审。

- **开源审计与架构说明**：[lean-harness-audit 源码](https://github.com/h1neolzr7f/lean-harness-audit) · [架构与压测遥测看板](https://h1neolzr7f.github.io/lean-harness-audit/) · [12 项工程翻车与修复复盘](https://github.com/h1neolzr7f/lean-harness-audit/blob/main/docs/FAILURE_MODES.md)
- **43 篇完整总仓与公网 CI**：[Monorepo 总仓](https://github.com/h1neolzr7f/litang-academic-club) · [在线总索引](https://h1neolzr7f.github.io/litang-academic-club/) · [llms.txt](https://h1neolzr7f.github.io/litang-academic-club/llms.txt) · [Zenodo 合集 (43)](https://zenodo.org/communities/litang-academic-club/) · [![Verify 43 Repos & DOIs](https://github.com/h1neolzr7f/litang-academic-club/actions/workflows/verify-catalog.yml/badge.svg)](https://github.com/h1neolzr7f/litang-academic-club/actions/workflows/verify-catalog.yml)

#### 1. 双内核验证集（Lean 4.34.1 + Rust `nanoda_bin` · 6 篇 · 32,266 行 · 31 条纯 Mathlib 陈述）

每篇均在 `Challenge.lean` 仅用原生 Mathlib 类型声明目标（零自定义 TCB），锁定 `lake-manifest.json`，单趟通过默认内核 + 独立 Rust `nanoda_bin` 复核 + GitHub Actions CI（源码已统一归入 `litang-academic-club/papers/<slug>`）：

| 目录（`papers/`） | 形式化主题（AI Harness 产出） | 规模 / 双内核耗时 | 永久 DOI | 源码与审计 |
| :--- | :--- | :--- | :-: | :--- |
| **[sharp-ball-l1-cotype-lean](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers/sharp-ball-l1-cotype-lean)** (`v1.1.0`) | 变分平势最优性（$\varphi_2, K=8$）与 Ball Hilbert→$L_1$ 扩张 / 连续 $L_1$ Markov cotype 2 显式上界 | 6,601L · 9 定理 (`109.2s`) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24833486.svg)](https://doi.org/10.5281/zenodo.24833486) | [Challenge](https://github.com/h1neolzr7f/litang-academic-club/blob/main/papers/sharp-ball-l1-cotype-lean/Challenge.lean) · [AUDIT](https://github.com/h1neolzr7f/litang-academic-club/blob/main/papers/sharp-ball-l1-cotype-lean/reports/AUDIT.md) · [Zenodo API](https://zenodo.org/api/records/24833486) |
| **[quantum-mass-gap-locality-lean](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers/quantum-mass-gap-locality-lean)** | 任意图 Lieb–Robinson 界、实高斯 Hastings 指数聚类、LSM / Affleck–Lieb 与周期 AKLT 唯一性 | 7,370L · 5 定理 (`293.7s`) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24827264.svg)](https://doi.org/10.5281/zenodo.24827264) | [Challenge](https://github.com/h1neolzr7f/litang-academic-club/blob/main/papers/quantum-mass-gap-locality-lean/Challenge.lean) · [Audit JSON](https://github.com/h1neolzr7f/litang-academic-club/blob/main/papers/quantum-mass-gap-locality-lean/reports/palomar_audit.json) · [Zenodo API](https://zenodo.org/api/records/24827264) |
| **[haldane-aklt-spectral-gap-lean](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers/haldane-aklt-spectral-gap-lean)** | 周期自旋-1 AKLT 一致谱间隙（$\gamma_L \ge 1/6$）、Knabe $m=3$、有限维 Trotter 正定性与 Haldane 自举 | 5,624L · 5 定理 (`155.2s`) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24818007.svg)](https://doi.org/10.5281/zenodo.24818007) | [Challenge](https://github.com/h1neolzr7f/litang-academic-club/blob/main/papers/haldane-aklt-spectral-gap-lean/Challenge.lean) · [Audit JSON](https://github.com/h1neolzr7f/litang-academic-club/blob/main/papers/haldane-aklt-spectral-gap-lean/reports/palomar_audit.json) · [Zenodo API](https://zenodo.org/api/records/24818007) |
| **[hilbert-l1-lipschitz-extension-lean](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers/hilbert-l1-lipschitz-extension-lean)** | Ball (1992) Hilbert→$\ell_1/L_1$ 扩张显式上界与任意测度空间连续 $L_1(\Omega,\mu)$ 非可逆 Markov cotype 2 | 4,050L · 5 定理 (`96.0s`) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24815209.svg)](https://doi.org/10.5281/zenodo.24815209) | [Challenge](https://github.com/h1neolzr7f/litang-academic-club/blob/main/papers/hilbert-l1-lipschitz-extension-lean/Challenge.lean) · [Audit JSON](https://github.com/h1neolzr7f/litang-academic-club/blob/main/papers/hilbert-l1-lipschitz-extension-lean/reports/palomar_audit.json) · [Zenodo API](https://zenodo.org/api/records/24815209) |
| **[lang-plaut-doubling-hilbert-lean](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers/lang-plaut-doubling-hilbert-lean)** | 有限网格望远镜构造的 Lang–Plaut (2001) 反例（倍增常数 2,484）与无穷维实 Hilbert 空间紧致反例 | 3,853L · 3 定理 (`113.2s`) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24813579.svg)](https://doi.org/10.5281/zenodo.24813579) | [Challenge](https://github.com/h1neolzr7f/litang-academic-club/blob/main/papers/lang-plaut-doubling-hilbert-lean/Challenge.lean) · [Audit JSON](https://github.com/h1neolzr7f/litang-academic-club/blob/main/papers/lang-plaut-doubling-hilbert-lean/reports/palomar_audit.json) · [Zenodo API](https://zenodo.org/api/records/24813579) |
| **[l1-markov-cotype-two-lean](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers/l1-markov-cotype-two-lean)** | $\ell_1$ 度量 Markov cotype 2（任意指标集与非可逆平稳链） | 4,768L · 4 定理 (`62.6s`) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24811658.svg)](https://doi.org/10.5281/zenodo.24811658) | [Challenge](https://github.com/h1neolzr7f/litang-academic-club/blob/main/papers/l1-markov-cotype-two-lean/Challenge.lean) · [Report JSON](https://github.com/h1neolzr7f/litang-academic-club/blob/main/papers/l1-markov-cotype-two-lean/reports/verification_report.json) · [Zenodo API](https://zenodo.org/api/records/24811658) |

#### 2. 第三方基准批量验证集（`lefttosolve2/open-math-agents` · 37 / 37 篇 · 37,605 行 Lean 4.33.1）

针对第三方预先冻结的 MathOverflow / OEIS 形式化基准，Harness 批量产出 37 篇可独立复现项目（24 证明 + 13 字面反例，均附 `DEVIATIONS.md` 声明差异记录、Zenodo DOI 与统一公网 CI，源码已全部归入 [`litang-academic-club/papers/`](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers)），完整清单见 [理塘学术俱乐部索引页](https://h1neolzr7f.github.io/litang-academic-club/)。

---

### 三、其他活跃工具、实验项目与课程工程

- **AI 工具链与实用小工具**：[yizi](https://github.com/h1neolzr7f/yizi)（v1.0.0 漫画对白识别与中文回填，**68 项** pytest）· [dsh-go-custom](https://github.com/h1neolzr7f/dsh-go-custom)（v1.6.1-jiaren.3 DSH Go 定制打包与无损迁移）· [dingzhen-notebook](https://github.com/h1neolzr7f/dingzhen-notebook)（v1.3.4 PaddleOCR 本地错题本）· [litang-baibaoxiang](https://github.com/h1neolzr7f/litang-baibaoxiang)（v2.4.4 批量超分与无头 PNG 清理 CLI）· [NaiXueZhang-Phone](https://github.com/h1neolzr7f/NaiXueZhang-Phone)（Android 独立端）· [manga-nai-editor](https://github.com/h1neolzr7f/manga-nai-editor)（NAI V5 实验线）
- **算法实验、仿真与多媒体**：[veric-systems](https://github.com/h1neolzr7f/veric-systems)（C99 系统论文实验）· [flowturbo-safeflow](https://github.com/h1neolzr7f/flowturbo-safeflow)（扩散采样加速与 ComfyUI 节点实验）· [fuli-yingmeng-wip](https://github.com/h1neolzr7f/fuli-yingmeng-wip)（MaleCNS-600b 果蝇连接组弹幕仿真）· [sakurayo-zombietide](https://github.com/h1neolzr7f/sakurayo-zombietide)（v4.4.6 离线 Roguelite 射击）· [hakoniwa-requiem-mv](https://github.com/h1neolzr7f/hakoniwa-requiem-mv)（AI MV 制作与镜头校验 CLI）
- **课程工程与索引**：[campus-sport](https://github.com/h1neolzr7f/campus-sport)（Spring Boot + Vue 3 + MySQL 8 Compose + 上传安全加固 10 单测）· [student-manager](https://github.com/h1neolzr7f/student-manager)（Java Swing + `--local` 零库 CSV + MySQL 8 Docker + 18 单测）· [dev-portfolio](https://github.com/h1neolzr7f/dev-portfolio)（作品集索引，含 STM32 智能鱼缸数字孪生）

完整活跃主线、43 篇单仓归档索引与仓库分工见 [仓库地图](docs/repositories.md)。

### 技术栈

[![Tech stack](https://skillicons.dev/icons?i=py,go,js,ts,java,c,bash,fastapi,react,vue,spring,androidstudio,sqlite,mysql,cloudflare,docker,linux,git&perline=18)](https://skillicons.dev)

---

<sub>欢迎在对应活跃仓库提 Issue 交流。涉及第三方平台的工具均为非官方项目；AI 辅助生成的 Lean 4 证明均已明示自动化来源与机械校验边界。</sub>
