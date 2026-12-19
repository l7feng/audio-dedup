# AGENTS.md — audio-dedup 协作与发版约定

本文件给后续接手的人/Agent 使用，只写现状与硬约束；面向使用者的口径见 [`README.md`](README.md)。

音效库重复音频识别工具：L1 字节级、L2 解码 PCM 哈希、L3 感知近三分层判定，Python 3.12 包 `audio_dedup` + PySide6 桌面界面，FFmpeg 为外部依赖。当前版本 `0.1.3`（`VERSION`）。

## 目录职责

- `src/audio_dedup/`：唯一可导入包，人手写源码。`cli.py` 是子命令入口（`scan` / `l3` / `report` / `export`）；`core/` 是判定与数据层（`scan` / `dedup` / `hashing` / `audio` / `fingerprint` / `peaks` / `store` / `export` / `report` / `quarantine` / `paths` / `proc`）；`gui/` 是 PySide6 界面（`app.py` 主窗口与默认 workdir、`data.py` 只读 `groups.json`、`theme.py` 取色、`widgets.py`），`gui/assets/` 放图标与品牌图。
- `tests/unit/`：pytest 用例与 `helpers.py`，只经安装后的 `audio_dedup` 包导入，不注入 `sys.path`。
- `docs/`：`0001-初始布局.md`、`0002-流式边导出与GUI数据契约.md` 两份 ADR，只追加不覆盖。
- `scripts/`：`build.ps1`（`setup` / `test` / `gui` / `package` 四个动作，唯一构建入口）、`run-gui.ps1`、`run-gui.cmd`、`gui-entry.py`（PyInstaller 入口）。
- `build/`：PyInstaller 中间物与样本、报告试跑产物，可再生、不手改、不进版本库。
- `Temp/`：一次性产物与实验脚本，`.gitignore` 忽略，只留占位 `.gitkeep`，可随时清空。
- 仓库根只放工程配置与文档：`pyproject.toml`、`requirements.lock`、`VERSION`、`README.md`、`CHANGELOG.md`、`STRUCTURE.md`、`env.md`、`.gitignore`。
- `STRUCTURE.md` 是落点契约（顶层分区表、落点路由表、命名、依赖方向），新增文件先按它的路由表判定归属。

## 命名

- 仓库名 `audio-dedup`；包名 `audio_dedup`；控制台入口 `audio-dedup`、`audio-dedup-gui`。
- 打包产物 `build\dist\audio-dedup-gui\audio-dedup-gui.exe`（onedir，同目录 `_internal\`）。
- 交付目录 `D:\Apps\audiodedup\app\`，其中 exe 名为 `audio-dedup-gui.exe`；发布包名 `audio-dedup-v<X.Y.Z>`。
- 主分支 `main`，发版标签 `vX.Y.Z`。
- 版本号只写在 `VERSION` 与 `src/audio_dedup/gui/app.py::APP_VERSION`，不写进目录名与文件名。

## 分支与提交信息

- trunk-based：改动直接提交到 `main`，不长期开分支；一次提交只含一个完整目的，可单独回滚。
- 提交信息用中文，格式 `<type>: <主题>`（现用 `feat` / `fix` / `chore` / `docs`）；格式化、搬文件不与功能混提。
- 远端为 `origin` → `https://github.com/l7feng/audio-dedup.git`。**未获用户授权不 push、不改写历史、不 force push**。

## 开发与运行

- 环境：Python 3.12，基座解释器固定 `D:\Ai-Files\Tools\BuildEnv\py312\python.exe`（`.venv` 由它创建，见 `env.md`）；FFmpeg 9.0.1（`ffmpeg` / `ffprobe` 在 PATH，或用 `--ffmpeg` / `--ffprobe` 指定）。
- 建环境：`.\scripts\build.ps1 setup`（建 `.venv`、`pip install -e .[dev]`、重生成 `requirements.lock`）。
- CLI：`.\.venv\Scripts\python -m audio_dedup.cli scan --root <音效库> --workdir <数据目录>`，另有 `l3` / `report` / `export` 三个子命令。
- GUI：`.\scripts\run-gui.ps1`（等价 `.\scripts\build.ps1 gui`），默认 workdir `D:/Apps/audiodedup/data`；GUI 依赖 PySide6（`pip install -e .[gui]`）。
- 源库全程只读：扫描不改源文件；隔离是同盘 rename + manifest，界面不提供永久删除路径。
- 同机协作：不自动打开 GUI 窗口、不抢前台与键鼠；需要目视确认的界面项写进回报待办。

