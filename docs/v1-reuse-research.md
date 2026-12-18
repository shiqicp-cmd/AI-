# 首版开源与硬件调研

这是文档核对后的初选。没有刷写设备、实测语音、验证国内成交价或确定最终物料清单。

| 候选 | 首版用法 | 需要验证 |
| --- | --- | --- |
| [ESP-IDF 的 I2S USB 示例](https://github.com/espressif/esp-idf/tree/master/examples/peripherals/i2s/i2s_advance/i2s_usb) | 首选固件参考。示例覆盖 ESP32-S3、ES8311、USB Audio Class 的录放 | 将示例的 codec 引脚映射到候选板。验证 Windows 同时识别麦克风、扬声器和触摸控制通道。示例未验证这款板上的组合接口 |
| [小智 ESP32](https://github.com/78/xiaozhi-esp32/blob/main/docs/websocket.md)及[自托管后端](https://github.com/xinnan-tech/xiaozhi-esp32-server) | 借鉴设备音频和会话，也可用网络版做快速语音基线 | 上游设备协议走网络。USB 有线原型另选传输，记忆、项目观察和迁移验收由本项目负责 |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | Windows 本地中文语音识别、语音合成和语音活动检测的候选 | 实测混说中文和技术术语的转录与延迟。逐个核查模型权重和音色授权 |
| [Project AIRI](https://github.com/moeru-ai/airi) | 参考陪伴表达、Windows 语音体验和人格配置 | 首版只借鉴相关实现。屏幕表现和数字角色渲染暂不进入设备 |
| [Win32 窗口与进程识别](https://learn.microsoft.com/en-us/windows/desktop/api/winuser/nf-winuser-getwindowthreadprocessid) | 按登记应用识别前台窗口 | 进程标识只能识别应用，不能单独确认是哪个项目。首版用登记窗口或编辑器提供的工作区信息，验证同一编辑器的多项目场景 |
| [SQLite](https://sqlite.org/backup.html) | 本地保存身份、任务、记忆和纠正。使用一致的备份与独立的可读导出 | 定义备份版本和迁移测试，确认恢复后旧项目关联与身份均保留，应用授权重新建立 |

## 开发板初选

优先验证 [M5Stack Atom VoiceS3R](https://docs.m5stack.com/en/core/Atom_VoiceS3R)。官方规格为 24 × 24 × 16.8 mm，使用 ESP32-S3、ES8311、内置麦克风和扬声器，提供 USB-C 及外设接口。官网页面标价 14.50 美元，未包含国内渠道溢价、运费和配件。[官方商品页](https://shop.m5stack.com/products/atom-echos3r-smart-speaker-dev-kit)

触摸区先考虑外接触摸模块，按键调试阶段可代替触摸。打壳前先在 Windows 验证录音、播放、触摸事件、断连后本地反馈和重新枚举。Windows 有 [USB Audio 2.0 类驱动](https://learn.microsoft.com/en-us/windows-hardware/drivers/audio/usb-2-0-audio-drivers)，具体固件的 USB 描述符仍需实测。

备选路线是已有的 ESP32-S3 板、兼容的 ES8311 音频板、触摸模块和扬声器，优先复用手头器件。若同一 USB 口同时承载音频和控制成为主要难点，可先在台架上用独立的电脑音频设备和 USB 设备控制通道跑通核心体验。台架通过后仍需验证装置自身的有线音频和控制，才能完成首版硬件验收。
