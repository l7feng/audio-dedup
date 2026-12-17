# env

## 运行时版本（2026-12-18 更新）

- 基座解释器：`D:\Ai-Files\Tools\BuildEnv\py312\python.exe`（便携 Python 3.12.14，7FENG / WORK-I9 统一路径，含 tkinter）。`.venv` 用它创建，`build.ps1 setup` 优先调用它；该路径不存在时才退回 PATH 的 `python`。
- FFmpeg 9.0.1-full / ffprobe 同目录（Gyan.FFmpeg winget 包，PATH 可达）：
  `C:/Users/Administrator/AppData/Local/Microsoft/Winget/Packages/Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe/ffmpeg-9.0.1-full_build/bin/`
- 运行时第三方 Python 依赖：无（标准库 + FFmpeg 子进程）；dev 依赖 pytest / ruff 由 `requirements.lock` 锁定。

## 重建

```powershell
& "D:\Ai-Files\Tools\BuildEnv\py312\python.exe" -m venv .venv
.\.venv\Scripts\python -m pip install -e .[dev]
.\.venv\Scripts\python -m pip freeze --exclude-editable > requirements.lock
.\scripts\build.ps1 test
```

或直接 `.\scripts\build.ps1 setup`（同效果，建 .venv 时优先用上面的统一解释器）。`.venv/` 不入库、不进同步，各机用统一解释器本机重建；FFmpeg 需另行安装（winget `Gyan.FFmpeg`）。