### 你好，我是 h1neolzr7f（litangking） 👋

**全栈 / AI 应用开发 · Lean 4 形式化数学笔记**：平时主要做本地优先的 AI 工具与 Linux 服务部署，业余和「理塘学术俱乐部」几位朋友一起用 Lean 4 整理一些公开数学问题的形式化证明与复核脚本。
<br><sub>Full-stack & applied-AI developer — building local-first tools, and writing Lean 4 formalization notes with Litang Academic Club.</sub>

- **方向**：AI 应用落地（图像生成 / OCR / CV / 多设备 Agent 编排）、Linux 服务轻量化、Lean 4 形式化数学笔记
- **常用**：Python · Lean 4 · Go · JavaScript / TypeScript · Java · Shell · FastAPI · React · Vue · Spring Boot · SQLite / MySQL · Cloudflare Workers
- **习惯**：每个项目都尽量配使用文档、发布包与校验、自动化测试，并把测过和没测过的情况写清楚
- **学术标识**：ORCID [0009-0004-8721-354X](https://orcid.org/0009-0004-8721-354X) · Zenodo 合集 [litang-academic-club](https://zenodo.org/communities/litang-academic-club/) · 索引站 [h1neolzr7f.github.io/litang-academic-club](https://h1neolzr7f.github.io/litang-academic-club/)

---

### 代表项目

| 项目 | 解决的问题 | 技术 | 结果 |
| --- | --- | --- | --- |
| **[dsh-edge-orchestrator](https://github.com/h1neolzr7f/dsh-edge-orchestrator)** | 跨手机、PC 与服务器的 AI Agent 难以稳定协同与续传产物 | Go · Dart / Flutter · Node.js · Docker | V1 运行时与 3 节点 TLS Docker 编排：动态配对、可续传产物、协议 Schema 校验（38 defs）、实测 10-node DAG **34.3k ops/s** & TLS p50 **0.65ms** |
| **[grokbot-lite](https://github.com/h1neolzr7f/grokbot-lite)** | 官方 Grok Bot 远程执行程序在**无图形界面的 Linux 服务器**上无法运行 | Bash · systemd · Electron fuses | 后台内存约 **190 MB**（桌面版约 740 MB），1–2 GB VPS 可用；一键安装/体检/还原；**69 个** Bats 测试（含 16 MiB 单字节翻转还原压测）与可复现基准 |
| **[apk-reverse](https://github.com/h1neolzr7f/apk-reverse)** | Android APK 逆向分析与脚本工具缺乏统一契约与自动化检查 | Python · Frida · ADB | 统一 18 脚本 CLI 契约，内置路径/脱敏/路由 4 大门禁与 **809 项**自动化测试（**0 xfail / 0 failed**） |
| **[GalleryEdge 边缘图阁](https://github.com/h1neolzr7f/GalleryEdge)** | 个人维护图库时，部署、入库、备份、回滚门槛高 | Python · TypeScript · SQLite / Turso · Cloudflare Workers · Docker | 图形化运维面板 + 合规边界；**211 项** pytest 全绿；实测 FTS5+BM25 检索 **1,608 QPS**（p50 0.573ms）、入库 **9,703/s**，附[在线预览](https://galleryedge-staging.nai-index.workers.dev) |
| **[Manga-NAI-GPT](https://github.com/h1neolzr7f/Manga-NAI-GPT)** | 从一段故事到成品漫画要分镜、作画、嵌字多道工序 | JavaScript · OCR · SAM2 · LaMa · Docker | 故事自动分镜、出图、嵌字成整章（v1.6+）；实测 CJK 禁则换行 **271k ops/s**、3 气泡避脸排布 **0.42ms/页**，配 CI 与容器化配置 |
| **[Nai 学长工作室](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Upgrade)** | AI 绘图素材、提示词和批量任务分散，难以管理 | FastAPI · React · TypeScript · Docker | 本地图库检索、参数快照、批量任务与后处理一体工作台；**v1.5** 一键包 + 跨平台 Docker；实测标签规范化 **4.02M/s**、草稿读取 **19k/s** |
| **[dingzhen-notebook 错题本](https://github.com/h1neolzr7f/dingzhen-notebook)** | 刷题截图堆积，整理错题耗时 | Python · PySide6 · PaddleOCR · SQLite · Android | 采集、OCR、校对、复习、组卷全流程（官方字段不可覆盖不变式）；实测 2,000 题校验 **37.4k/s**、答案解析 **772k/s** |
| **[smart-site-safety](https://github.com/h1neolzr7f/smart-site-safety)** | 工地安全巡检依赖人工，规则逻辑与 UI 紧耦合 | Python · YOLO · OpenCV · Streamlit · Docker | 解耦零 Torch 依赖 `safety_engine/` 规则引擎（**13,267 poses/s**），内置 YOLO 标注审计 CLI、pytest 与容器部署 |

### 形式化数学笔记（Lean 4）

和「[理塘学术俱乐部](https://github.com/h1neolzr7f/litang-academic-club)」几位朋友一起，业余尝试把 MathOverflow 与 OEIS 中部分公开或尚未形式化的问题整理成 **Lean 4 + Mathlib** 证明或反例（无 `sorry` / 自定义 `axiom` / `native_decide`），并附纯 Python 标准库复核脚本与文字说明归档在 Zenodo。目前共整理 37 篇预印本（尚未经过传统期刊同行评审，欢迎提 Issue 交流指正），完整目录与 BibTeX 见 **[在线索引页](https://h1neolzr7f.github.io/litang-academic-club/)**。

部分代表条目：

| 题号 | 类型 | 内容简述 | Zenodo DOI | 仓库 |
| :--- | :-: | :--- | :--- | :--- |
| `mo-514640` | 证明 | 确定四维六进制汉明图 $H(4,6)$ 的精确度量维数为 10 | [10.5281/zenodo.24770116](https://zenodo.org/records/24770116) | [hamming-h46-metric-dimension](https://github.com/h1neolzr7f/hamming-h46-metric-dimension) |
| `oeis-a035319` | 证明 | 迭代 Chapuy 双射证明单顶点单面有向地图计数公式 $(4n-1)!!/(2n+1)$ | [10.5281/zenodo.24771374](https://zenodo.org/records/24771374) | [one-face-orientable-maps-harer-zagier](https://github.com/h1neolzr7f/one-face-orientable-maps-harer-zagier) |
| `mo-375886` | 证明 | $1/\zeta(s)$ 的 Aitken 型有限差分序列收敛性与实部 $1/2$ 证明 | [10.5281/zenodo.24770165](https://zenodo.org/records/24770165) | [riemann-zeta-aitken-limit](https://github.com/h1neolzr7f/riemann-zeta-aitken-limit) |
| `mo-110769` | 证明 | 排列型一致性哈希（平衡桶排列）负载偏差与有限桶障碍 | [10.5281/zenodo.24770129](https://zenodo.org/records/24770129) | [balanced-bucket-permutations](https://github.com/h1neolzr7f/balanced-bucket-permutations) |
| `mo-474314` | 反例 | 构造 48 顶点、最小度 7、色数为 6 的直线 1-平面图反例 | [10.5281/zenodo.24770135](https://zenodo.org/records/24770135) | [five-colorable-1-planar-graphs](https://github.com/h1neolzr7f/five-colorable-1-planar-graphs) |
| `mo-430056` | 证明 | 2-球面开圆盘并补集的初等 Jordan 曲线分离准则 | [10.5281/zenodo.24770666](https://zenodo.org/records/24770666) | [sphere-disk-complement-jordan](https://github.com/h1neolzr7f/sphere-disk-complement-jordan) |

### 其他项目

- **AI 与创作工具**：[yizi](https://github.com/h1neolzr7f/yizi)（漫画对白识别与中文回填，**68 项** pytest、832×1216 整页管线 **314 ms/页**）· [litang-baibaoxiang](https://github.com/h1neolzr7f/litang-baibaoxiang)（本地超分、打码与跨平台无头 PNG 元数据清理 CLI，**513.5 MiB/s** / 43 项单测）· [manga-nai-editor](https://github.com/h1neolzr7f/manga-nai-editor)（Manga-NAI-GPT 实验线）· [astrbot-plugin-nai5-mutsumi](https://github.com/h1neolzr7f/astrbot-plugin-nai5-mutsumi)（QQ 机器人 AstrBot 出图插件，**33 项**含并发配额单测）· [NaiXueZhang-Phone](https://github.com/h1neolzr7f/NaiXueZhang-Phone)（Android 客户端）
- **游戏、多媒体与实验**：[sakurayo-zombietide](https://github.com/h1neolzr7f/sakurayo-zombietide)（离线 Roguelite 射击，HTML5 Canvas + Android，5 道离线 QA 门禁 + 零 Playwright Node VM 单测）· [hakoniwa-requiem-mv](https://github.com/h1neolzr7f/hakoniwa-requiem-mv)（箱庭的镇魂曲 AI MV 制作工程，含 49 镜头/42 行逐字歌词一致性校验 CLI）· [fuli-yingmeng-wip](https://github.com/h1neolzr7f/fuli-yingmeng-wip)（果蝇连接组打东方弹幕仿真，600 神经元闭环 **2,343 FPS**、内置 POV 渲染器、`FOCUS` 评估与性能门控 CMA 调度）
- **工具链与配置**：[dsh-go-custom](https://github.com/h1neolzr7f/dsh-go-custom)（DSH Go 定制打包与跨版本无损迁移套件，6 项管道单测）· [dsh-optimized-config](https://github.com/h1neolzr7f/dsh-optimized-config)（DSH 优化配置包，5 项 Bats 沙盒集成测试）
- **公开资料与刷题应用**：[guokao-real-exams-2022-2026](https://github.com/h1neolzr7f/guokao-real-exams-2022-2026)（2022–2026 国考 15 卷行测 + 15 套申论汇编，内置零依赖检索/核验 CLI）· [guokao-exam-bank](https://github.com/h1neolzr7f/guokao-exam-bank)（1,197 题去重题库 + 零依赖离线单页 Web 刷题器/错题本导出 + CLI）
- **课程工程**：[campus-sport](https://github.com/h1neolzr7f/campus-sport)（Spring Boot + Vue 3 体育馆预约，全栈 MySQL 8 Compose、文件上传/下载安全加固与 10 项安全单测、V1–V4 迁移与 **278 个** REST 接口清单）· [student-manager](https://github.com/h1neolzr7f/student-manager)（Java Swing JTable + 实时搜索 + `--local` 零库 CSV 持久化 + `--cli` 与 18 项单测）· [dev-portfolio](https://github.com/h1neolzr7f/dev-portfolio)（作品集索引，含 STM32 智能鱼缸主机端数字孪生与单测）

完整仓库关系与版本线见 [仓库地图](docs/repositories.md)。

### 技术栈

[![Tech stack](https://skillicons.dev/icons?i=py,go,js,ts,java,c,bash,fastapi,react,vue,spring,androidstudio,sqlite,mysql,cloudflare,linux,git&perline=17)](https://skillicons.dev)

---

<sub>欢迎在对应仓库提 Issue 交流。涉及第三方平台的工具均为非官方项目。</sub>
