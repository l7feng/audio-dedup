# Changelog

## Unreleased (2026-12-18)

- 仓库根目录收口：`build.ps1` 移入 `scripts/build.ps1`（内部 `.venv`、`src`、`build` 等路径改为以仓库根为基准），README / env.md / STRUCTURE.md / `scripts/run-gui.ps1` 的引用同步；新增 `Temp/`（仅 `.gitkeep`，`.gitignore` 以 `Temp/*` + `!Temp/.gitkeep` 忽略），STRUCTURE.md 登记 `Temp/` 行与根目录约定。

## 0.1.3 (2026-12-15)

- 运行数据根迁移：`D:/audiodedup/data` → `D:/Apps/audiodedup/data`（`gui/app.py::DEFAULT_WORKDIR`、`scripts/run-gui.ps1` 的 `-Workdir` 默认值同步改；`--workdir` / `-Workdir` 显式传参与环境变量覆盖机制不变）。旧目录当时只有空的 `data` 目录（0 文件 / 0 字节），已备份后删除，`D:/audiodedup` 不再存在。
- 版本 0.1.3（`VERSION`、`gui/app.py::APP_VERSION`），重打包 `audio-dedup-v0.1.3`。
## 0.1.2 (2026-12-15)


- 运行数据统一：GUI 默认 workdir 由 `D:/Ai-Files/Repos/audio-dedup/build/scan-20261109` 改为 `D:/Apps/audiodedup/data`（`gui/app.py::DEFAULT_WORKDIR`），`scripts/run-gui.ps1` 的 `-Workdir` 默认值同步；`--workdir` / `-Workdir` 显式传参仍然生效，CLI 的 `--workdir` 仍为必填。
- 版本 0.1.2（`VERSION`、`gui/app.py::APP_VERSION`），重新打包 `audio-dedup-v0.1.2`。
- 旧默认 workdir 目录（`D:/Ai-Files/Repos/audio-dedup/build/scan-20261109`）在本机不存在，无可迁移的旧索引/报告数据。

## Unreleased

- 流式边导出：`fingerprint.match()` 新增 `edge_sink(a, b, ber)`，每条 L3 相似边确认即落库，中断不丢已导出的边；`Store.append_l3_edge` 增量 upsert 保留更优 BER；`l3 --reset-edges` 才清空重建。
- 分组统一从既有边重建：新增 `core/export.py`，导出 `groups.json`（GUI 唯一数据源）与 `edges.csv`（可读边清单）；`report` 与 GUI 都不重算指纹。无直连边的传递成员 BER 留空显示「—」，不伪造数值。CLI 新增 `export` 子命令（只导出不重算）。
- PySide6 GUI（`src/audio_dedup/gui/`）：分组浏览（层／等级／搜索）、组内文件表与隔离勾选、最多 5 轨波形对比、内嵌试听＋系统播放器回退、报告与数据包导出、后台扫描／L3 实时日志、人类逐次确认后隔离与按批次恢复；深色主题，源库只读、无永久删除路径。
- GUI 交互第二轮（2026-11-11）：文件表每行独立 `▶` 试听（不再只播当前行）；分组列表改多选并加「全选／清空」，新增「批量隔离选中组」；左侧新增目录树，可按文件夹（含子目录）筛选分组并「在该目录下批量隔离」；隔离统一走单一确认弹窗，≥50 个文件时强制勾选「我已核对清单」才放行；搜索加 250ms 防抖；修筛选后选中行与文件面板不同步、`QLabel` 继承深色底造成的顶栏色块、`⬅` 字形缺字；应用图标（三层叠片＋声波，`assets/icon.png`／`icon.ico`）接入窗口与 exe。
- GUI 交互第三轮（2026-11-11，按人类「色彩花哨／字体丑／波形与文件不对齐」反馈）：视觉改「工业工作台」口径——去掉彩虹轨迹色与多色强调，收敛为深灰阶＋单一暖金（`#d9a441`），层级色改为灰阶递进且只有 L3 与「预计可释放」上色；正文字号 12→13px，数值／路径列改用 Consolas 等宽，粗体从满屏降到标题与数值。波形重构对齐 SFX Tools：真实峰值镜像包络填充（代替竖线森林）、轨道数＝组内文件数（不再截断 5 条，超出滚动）、每轨左侧独立标签（序号／文件名／时长，保留项金色竖条）、顶部时间刻度按总时长自适应秒或 `m:ss`、活跃轨高亮；新增双向联动——选文件行即高亮并滚到对应轨道，点／双击轨道即选中并试听对应文件。
- 工程：`pyproject.toml` 增加 `gui`／`dev` 可选依赖与 `audio-dedup-gui` 入口；`scripts/run-gui.ps1` 启动脚本；`build.ps1 package` 一键打包（含图标与 `assets` 数据文件）；`STRUCTURE.md` 与 `docs/adr/0002` 登记依赖方向和数据契约。
- 验证：`ruff check` 全绿、`pytest` 45 项通过；GUI 真启动冒烟（offscreen＋系统字体）渲染真实索引 48,009 文件／6,055 组／5 轨真实波形并截图；`QMediaPlayer` 实测解码源库 mp3（duration 4349ms、position 递增、零错误）；打包版 265 文件、exe 4.57 MB，资源内嵌 `_internal/audio_dedup/gui/assets/`，`--cli --version` 分发正常。

- 修复（2026-11-13）：打包版启动刷一堆黑窗。`--windowed` 的 exe 本身没有控制台，启动自动打开默认工作目录后要为组内每个文件解码波形，ffmpeg／ffprobe 是控制台程序，每被拉起一次就新建一个控制台窗口（实测启动瞬间 14 个 ffmpeg 各弹一个黑窗）。新增 `core/proc.py::hidden_kwargs()`，`audio.probe_duration`／`audio.decode_pcm_hash`／`fingerprint.decode_pcm` 统一带上 `CREATE_NO_WINDOW` 与隐藏窗口的 `STARTUPINFO`；不改命令、解码口径与统计逻辑。修复后同样 4 路并发解码波形，新建控制台 0 个，45 项测试仍全绿。

## 0.1.0 (2026-11-09)

- 建仓骨架：Python src 布局（07 模板 03-Python源码卡）、STRUCTURE.md、元文件、build.ps1。
- 扫描与索引：音频扩展名过滤、SQLite WAL 增量索引、超长路径 `\\?\` 支持、坏文件黑名单、消失文件标记。
- L1 字节级：同大小分组内 SHA256 比对。
- L2 音频级：native WAV／ffprobe 取时长，时长分桶±1 预筛候选，FFmpeg 流式解码 48kHz 单声道 PCM 后 SHA256；同 SHA256 只解码一次并传播；超时看门狗、空解码判错。
- 报告：Markdown＋CSV 分组报告（保留建议：无损优先→码率→路径短），原子写入；`scan`／`report` 子命令；MSVCRT 单实例文件锁。
- L3 感知疑似（2026-11-11）：numpy 频带能量差指纹（32 对数频带、相对/绝对本底、活跃位掩码、bit＋活跃位差异 BER）；倒排索引投票＋频带直方图兜底匹配；高/中/低疑似分级（0.10/0.25/0.35），只报告不处置；`l3` 子命令（线程池解码、指纹黑名单、断点续算）；选型实测见知识库项目 92《01-L3指纹选型实测》。
- 测试：33 项（含合成样本矩阵零误报、只读校验、复扫复用、黑名单、单实例锁、指纹正负例/静音/纯音/迁移/L3 端到端）。