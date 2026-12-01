### 你好，我是 h1neolzr7f 👋

**全栈 / AI 应用开发**：把 AI 能力做成普通人能直接用的本地工具，从后端、桌面与 Web 前端，到 Linux 部署和一键安装包。
<br><sub>Full-stack & applied-AI developer — I turn AI models into local-first tools that ship with one-click installers, tests and docs.</sub>

- **方向**：AI 应用落地（图像生成 / OCR / CV / 多设备 Agent 编排）、Linux 服务部署与轻量化、开发者与逆向工具
- **常用**：Python · Go · JavaScript / TypeScript · Java · Shell · FastAPI · React · Vue · Spring Boot · SQLite / MySQL · Cloudflare Workers
- **习惯**：每个项目都配使用文档、发布包与校验、自动化测试，并把测过和没测过的情况写清楚

---

### 代表项目

| 项目 | 解决的问题 | 技术 | 结果 |
| --- | --- | --- | --- |
| **[dsh-edge-orchestrator](https://github.com/h1neolzr7f/dsh-edge-orchestrator)** | 跨手机、PC 与服务器的 AI Agent 难以稳定协同与续传产物 | Go · Dart / Flutter · Node.js | V1 运行时与 DSH 接入包：动态配对审批、可续传产物、隔离补丁执行、8 个 Cordis 工具，配完整端到端验证与 CI |
| **[grokbot-lite](https://github.com/h1neolzr7f/grokbot-lite)** | 官方 Grok Bot 远程执行程序在**无图形界面的 Linux 服务器**上无法运行 | Bash · systemd · Electron fuses | 后台内存约 **190 MB**（桌面版约 740 MB），1–2 GB VPS 可用；`curl \| bash` 一键安装、体检与还原命令；**58 个** bats 测试 |
| **[Manga-NAI-GPT](https://github.com/h1neolzr7f/Manga-NAI-GPT)** | 从一段故事到成品漫画要分镜、作画、嵌字多道工序 | JavaScript · OCR · SAM2 · LaMa · 图像生成 API | 故事自动分镜、出图、嵌字成整章；OCR、去字、抠图在本机 CPU 运行；已迭代到 **v1.6**，配 CI 与 Windows 检查 |
| **[GalleryEdge 边缘图阁](https://github.com/h1neolzr7f/GalleryEdge)** | 个人维护图库时，部署、入库、备份、回滚门槛高 | Python · TypeScript · SQLite / Turso · Cloudflare Workers | 图形化运维面板，主要操作点按钮完成；内置合规边界（只收可再分发许可）；有 CI 与[在线预览](https://galleryedge-staging.nai-index.workers.dev) |
| **[Nai 学长工作室](https://github.com/h1neolzr7f/NaiXueZhang-Studio-Upgrade)** | AI 绘图素材、提示词和批量任务分散，难以管理 | FastAPI · React · TypeScript | 本地图库检索、参数快照、批量任务与后处理集成在一个界面；**v1.5** Windows 一键包，附 SHA-256 校验 |
| **[dingzhen-notebook 错题本](https://github.com/h1neolzr7f/dingzhen-notebook)** | 刷题截图堆积，整理错题耗时 | Python · PySide6 · PaddleOCR · SQLite · Android | 导入、OCR、人工校对、复习、组卷全流程，桌面端加 Android 采集端；带合成数据回归样例 |
| **[apk-reverse](https://github.com/h1neolzr7f/apk-reverse)** | Android APK 逆向分析与脚本工具缺乏统一契约与自动化检查 | Python · Frida · ADB | 模块化逆向工具与技能集，内置路径/脱敏/契约自检与 **778+** 项自动化测试 |
| **[smart-site-safety](https://github.com/h1neolzr7f/smart-site-safety)** | 工地安全巡检依赖人工 | YOLO · OpenCV · Streamlit | 安全帽检测加 17 个关键点姿态告警，支持批量推理与 CSV / Excel 导出 |

### 其他项目

- **AI 与创作工具**：[yizi](https://github.com/h1neolzr7f/yizi)（漫画对白识别与中文回填）· [litang-baibaoxiang](https://github.com/h1neolzr7f/litang-baibaoxiang)（本地超分、自动打码与元数据清理）· [manga-nai-editor](https://github.com/h1neolzr7f/manga-nai-editor)（Manga-NAI-GPT 实验线）· [astrbot-plugin-nai5-mutsumi](https://github.com/h1neolzr7f/astrbot-plugin-nai5-mutsumi)（QQ 机器人 AstrBot 出图插件）· [NaiXueZhang-Phone](https://github.com/h1neolzr7f/NaiXueZhang-Phone)（Android 客户端）
- **游戏、多媒体与实验**：[sakurayo-zombietide](https://github.com/h1neolzr7f/sakurayo-zombietide)（离线 Roguelite 射击，HTML5 Canvas，提供 Android 版）· [hakoniwa-requiem-mv](https://github.com/h1neolzr7f/hakoniwa-requiem-mv)（箱庭的镇魂曲 AI MV 制作工程）· [fuli-yingmeng-wip](https://github.com/h1neolzr7f/fuli-yingmeng-wip)（果蝇连接组打东方弹幕研究）
- **公开资料与题库**：[guokao-real-exams-2022-2026](https://github.com/h1neolzr7f/guokao-real-exams-2022-2026)（2022–2026 国考 15 卷行测 + 15 套申论汇编与核验报告）· [guokao-exam-bank](https://github.com/h1neolzr7f/guokao-exam-bank)（国考行测按题型 6 大模块去重题库）
- **课程工程**：[campus-sport](https://github.com/h1neolzr7f/campus-sport)（Spring Boot + Vue 3 体育馆预约）· [student-manager](https://github.com/h1neolzr7f/student-manager)（Java Swing + JDBC）· [dev-portfolio](https://github.com/h1neolzr7f/dev-portfolio)（作品集索引，含 STM32 智能鱼缸）

完整仓库关系与版本线见 [仓库地图](docs/repositories.md)。

### 技术栈

[![Tech stack](https://skillicons.dev/icons?i=py,go,js,ts,java,c,bash,fastapi,react,vue,spring,androidstudio,sqlite,mysql,cloudflare,linux,git&perline=17)](https://skillicons.dev)

---

<sub>欢迎在对应仓库提 Issue 交流。涉及第三方平台的工具均为非官方项目。</sub>
