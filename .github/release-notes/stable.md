## Cap 0.7.1 · Windows x64

### 同步上游

- 基于 Cap 上游 `7bbbf3f7c5`，包含 [Cap 0.7.0 的更新](https://github.com/CapSoftware/Cap/releases/tag/cap-v0.7.0)。
- 新增 Cap Notes 会议笔记，支持实时转录和会后摘要。
- 截图增加快速捕获、滚动截图、贴图和文字识别，并扩展截图编辑器。
- 新增纯音频录制，支持在录制中切换麦克风或摄像头。视频编辑器增加 Looks 预设。
- 同步 0.7.1 的录制启动、音频处理和 macOS 截图兼容性修复。[查看上游提交](https://github.com/CapSoftware/Cap/compare/cap-v0.7.0...7bbbf3f7c5)

### 本仓库修复

- 修复安装 vivo 办公套件 Windows 虚拟摄像头时，Cap 可能卡在设备初始化并提示「录制设备尚未就绪」的问题。
- Windows 摄像头格式查询使用独立的临时 Media Foundation 媒体源。读取器关闭时一并释放该源，正式摄像头采集使用自己的媒体源。

附件为 Windows x64 安装包。安装包未经商业代码签名，Windows SmartScreen 可能显示提示。
