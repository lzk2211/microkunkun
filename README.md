<div align="center">

# 小鸭驾驶舱 · Microduck Cockpit

**在 Android 上驾驶你的 Microduck。**

横屏双摇杆、第一视角、双向通话与实测 3D 姿态，集中在一块手机屏幕上。

[下载 Android APK](https://github.com/lzk2211/microkunkun/releases/latest) · [快速开始](#快速开始) · [从源码构建](#从源码构建)

<img src="docs/screenshots/cockpit.png" alt="横屏驾驶舱，包含相机示意画面、ToF、双摇杆和快捷动作" width="920">

</div>

## 车库与驾驶舱

| 工作台 | 头部控制 |
| --- | --- |
| <img src="docs/screenshots/workbench.png" alt="工作台中的 3D 小鸭和板端状态" width="480"> | <img src="docs/screenshots/head-control.png" alt="头部模式中的转头最大幅度和四向目标角度" width="480"> |
| 查看关节、IMU 与传感器。在连接设备时读取主板状态。 | 用百分比设置满推范围。四向角度表示指令上限，实机角度由舵机回读。 |

截图来自 0.5.4 的离线演示。相机是示意画面，动作和姿态用于预览界面。

## 已实现

- **驾驶与动作** · 行走、转向、头颈控制、转头幅度、START 回 HOME／解锁、STOP 卸力。动作列表随板端能力更新。
- **相机与测距** · IMX219 第一视角、ToF 8×8 距离分布和分格查看。
- **双向通话** · 手机麦克风发到小鸭喇叭，小鸭麦克风回传到手机。
- **实测姿态** · 可查看 15 个关节、IMU、相对里程计、CPU 温度与占用、内存占用。电量百分比在板端有电量计数据时显示。
- **离线演示** · 无须连接机器人，可体验摇杆，以及坐下、站起、装死等模型动画。

## 快速开始

1. 在 Android 9 或更新版本上安装 [Releases 中的 APK](https://github.com/lzk2211/microkunkun/releases/latest)。
2. 只想体验界面时，直接进入驾驶舱。按 START 回 HOME，锁定后再按 START 解锁。
3. 使用真机时，让手机与 Zero 3W 网络互通。打开「连接小鸭」，填写机器人的地址、SSH 用户名、端口和登录密码。若提示新指纹，核对设备身份后再信任。
4. 首次使用实机功能时，按[板端部署说明](control/README.md)确认手机接口版本。相机、ToF、通话和扩展动作依赖相应板端服务及外设。

测试配置为 Microduck-kissqy R3、Radxa ZERO 3W、HD1910 舵机和 `control.130-local` 手机接口层。原生运动由项目配套的 `robotd` 提供。

## 从源码构建

使用 JDK 17 或 21、Android SDK 35。Android Studio 打开 `android/`，默认调试包可用于本机安装。

```sh
cd android
./gradlew :app:assembleDebug
python3 -m unittest discover -s tests
```

APK 输出为 `android/app/build/outputs/apk/debug/app-debug.apk`。

- `index.html` 提供工作台、驾驶舱、3D 渲染与离线演示。
- `android/app/` 提供 Android 封装、SSH 会话与音视频桥接。
- `control/releases/` 提供复制到 Zero 3W 的手机接口脚本。

## 路线图

本地人脸和骨骼跟踪、离线语音口令、可选云端对话，以及能编排动作与台词的玩法工坊。

## 致谢与素材

硬件和运动运行时建立在 [Microduck-kissqy](https://github.com/kissqy/Microduck-kissqy) 及 [Pollen Robotics Microduck](https://github.com/pollen-robotics/microduck) 的工作之上。这是独立的 Android 驾驶舱项目。3D 网格、依赖及相关素材的来源和许可见 [第三方说明](THIRD_PARTY_NOTICES.md)。
