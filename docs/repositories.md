# 公开仓库地图（Repository Map）

这里按用途与维护状态整理全部公开仓库。历史版本线、旧交接仓与纯上游收藏 Fork 均已统一标记为 `Archived`，避免与当前活跃主线混淆。

---

## 一、当前活跃系统工程、AI 工具链与原创项目主线

| 项目 | 入口 | 仓库分工与最新状态 |
| --- | --- | --- |
| Linux Headless Guardian | [源码与零依赖自愈套件](https://github.com/h1neolzr7f/linux-headless-guardian) | 无头 Linux 24/7 高可用自愈工具包：双端口零信任反向隧道 SSRF 守门桥 + 纯 stdlib `asyncio` 代理自愈反应器 + IFB 对称 CAKE SQM / DSCP EF QoS + zstd zram & OOM 免疫（全绿 CI + ShellCheck） |
| Lean Harness Audit | [源码](https://github.com/h1neolzr7f/lean-harness-audit) · [遥测看板](https://h1neolzr7f.github.io/lean-harness-audit/) | 自研闭源多 Agent Lean 4 求解 Harness 的**开源防作弊审计层**：0ms 嵌套注释预检 CLI、`/proc/meminfo` OOM 守护、`#print axioms` 校验与 12 项工程复盘 |
| GeoVec-Math-Flow (CPVF-v6) | [源码](https://github.com/h1neolzr7f/geovec-math-flow) · [在线三语矢量工坊](https://h1neolzr7f.github.io/geovec-math-flow/) | 水密平滑单元 + 5-Stop 渐变 + 余维-1 独立墨线矢量化与解析 Cauchy–Poisson 引擎；在线工坊支持 4 位 AI 娘 4K 卷帘放大、提线稿、局部换色、传图本地矢量化与 SVG 导出，附 16 条 Lean 4 辅助核验 |
| Verified C99 Kernels | [源码与 34 条核验](https://github.com/h1neolzr7f/verified-c99-kernels) | 零依赖验证 C99 微算子库（纯核心 Lean 4.36.0 零 Mathlib 34 条等价性核验 + AST→C99 字节级生成校验 + ASan/UBSan + 614k 差分测试） |
| DSH Edge Orchestrator | [源码与基准](https://github.com/h1neolzr7f/dsh-edge-orchestrator) | 跨设备 Agent 编排系统（Go / Flutter / Cordis），3 节点 TLS Docker 编排、38 defs Schema 校验、10-node DAG 34.3k ops/s |
| grokbot-lite | [源码与 v0.4.0 发布](https://github.com/h1neolzr7f/grokbot-lite) | 无头 Linux Grok Bot：零 Electron 纯 Node 抽取（6.1–7.4 MB，-98.6% 磁盘）+ ~104 MB cgroup 抗长跑调优 + 78 项 Bats 测试 |
| 边缘图阁 GalleryEdge | [源码与 v1.0.0](https://github.com/h1neolzr7f/GalleryEdge) | 作品索引 + 图形化运维面板（SQLite/Turso/CF Workers/Docker），211 pytest 全绿、FTS5 1,608 QPS |
| Manga-NAI-GPT | [当前主线 v1.6.12](https://github.com/h1neolzr7f/Manga-NAI-GPT) | 基于 `Manga Editor Desu` 下游拓展：故事分镜、出图、嵌字、换角色、分层，CJK 禁则换行 271k ops/s、Docker & CI |
| manga-nai-editor | [实验线](https://github.com/h1neolzr7f/manga-nai-editor) | NAI V5 整页直出、原生中文气泡、分格局部重绘实验；正式发布以 `Manga-NAI-GPT` 为准 |
| Nai学长工作室 | [当前主线 v1.5.2](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Upgrade) | 本地 NovelAI 图库与批量任务工作台（FastAPI/React/Docker）；Android 独立端见 [NaiXueZhang-Phone](https://github.com/h1neolzr7f/NaiXueZhang-Phone) |
| DSH Optimized Config | [v2.0.0 便携整包](https://github.com/h1neolzr7f/dsh-optimized-config) | DeepSeek Harness 零依赖全栈便携整包（内置 Node v24 + DSH + 6 插件 + 离线 MCP + 5 项 Bats 沙盒测试） |
| DSH Go Custom | [定制打包与迁移](https://github.com/h1neolzr7f/dsh-go-custom) | DSH Go 定制构建工具链、预编译 APK（`v1.6.1-jiaren.3`）与跨版本无损用户数据迁移套件 |
| 丁真笔记本 | [源码与 v1.3.4](https://github.com/h1neolzr7f/dingzhen-notebook) | 桌面 / Android 本地错题本（采集、PaddleOCR、人工校对、组卷，官方字段不可覆盖不变式） |
| 理塘百宝箱 | [源码与 v2.4.4](https://github.com/h1neolzr7f/litang-baibaoxiang) | 本地超分、自动打码与跨平台无头 PNG 元数据清理 CLI（513.5 MiB/s，43 项单测） |
| yizi | [源码与 v1.0.0](https://github.com/h1neolzr7f/yizi) | 已有漫画页面的本机中文编剧/对白回填工作台（832×1216 整页管线 314 ms/页，68 pytest） |
| 樱夜·尸潮 | [玩家仓 v4.4.6](https://github.com/h1neolzr7f/sakurayo-zombietide) | 离线 Roguelite 射击游戏（HTML5 / Android），5 道离线 QA 门禁 + 零 Playwright Node VM 单测 |
| 傅丽蝇梦 | [研究与仿真](https://github.com/h1neolzr7f/fuli-yingmeng-wip) | MaleCNS-600b 果蝇连接组打东方弹幕仿真（2,343 FPS）、独立 Pillow POV 渲染器、`FOCUS` 与性能门控 CMA |
| 箱庭的镇魂曲 MV | [制作工程](https://github.com/h1neolzr7f/hakoniwa-requiem-mv) | Vocaloid 叙事绘本风 AI MV 工程（Remotion 合成 + 49 镜头/42 行逐字歌词一致性校验 CLI） |
| Qwen4 PostTrain Suite | [源码与评测套件](https://github.com/h1neolzr7f/Qwen4-35B-A3B-PostTrain-Suite) · [HuggingFace](https://huggingface.co/master-is-six) | 消费级显卡 Qwen4/Qwen3.5 MoE GGUF 量化分级、Engram/PLE CPU Offload 与 94 任务 Visual/ComputerUse 评测套件（HF 累计 98k+ 下载） |
| VeriC-Systems + VeriRoute-SQ8 | [引擎 v1.5.3](https://github.com/h1neolzr7f/veric-systems) · [预印本 v1.0.3](https://github.com/h1neolzr7f/veriroute-sq8-dynamic-ann) · [Scholar 页](https://h1neolzr7f.github.io/litang-academic-club/systems/veriroute-sq8-dynamic-ann/) · [DOI](https://doi.org/10.5281/zenodo.24999009) | 零依赖单头文件 C99+AVX2/BMI2 动态图向量检索引擎（28 条纯核心 Lean 4.36 定理、静默只读无锁 8T TSan、SIFT-1M 50% 删除零重建、768D BGE & 12× 离群 Pareto；配 [HF Space](https://huggingface.co/spaces/master-is-six/verified-ai-systems-lab)） |
| SpecTr-GBV Refutation & ZeroSort | [源码与预印本 v1.0.3](https://github.com/h1neolzr7f/spectr-gbv-erratum-zerosort) · [Scholar 页](https://h1neolzr7f.github.io/litang-academic-club/systems/spectr-gbv-erratum-zerosort/) · [DOI](https://doi.org/10.5281/zenodo.24999008) | 纯核心 Lean 4.36（14 条定理）可执行解释器反驳 SpecTr-GBV (`arXiv:2604.25925v1`, `2/9` 可达 Eq. (4) `0/0` 奇点) + 1.73×–1.84× T4 同等工作量 CUDA ZeroSync 验证器（配 [HF Space](https://huggingface.co/spaces/master-is-six/verified-ai-systems-lab)） |
| FlowTurbo / SafeFlow | [源码](https://github.com/h1neolzr7f/flowturbo-safeflow) | 扩散模型无训练采样加速与安全采样 ComfyUI 节点实验 |
| astrbot-plugin-nai5-mutsumi | [源码](https://github.com/h1neolzr7f/astrbot-plugin-nai5-mutsumi) | AstrBot 插件：NAI5 出图/反推/漫画分格反推 + SQLite 并发配额（33 项 pytest 全绿） |
| 智慧工地识别 | [源码](https://github.com/h1neolzr7f/smart-site-safety) | 解耦 `safety_engine/` 规则引擎（13.2k poses/s）+ SQLite WAL 告警库 + YOLO 标注审计 CLI + Docker |
| 体育馆预约 | [源码](https://github.com/h1neolzr7f/campus-sport) | Spring Boot + Vue 3 + 全栈 MySQL 8 Compose + 文件上传安全加固（10 单测）+ V1–V4 迁移 + 278 API 清单 |
| 学生管理 | [源码](https://github.com/h1neolzr7f/student-manager) | Java Swing JTable + 实时搜索 + `--local` 零库 CSV + `--cli` 模式 + MySQL 8 Docker + 18 项单测 |

---

## 二、AI 形式化验证 Harness 压测产出（Lean 4 + Mathlib · 43 篇，统一归入 Monorepo）

> 以下 43 篇项目均由本人自研闭源多 Agent Lean 4 Harness 协作生成，源码已统一合并至公开总仓 [`litang-academic-club/papers/`](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers) 以便集中维护与检索；作为自动化形式化验证流水线与反作弊审计（[`lean-harness-audit`](https://github.com/h1neolzr7f/lean-harness-audit)）的批量压测产出，仅主张通过 Lean 4 + Rust `nanoda_bin` 机械核验与公网 CI，未经传统数学期刊同行评审。

| 仓库 / 目录 | 验证方式 | 说明 |
| --- | :-: | --- |
| [litang-academic-club](https://github.com/h1neolzr7f/litang-academic-club) | **总仓与索引（43 篇）** | 43 篇 Lean 4 自动化产出单一总仓（`papers/`）、[GitHub Pages 检索页](https://h1neolzr7f.github.io/litang-academic-club/)、`llms.txt`、`papers.json` 与全量 CI |
| [papers/sharp-ball-l1-cotype-lean](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers/sharp-ball-l1-cotype-lean) | 双内核 + CI | `v1.1.0` 9 条纯 Mathlib 陈述：$\varphi_2$ 变分最优性、Ball 扩张上界与连续 $L_1$ Markov cotype 2（6,601L） |
| [papers/quantum-mass-gap-locality-lean](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers/quantum-mass-gap-locality-lean) | 双内核 + CI | 5 条纯 Mathlib 陈述：任意图 Lieb–Robinson、实高斯 Hastings 指数聚类、LSM / Affleck–Lieb、周期 AKLT 唯一性（7,370L） |
| [papers/haldane-aklt-spectral-gap-lean](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers/haldane-aklt-spectral-gap-lean) | 双内核 + CI | 周期自旋-1 AKLT 一致谱间隙（$\ge 1/6$）、Knabe $m=3$、有限维 Trotter 正定性与 Haldane 自举（5,624L） |
| [papers/hilbert-l1-lipschitz-extension-lean](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers/hilbert-l1-lipschitz-extension-lean) | 双内核 + CI | Ball (1992) Hilbert→$\ell_1/L_1$ 扩张显式上界与连续 $L_1(\Omega,\mu)$ 非可逆 Markov cotype 2（4,050L） |
| [papers/lang-plaut-doubling-hilbert-lean](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers/lang-plaut-doubling-hilbert-lean) | 双内核 + CI | 有限网格望远镜 Lang–Plaut (2001) 反例（2,484）与无穷维实 Hilbert 空间紧致反例（3,853L） |
| [papers/l1-markov-cotype-two-lean](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers/l1-markov-cotype-two-lean) | 双内核 + CI | $\ell_1$ 度量 Markov cotype 2（任意指标集与非可逆平稳链，4,768L） |
| 其余 37 篇 OMA 基准项目（[`papers/`](https://github.com/h1neolzr7f/litang-academic-club/tree/main/papers)） | Lean 4.33.1 CI | 针对 `lefttosolve2/open-math-agents` 冻结声明的 37 篇批量产出，全配公网 CI 与 `DEVIATIONS.md` |
| [open-math-agents](https://github.com/h1neolzr7f/open-math-agents) | 上游 PR Fork | 保持活跃以支撑提交至 `lefttosolve2/open-math-agents` 的公开 PR 溯源 |

---

## 三、社区接力维护的第三方开源镜像

以下项目原作者为第三方社区成员，因历史仓下架/迁移且已有外部用户收藏与 Fork，本账号保持同步上游并持续做兼容/工程补丁维护，**不列作个人原创代表作**：

| 仓库 | 上游出处与维护说明 |
| --- | --- |
| [apk-reverse](https://github.com/h1neolzr7f/apk-reverse) | 原作 `newliver666/apk-reverse`（现上游主仓 [`codeberg.org/reverse-skill-lab/apk-reverse`](https://codeberg.org/reverse-skill-lab/apk-reverse)，作者 `inliver233` / `dabao1955`）；本仓保持同步上游最新提交（含 Claude Code / Codex 插件与 IL2CPP/Unity 扩展）并叠加统一 CLI 契约增强补丁 |

---

## 四、上游只读收藏 Fork（保留未删）

- `ARTEX` · `Novelai-harness` · `shuixian-prompts` · `HAST-SEC` · `BH-LOCRENASCI-ACT-EDIT` · `BH2017-LOCRENASCI` · `BH-NX-Ferculum`（均无个人提交，仅作只读收藏保留；早期个人历史版本线已转为私密归档）

---

## 五、索引仓库

- [lean-harness-audit](https://github.com/h1neolzr7f/lean-harness-audit) — AI 形式化验证 Harness 开源审计层与遥测看板。
- [litang-academic-club](https://github.com/h1neolzr7f/litang-academic-club) — 43 篇 Lean 4 自动化产出单一归档总仓（`papers/`）与 Zenodo 合集。
- [dev-portfolio](https://github.com/h1neolzr7f/dev-portfolio) — 公开代表项目与课程工程索引（含 STM32 智能鱼缸）。
- [h1neolzr7f](https://github.com/h1neolzr7f/h1neolzr7f) — GitHub 个人主页仓库。
