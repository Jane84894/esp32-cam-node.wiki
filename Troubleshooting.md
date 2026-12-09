## 常见问题与排障

- **串口刷写失败**：确认串口可见、接线符合模块定义并且处于正确的刷写模式；完成后恢复正常启动，再看日志。
- **摄像头初始化不成功**：对照 OV2640 排线和 `esp32-cam.yaml` 的相机引脚，检查供电稳定性；不要先改一串参数再重新排查。
- **高分辨率卡顿**：默认 XGA，可测试较低分辨率来区分网络吞吐与设备端负载。HA 卡片没有画面时，先确认当前实体 ID 和设备是否在线。
- **无法添加到 HA**：用本机 secrets 配置中的 API 加密密钥，不要把凭据发到 Issues。

[Wiki 首页](https://github.com/Jane84894/esp32-cam-node/wiki) · [项目 README](https://github.com/Jane84894/esp32-cam-node#readme)
