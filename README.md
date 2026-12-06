# 真实之境 · TrueView

**非镜像镜子 / Non-Mirrored Mirror for Android**

这是我的第一个项目。我想做一面打开就能用的手机镜子，让人能用前置摄像头实时看到自己面对他人时的左右方向。举起左手，手会出现在屏幕右边。对着镜头展示一张纸，纸上的字可以正常阅读。

My first Android project is a mirror and selfie camera that opens directly to a live, unmirrored front-camera view. Raise your left hand and it appears on the right side of the screen, as it would to someone facing you.

## 功能 / Features

| 中文 | English |
| --- | --- |
| 默认以非镜像模式打开前置摄像头。 | Opens directly to an unmirrored front-camera preview. |
| 轻点右上角按钮，切换并保持镜像或非镜像。 | Tap the top-right button to toggle between mirrored and unmirrored views. |
| 长按按钮临时翻转，松手恢复原模式。 | Hold the same button to flip temporarily. Release to restore the previous view. |
| 实时预览按原比例居中裁切，铺满屏幕。 | The live preview fills the screen with a proportional center crop. |
| 快门将完整画幅的非镜像照片存入系统相册。 | The shutter saves the full camera frame as an unmirrored photo to the phone's gallery. |

## 安装 / Install

[下载 APK / Download APK](FrontView-1.2.apk)

版本 / Version **1.2** · Android 10+ (API 29+)

安装后打开「正面相机」，允许摄像头权限即可使用。照片保存在系统相册的「正面相机」目录。应用可以离线使用。

Open the installed app, shown as 正面相机, and grant camera permission. Photos are stored locally in the 正面相机 album. The app works offline.

## 源码 / Source code

使用原生 Java 和 Android Camera2 构建。 / Built with Java and Android Camera2.

[下载源码 / Download source](FrontView-1.2-source.zip)。构建说明在压缩包的 `app/README.md`。 The archive includes build instructions in `app/README.md`.
