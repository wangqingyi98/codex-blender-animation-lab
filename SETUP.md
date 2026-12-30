# Windows 环境与排错

[回到任务书](START-HERE.md) · [案例与可选工具](RESEARCH.md)

下列是上游文档中的安装入口。操作前核对当前发行版和已有配置。这份记录不代表已经安装。

## 0　阿哈静帧测试优先读这里

按 [阿哈任务书](START-HERE.md) 执行。下载 [MMD Tools 对应发行版](https://github.com/MMD-Blender/blender_mmd_tools/releases)，先查 [兼容表](https://github.com/MMD-Blender/blender_mmd_tools)，在目标 Blender 的偏好设置中从磁盘安装对应插件包并启用。确认存在 PMX 导入入口，实际导入后检查中文路径与贴图。MCP 用于交互，bpy 用于可复现渲染。第 1 节的 FFmpeg、ffprobe 和第 4 节仅供 [风铃动画](WINDBELL.md) 使用。静帧验收见任务书第五节。

## 1　最小环境

从 [Blender 官方下载页](https://www.blender.org/download/) 获取与模型兼容的稳定版，优先 5.2 LTS。已有可用版本可复用。Windows 可用官方 ZIP 放在独立用户目录，不必替换旧版。记录实际 blender.exe 路径，单独用 --version 测试。准备 [uv](https://docs.astral.sh/uv/)、Python 3.10+ 和 [FFmpeg / ffprobe](https://ffmpeg.org/download.html)。不要替换 Blender 内置 Python。只在使用下面 npx 路径时需要 Node.js 22.20+ 和 Git。

## 2　只接一个 MCP

参考 [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender)。有 Codex CLI 时，先查已有配置。以下为手动方式，已配置的步骤跳过，避免与自动 setup 重复。

```powershell
codex mcp list
codex mcp add blender -- uvx mcp-for-blender
uvx mcp-for-blender install-addon
```

在 Blender 首选项的 Add-ons 中启用 Interface: MCP for Blender。没有 CLI 时，按上游 Codex 文档在应用 MCP 设置里新增本地 stdio 服务，命令 uvx，参数 mcp-for-blender。保留原有服务和配置备份。确认仅本机可访问，避免对局域网开放。能运行 Python 的插件只连接受信任的客户端。

**验收**　在临时空场景中，通过 MCP 查询版本和场景，创建名为 Probe 的物体，读回名称与变换，移除测试物体。配置列表出现服务名只证明已登记。插件没连上时检查是否选对 Blender 版本、插件是否启用、进程是否读取到 uvx 路径及端口是否冲突。不要关闭未保存工程。

## 3　项目级 Skill

[Conceptual Smooth Rigging](https://github.com/gokayfem/conceptual-smooth-rigging) 安装时选择 Codex 和当前项目。先审查来源与脚本。

```powershell
npx skills add gokayfem/conceptual-smooth-rigging
```

也可以用上游发布的 Skill ZIP，只将对应技能目录解压到项目 .agents/skills/conceptual-smooth-rigging/。核对 SKILL.md 和引用脚本是否齐全。若当前会话未发现新技能，直接阅读该文件执行检查，记录待新会话验证的部分。不要把其他角色专用的修正值直接施加给当前角色。

## 4　检查交付

以下示例假设从独立工作目录运行，PNG 编号从 0001 到 0240。输出路径已有文件时改用新版本名。

```powershell
ffmpeg -n -framerate 24 -start_number 1 -i "frames/%04d.png" -frames:v 240 -c:v libx264 -crf 17 -pix_fmt yuv420p -movflags +faststart "silent.mp4"
ffmpeg -n -i "silent.mp4" -i "bell.wav" -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -af apad -t 10 -movflags +faststart "windbell.mp4"
ffprobe -v error -count_frames -show_entries stream=codec_name,width,height,avg_frame_rate,nb_read_frames:format=duration -of json "windbell.mp4"
```

bell.wav 应从时间零开始，前段留白，在约 2 秒处响铃。检查视频流 240 帧、24 fps、时长 10 秒和音频存在。另看连续预览核对表演，不用文件存在或帧数代替画面验收。若 MCP 需要重启，保存进度后先用 Blender 自带 bpy 脚本完成本地渲染，另列未通过的连接测试。
