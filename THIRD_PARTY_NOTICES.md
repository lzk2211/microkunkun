# 第三方素材与依赖

- **Microduck 3D 模型**　Pollen Robotics 及上游贡献者。原始 STL／MJCF 取自 [microduck_rl 固定提交 e8a2de5](https://github.com/pollen-robotics/microduck_rl/tree/e8a2de510b6cb5062e9ccab8b41f2d47f2186504/src/mjlab_microduck/robot/microduck)。驾驶舱以 Microduck-kissqy V315 转换后的可视模型为基础，进一步做了网格减面、坐标量化与关节显示适配，并嵌入 `index.html`。此派生模型按 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 提供。
- **板端 WebSocket 客户端**　`control/releases/` 中的 websocket-client 副本采用 Apache-2.0。许可全文随各版本的 `vendor/WEBSOCKET-CLIENT-LICENSE.txt` 分发。
- **Android 依赖**　[JSch](https://github.com/mwiede/jsch) 采用 BSD-3-Clause，[Bouncy Castle](https://www.bouncycastle.org/licence.html) 采用其发布的许可。版本定义见 `android/app/build.gradle`。
- 相机离线示意画面为本次发布制作。截图展示相同版本的界面和示意数据。
