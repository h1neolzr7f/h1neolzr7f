### 你好，我是 h1neolzr7f（litangking） 👋

**全栈 / 本地优先 AI 与系统工程 · Lean 4 双内核形式化数学研究**：平时主要做轻量级 Linux 服务、多设备 AI Agent 工具链与本地创作工作台，同时和「[理塘学术俱乐部（Litang Academic Club）](https://github.com/h1neolzr7f/litang-academic-club)」合作，在 Lean 4 + Mathlib 中推进量子多体物理、度量几何与公开数学问题的机器验证形式化证明。
<br><sub>Local-first AI &amp; systems engineer — building lightweight Linux/AI tooling and dual-kernel verified Lean 4 formalizations at Litang Academic Club.</sub>

- **核心方向**：Lean 4 双内核形式化数学与数学物理 · 本地优先 AI 应用与多设备 Agent 编排 · Linux 服务极致瘦身与工程可靠性
- **常用技术**：Lean 4 · Python · Go · JavaScript / TypeScript · Java · C · Shell · FastAPI · React · Vue · Spring Boot · SQLite · Cloudflare Workers · Docker
- **工程习惯**：每个主力项目坚持配齐可复现 Benchmark、自动化测试、容器化或一键发布包，并明确写清验证边界
- **学术档案**：ORCID [0009-0004-8721-354X](https://orcid.org/0009-0004-8721-354X) · Zenodo 官方合集 [litang-academic-club (42 DOIs)](https://zenodo.org/communities/litang-academic-club/) · 在线总索引 [h1neolzr7f.github.io/litang-academic-club](https://h1neolzr7f.github.io/litang-academic-club/)

---

### 一、形式化数学与数学物理（Lean 4 + Mathlib · 42 篇 · 63,270 行 · 42 枚 Zenodo DOI）

和「[理塘学术俱乐部](https://github.com/h1neolzr7f/litang-academic-club)」共同维护的分层开源形式化档案（全部零 `sorry`、零 `native_decide`、仅依赖标准公理 `{propext, Classical.choice, Quot.sound}`，归档于 CERN Zenodo，尚未经传统期刊同行评审）：

- **双验证体系（分层归档、绝不混装）**：
  - **Tier 0 · 双内核认证旗舰（5 篇 · 25,665 行 Lean 4.34.1 · 22 条纯 Mathlib 主定理）**：全部主定理在 `Challenge.lean` 仅 `import Mathlib` 原生陈述（零自定义 TCB 定义），单趟同时通过 **Lean 4.34.1 默认内核** 与 **独立 Rust `nanoda_bin` 内核**（经 `comparator` + `lean4export`）认证。
  - **Tier 1–3 · OMA 第三方基准公网 CI（37 / 37 仓 · 37,605 行 Lean 4.33.1）**：针对 [`lefttosolve2/open-math-agents`](https://github.com/lefttosolve2/open-math-agents) 预先冻结的 MathOverflow / OEIS 声明，全部 37 仓实机跑通 GitHub Actions 内核编译、`#print axioms` 核验、独立 Python 复核与 `DEVIATIONS.md` 声明审计（10 篇核心精选 · 14 篇实质形式化 · 13 篇字面反例/技术笔记）。
- **总站与机读入口**：[在线 SSR 索引页](https://h1neolzr7f.github.io/litang-academic-club/) · [llms.txt](https://h1neolzr7f.github.io/litang-academic-club/llms.txt) · [papers.json](https://h1neolzr7f.github.io/litang-academic-club/papers.json) · [![Verify 42 Repos & DOIs](https://github.com/h1neolzr7f/litang-academic-club/actions/workflows/verify-catalog.yml/badge.svg)](https://github.com/h1neolzr7f/litang-academic-club/actions/workflows/verify-catalog.yml)

#### Tier 0 · 双内核认证旗舰（Lean 4.34.1 + Rust `nanoda_bin` · 5 篇）

| 课题与仓库 | 学科 | 核心突破与定量成果 | 规模与双内核耗时 | DOI / 审计 |
| :--- | :--- | :--- | :-: | :--- |
| **[quantum-mass-gap-locality-lean](https://github.com/h1neolzr7f/quantum-mass-gap-locality-lean)** | 数学物理 | **5/5 100% 无条件纯 Mathlib**：零开销任意图 Lieb–Robinson 界、原创无围道实高斯 Hastings 质量间隙指数聚类、定量自旋-1/2 LSM 与全半整数 Affleck–Lieb、周期自旋-1 AKLT 基态唯一性与指数聚类 | 7,370L · 5 定理 · 7p (`293.7s`) | [DOI](https://doi.org/10.5281/zenodo.24827264) · [Challenge](https://github.com/h1neolzr7f/quantum-mass-gap-locality-lean/blob/main/Challenge.lean) · [Audit](https://github.com/h1neolzr7f/quantum-mass-gap-locality-lean/blob/main/reports/palomar_audit.json) |
| **[haldane-aklt-spectral-gap-lean](https://github.com/h1neolzr7f/haldane-aklt-spectral-gap-lean)** | 数学物理 | 全球首个无条件双内核周期自旋-1 AKLT 一致谱间隙（$\gamma_L \ge 1/6, \forall L \ge 4$）、通用 Knabe $m=3$ 定理、原创有限维 Trotter 空间转移正定性、**11.9× 锐化**非对称 Haldane 自举（$\gamma_L > 0.0057$） | 5,624L · 5 定理 · 9p (`155.2s`) | [DOI](https://doi.org/10.5281/zenodo.24818007) · [Challenge](https://github.com/h1neolzr7f/haldane-aklt-spectral-gap-lean/blob/main/Challenge.lean) · [Audit](https://github.com/h1neolzr7f/haldane-aklt-spectral-gap-lean/blob/main/reports/palomar_audit.json) |
| **[hilbert-l1-lipschitz-extension-lean](https://github.com/h1neolzr7f/hilbert-l1-lipschitz-extension-lean)** | 度量几何 | 直接游程鞅证明 Ball (1992) Hilbert→$\ell_1/L_1$ Lipschitz 扩张显式普适常数 **$K_\mathbb{R}=9\sqrt{2},\,K_\mathbb{C}=18$**，并建立任意测度空间连续 $L_1(\Omega,\mu)$ 非可逆 Markov cotype 2 | 4,050L · 5 定理 · 7p (`96.0s`) | [DOI](https://doi.org/10.5281/zenodo.24815209) · [Challenge](https://github.com/h1neolzr7f/hilbert-l1-lipschitz-extension-lean/blob/main/Challenge.lean) · [Audit](https://github.com/h1neolzr7f/hilbert-l1-lipschitz-extension-lean/blob/main/reports/palomar_audit.json) |
| **[lang-plaut-doubling-hilbert-lean](https://github.com/h1neolzr7f/lang-plaut-doubling-hilbert-lean)** | 度量几何 | 100% 无微分有限网格望远镜证明否定 Lang–Plaut (2001) 问题：倍增常数锐化 **30.9×**（2,484 vs 76,800），并无条件证出任意无穷维实 Hilbert 空间紧致反例（$2484^2$） | 3,853L · 3 定理 · 7p (`113.2s`) | [DOI](https://doi.org/10.5281/zenodo.24813579) · [Challenge](https://github.com/h1neolzr7f/lang-plaut-doubling-hilbert-lean/blob/main/Challenge.lean) · [Audit](https://github.com/h1neolzr7f/lang-plaut-doubling-hilbert-lean/blob/main/reports/palomar_audit.json) |
| **[l1-markov-cotype-two-lean](https://github.com/h1neolzr7f/l1-markov-cotype-two-lean)** | 度量几何 | 双内核认证 $\ell_1$ 度量 Markov cotype 2（Mendel–Naor Q1.15）：实/复常数 $C^2$ 锐化 **35.7%**（1,944 / 3,888），推广至任意指标集与非可逆平稳链及期望中位数构造 | 4,768L · 4 定理 · 5p (`62.6s`) | [DOI](https://doi.org/10.5281/zenodo.24811658) · [Challenge](https://github.com/h1neolzr7f/l1-markov-cotype-two-lean/blob/main/Challenge.lean) · [Audit](https://github.com/h1neolzr7f/l1-markov-cotype-two-lean/blob/main/palomar_audit.json) |

#### Tier 1 · OMA 第三方基准核心精选（节选 7 / 10 篇，全配公网 Lean 4.33.1 内核 CI）

| 题号 | 类型 | 内容简述 | Lean 4 内核 CI | DOI / 仓库 / 审计 |
| :--- | :-: | :--- | :-: | :--- |
| `mo-514640` | 原创·证明 | 确定四维六进制汉明图 $H(4,6)$ 的精确度量维数为 10（3,720L，MO 未解） | [![Lean 4 CI](https://github.com/h1neolzr7f/hamming-h46-metric-dimension/actions/workflows/lean-verify.yml/badge.svg)](https://github.com/h1neolzr7f/hamming-h46-metric-dimension/actions/workflows/lean-verify.yml) | [DOI](https://zenodo.org/records/24770116) · [Repo](https://github.com/h1neolzr7f/hamming-h46-metric-dimension) · [DEVIATIONS](https://github.com/h1neolzr7f/hamming-h46-metric-dimension/blob/main/DEVIATIONS.md) |
| `mo-474314` | 原创·反例 | 构造 48 顶点、最小度 7、色数为 6 的直线 1-平面图反例（1,422L，MO 未解） | [![Lean 4 CI](https://github.com/h1neolzr7f/five-colorable-1-planar-graphs/actions/workflows/lean-verify.yml/badge.svg)](https://github.com/h1neolzr7f/five-colorable-1-planar-graphs/actions/workflows/lean-verify.yml) | [DOI](https://zenodo.org/records/24770135) · [Repo](https://github.com/h1neolzr7f/five-colorable-1-planar-graphs) · [DEVIATIONS](https://github.com/h1neolzr7f/five-colorable-1-planar-graphs/blob/main/DEVIATIONS.md) |
| `mo-497814` | 原创·证明 | 证明模 2 Steenrod 代数保长 Adem 展开尾指标单调性 $j_k \ge i_k$（1,807L，MO 未解） | [![Lean 4 CI](https://github.com/h1neolzr7f/steenrod-adem-tail-index/actions/workflows/lean-verify.yml/badge.svg)](https://github.com/h1neolzr7f/steenrod-adem-tail-index/actions/workflows/lean-verify.yml) | [DOI](https://zenodo.org/records/24770151) · [Repo](https://github.com/h1neolzr7f/steenrod-adem-tail-index) · [DEVIATIONS](https://github.com/h1neolzr7f/steenrod-adem-tail-index/blob/main/DEVIATIONS.md) |
| `mo-499500` | 原创·反例 | 证明含幺环中迫使交换性的单变量一阶语句不存在最大元（549L，MO 11 赞未解） | [![Lean 4 CI](https://github.com/h1neolzr7f/ring-commutativity-one-variable-sentence/actions/workflows/lean-verify.yml/badge.svg)](https://github.com/h1neolzr7f/ring-commutativity-one-variable-sentence/actions/workflows/lean-verify.yml) | [DOI](https://zenodo.org/records/24772986) · [Repo](https://github.com/h1neolzr7f/ring-commutativity-one-variable-sentence) · [DEVIATIONS](https://github.com/h1neolzr7f/ring-commutativity-one-variable-sentence/blob/main/DEVIATIONS.md) |
| `mo-156682` | 原创·证明 | 在有限单群 $\mathrm{SL}_5(\mathbb{F}_{17})$ 中实现 8 阶元非对称 7-共轭类融合模式（706L，MO 12 年未解） | [![Lean 4 CI](https://github.com/h1neolzr7f/cyclic-order8-fusion-pattern/actions/workflows/lean-verify.yml/badge.svg)](https://github.com/h1neolzr7f/cyclic-order8-fusion-pattern/actions/workflows/lean-verify.yml) | [DOI](https://zenodo.org/records/24772427) · [Repo](https://github.com/h1neolzr7f/cyclic-order8-fusion-pattern) · [DEVIATIONS](https://github.com/h1neolzr7f/cyclic-order8-fusion-pattern/blob/main/DEVIATIONS.md) |
| `mo-375886` | 大型形式化 | $1/\zeta(s)$ 的 Aitken 型有限差分序列收敛性与实部 $1/2$ 区间认证（5,234L） | [![Lean 4 CI](https://github.com/h1neolzr7f/riemann-zeta-aitken-limit/actions/workflows/lean-verify.yml/badge.svg)](https://github.com/h1neolzr7f/riemann-zeta-aitken-limit/actions/workflows/lean-verify.yml) | [DOI](https://zenodo.org/records/24770165) · [Repo](https://github.com/h1neolzr7f/riemann-zeta-aitken-limit) · [DEVIATIONS](https://github.com/h1neolzr7f/riemann-zeta-aitken-limit/blob/main/DEVIATIONS.md) |
| `oeis-a035319` | 大型形式化 | 迭代 Chapuy 3-轮换双射纯组合证明 Harer–Zagier 公式 $(4n-1)!!/(2n+1)$（3,344L） | [![Lean 4 CI](https://github.com/h1neolzr7f/one-face-orientable-maps-harer-zagier/actions/workflows/lean-verify.yml/badge.svg)](https://github.com/h1neolzr7f/one-face-orientable-maps-harer-zagier/actions/workflows/lean-verify.yml) | [DOI](https://zenodo.org/records/24771374) · [Repo](https://github.com/h1neolzr7f/one-face-orientable-maps-harer-zagier) · [DEVIATIONS](https://github.com/h1neolzr7f/one-face-orientable-maps-harer-zagier/blob/main/DEVIATIONS.md) |

---

### 二、核心工程与本地优先 AI 代表作

| 项目 | 解决的问题 | 技术栈 | 实测成果与最新版本 |
| --- | --- | --- | --- |
| **[grokbot-lite](https://github.com/h1neolzr7f/grokbot-lite)** | 官方 Grok Bot 无法在**无图形界面 Linux VPS** 上轻量常驻 | Bash · Node · systemd · Electron fuses | **v0.4.0 零 Electron 纯 Node 抽取（6.1–7.4 MB，磁盘 -98.6%）** + V8 双上限抗长跑调优（**~104 MB cgroup / 139 MB PSS**，原桌面版 ~740 MB）；运维三件套 + **78 项** Bats 测试 & ShellCheck CI |
| **[dsh-edge-orchestrator](https://github.com/h1neolzr7f/dsh-edge-orchestrator)** | 跨手机、PC 与服务器的 AI Agent 难以稳定协同与续传产物 | Go · Dart / Flutter · Node.js · Docker | V1 运行时 + 3 节点 TLS Docker 编排：动态配对、可续传产物、协议 Schema 校验（38 defs），实测 10-node DAG **34.3k ops/s** & TLS p50 **0.65ms** |
| **[apk-reverse](https://github.com/h1neolzr7f/apk-reverse)** | Android APK 逆向分析与脚本工具缺乏统一契约与自动化门禁 | Python · Frida · ADB | 统一 18 脚本 CLI 契约，内置路径/脱敏/路由 4 大门禁与 **809 项**自动化测试（**0 xfail / 0 failed**） |
| **[GalleryEdge 边缘图阁](https://github.com/h1neolzr7f/GalleryEdge)** | 个人维护图库时，部署、入库、备份、回滚门槛高 | Python · TypeScript · SQLite / Turso · CF Workers · Docker | **v1.0.0** 图形化运维面板 + 合规边界；**211 项** pytest 全绿；实测 FTS5+BM25 检索 **1,608 QPS**（p50 0.573ms）、入库 **9,703/s**，附[在线预览](https://galleryedge-staging.nai-index.workers.dev) |
| **[Manga-NAI-GPT](https://github.com/h1neolzr7f/Manga-NAI-GPT)** | 从一段故事到成品漫画需经历分镜、作画、嵌字多道工序 | JavaScript · OCR · SAM2 · LaMa · Docker | **v1.6.12** 故事自动分镜、出图、嵌字成整章 + 换角色/分层；实测 CJK 禁则换行 **271k ops/s**、3 气泡避脸排布 **0.42ms/页**，配 CI 与容器化配置 |
| **[Nai 学长工作室](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Upgrade)** | AI 绘图素材、提示词和批量任务分散，难以本地统一管理 | FastAPI · React · TypeScript · Docker | **v1.5.2** 本地图库检索、参数快照、批量任务与后处理一体工作台；一键包 + 跨平台 Docker；实测标签规范化 **4.02M/s**、草稿读取 **19k/s** |
| **[dsh-optimized-config](https://github.com/h1neolzr7f/dsh-optimized-config)** | DeepSeek Harness 新机部署依赖繁琐、缺安全护栏与便携迁移 | Shell · Node 24 · MCP · Bats | **v2.0.0 零依赖全栈便携整包（221 MiB）**：内置 Node v24 + DSH + 6 核心插件 + 离线知识图谱 MCP + 权限/预算熔断 + **5 项** Bats 沙盒测试 |
| **[dingzhen-notebook 错题本](https://github.com/h1neolzr7f/dingzhen-notebook)** | 刷题截图堆积，整理、校对与组卷耗时 | Python · PySide6 · PaddleOCR · SQLite · Android | **v1.3.4** 采集/OCR/校对/复习/组卷全流程（官方字段不可覆盖不变式）；实测 2,000 题校验 **37.4k/s**、答案解析 **772k/s** |

---

### 三、其他活跃工具、仿真研究与课程工程

- **AI 创作与工具链**：[yizi](https://github.com/h1neolzr7f/yizi)（v1.0.0 漫画对白识别与中文回填，**68 项** pytest、832×1216 整页管线 **314 ms/页**）· [litang-baibaoxiang](https://github.com/h1neolzr7f/litang-baibaoxiang)（v2.4.4 本地超分、打码与跨平台无头 PNG 清理 CLI，**513.5 MiB/s** / 43 项单测）· [dsh-go-custom](https://github.com/h1neolzr7f/dsh-go-custom)（v1.6.1-jiaren.3 DSH Go 定制打包、5 校验位重打包与跨版本无损迁移套件，6 项单测）· [astrbot-plugin-nai5-mutsumi](https://github.com/h1neolzr7f/astrbot-plugin-nai5-mutsumi)（QQ 机器人 AstrBot 出图/反推插件，**33 项**含并发配额单测）· [NaiXueZhang-Phone](https://github.com/h1neolzr7f/NaiXueZhang-Phone)（Android 独立端）· [manga-nai-editor](https://github.com/h1neolzr7f/manga-nai-editor)（Manga-NAI-GPT NAI V5 整页直出实验线）
- **仿真、游戏与多媒体**：[fuli-yingmeng-wip](https://github.com/h1neolzr7f/fuli-yingmeng-wip)（MaleCNS-600b 果蝇连接组打东方弹幕仿真，600 神经元闭环 **2,343 FPS**、独立 Pillow POV 渲染器、`FOCUS` 评估与性能门控 CMA）· [sakurayo-zombietide](https://github.com/h1neolzr7f/sakurayo-zombietide)（v4.4.6 离线 Roguelite 射击，5 道离线 QA 门禁 + 零 Playwright Node VM 单测）· [hakoniwa-requiem-mv](https://github.com/h1neolzr7f/hakoniwa-requiem-mv)（箱庭的镇魂曲 AI MV 制作工程，含 49 镜头 / 42 行逐字歌词一致性校验 CLI）
- **公开资料与刷题应用**：[guokao-real-exams-2022-2026](https://github.com/h1neolzr7f/guokao-real-exams-2022-2026)（2022–2026 国考 15 卷 1,974 题行测 + 15 套申论汇编 + 零依赖核验/检索 CLI）· [guokao-exam-bank](https://github.com/h1neolzr7f/guokao-exam-bank)（1,197 题去重题库 + 零依赖离线单页 Web 刷题器/错题本导出 + CLI）
- **课程工程与作品集**：[smart-site-safety](https://github.com/h1neolzr7f/smart-site-safety)（解耦零 Torch `safety_engine/` 规则引擎 **13,267 poses/s** + SQLite WAL 告警库 + YOLO 标注审计 CLI + Docker）· [campus-sport](https://github.com/h1neolzr7f/campus-sport)（Spring Boot + Vue 3 + 全栈 MySQL 8 Compose + 文件上传安全加固 10 单测 + V1–V4 迁移 + **278 个** REST 接口清单）· [student-manager](https://github.com/h1neolzr7f/student-manager)（Java Swing JTable + 实时搜索 + `--local` 零库 CSV + `--cli` + MySQL 8 Docker + 18 项单测）· [dev-portfolio](https://github.com/h1neolzr7f/dev-portfolio)（作品集总索引，含 STM32 智能鱼缸主机端数字孪生与单测）

完整活跃主线、42 篇形式化数学与已归档历史仓库关系见 [仓库地图](docs/repositories.md)。

### 技术栈

[![Tech stack](https://skillicons.dev/icons?i=py,go,js,ts,java,c,bash,fastapi,react,vue,spring,androidstudio,sqlite,mysql,cloudflare,docker,linux,git&perline=18)](https://skillicons.dev)

---

<sub>欢迎在对应活跃主线仓库提 Issue 交流。涉及第三方平台的工具均为非官方项目。</sub>