## 构建与打包

- Python 包栈用 PyInstaller onedir：`.\scripts\build.ps1 package` → `build\dist\audio-dedup-gui\audio-dedup-gui.exe`（含图标与 `assets/` 数据文件；同一 exe 加 `--cli` 分发 CLI 子命令）。
- 交付位置 `D:\Apps\audiodedup\app\`：`audio-dedup-gui.exe`、`_internal\`、`README.md`、`VERSION`、`SHA256SUMS.txt`。
- `SHA256SUMS.txt` 覆盖交付目录全部文件，格式 `<sha256小写>  <相对路径>`（含 `_internal/...` 逐文件），LF 换行，兼容 `sha256sum -c`。
- 构建只走 `scripts/build.ps1`（内部用 `.venv` 里的 PyInstaller），不手工拼 PyInstaller 参数。

## 版本与发版

- SemVer（`MAJOR.MINOR.PATCH`）：日常开发不动版本号，只有更新交付版才发版；新功能升 MINOR，纯修复/文案升 PATCH。
- 版本单一真源 `VERSION`（`pyproject.toml` 由 hatch 动态读取），同步点：`VERSION`、`src/audio_dedup/gui/app.py::APP_VERSION`、`README.md` 的版本行、`CHANGELOG.md`。
- `CHANGELOG.md` 顶部维护 `## Unreleased`，发版改为 `## X.Y.Z (YYYY-MM-DD)`，最新在上。
- 发布顺序：`.\scripts\build.ps1 test` → `package` → 校验产物（字节数、文件数、启动）→ 覆盖 `D:\Apps\audiodedup\app\` → 重算 `SHA256SUMS.txt` → 回报。覆盖失败时中止并如实回报，不结束用户进程。
- 不发布没有 CHANGELOG 条目的版本。

## 运行数据落点

- 运行数据根固定 `D:\Apps\audiodedup\data`（`src/audio_dedup/gui/app.py::DEFAULT_WORKDIR`）：索引 `index.sqlite3`、报告、`groups.json`、`edges.csv`、隔离区都在其下。
- 覆盖方式：GUI 用 `--workdir` 或 `.\scripts\run-gui.ps1 -Workdir <目录>`；CLI 的 `--workdir` 由调用时显式指定。
- `groups.json` 是 GUI 唯一数据源，由 `core/export.py` 生成，含三层分组、文件元数据、L3 相似边与分级；GUI 不重算指纹、不碰源音频。
- 源码仓内不落运行数据；`build/` 只放可再生的样本与打包中间物。
- 源音效库（如 `E:\音效库-New`）只读，运行数据不写回源库。

## 禁止进仓与禁止改动

- 禁止进仓（`.gitignore` 已覆盖）：`.venv/`、`build/`、`dist/`、`__pycache__/`、`*.pyc`、`.pytest_cache/`、`.ruff_cache/`、`*.egg-info/`、`_shots/`、`*.bak-*`、`*_bak-*`、`node_modules/`、`*.log`、`Temp/*`。
- 不手改：`build/`、`.venv/`、`src/audio_dedup.egg-info/`。
- `requirements.lock` 只在依赖变更时由 `build.ps1 setup` 重生成，不手工编辑。
- `docs/` 下的 ADR 只追加不覆盖；`STRUCTURE.md` 的落点表随新目录同步。
- 判据：一条路径能否进仓，看它能否由仓库内容确定性重建。

## 常用命令

- 建环境：`.\scripts\build.ps1 setup`
- 测试：`.\scripts\build.ps1 test`（`ruff check src tests` + `pytest`）；当前基线 `ruff` 全绿、`pytest` 45 passed。
- 仅 pytest：`.\.venv\Scripts\python -m pytest -q`；仅 lint：`.\.venv\Scripts\python -m ruff check src tests`。
- GUI：`.\scripts\run-gui.ps1`；打包：`.\scripts\build.ps1 package`。
- 收尾：清掉 `build\`、临时日志与一次性脚本，仓库内不留构建产物。
