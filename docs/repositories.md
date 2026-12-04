# 公开仓库地图（Repository Map）

这里按用途与维护状态整理全部公开仓库。历史版本线、旧交接仓与纯上游收藏 Fork 均已统一标记为 `Archived`，避免与当前活跃主线混淆。

---

## 一、形式化数学与数学物理（Lean 4 + Mathlib · 43 篇）

所有 43 篇「一题一仓 / 一专题一仓」的 Lean 4 源码、预印本 PDF 与 Zenodo DOI 统一由总索引仓收口，此处按体系分层列出总入口与 6 篇双内核 + 公网 CI 旗舰：

| 仓库 | 体系 / 版本 | 说明 |
| --- | :-: | --- |
| [litang-academic-club](https://github.com/h1neolzr7f/litang-academic-club) | **总站（43 篇）** | 43 篇 Lean 4 形式化数学成果总目录、[GitHub Pages 在线检索页](https://h1neolzr7f.github.io/litang-academic-club/)、`llms.txt`、`papers.json` 与全量 CI（Zenodo 43/43） |
| [sharp-ball-l1-cotype-lean](https://github.com/h1neolzr7f/sharp-ball-l1-cotype-lean) | Tier 0 双内核+CI | `v1.1.0` 9/9 纯 Mathlib：$\varphi_2$ 零正则性精确最优与唯一性（$K=8$）、Ball 扩张改进上界（$2\sqrt{2},\, 8\sqrt{2}/\pi$）、6× 锚点回收连续 $L_1$ Markov cotype 2（$C^2\le 32 / 52$，6,601L） |
| [quantum-mass-gap-locality-lean](https://github.com/h1neolzr7f/quantum-mass-gap-locality-lean) | Tier 0 双内核+CI | 5/5 无条件纯 Mathlib：任意图 Lieb–Robinson、无围道实高斯 Hastings 指数聚类、LSM、Affleck–Lieb、周期 AKLT 唯一性与指数聚类（7,370L） |
| [haldane-aklt-spectral-gap-lean](https://github.com/h1neolzr7f/haldane-aklt-spectral-gap-lean) | Tier 0 双内核+CI | 无条件周期自旋-1 AKLT 一致谱间隙（≥1/6）、Knabe $m=3$、有限维 Trotter 空间转移正定性与 11.9× 锐化 Haldane 自举（5,624L） |
| [hilbert-l1-lipschitz-extension-lean](https://github.com/h1neolzr7f/hilbert-l1-lipschitz-extension-lean) | Tier 0 双内核+CI | Ball (1992) Hilbert→$\ell_1/L_1$ 扩张显式上界 $9\sqrt{2}, 18$ 与任意测度空间连续 $L_1(\Omega,\mu)$ 非可逆 Markov cotype 2（4,050L） |
| [lang-plaut-doubling-hilbert-lean](https://github.com/h1neolzr7f/lang-plaut-doubling-hilbert-lean) | Tier 0 双内核+CI | 无微分 Lang–Plaut (2001) 反例：30.9× 锐化倍增常数 2,484 与无穷维实 Hilbert 空间紧致反例（3,853L） |
| [l1-markov-cotype-two-lean](https://github.com/h1neolzr7f/l1-markov-cotype-two-lean) | Tier 0 双内核+CI | $\ell_1$ 度量 Markov cotype 2（35.7% 锐化 $C^2=1944/3888$，任意指标集与非可逆平稳链，4,768L） |
| 其余 37 篇 OMA 基准独立仓 | Tier 1–3 CI | 全部收录于 [litang-academic-club](https://h1neolzr7f.github.io/litang-academic-club/)，37/37 仓运行公网 Lean 4.33.1 内核 CI 与 `DEVIATIONS.md` 审计 |
| [open-math-agents](https://github.com/h1neolzr7f/open-math-agents) | 上游 PR Fork | 保持活跃以支撑提交至 `lefttosolve2/open-math-agents` 的公开 PR 溯源 |

---

## 二、当前活跃原创算法、系统与工程主线

| 项目 | 入口 | 仓库分工与最新状态 |
| --- | --- | --- |
| GeoVec-Math-Flow (CPVF) | [源码与 16 条 Lean 4 定理](https://github.com/h1neolzr7f/geovec-math-flow) · [在线 WebGL2 实验室](https://h1neolzr7f.github.io/geovec-math-flow/) | 原生矢量空间建模与生成（Cauchy–Poisson 势能 / Varifold SRVF / 零自交曲线缩短流 / 离散 Hodge 分层），在线 60fps 无限缩放 WebGL2 交互实验室 + PyTorch & 16 条 Lean 4.34.1 定理双轨全绿 CI |
| Verified C99 Kernels | [源码与 34 条 Lean 4 定理](https://github.com/h1neolzr7f/verified-c99-kernels) | 零依赖验证 C99 微算子库（纯核心 Lean 4.36.0 零 Mathlib 34 定理 + AST→C99 字节级生成校验 + ASan/UBSan + 614k 差分测试 + 2.7×–289× 实测加速） |
| Linux Headless Guardian | [源码与零依赖自愈套件](https://github.com/h1neolzr7f/linux-headless-guardian) | 无头 Linux 24/7 高可用自愈工具包：双端口零信任反向隧道 SSRF 守门桥 + 纯 stdlib asyncio 代理自愈反应器 + IFB 对称 CAKE SQM / DSCP EF QoS + zstd zram & OOM 免疫（全绿 CI + ShellCheck） |
| grokbot-lite | [源码与 v0.4.0 发布](https://github.com/h1neolzr7f/grokbot-lite) | 无头 Linux Grok Bot：零 Electron 纯 Node 抽取（6.1–7.4 MB，-98.6% 磁盘）+ ~104 MB cgroup 抗长跑调优 + 78 项 Bats 测试 |
| DSH Edge Orchestrator | [源码与基准](https://github.com/h1neolzr7f/dsh-edge-orchestrator) | 跨设备 Agent 编排系统（Go / Flutter / Cordis），3 节点 TLS Docker 编排、38 defs Schema 校验、10-node DAG 34.3k ops/s |
| 边缘图阁 GalleryEdge | [源码与 v1.0.0](https://github.com/h1neolzr7f/GalleryEdge) | 作品索引 + 图形化运维面板（SQLite/Turso/CF Workers/Docker），211 pytest 全绿、FTS5 1,608 QPS |
| Manga-NAI-GPT | [当前主线 v1.6.12](https://github.com/h1neolzr7f/Manga-NAI-GPT) | 一个故事变成漫画：自动分镜、出图、嵌字、换角色、分层，CJK 禁则换行 271k ops/s、Docker & CI |
| manga-nai-editor | [实验线](https://github.com/h1neolzr7f/manga-nai-editor) | NAI V5 整页直出、原生中文气泡、分格局部重绘等前沿实验；正式发布以 `Manga-NAI-GPT` 为准 |
| Nai学长工作室 | [当前主线 v1.5.2](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Upgrade) | 本地 NovelAI 图库与批量任务工作台（FastAPI/React/Docker）；Android 独立端见 [NaiXueZhang-Phone](https://github.com/h1neolzr7f/NaiXueZhang-Phone) |
| DSH Optimized Config | [v2.0.0 便携整包](https://github.com/h1neolzr7f/dsh-optimized-config) | DeepSeek Harness 零依赖全栈便携整包（内置 Node v24 + DSH + 6 插件 + 离线 MCP + 5 项 Bats 沙盒测试） |
| DSH Go Custom | [定制打包与迁移](https://github.com/h1neolzr7f/dsh-go-custom) | DSH Go 定制构建工具链、预编译 APK（`v1.6.1-jiaren.3`）与跨版本无损用户数据迁移套件 |
| 丁真笔记本 | [源码与 v1.3.4](https://github.com/h1neolzr7f/dingzhen-notebook) | 桌面 / Android 本地错题本（采集、PaddleOCR、人工校对、组卷，官方字段不可覆盖不变式） |
| 理塘百宝箱 | [源码与 v2.4.4](https://github.com/h1neolzr7f/litang-baibaoxiang) | 本地超分、自动打码与跨平台无头 PNG 元数据清理 CLI（513.5 MiB/s，43 项单测） |
| yizi | [源码与 v1.0.0](https://github.com/h1neolzr7f/yizi) | 已有漫画页面的本机中文编剧/对白回填工作台（832×1216 整页管线 314 ms/页，68 pytest） |
| 樱夜·尸潮 | [玩家仓 v4.4.6](https://github.com/h1neolzr7f/sakurayo-zombietide) | 离线 Roguelite 射击游戏（HTML5 / Android），5 道离线 QA 门禁 + 零 Playwright Node VM 单测 |
| 傅丽蝇梦 | [研究与仿真](https://github.com/h1neolzr7f/fuli-yingmeng-wip) | MaleCNS-600b 果蝇连接组打东方弹幕仿真（2,343 FPS）、独立 Pillow POV 渲染器、`FOCUS` 与性能门控 CMA |
| 箱庭的镇魂曲 MV | [制作工程](https://github.com/h1neolzr7f/hakoniwa-requiem-mv) | Vocaloid 叙事绘本风 AI MV 工程（Remotion 合成 + 49 镜头/42 行逐字歌词一致性校验 CLI） |
| 国考真题与题库 | [真题汇编](https://github.com/h1neolzr7f/guokao-real-exams-2022-2026) · [分类题库](https://github.com/h1neolzr7f/guokao-exam-bank) | 2022–2026 15 卷行测 + 15 套申论汇编、1,197 去重题库 + 零依赖离线单页 Web 刷题器/错题本导出 + CLI |
| astrbot-plugin-nai5-mutsumi | [源码](https://github.com/h1neolzr7f/astrbot-plugin-nai5-mutsumi) | AstrBot 插件：NAI5 出图/反推/漫画分格反推 + SQLite 并发配额（33 项 pytest 全绿） |
| 智慧工地识别 | [源码](https://github.com/h1neolzr7f/smart-site-safety) | 解耦 `safety_engine/` 规则引擎（13.2k poses/s）+ SQLite WAL 告警库 + YOLO 标注审计 CLI + Docker |
| 体育馆预约 | [源码](https://github.com/h1neolzr7f/campus-sport) | Spring Boot + Vue 3 + 全栈 MySQL 8 Compose + 文件上传安全加固（10 单测）+ V1–V4 迁移 + 278 API 清单 |
| 学生管理 | [源码](https://github.com/h1neolzr7f/student-manager) | Java Swing JTable + 实时搜索 + `--local` 零库 CSV + `--cli` 模式 + MySQL 8 Docker + 18 项单测 |

---

## 三、社区接力维护的第三方开源镜像

以下项目原作者为第三方社区成员，因历史仓下架/迁移且已有外部用户收藏与 Fork，本账号保持同步上游并持续做兼容/工程补丁维护，**不列作个人原创代表作**：

| 仓库 | 上游出处与维护说明 |
| --- | --- |
| [apk-reverse](https://github.com/h1neolzr7f/apk-reverse) | 原作 `newliver666/apk-reverse`（现上游主仓 [`codeberg.org/reverse-skill-lab/apk-reverse`](https://codeberg.org/reverse-skill-lab/apk-reverse)，作者 `inliver233` / `dabao1955`）；本仓保持同步上游最新提交（含 Claude Code / Codex 插件与 IL2CPP/Unity 扩展）并叠加统一 CLI 契约增强补丁 |

---

## 四、已归档（Archived · 历史线与只读保留）

| 仓库 | 归档原因 / 迁移入口 |
| --- | --- |
| [NaiXueZhang-Studio](https://github.com/h1neolzr7f/NaiXueZhang-Studio) | v1.4 历史保留线；当前主线为 [NaiXueZhang-Studio-Upgrade](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Upgrade) |
| [NaiXueZhang-Studio-Dev](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Dev) | 历史开发快照；迁移至 [NaiXueZhang-Studio-Upgrade](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Upgrade) |
| [pixiv-nai-gallery-public](https://github.com/h1neolzr7f/pixiv-nai-gallery-public) | 早期公开快照；迁移至 [NaiXueZhang-Studio-Upgrade](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Upgrade) |
| [NaiXueZhang-Phone-APK](https://github.com/h1neolzr7f/NaiXueZhang-Phone-APK) | 临时 APK 下载说明占位仓；源码见 [NaiXueZhang-Phone](https://github.com/h1neolzr7f/NaiXueZhang-Phone) |
| [Manga-Editor-Desu-NAI](https://github.com/h1neolzr7f/Manga-Editor-Desu-NAI) | 历史 NovelAI 改版线；当前主线为 [Manga-NAI-GPT](https://github.com/h1neolzr7f/Manga-NAI-GPT) |
| [sakurayo-v46-handoff](https://github.com/h1neolzr7f/sakurayo-v46-handoff) | 樱夜·尸潮 v4.6 旧开发交接仓；玩家版见 [sakurayo-zombietide](https://github.com/h1neolzr7f/sakurayo-zombietide) |
| 7 个上游只读收藏 Fork | `ARTEX` · `Novelai-harness` · `shuixian-prompts` · `HAST-SEC` · `BH-LOCRENASCI-ACT-EDIT` · `BH2017-LOCRENASCI` · `BH-NX-Ferculum`（均无个人提交，仅作只读归档保留） |

---

## 五、索引仓库

- [litang-academic-club](https://github.com/h1neolzr7f/litang-academic-club) — 43 篇 Lean 4 形式化数学成果总站与 Zenodo 合集。
- [dev-portfolio](https://github.com/h1neolzr7f/dev-portfolio) — 公开代表项目与课程工程索引（含 STM32 智能鱼缸）。
- [h1neolzr7f](https://github.com/h1neolzr7f/h1neolzr7f) — GitHub 个人主页仓库。

> 私有开发底稿、实验草稿与内部服务不列入公开作品集。反馈问题请提交至对应活跃主线仓库，并确保移除个人账号、令牌与本机路径。
