## 安装与使用

1. 用 ESP32-CAM（OV2640）和 USB 串口模块，按 README 的 GPIO 表检查接线。首次上传时准备稳定供电和真实串口。
2. 安装 ESPHome，用模板创建本机 `secrets.yaml`，通过 `openssl rand -base64 32` 生成独立 API 加密密钥。运行：

   ```sh
   esphome compile esp32-cam.yaml
   esphome upload esp32-cam.yaml
   ```

3. 设备上线后在 Home Assistant 的 ESPHome 集成添加节点，从设备页确认摄像头实体和补光开关。Lovelace 卡片使用当前实际实体 ID。首次联网后再考虑 OTA。

[Wiki 首页](https://github.com/Jane84894/esp32-cam-node/wiki) · [项目 README](https://github.com/Jane84894/esp32-cam-node#readme)
